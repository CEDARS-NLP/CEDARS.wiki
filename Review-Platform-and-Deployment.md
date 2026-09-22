# Review: Platform and Deployment

Authentication, secret handling, MSK deployment practice, and the Databricks
integration. Reviewed 2026-09-22 against `feature/v2-platform`.

MSK-internal identifiers — account numbers, identity-provider hostnames, Service
Catalog product IDs — are deliberately referenced by name only. The concrete values
live in `infra/cedars-v2/terraform.tfvars.example` and Terraform Cloud workspace
variables.

## Authentication today

Local email and password. bcrypt via passlib, JWT access and refresh tokens in
httpOnly cookies, cookie paths scoped so the refresh token is only sent to the
refresh endpoint (`backend/app/auth/router.py:22-41`). Access tokens are short-lived
(15 minutes default), refresh tokens 7 days.

The structure is sound. `get_current_user` handles authentication,
`require_project_role` handles authorization, and each route declares its required
roles as a dependency so access control is visible in the signature. Login returns a
generic `"Invalid credentials"` rather than distinguishing unknown-email from
wrong-password.

The findings below are about what happens when this is exposed to traffic you do not
control.

## S1 — LLM API keys stored in plaintext and served to any project viewer

**Severity: high. Fix before any external deployment.**

Three things compose into a credential disclosure:

```python
# backend/app/pipeline/models.py:93 — stored unencrypted on the event config
llm_api_key: str | None = Field(default=None, max_length=500)

# backend/app/pipeline/orchestrator.py:96 — copied into every run's snapshot
config_snapshot = { ..., "llm_api_key": ec.llm_api_key }

# backend/app/pipeline/schemas.py:63 — returned to API clients verbatim
config_snapshot: dict
```

`GET /pipeline/runs` and `GET /pipeline/runs/{run_id}` return `PipelineRunResponse`,
and both are gated on `require_project_role("admin", "annotator", "viewer")`
(`pipeline/router.py:230`, `:242-247`). So **any project viewer can read the
project's LLM API key in plaintext**, and the key is additionally duplicated into
every `PipelineRun` row, spreading it across backups, replicas, and exports.

The codebase already knows the right pattern — Databricks tokens are encrypted at
rest with Fernet and decrypted only at the point of use:

```python
# backend/app/connectors/service.py:33-42
def _encrypt_secrets(connector_type: ConnectorType, config: dict) -> dict:
    """Databricks access tokens are stored encrypted at rest..."""
    config = {**config, "token": encrypt_value(config["token"])}
```

`app/common/crypto.py` exists and is used. It was simply never applied to
`llm_api_key`.

**Fix, all three parts needed:**

1. Encrypt `EventConfig.llm_api_key` with `encrypt_value` on write, decrypt at call
   time — mirroring the connector path exactly.
2. Remove `llm_api_key` from `config_snapshot`. It is not needed for
   reproducibility; the provider and model are. Backfill existing rows to strip it.
3. Exclude `config_snapshot` from the response schema, or redact secret keys in the
   serialiser. Returning a raw `dict` from the database to clients is the underlying
   mistake — it means any future field added to the snapshot is published by default.

Point 3 is the general lesson: an opaque `dict` in a response model opts out of the
schema review that every other field gets.

## S2 — Refresh tokens cannot be revoked

**Severity: high. Effort: small.**

```python
# backend/app/auth/service.py:42-46
def create_refresh_token(user_id: str) -> str:
    payload = {"sub": user_id, "type": "refresh", "exp": expire}
```

The payload is `sub`, `type`, `exp`. `refresh_access_token` decodes it and checks
`is_active`. There is no mechanism to invalidate a refresh token before its 7-day
expiry, which means:

- "Log out everywhere" cannot be implemented
- A password change does not eject an attacker who already holds a refresh token
- Deactivating a user is the only lever, and it is all-or-nothing

Any future password-reset flow is close to meaningless without this — resetting a
password while the attacker's session stays live defeats the purpose of resetting it.

**Fix:** a `token_version` integer on `User`, emitted as a `ver` claim and compared
in `get_current_user` and `refresh_access_token`; treat a missing claim as `0` for
backwards compatibility. Bump on password change, admin deactivation, and explicit
log-out-everywhere. This is free at request time — `get_current_user` already loads
the user row on every request (`dependencies.py:26`).

## S3 — Open registration, no rate limiting

**Severity: medium internally, high externally.**

`POST /auth/register` (`auth/router.py:44`) lets anyone who can reach the app create
an account. The only middleware installed is CORS (`main.py:110-116`) — no rate
limiting on login, registration, or any other endpoint. Combined with an 8-character
password minimum (`auth/schemas.py:7`) and no breach-corpus check, that is an
unthrottled credential-stuffing target.

For a platform handling clinical notes, self-service registration is the wrong default
regardless of throttling. Access should be invite-only or admin-approved.

**Fix:** an `allow_local_login` setting that closes `/login` and `/register`
entirely where SSO is the intended path; rate limiting on auth endpoints where local
login stays open; and NIST SP 800-63B password guidance — 12-character minimum, no
composition rules, no forced rotation, but check candidates against a breach corpus,
which buys far more than any complexity rule.

## S4 — Registration enumerates registered emails

**Severity: low.**

```python
# backend/app/auth/router.py:47-50
except ValueError as e:
    raise HTTPException(status_code=400, detail=str(e))   # "Email already registered"
```

Login is correctly generic; registration is not, and confirms whether an address has
an account. Minor on its own, and it disappears entirely if registration closes per
S3.

## S5 — Unsafe defaults do not fail fast

**Severity: medium.**

```python
# backend/app/config.py
secret_key: str = "change-me-in-production"
cookie_secure: bool = False
```

