# Review: Data Architecture

CEDARS v2 read against the standard concerns of data-intensive systems design — the
vocabulary here is Kleppmann's *Designing Data-Intensive Applications*: data models
and encoding, indexing and retrieval, transaction boundaries and isolation, and the
idempotency requirements that at-least-once message delivery imposes on consumers.

Reviewed 2026-09-22 against `feature/v2-platform`. The stated scale target is **10
million notes per project**, and several findings below are only problems at that
scale — they are fine today and will not be fine then.

## What is sound

**Invariants are enforced in the database.** DDIA's argument for pushing
constraints down to the storage layer is that application-level checks cannot be
made safe under concurrency. CEDARS does this:

```python
# backend/app/connectors/models.py:74, :115
UniqueConstraint("project_id", "patient_id_ext", name="uq_patient_ext_id")
UniqueConstraint("project_id", "text_id",        name="uq_note_text_id")
# backend/app/nlp/models.py:18
UniqueConstraint("note_id", "sentence_number",   name="uq_sentence_note_pos")
```

These are real natural keys, scoped per project, which is exactly right for a
multi-tenant schema.

**Work claiming uses the correct primitive.** `SELECT … FOR UPDATE SKIP LOCKED`
(`backend/app/worker.py:183`) lets N workers drain a queue table without
contending on the same row and without a distributed lock. Getting this wrong
produces either duplicate processing or a serialised worker pool; the codebase gets
it right.

**Retry semantics are a decision, not a default.** `max_tries = 1` with a comment
explaining that ARQ-level retries would re-run jobs whose DB state is already marked
`FAILED` (`backend/app/worker.py:455`). Retries are handled deliberately at the
layers that can reason about them — LiteLLM for LLM calls, the circuit breaker for
runs.

**Ingestion is batched and bounded.** Connectors fetch in 1,000-row batches
(`backend/app/connectors/service.py:183-193`) rather than materialising a whole
table. Fan-out from search queries is explicitly bounded.

## D1 — `JSON` columns instead of `JSONB`

**Severity: medium. Effort: one migration.**

Every JSON column in the schema is `sa.JSON()`, which the PostgreSQL dialect renders
as `json`, not `jsonb`:

```python
# backend/app/connectors/models.py:88, :128
sa_column=Column("metadata", JSON, nullable=False, server_default="{}")
# and in all 25 migrations, e.g.
# migrations/versions/afa309181dae_add_data_sources_patients_notes_tables.py:48
sa.Column('metadata', sa.JSON(), server_default='{}', nullable=False)
```

`CLAUDE.md` describes the v2 database as "PostgreSQL (JSONB for flexibility)". That
is not what is deployed.

The difference is not cosmetic. Postgres `json` stores the original text verbatim and
re-parses it on **every** access; `jsonb` stores a decomposed binary form, parsed once
on write. More importantly, `json` cannot be GIN-indexed, so any query that filters
on a key inside `notes.metadata` or `patients.metadata` must sequentially scan and
parse every row. At 10M notes that is not a slow query, it is an unavailable one.

DDIA's framing is that a document field is only as useful as your ability to index
it. Right now these columns are write-only in practice.

The counter-argument for `json` is preservation of key order and duplicate keys.
Neither matters here — these are application-authored dictionaries.

**Fix:** migrate to `postgresql.JSONB` with `USING col::jsonb`, then add GIN indexes
on the metadata columns that are actually queried. Cheap now, expensive at 10M rows,
because the rewrite takes an `ACCESS EXCLUSIVE` lock proportional to table size.

## D2 — `OFFSET` pagination

**Severity: medium at target scale.**

```python
# backend/app/connectors/service.py:741-742, :773-774
.offset(offset).limit(limit)
# backend/app/pipeline/orchestrator.py:451-452, :467-468
.limit(limit).offset(offset)
```

`OFFSET n` requires the database to produce and discard n rows. Cost grows linearly
with page depth, so the patient browser is fast on page 1 and unusable on page 5,000.
The same query is also vulnerable to rows shifting between requests, which shows up
as items appearing twice or being skipped during paging.

**Fix:** keyset (cursor) pagination — `WHERE (created_at, id) < (:last_ts, :last_id)
ORDER BY created_at DESC, id DESC LIMIT :n`. Constant cost per page and stable under
concurrent writes. Requires a composite index on the sort key, which the planned
index migration should include anyway.

Worth being pragmatic: keep `OFFSET` for any UI that only ever shows the first few
pages, and fix it where deep paging is real — note lists and patient lists.

## D3 — `SELECT *` with `LIMIT/OFFSET` against Databricks

**Severity: medium. This one costs money.**

```python
# backend/app/connectors/databricks.py:87
f"SELECT * FROM {_fqn(config)} LIMIT {int(batch_size)} OFFSET {int(offset)}"
```

Two compounding problems in an ingestion loop that runs once per 1,000 rows:

1. **`OFFSET` on a distributed query engine re-scans.** Databricks has no cheap way
   to skip rows; each batch re-reads and discards everything before it. Ingesting a
   10M-row table in 1,000-row batches means roughly 10,000 queries whose scanned
   volume grows linearly — quadratic total work, billed as warehouse time.
2. **`SELECT *` defeats columnar storage.** Delta is columnar; projecting only the
   columns the connector maps is usually an order-of-magnitude less I/O. Pulling
   every column also drags whatever wide fields the source table happens to carry,
   and makes the ingest silently sensitive to upstream schema changes.

There is also a `SELECT COUNT(*)` for the row-count pre-check
(`databricks.py:72`), which is a full scan on a large Delta table.

