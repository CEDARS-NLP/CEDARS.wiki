# CEDARS Engineering Wiki

Engineering-facing documentation for CEDARS: where the v2 platform stands, how it
is put together, and where it diverges from established practice in data-intensive
and AI systems design.

User-facing documentation (admin manual, annotator manual, file formats, query
syntax) lives in [`docs/`](https://github.com/CEDARS-NLP/CEDARS/tree/main/docs) and
is published via MkDocs. This wiki is for the people building the thing.

*Last reviewed: 2026-09-22, against branch `feature/v2-platform`.*

## Pages

| Page | Contents |
|---|---|
| [Architecture Overview](Architecture-Overview) | Module map, request and data flow, current status |
| [Review: Data Architecture](Review-Data-Architecture) | Storage, indexing, pagination, job semantics — read against *Designing Data-Intensive Applications* |
| [Review: AI Engineering](Review-AI-Engineering) | Evaluation, reproducibility, prompt management, cost — read against *AI Engineering* |
| [Review: Platform and Deployment](Review-Platform-and-Deployment) | Auth, secrets, MSK deployment practice, Databricks integration |

## Where we are

v2 is a full reimplementation, not a migration: Flask → FastAPI, Jinja2 → React +
TypeScript, MongoDB → PostgreSQL, single-project → multi-tenant. The v1 Flask app
(`cedars/`) still exists in-tree and still runs; v2 lives in `backend/` and
`frontend/`.

**Shipped and working**

- Multi-project platform with JWT cookie auth and per-project roles (admin,
  annotator, viewer) plus a global platform-admin role
- File-upload and Databricks ingestion connectors behind a plugin interface
- spaCy NLP pipeline with regex/proximity search-query matching
- LLM predictors across providers via LiteLLM, plus PINES
- Unified evaluation session: sample → review → commit → validated predictor
- Patient-first annotation review UI, CSV/JSON export, background job dashboard
- Audit log, Prometheus metrics, ARQ worker pool
- Terraform ECS stack in `infra/cedars-v2/`; first full deploy succeeded 2026-07-01

**Rough size**

| | |
|---|---|
| Backend | ~13,600 lines Python across 9 domain modules |
| Frontend | ~9,400 lines TypeScript/React |
| Migrations | 25 Alembic revisions |
| Tests | 347 tests across 40 files; runs on SQLite by default, Postgres via `CEDARS_TEST_POSTGRES=1` |

**In flight**

- MSK SSO (Ping → Cognito → FastAPI as OIDC client). Design agreed, not yet
  written up as a spec. Blocked on an ACM certificate for the internal ALB.
- Database scale work targeting 10M notes per project
- Patient browser for attending oversight

## Findings summary

Detail and file references on the review pages. Ordered by what I would fix first.

| # | Finding | Severity | Page |
|---|---|---|---|
| S1 | LLM API keys stored in plaintext and served to any project viewer | High | [Platform](Review-Platform-and-Deployment) |
| S2 | Refresh tokens cannot be revoked | High | [Platform](Review-Platform-and-Deployment) |
| D5 | Audit writes commit the caller's transaction | High | [Data](Review-Data-Architecture) |
| D1 | `JSON` columns instead of `JSONB` throughout | Medium | [Data](Review-Data-Architecture) |
| D4 | Read-then-write dedupe instead of `ON CONFLICT` | Medium | [Data](Review-Data-Architecture) |
| A3 | Run snapshots omit the prompt template | Medium | [AI](Review-AI-Engineering) |
| A4 | No inter-annotator agreement measurement | Medium | [AI](Review-AI-Engineering) |
| D2/D3 | `OFFSET` pagination, including against Databricks | Medium | [Data](Review-Data-Architecture) |
| S3 | Open registration, no rate limiting | Medium | [Platform](Review-Platform-and-Deployment) |
| A7 | No LLM response cache | Low | [AI](Review-AI-Engineering) |

## What the codebase already gets right

Worth stating plainly, because the review pages are by nature a list of problems.

- **Work claiming is correct.** `with_for_update(skip_locked=True)`
  (`backend/app/worker.py:183`) is the right primitive for a multi-worker queue and
  is easy to get wrong.
- **Natural keys are enforced in the schema**, not just in application code —
  `(project_id, patient_id_ext)`, `(project_id, text_id)`,
  `(note_id, sentence_number)`.
- **Retry policy is deliberate and documented.** `max_tries = 1` with a comment
  explaining that ARQ-level retries would re-run jobs whose DB state is already
  `FAILED` (`backend/app/worker.py:455`). A considered choice beats a default.
- **Databricks identifiers are validated** before interpolation
  (`backend/app/connectors/databricks.py:36-44`), closing the obvious injection path.
- **LLM provider quirks are consolidated in one place** (`backend/app/llm/client.py`)
  with comments explaining *why* each workaround exists.
- **Evaluation was built first.** Most LLM applications bolt evaluation on after
  the fact, if ever. See the [AI Engineering review](Review-AI-Engineering).