Correct for local development, catastrophic in production, and nothing refuses to
boot. The deployed stack does generate a real 64-character secret into Secrets Manager
(`infra/cedars-v2/secrets.tf`) and inject it, so this is a guardrail rather than a live
defect — but it is the guardrail that catches a misconfigured environment before users
do.

**Fix:** a startup assertion — refuse to start when `cookie_secure` is true and
`secret_key` is still the default. Add HSTS and `TrustedHostMiddleware` at the same
time, since both are currently absent.

## MSK deployment practice

What the platform does and what the surrounding environment requires. The Terraform
stack lives in `infra/cedars-v2/`; the first full deploy succeeded 2026-07-01 via
Terraform Cloud.

**Identity: federate, do not store passwords.** The institutional pattern is the
MSK Ping identity provider federated into an AWS Cognito user pool, with the
application as an ordinary OIDC client. This is worth following rather than
reinventing — a sibling MSK project already runs it in production, and CEDARS should
port that implementation rather than write a second one. The application never sees a
password, MFA and conditional access are the identity provider's problem, and from
the application's perspective the issuer is opaque, so swapping it later is
configuration rather than code.

Design agreed for CEDARS, not yet specced:

- Authorization-code flow with PKCE, `state`, and `nonce`
- ID token verified against the issuer's JWKS with `iss`, `aud`, `exp` required, plus
  an explicit nonce check
- The OIDC callback reuses CEDARS's existing `_set_auth_cookies`, so
  `get_current_user`, `require_project_role`, and the whole frontend are untouched.
  SSO replaces only how identity is established.
- `auth_provider` column plus nullable `password_hash`, with the hard rule that an
  SSO-provisioned user can never password-login or password-reset. Without that rule,
  password reset becomes an SSO bypass routing around the institution's MFA — the most
  common mistake in mixed-authentication applications.
- First login auto-creates a user with **zero project memberships**: authenticated but
  sees nothing until invited. This replaces the allowlist-in-an-environment-variable
  approach with the project membership model CEDARS already has.

**Infrastructure conventions worth knowing:**

- **Cognito comes from a Service Catalog product**, not hand-written Terraform. The
  CloudFormation behind it is institution-internal and cannot be read, so its
  parameter shapes have to be verified empirically against an existing stack.
- **IAM role creation is constrained.** Roles must carry a required name prefix and an
  automation permission boundary, so task roles needing broader permissions must be
  provisioned by an administrator rather than by the pipeline.
- **The ALB is internal-only.** No public ingress, which is why an ACM certificate is
  the current blocker for SSO: the OIDC `redirect_uri` needs HTTPS on a real hostname,
  and `infra/cedars-v2/variables.tf:67` records that no certificate exists in-account
  yet. `enable_sso` should be gated on `enable_https`.
- **Secrets flow Terraform Cloud → Secrets Manager → ECS `valueFrom`**, never through
  the filesystem, a CLI argument, or git. The existing `CEDARS_SECRET_KEY` wiring in
  `infra/cedars-v2/ecs.tf:50-53` is the pattern to copy for OIDC client secrets.
- **Build for `linux/amd64` explicitly.** Images built on an Apple Silicon laptop will
  start and then fail on Fargate in ways that look like application errors.

## Databricks integration

`backend/app/connectors/databricks.py` and `backend/app/export/databricks.py`.

**Done right:**

- **Tokens are encrypted at rest** (`connectors/service.py:33-42`) and decrypted only
  at connection time (`databricks.py:26-28`).
- **Identifiers are validated before interpolation** (`databricks.py:36-44`) —
  alphanumeric and underscore only, then backtick-quoted. This closes the injection
  path that string-built SQL usually opens.
- **Unity Catalog three-level naming** is assumed throughout
  (`catalog.schema.table`), defaulting to `hive_metastore` for legacy workspaces.
- **The synchronous driver is isolated correctly.** `asyncio.to_thread(_fetch_sync, …)`
  (`databricks.py:162`) keeps blocking driver calls off the event loop — the right fix,
  and frequently gotten wrong.

**Worth changing:**

- **Personal access tokens are the wrong long-term credential.** A PAT is
  user-scoped, long-lived, and dies when the issuing user leaves or rotates it —
  which for a research platform ingesting on a schedule means silent pipeline
  failure. The institutional direction is OAuth machine-to-machine with a workspace
  service principal, or identity federation so the ingesting identity is the platform
  rather than a person. A sibling project has already written this up; worth reading
  before designing CEDARS's version.
- **`SELECT *` with `LIMIT`/`OFFSET` paging** is the main performance and cost
  problem. Covered in detail as
  [D3 in the data review](Review-Data-Architecture) — `OFFSET` makes a distributed
  engine re-scan per batch, and `SELECT *` defeats columnar projection.
- **`SELECT COUNT(*)` for the row-count pre-check** (`databricks.py:72`) is a full
  scan on a large Delta table. Acceptable for a one-off connection test, expensive if
  it runs per ingestion.
- **No incremental ingestion.** Every ingest re-reads the source table. A watermark on
  a modification column, or Delta change data feed, turns a repeated full scan into an
  incremental read. This matters most for the recurring-ingest case the platform is
  heading toward.
- **No warehouse sizing guidance.** Nothing documents whether these queries should hit
  a serverless SQL warehouse or a sized cluster, or what happens when the warehouse is
  asleep — a cold start looks to the application like a slow query, and the connector
  has no distinct handling or messaging for it.

## Priority order

1. **S1** — a credential is readable by any project viewer
2. **S2** — prerequisite for any meaningful session or password management
3. **S5** — a few lines, prevents a misconfigured deployment
4. Databricks PAT → service principal, before token rotation breaks ingestion silently
5. **S3, S4** — required before any externally reachable deployment, not before an
   internal one