**Fix:** project explicit columns from the configured mapping; page by a stable key
(`WHERE id > :last ORDER BY id LIMIT :n`) rather than `OFFSET`; or drop paging and
stream a single cursor, which the `databricks-sql-connector` supports and which
`asyncio.to_thread` (`databricks.py:162`) already isolates correctly. For repeat
ingests, a watermark on a modification timestamp — or Delta change data feed — turns
a full re-scan into an incremental read.

## D4 — Read-then-write dedupe instead of `ON CONFLICT`

**Severity: medium.**

```python
# backend/app/connectors/service.py:570-593
# Batch duplicate check: collect all text_ids, query once
existing_text_ids: set[str] = {r[0] for r in existing_result.all()}
...
if text_id in existing_text_ids:   # in-memory check
    continue
```

This is the read-modify-write cycle DDIA warns about, and the unique constraints from
D1's "what is sound" section are what catch it. Two concurrent ingestion jobs — or
one job retried after a partial failure — both read "not present" and both insert.
One wins; the other raises `IntegrityError` and fails the batch. The correct
behaviour for a retried ingestion is to converge, not to error.

The batch-query optimisation is good instinct; the problem is that the check and the
write are not atomic.

Two secondary problems in the same function, both scale-only:

- `existing_text_ids` holds every existing `text_id` for the project in memory. At
  10M notes that is a multi-hundred-megabyte Python set inside a worker process.
- `patient_cache` (`service.py:431`, `:582`) grows without bound for the same reason.

**Fix:** `INSERT … ON CONFLICT (project_id, text_id) DO NOTHING` — or `DO UPDATE` for
the re-fetch path, which already wants update-or-insert semantics
(`service.py:423-472`). This makes ingestion genuinely idempotent, which is the
property at-least-once job delivery requires of its consumers, and it deletes the
in-memory set entirely.

## D5 — Audit writes commit the caller's transaction

**Severity: high. Effort: small.**

```python
# backend/app/audit/service.py:14-33
async def log_action(session: AsyncSession, ...) -> None:
    """Append an audit entry. Fire-and-forget — logs but never raises."""
    try:
        entry = AuditEntry(...)
        session.add(entry)
        await session.commit()      # ← commits everything else pending too
    except Exception:
        await session.rollback()    # ← rolls back everything else too
```

`log_action` receives the caller's request-scoped session and calls `commit()` on it.
Because a SQLAlchemy session holds one transaction, this commits **whatever else the
caller had in flight**, not just the audit row. A handler that mutates several rows
and audits partway through has its work committed at that point; if a later step
fails, the earlier writes are already durable. The `except` branch is worse — it
rolls back the caller's uncommitted work as a side effect of an audit failure.

This is a transaction-boundary violation in the precise sense DDIA means: the unit of
atomicity no longer corresponds to the unit of business meaning, and the docstring's
"never raises" guarantee is achieved by quietly breaking the caller's atomicity.

**Fix:** pick one of two clear semantics and document it.

- *Audit inside the caller's transaction:* `session.add(entry)` and **no commit** —
  the audit row lands when the caller commits and vanishes when it rolls back. Right
  choice when an audit entry for uncommitted work would be a lie.
- *Audit independent of the caller:* open a fresh short-lived session, commit there.
  Right choice when the audit trail must survive a failed operation — e.g. logging
  denied access attempts.

For a clinical audit trail I would take the first as the default and use the second
deliberately for security events.

## D6 — Note text stored inline, no partitioning

**Severity: low now, structural at target scale.**

`Note.text` is a `Text` column on the main `notes` table
(`backend/app/connectors/models.py:125`). Postgres will TOAST large values out of
line, which handles the worst case, but the table still carries every note body in
its primary heap. Any query that selects the whole row drags the text with it, and
`notes` is the table most often scanned for counts and status rollups.

v1 kept note bodies in MinIO and metadata in MongoDB. v2 consolidated into Postgres,
which is a real simplification — one store, transactional consistency between a note
and its annotations — but it trades away the separation of hot metadata from cold
blobs.

There is also no partitioning strategy. `notes` and `annotations` are the two tables
with 10M-row ambitions, and both are naturally partitionable by `project_id`, which
is already in every query predicate and every index.

**Fix (when the scale is real, not before):** ensure hot paths project explicit
columns and never `SELECT *` on `notes`; then consider `PARTITION BY LIST (project_id)`
or hash partitioning. Partitioning makes per-project deletion a `DROP TABLE`
rather than a 10M-row `DELETE`, which for a research platform where projects end is
a substantial operational win.

## D7 — No statement timeouts or read/write split

**Severity: low.**

Nothing sets `statement_timeout`. A single pathological analytical query — a stats
rollup over a large project, an unindexed `metadata` filter per D1 — can occupy a
connection indefinitely and, with a small pool, stall the API. A conservative
per-session timeout is a few lines in the engine configuration and converts a
cascading outage into one failed request.

Similarly, the Aurora deployment has a reader endpoint that nothing uses. Stats,
export, and the job dashboard are all read-only and latency-tolerant; routing them to
a replica is the cheapest available headroom. Worth doing only once the read-after-write
implications are thought through — the annotation UI must not read stale data
immediately after a decision.

## Priority order

1. **D5** — smallest fix, actively corrupts transaction boundaries today
2. **D1** — one migration, and the cost of deferring grows with table size
3. **D4** — makes ingestion retry-safe, which the queue's delivery semantics require
4. **D3** — direct warehouse cost, worsens with every ingest
5. **D2** — needed before the patient browser meets a large project
6. **D6, D7** — at the point where 10M notes stops being a target and becomes a number
