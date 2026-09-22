# Architecture Overview

How CEDARS v2 is assembled. Written for someone who needs to change it.

## Stack

| Concern | Choice |
|---|---|
| API | FastAPI, async throughout |
| ORM | SQLAlchemy 2.0 + SQLModel, Alembic migrations |
| Database | PostgreSQL (Aurora in deployment) |
| Queue | ARQ on Redis, single worker pool |
| Object storage | S3-compatible (MinIO locally, native S3 deployed) |
| Frontend | React + TypeScript, Vite, shadcn/ui, TanStack Query |
| Auth | JWT access + refresh in httpOnly cookies |
| LLM access | LiteLLM, multi-provider |
| NLP | spaCy + regex/proximity search queries |
| Deployment | Docker Compose locally; ECS Fargate via Terraform |

## Module map

The backend is organised by domain, each module owning its models, schemas, router,
and service layer. This is the main structural improvement over v1, where
`cedars/app/db.py` grew to roughly 2,200 lines mixing data access, business logic,
NLP coordination, and queue management.

```
backend/app/
├── auth/          JWT issuance, password hashing, User model
├── projects/      Project CRUD, membership, per-project stats
├── connectors/    DataSource, Patient, Note models; file upload + Databricks
├── nlp/           spaCy engine, sentence splitting, search-query matching
├── pipeline/      EventConfig, PipelineRun, PatientTask; run orchestration
├── predictors/    LLM and PINES predictor configs, testing, activation
├── evaluation/    Unified evaluation sessions, judgments, validated predictors
├── annotations/   Annotation CRUD, review workflow, bulk prediction
├── export/        CSV/JSON export, Databricks export
├── jobs/          BackgroundJob model, job executors
├── audit/         Append-only audit log
├── admin/         Platform-admin queue/worker/job monitoring
├── llm/           Shared LiteLLM plumbing
├── common/        DB session, S3 client, crypto, utils
├── config.py      Pydantic settings, CEDARS_ env prefix
├── dependencies.py get_current_user, require_project_role
└── worker.py      ARQ WorkerSettings and task entry points
```

Largest files, as a proxy for where complexity has accumulated:

| File | Lines |
|---|---|
| `evaluation/service.py` | 1,460 |
| `connectors/service.py` | 777 |
| `evaluation/router.py` | 542 |
| `pipeline/orchestrator.py` | 540 |
| `annotations/review_service.py` | 531 |
| `frontend/src/projects/AnnotationsPage.tsx` | 1,561 |

`evaluation/service.py` and `AnnotationsPage.tsx` are the two places where the v1
god-module pattern is starting to reappear. Both are candidates for splitting before
they grow further.

## Authorization

Two layers, and they are separate on purpose:

- **`get_current_user`** (`dependencies.py:12`) reads the `access_token` cookie,
  decodes the JWT, loads the user, and checks `is_active`. This is authentication.
- **`require_project_role(*roles)`** (`dependencies.py:32`) resolves the caller's
  `ProjectMember` row for the path's `project_id` and checks the role against the
  allowed set. Platform admins bypass. This is authorization.

Project listing is membership-filtered, so users only see projects they belong to.
Every project-scoped route declares its required roles as a dependency, which means
access control is visible in the route signature rather than buried in the handler.

## Data flow: ingestion to annotation

```
1. Data source configured  →  DataSource row, secrets encrypted at rest
2. Ingestion job (ARQ)     →  connector.fetch() in 1,000-row batches
                           →  Patient + Note rows, deduped on natural keys
3. NLP job (ARQ)           →  spaCy sentence split → Sentence rows
                           →  search queries matched → SearchMatch rows
4. Evaluation session      →  sample patients → LLM classify → PatientResult
                           →  human reviews → confusion matrix → commit
5. Validated predictor     →  full pipeline run over all patients
6. Annotation review       →  patient-first UI, decisions → Annotation rows
7. Export                  →  CSV/JSON, or back to Databricks
```

The evaluation session is the conceptual centre of v2 and the main departure from
v1. Rather than configuring a predictor and hoping, you sample, measure against
human judgment, and only then promote the configuration to a validated predictor
that may run at scale. See [Review: AI Engineering](Review-AI-Engineering).

One wrinkle worth knowing: `PipelineRun.event_config_id` is not nullable, so
evaluation sessions create a **synthetic `EventConfig`** to satisfy the foreign key.
This bridge exists for pipeline compatibility and is a known piece of debt.

## Background jobs

A single ARQ worker pool handles all task types, replacing v1's split
`worker-task` / `worker-ops` RQ setup where `worker-ops` was pinned to one instance
and became a bottleneck.

```python
# backend/app/worker.py:440
functions   = [run_nlp_job, run_prediction_job, run_ingestion_job, run_export_job,
               run_pipeline_job, run_patient_task, run_sample_llm_job,
               run_eval_pipeline_job]
max_jobs    = 10
job_timeout = 3600
max_tries   = 1
```

Pipeline runs use a **fan-out plus monitor** shape: `run_pipeline_job` enqueues one
`run_patient_task` per patient, then polls for completion and applies circuit-breaker
logic so a systematically failing configuration (bad credentials, wrong model name)
aborts the run instead of burning through every patient. Per-patient tasks are
claimed with `SELECT … FOR UPDATE SKIP LOCKED`.

Every job has a `BackgroundJob` row tracking status, progress, and an `arq_job_id`,
which is what the job dashboard and the `JobBanner` component read.

## Configuration

All settings come from `backend/app/config.py`, a single Pydantic `BaseSettings`
class with the `CEDARS_` env prefix. This is a direct fix for v1, where
`dotenv_values(".env")` was called independently in three places.

In deployment, non-secret values arrive as ECS task environment variables and
secrets arrive via `valueFrom` pointing at Secrets Manager ARNs. See
[Review: Platform and Deployment](Review-Platform-and-Deployment).

## Testing

347 tests across 40 files. Router tests drive the real ASGI app through
`httpx.ASGITransport` with register-and-login fixtures, so auth and authorization
are exercised rather than mocked out. NLP and LLM calls are patched at the service
boundary.

The suite defaults to in-memory SQLite for speed but can run against Postgres with
`CEDARS_TEST_POSTGRES=1`. **Use the Postgres path before shipping schema changes.**
SQLite has previously hidden real production bugs in this codebase — missing
columns, enum case mismatches, and integer-versus-string type differences all passed
on SQLite and failed on Aurora.
