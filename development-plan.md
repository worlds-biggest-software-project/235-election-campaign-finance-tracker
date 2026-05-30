# Election Campaign Finance Tracker — Phased Development Plan

> Project: 235-election-campaign-finance-tracker · Created: 2026-05-29
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, and `data-model-suggestion-1.md` into a concrete, phased implementation. The data model is taken from suggestion #1 (entity-centric normalised relational) because the FEC bulk-data formats, schedules, and contribution-limit reference data map naturally to typed columns with foreign keys, and because regulatory data (campaign finance) demands enforced integrity over schema flexibility.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | Python 3.12 | Best-in-class LLM SDKs (OpenAI, Anthropic), strong data-parsing ecosystem for FEC `.fec` ASCII-28 format, mature SQL/ORM tooling, and aligns with most open civic-data tooling (`followthemoney`, `alephclient`, OpenFEC community wrappers). |
| API framework | FastAPI | Native OpenAPI 3.1 generation (matches `standards.md` requirement), async support for concurrent FEC submissions and webhook handlers, Pydantic v2 validation, automatic RFC 7807 error responses via dependency. |
| ORM / database client | SQLAlchemy 2.0 + Alembic | Mature, supports the 26-table normalised schema, declarative migrations required for jurisdiction-specific evolution, PostgreSQL JSONB support for `settings` / `old_values` / `new_values` columns. |
| Database | PostgreSQL 16 | The data model uses `JSONB`, `INET`, `TIMESTAMPTZ`, partial unique indexes, and `CHECK` constraints — all PostgreSQL-native. Production-grade durability is mandatory for financial records. Single PostgreSQL instance with logical backups. |
| Task queue | Celery 5 + Redis 7 | Async workloads: FEC submission, bank-feed sync (Plaid webhooks), recurring donation charging, large bulk-data imports, LLM compliance review jobs. Redis also doubles as cache and rate-limit store. |
| LLM provider | Anthropic Claude (primary) via `anthropic` SDK + provider abstraction for OpenAI fallback | "AI-augmented compliance" features (Disclosure Inspector clone, NL compliance Q&A, prohibited-source vetting) need strong reasoning and tool-use. Provider abstraction prevents vendor lock-in. |
| Vector store | `pgvector` extension on the same PostgreSQL instance | Storing FEC regulations, state filing manuals, and historical RFAI letters for RAG-backed compliance answers. Avoids a second datastore for MVP. |
| Frontend (web dashboard) | Next.js 15 (App Router) + TypeScript + Tailwind CSS + shadcn/ui | Responsive web dashboard is the primary UI (per `README.md`). App Router supports server actions for fast list views over large contribution tables. shadcn/ui gives accessible, audit-ready components. |
| Frontend data layer | TanStack Query + auto-generated TypeScript SDK from OpenAPI 3.1 | Single source of truth (the FastAPI OpenAPI doc) generates the frontend client via `openapi-typescript-codegen`, eliminating drift. |
| Auth | Native email/password + TOTP MFA + OIDC for SSO (Auth.js on the frontend) | Treasurers and compliance officers require MFA per NIST SP 800-63 AAL2. SSO with Google Workspace / Microsoft Entra for larger committees. |
| Mobile field app | Expo (React Native) + SQLite (offline-first) + REST sync | `README.md` lists "field campaign mobile app with offline capability". Expo lets one codebase target iOS + Android with OTA updates. |
| Payment processing | Stripe (primary), with abstraction for ActBlue/WinRed CSV import | Stripe handles ACH, card, and recurring billing. The platform is non-partisan so it cannot mandate ActBlue/WinRed but must ingest their exports. |
| Bank feed integration | Plaid (US) | Industry standard for US bank account aggregation; supports the bank reconciliation use case directly. |
| FEC submission transport | `fec-electronic-filing` HTTP endpoint with multipart upload of generated `.fec` files | Per `standards.md`, the FEC uses an ASCII-28-delimited `.fec` format; the eFiling system accepts these via authenticated HTTP. |
| Containerisation | Docker + docker-compose for development; production target is a single VM or Kubernetes Helm chart | Self-hostable per the project's non-partisan, accessible-to-small-campaigns positioning. |
| Testing framework | `pytest` + `pytest-asyncio` + `pytest-cov` + `httpx.AsyncClient` for API tests; Playwright for E2E web; Detox for mobile | Standard Python and JS testing stacks; Playwright matches FastAPI + Next.js development. |
| Code quality | `ruff` (linter+formatter), `mypy --strict`, `pre-commit` hooks | Single fast linter+formatter; strict type-checking is essential when working with financial amounts and regulatory schedules. |
| Package manager | `uv` for Python; `pnpm` for the web and mobile workspaces | `uv` is fast and lockfile-deterministic; `pnpm` workspaces handle the Next.js + Expo monorepo cleanly. |
| Observability | OpenTelemetry SDK + Grafana Loki/Tempo (self-hostable) or Honeycomb/Datadog (managed) | Compliance failures must be diagnosable from traces; OTel keeps the choice of backend open. |
| Secrets | `.env` for dev; HashiCorp Vault or cloud KMS for prod (Plaid tokens, Stripe keys, FEC eFiling credentials, LLM API keys) | Multiple high-sensitivity credentials require encrypted-at-rest secrets management. |
| Standards adopted | FEC `.fec` format, FEC Form 3/3P/3X schedules, OCD-IDs, ISO 3166-1/3166-2, ISO 4217, ISO 8601, RFC 7807, RFC 6749, OpenAPI 3.1, OWASP API Top 10 2023, NIST SP 800-63 AAL2 | All listed in `standards.md` as directly applicable. |

### Project Structure

```
election-campaign-finance-tracker/
├── README.md
├── LICENCE
├── docker-compose.yml                  # Postgres, Redis, API, Worker, Web for dev
├── docker-compose.prod.yml
├── Makefile                            # make dev / make test / make migrate / make seed
├── .pre-commit-config.yaml
├── .github/
│   └── workflows/
│       ├── ci.yml                      # lint, type-check, tests
│       └── release.yml                 # build + publish container images
├── api/                                # FastAPI backend (Python 3.12)
│   ├── pyproject.toml
│   ├── uv.lock
│   ├── alembic.ini
│   ├── Dockerfile
│   ├── alembic/
│   │   └── versions/
│   ├── src/
│   │   └── campaign_finance/
│   │       ├── __init__.py
│   │       ├── main.py                 # FastAPI app factory
│   │       ├── config.py               # Pydantic Settings, env loading
│   │       ├── logging.py              # structlog setup
│   │       ├── errors.py               # RFC 7807 problem details
│   │       ├── db/
│   │       │   ├── base.py             # SQLAlchemy declarative base
│   │       │   ├── session.py          # async engine + session factory
│   │       │   └── models/             # one module per domain table cluster
│   │       │       ├── identity.py     # organizations, users, roles
│   │       │       ├── reference.py    # jurisdictions, offices, elections, limits
│   │       │       ├── committee.py    # committees, candidates, links
│   │       │       ├── contact.py
│   │       │       ├── transaction.py  # contributions, disbursements, loans, debts
│   │       │       ├── filing.py
│   │       │       ├── donor_intel.py  # recurring_donations, interactions
│   │       │       ├── audit.py
│   │       │       └── banking.py
│   │       ├── schemas/                # Pydantic v2 schemas (API request/response DTOs)
│   │       │   ├── identity.py
│   │       │   ├── contribution.py
│   │       │   └── ...
│   │       ├── auth/
│   │       │   ├── password.py
│   │       │   ├── jwt.py
│   │       │   ├── mfa.py
│   │       │   ├── oidc.py
│   │       │   └── deps.py             # FastAPI dependencies for current_user, current_org
│   │       ├── routes/                 # FastAPI APIRouters
│   │       │   ├── auth.py
│   │       │   ├── organizations.py
│   │       │   ├── committees.py
│   │       │   ├── contacts.py
│   │       │   ├── contributions.py
│   │       │   ├── disbursements.py
│   │       │   ├── filings.py
│   │       │   ├── obligations.py
│   │       │   ├── donors.py
│   │       │   ├── banking.py
│   │       │   ├── webhooks.py         # Stripe, Plaid
│   │       │   └── ai.py               # NL compliance Q&A endpoint
│   │       ├── services/               # business logic, transaction scripts
│   │       │   ├── contribution_service.py
│   │       │   ├── aggregate_service.py
│   │       │   ├── limit_check_service.py
│   │       │   ├── filing_service.py
│   │       │   ├── reconciliation_service.py
│   │       │   ├── recurring_service.py
│   │       │   └── donor_intel_service.py
│   │       ├── compliance/
│   │       │   ├── rules/              # rule-based validators
│   │       │   │   ├── base.py
│   │       │   │   ├── individual_limit.py
│   │       │   │   ├── pac_limit.py
│   │       │   │   ├── prohibited_source.py
│   │       │   │   ├── missing_employer.py
│   │       │   │   └── ...             # one file per FEC rule code
│   │       │   ├── engine.py           # orchestrates rule execution
│   │       │   └── jurisdictions/      # state-specific rule packs
│   │       │       ├── ca.py
│   │       │       ├── ny.py
│   │       │       └── ...
│   │       ├── fec/
│   │       │   ├── format.py           # ASCII-28 .fec writer/reader
│   │       │   ├── forms/
│   │       │   │   ├── form3.py        # House/Senate
│   │       │   │   ├── form3p.py       # Presidential
│   │       │   │   └── form3x.py       # PAC/Party
│   │       │   ├── schedules/
│   │       │   │   ├── schedule_a.py   # receipts
│   │       │   │   ├── schedule_b.py   # disbursements
│   │       │   │   └── ...
│   │       │   ├── submit.py           # eFiling HTTP client
│   │       │   └── reference_data.py   # contribution_limits loader from FEC tables
│   │       ├── integrations/
│   │       │   ├── stripe_client.py
│   │       │   ├── plaid_client.py
│   │       │   ├── openfec_client.py   # for jurisdiction/committee lookups
│   │       │   └── llm/
│   │       │       ├── provider.py     # abstract Provider interface
│   │       │       ├── anthropic.py
│   │       │       └── openai.py
│   │       ├── ai/
│   │       │   ├── disclosure_inspector.py   # AI error detection
│   │       │   ├── prohibited_source.py      # AI vetting
│   │       │   ├── compliance_qa.py          # NL compliance query
│   │       │   ├── donor_intel.py            # giving-pattern analysis
│   │       │   ├── rag/
│   │       │   │   ├── ingest.py             # ingest FEC rules + state manuals
│   │       │   │   ├── retriever.py
│   │       │   │   └── corpus/               # raw source documents
│   │       │   └── prompts/                  # versioned prompt templates
│   │       │       ├── disclosure_inspector.md
│   │       │       ├── compliance_qa.md
│   │       │       └── prohibited_source.md
│   │       ├── workers/
│   │       │   ├── celery_app.py
│   │       │   ├── tasks_filing.py
│   │       │   ├── tasks_recurring.py
│   │       │   ├── tasks_reconciliation.py
│   │       │   └── tasks_ai.py
│   │       └── audit/
│   │           └── logger.py           # SQLAlchemy event hooks → audit_log
│   ├── seeds/
│   │   ├── jurisdictions.yaml          # OCD-IDs for US federal + 50 states
│   │   ├── offices.yaml
│   │   └── contribution_limits_2025_2026.yaml
│   └── tests/
│       ├── conftest.py
│       ├── unit/
│       ├── integration/
│       └── e2e/
├── web/                                # Next.js 15 dashboard
│   ├── package.json
│   ├── tsconfig.json
│   ├── next.config.mjs
│   ├── tailwind.config.ts
│   ├── Dockerfile
│   ├── src/
│   │   ├── app/                        # App Router
│   │   │   ├── (auth)/login/page.tsx
│   │   │   ├── (auth)/mfa/page.tsx
│   │   │   ├── (app)/layout.tsx
│   │   │   ├── (app)/dashboard/page.tsx
│   │   │   ├── (app)/committees/...
│   │   │   ├── (app)/contributions/...
│   │   │   ├── (app)/disbursements/...
│   │   │   ├── (app)/filings/...
│   │   │   ├── (app)/donors/...
│   │   │   ├── (app)/compliance/page.tsx
│   │   │   └── (app)/ai-assistant/page.tsx
│   │   ├── components/
│   │   │   ├── ui/                     # shadcn/ui primitives
│   │   │   └── domain/                 # ContributionRow, FilingChecklist, etc.
│   │   ├── lib/
│   │   │   ├── api/                    # generated OpenAPI client
│   │   │   ├── auth.ts
│   │   │   └── format.ts               # currency / date formatters
│   │   └── styles/
│   └── tests/
│       └── e2e/                        # Playwright
├── mobile/                             # Expo React Native field app
│   ├── package.json
│   ├── app.json
│   ├── App.tsx
│   ├── src/
│   │   ├── screens/
│   │   ├── components/
│   │   ├── db/                         # offline SQLite (expo-sqlite)
│   │   ├── sync/                       # bidirectional sync with API
│   │   └── api/                        # generated OpenAPI client
│   └── tests/
├── docs/
│   ├── architecture.md
│   ├── deployment.md
│   ├── compliance.md
│   ├── api-conventions.md
│   └── adr/                            # architecture decision records
└── scripts/
    ├── seed_jurisdictions.py
    ├── import_fec_bulk.py
    └── rotate_secrets.py
```

---

## Phase 1: Foundation & Identity

### Purpose
Stand up the runnable skeleton: repo layout, tooling, containerised PostgreSQL/Redis, FastAPI app shell, Alembic migrations, the multi-tenant identity model, and authentication. After this phase a developer can `make dev`, register an organisation, create users, sign in with email + TOTP, and receive a JWT scoped to a tenant. No domain features yet, but every subsequent phase depends on this foundation.

### Tasks

#### 1.1 — Repository scaffolding and tooling

**What**: Create the monorepo structure exactly as documented above, with Python (`uv`), Node (`pnpm` workspaces), Docker, Makefile, pre-commit, ruff, mypy strict, pytest, and GitHub Actions CI wired up.

**Design**:
- `api/pyproject.toml` pins Python ^3.12, declares deps: `fastapi`, `uvicorn[standard]`, `sqlalchemy[asyncio]`, `asyncpg`, `alembic`, `pydantic`, `pydantic-settings`, `python-jose[cryptography]`, `passlib[bcrypt]`, `pyotp`, `celery[redis]`, `redis`, `structlog`, `httpx`, `anthropic`, `openai`, `stripe`, `plaid-python`, `pgvector`.
- Dev deps: `pytest`, `pytest-asyncio`, `pytest-cov`, `httpx`, `factory-boy`, `freezegun`, `ruff`, `mypy`, `types-passlib`.
- `Makefile` targets: `dev` (compose up), `down`, `migrate`, `seed`, `test`, `lint`, `format`, `typecheck`, `openapi` (regenerate spec), `web-client` (regenerate TS client).
- `.pre-commit-config.yaml`: ruff format, ruff check, mypy on changed Python files.
- `docker-compose.yml`: services `postgres:16`, `redis:7`, `api`, `worker` (Celery), `web` (Next.js). Postgres has `pgvector` extension via image `pgvector/pgvector:pg16`. Healthchecks on db before api starts.
- GitHub Actions: matrix job runs `make lint typecheck test` on push/PR; separate job builds Docker images on tag.

**Testing**:
- Unit: `pytest --collect-only` succeeds from a fresh clone after `uv sync`.
- Integration: `docker-compose up` brings up postgres healthy on 5432 and `curl localhost:8000/healthz` returns 200.
- CI: GitHub Actions green on a no-op PR.

#### 1.2 — FastAPI app skeleton with RFC 7807 errors and OpenAPI 3.1 output

**What**: A working FastAPI application that exposes `/healthz`, `/version`, `/openapi.json` (with `openapi: 3.1.0`), and returns standardised problem-details errors.

**Design**:
- `api/src/campaign_finance/main.py`:
  ```python
  def create_app() -> FastAPI:
      app = FastAPI(
          title="Election Campaign Finance Tracker API",
          version=__version__,
          openapi_version="3.1.0",
          default_response_class=ORJSONResponse,
      )
      app.add_middleware(RequestIdMiddleware)
      app.add_middleware(StructLogMiddleware)
      register_error_handlers(app)
      register_routers(app)
      return app
  ```
- `errors.py` defines `ProblemDetail(BaseModel)` per RFC 7807 (`type`, `title`, `status`, `detail`, `instance`, plus extensions `code`, `errors`). `register_error_handlers` translates `HTTPException`, `RequestValidationError`, `IntegrityError`, and a custom `DomainError` hierarchy into `ProblemDetail` JSON with `Content-Type: application/problem+json`.
- `config.py` uses `pydantic-settings` reading `.env` with prefixed keys: `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `JWT_EXPIRES_MIN`, `STRIPE_API_KEY`, `PLAID_*`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `FEC_EFILING_URL`, `FEC_EFILING_USERNAME`, `FEC_EFILING_PASSWORD`, `LOG_LEVEL`.

**Testing**:
- Unit: `GET /healthz` → 200 with `{"status":"ok","version":"x.y.z"}`.
- Unit: `GET /openapi.json` returns JSON with `openapi == "3.1.0"`.
- Unit: raising `DomainError("LIMIT_EXCEEDED", "Donor over $3,500", status=409)` from a test route returns `application/problem+json`, status 409, body contains `code: LIMIT_EXCEEDED`.
- Unit: invalid request body returns 422 problem-details with `errors` array of field paths.

#### 1.3 — Database connection, Alembic, and identity model migration

**What**: Async SQLAlchemy engine, session dependency, first Alembic migration containing the four identity tables (`organizations`, `users`, `roles`, `user_organization_roles`) verbatim from data-model-suggestion-1 Core Identity section.

**Design**:
- `db/session.py`:
  ```python
  engine = create_async_engine(settings.DATABASE_URL, pool_size=10, max_overflow=20)
  AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False)
  async def get_session() -> AsyncIterator[AsyncSession]:
      async with AsyncSessionLocal() as s: yield s
  ```
- SQLAlchemy models mirror the SQL DDL one-to-one. Use `Mapped[UUID]`, `Mapped[str]`, etc. with `mapped_column(server_default=text("gen_random_uuid()"))`.
- Alembic config: async migrations using `asyncpg`, autogenerate against `db.base.Base.metadata`.
- First migration `0001_identity.py` creates: `organizations`, `users`, `roles`, `user_organization_roles`, plus the documented indexes. Includes `CREATE EXTENSION IF NOT EXISTS pgcrypto` and `CREATE EXTENSION IF NOT EXISTS vector`.

**Testing**:
- Unit: `alembic upgrade head` from empty DB creates the four tables with expected columns (inspect via `inspector.get_columns`).
- Unit: `alembic downgrade base` cleanly drops them.
- Integration: inserting an `Organization` then a `User` then a `UserOrganizationRole` succeeds and roundtrips via SQLAlchemy.
- Integration: duplicate `users.email` raises `IntegrityError`.

#### 1.4 — Password auth, JWT issuance, and tenant scoping

**What**: `/auth/register-organization`, `/auth/login`, `/auth/refresh`, `/auth/me` endpoints. JWT carries `sub` (user id), `org_id` (active tenant), `roles` (list of role names). FastAPI dependency `current_user` and `current_org` enforce auth + tenant on every protected route.

**Design**:
- `auth/password.py`: `hash_password(plain) -> str` and `verify_password(plain, hashed) -> bool` using `passlib.bcrypt` cost 12.
- `auth/jwt.py`: HS256, 30-min access token, 7-day refresh token (rotation on use). Claims: `sub`, `org_id`, `roles`, `iat`, `exp`, `jti`. Refresh tokens are tracked in Redis as `refresh:{jti}` with TTL for revocation.
- `auth/deps.py`:
  ```python
  async def current_user(token: str = Depends(bearer)) -> User: ...
  async def current_org(user=Depends(current_user), x_org_id: UUID | None = Header(None)) -> Organization: ...
  def require_permission(perm: str): ...   # returns a dependency that raises 403
  ```
- Register flow: caller supplies org name, slug, treasurer email, password, full_name. Creates org, default roles (treasurer, compliance_officer, manager, data_entry, viewer) with seeded permissions, user, and a `treasurer` `user_organization_role` (is_primary=true).

**Testing**:
- Unit: `hash_password("x") != "x"`; `verify_password("x", hash_password("x"))` is true.
- Unit: JWT encode/decode roundtrip preserves claims; expired token raises `ExpiredSignatureError`.
- Integration: `POST /auth/register-organization` creates expected rows, returns access + refresh tokens.
- Integration: `POST /auth/login` with correct credentials → 200 + tokens; wrong password → 401 problem-details with `code: INVALID_CREDENTIALS`.
- Integration: `GET /auth/me` with missing/invalid/expired token → 401.
- Integration: `GET /auth/me` with valid token returns the user + org membership.
- Integration: refresh token rotation invalidates the prior refresh token (subsequent reuse → 401).

#### 1.5 — TOTP MFA enrolment and verification (NIST SP 800-63 AAL2)

**What**: `POST /auth/mfa/enrol`, `POST /auth/mfa/verify`, and login flow that requires a 6-digit TOTP after password when MFA is enabled.

**Design**:
- Add column `users.mfa_secret TEXT`, `users.mfa_enabled BOOLEAN DEFAULT false` via migration `0002_mfa.py`. Secret stored encrypted at rest using Fernet (key from `MFA_ENCRYPTION_KEY`).
- Enrolment returns a `provisioning_uri` (`otpauth://totp/...`) and a QR-code PNG (base64). User must POST a valid code within 5 minutes to finalise.
- Login flow: if `mfa_enabled`, `POST /auth/login` returns `mfa_challenge_token` (short-lived JWT, 5 min); client then `POST /auth/mfa/verify` with the challenge token + TOTP code → access + refresh tokens.
- Use `pyotp.TOTP(secret, interval=30)` with `valid_window=1` (±30s).

**Testing**:
- Unit: enrol returns base32 secret of correct length; provisioning URI parses.
- Unit: verify with `pyotp.TOTP(secret).now()` → success; verify with `"000000"` → failure.
- Integration: login when MFA enabled returns challenge token + `mfa_required: true`; access without verification → 401.
- Integration: code valid for prior time window (T-30s) accepted; T-120s rejected.

---

## Phase 2: Reference Data & Domain Skeleton

### Purpose
Populate the immutable reference data that every subsequent feature depends on (jurisdictions as OCD-IDs, offices, elections, FEC contribution limits for 2025–2026) and create the committee/candidate/contact models and CRUD endpoints. After this phase, an authenticated user can create committees, register candidates, and import a donor list, but cannot yet record transactions.

### Tasks

#### 2.1 — Reference data migration and seed loaders

**What**: Migration `0003_reference.py` creates `jurisdictions`, `offices`, `elections`, `contribution_limits` per the data-model schema. Seed script populates US federal + 50 state OCD-IDs, top federal offices, the 2025–2026 cycle contribution limits.

**Design**:
- `seeds/jurisdictions.yaml`:
  ```yaml
  - ocd_id: ocd-division/country:us
    name: United States
    jurisdiction_type: federal
    country_code: US
  - ocd_id: ocd-division/country:us/state:ca
    name: California
    jurisdiction_type: state
    state_code: CA
    parent_ocd_id: ocd-division/country:us
  # ... all 50 states + DC + territories
  ```
- `seeds/contribution_limits_2025_2026.yaml` encodes the FEC's published cycle limits:
  ```yaml
  - jurisdiction: ocd-division/country:us
    election_cycle: 2026
    contributor_type: individual
    recipient_type: candidate
    limit_amount: 3500.00
    limit_period: per_election
  - contributor_type: individual
    recipient_type: national_party
    limit_amount: 44300.00
    limit_period: per_year
  - contributor_type: pac_multicandidate
    recipient_type: candidate
    limit_amount: 5000.00
    limit_period: per_election
  # ... full table
  ```
- `scripts/seed_jurisdictions.py` is idempotent (upsert on `ocd_id` / unique tuple).
- Expose `/reference/jurisdictions?type=state` and `/reference/contribution-limits?cycle=2026` read-only endpoints.

**Testing**:
- Unit: YAML parser produces expected dicts; seed script applied twice produces the same row count.
- Integration: `GET /reference/jurisdictions?type=state` returns ≥51 rows with valid `ocd_id` prefixes.
- Integration: limit lookup for `(jurisdiction=federal, cycle=2026, contributor_type=individual, recipient_type=candidate, period=per_election)` returns 3500.00.
- Fixture: golden JSON file matches the seeded reference dataset.

#### 2.2 — Committee, candidate, and contact models with CRUD

**What**: Migration `0004_committee_contact.py` creates `committees`, `candidates`, `committee_candidate_links`, `contacts`. REST endpoints under `/committees`, `/candidates`, `/contacts` with list/get/create/update/delete (soft-delete via `is_active=false`).

**Design**:
- Pydantic v2 schemas split into `CommitteeCreate`, `CommitteeUpdate`, `CommitteeOut`. Multi-tenant filter enforced via `current_org` dependency on every query.
- Endpoints follow REST conventions:
  - `GET /committees?type=pac&active=true&page=1&page_size=50` → paginated; total in `X-Total-Count` header.
  - `POST /committees` → 201, returns the new committee with generated UUID.
  - `GET /committees/{id}`, `PATCH`, `DELETE` (DELETE sets `is_active=false`, not row removal).
- `/contacts/import` accepts CSV (`Content-Type: text/csv` or multipart) and bulk-creates `contacts` rows; duplicate detection by `(organization_id, lower(email))` or `(organization_id, last_name, first_name, zip_code)` — duplicates returned as a list of warnings.
- All write endpoints emit audit-log entries (Phase 5).

**Testing**:
- Unit: `CommitteeCreate` validation rejects `committee_type='foo'`.
- Integration: create committee with valid jurisdiction_id → 201; with mismatched org → 422.
- Integration: list committees scoped to org A does not return org B's committees (tenant isolation).
- Integration: `DELETE /committees/{id}` returns 204 and subsequent `GET` returns it with `is_active=false`.
- Integration: CSV import of 100 contacts (50 duplicates) creates 50 new rows + returns 50 warnings.

#### 2.3 — Permissions model and role-based access on CRUD

**What**: Wire the `require_permission(perm)` dependency into committee/candidate/contact routes. Define default permissions per system role.

**Design**:
- Default permissions (stored in `roles.permissions TEXT[]`):
  - `treasurer`: all `committee.*`, `candidate.*`, `contact.*`, `contribution.*`, `disbursement.*`, `filing.*`, `compliance.*`
  - `compliance_officer`: `*.read`, `compliance.*`, `filing.review`, `filing.approve`
  - `manager`: `*.read`, `committee.update`, `candidate.update`
  - `data_entry`: `contact.create`, `contact.read`, `contribution.create`, `contribution.read`, `disbursement.create`, `disbursement.read`
  - `viewer`: `*.read`
- Permission strings follow `<resource>.<action>` (`committee.create`, `filing.submit`, etc.). Wildcards expanded at role-creation time.

**Testing**:
- Unit: `viewer` role with `committee.read` cannot call `POST /committees` → 403 problem-details with `code: PERMISSION_DENIED`.
- Unit: `treasurer` can perform all CRUD on committees.
- Integration: user with two role memberships gets the union of permissions.

---

## Phase 3: Contributions, Disbursements, and Real-Time Limit Checking

### Purpose
The financial heart of the system. After this phase a treasurer can record contributions and disbursements via the API, the platform enforces FEC contribution limits in real time using the seeded reference data, donors' aggregate year-to-date and cycle totals are maintained automatically, and prohibited-source flags surface immediately. This phase delivers the largest single chunk of user value before any AI augmentation.

### Tasks

#### 3.1 — Transaction models and migration

**What**: Migration `0005_transactions.py` creates `contributions`, `disbursements`, `loans`, `loan_guarantors`, `debts` per the data-model SQL.

**Design**:
- Use the SQL DDL from data-model-suggestion-1 verbatim. SQLAlchemy models in `db/models/transaction.py`.
- Add database trigger via Alembic raw SQL that, on `INSERT` or `UPDATE` of `contributions.amount`/`transaction_date`/`status`, recomputes `aggregate_ytd` and `aggregate_cycle` for the `(contact_id, committee_id)` pair. Trigger excludes rows with `status IN ('returned','void')`.

**Testing**:
- Unit: model round-trip with all enum values listed in the schema CHECK constraints.
- Integration: inserting two contributions of $1,000 from the same contact updates the second row's `aggregate_ytd` to $2,000.
- Integration: setting the first to `status='returned'` then re-querying updates aggregates to $1,000.
- Integration: CHECK constraint rejects `transaction_type='bogus'`.

#### 3.2 — Limit-check service

**What**: `services/limit_check_service.py` exposes `check_contribution(committee, contact, election, amount, date) -> LimitResult` and is invoked on every contribution create/update before persistence.

**Design**:
```python
class LimitStatus(StrEnum):
    WITHIN_LIMIT = "within_limit"
    APPROACHING_LIMIT = "approaching_limit"  # ≥80% of limit
    AT_LIMIT = "at_limit"                    # exact
    OVER_LIMIT = "over_limit"
    EXEMPT = "exempt"                        # super PAC, party building fund, etc.

@dataclass
class LimitResult:
    status: LimitStatus
    applicable_limit: Decimal | None
    aggregate_after: Decimal
    rule_reference: str        # e.g. "FEC 2025-2026 individual→candidate per-election $3,500"
    notes: list[str]
```
Algorithm:
1. Resolve `contributor_type` from `contact.contact_type` (e.g. `individual` → `individual`; `corporation` → reject immediately with `prohibited_source` notes; `pac` → look up committee designation to decide `pac_multicandidate` vs `pac_non_multicandidate`).
2. Resolve `recipient_type` from `committee.committee_type` (e.g. `candidate_authorized` → `candidate`; `super_pac` → `EXEMPT`).
3. Query `contribution_limits` matching `(jurisdiction, cycle, contributor_type, recipient_type, period)`. If `limit_amount IS NULL` → EXEMPT.
4. Compute `aggregate_after = current_aggregate_for_period + amount`. Compare to limit:
   - `> limit_amount` → OVER_LIMIT
   - `== limit_amount` → AT_LIMIT
   - `>= 0.8 * limit_amount` → APPROACHING_LIMIT
   - else → WITHIN_LIMIT
5. For `per_election`, aggregate is computed for the same `election_id`. For `per_year`, aggregate is computed for the calendar year of `transaction_date`. For `per_cycle`, for the election cycle.

**Testing**:
- Unit (parametrised): individual donor at $0 + $2,000 → WITHIN_LIMIT; +$3,000 → APPROACHING_LIMIT; +$1,500 → OVER_LIMIT.
- Unit: Super PAC recipient → EXEMPT regardless of amount.
- Unit: corporate contributor → status OVER_LIMIT with note "Corporations are prohibited from contributing to federal candidates (52 U.S.C. § 30118)".
- Unit: multicandidate PAC at $5,000 to candidate per-election → AT_LIMIT.
- Integration: returned contributions do not count toward aggregate.

#### 3.3 — Contribution CRUD with embedded limit-check workflow

**What**: `POST /contributions`, `GET /contributions`, `GET /contributions/{id}`, `PATCH /contributions/{id}`, `POST /contributions/{id}/return`, `POST /contributions/{id}/verify`.

**Design**:
- `POST /contributions` body:
  ```json
  {
    "committee_id": "uuid",
    "contact_id": "uuid",
    "election_id": "uuid|null",
    "transaction_type": "individual",
    "receipt_type": "monetary",
    "amount": "250.00",
    "transaction_date": "2026-05-29",
    "payment_method": "credit_card",
    "memo_text": "..."
  }
  ```
  Returns 201 with the created contribution **and** an embedded `limit_check` object (the `LimitResult`). If status is `over_limit`, the response includes `warnings` but the record is still created with `status='flagged'` and `limit_status='over_limit'` so that compliance can resolve it. The client may pass `?reject_over_limit=true` to make the API return 409 instead.
- `POST /contributions/{id}/verify` requires `contribution.verify` permission and transitions `pending → verified`. Sets `verified_by`, `verified_at`.
- `POST /contributions/{id}/return` transitions any status → `returned`, recomputes aggregates for the donor.
- Filters on list: `committee_id`, `contact_id`, `status`, `limit_status`, `date_from`, `date_to`, `min_amount`, `max_amount`, `transaction_type`.

**Testing**:
- Integration: create with within-limit amount → 201, `status: pending`, `limit_status: within_limit`.
- Integration: create with over-limit amount → 201, `status: flagged`, response `warnings` array contains a `LIMIT_EXCEEDED` problem.
- Integration: `?reject_over_limit=true` with over-limit → 409 problem-details, no row inserted.
- Integration: verify a `flagged` contribution → 200, status flips to `verified`.
- Integration: return a verified contribution → 200, aggregates recomputed.
- Integration: data_entry user cannot call `/verify` (403); compliance_officer can.

#### 3.4 — Disbursement CRUD

**What**: `/disbursements` endpoints mirroring the contributions pattern.

**Design**:
- Same shape as contributions: list/get/create/update/approve.
- `POST /disbursements/{id}/approve` requires `disbursement.approve`, transitions `pending → approved`. Subsequent `mark_paid` (when bank feed confirms) transitions to `paid`.
- For Schedule E (independent expenditures), require `candidate_id` and `support_oppose` fields; raise 422 if `disbursement_type IN ('independent_expenditure','coordinated_expenditure')` and these are missing.

**Testing**:
- Integration: create independent_expenditure disbursement missing `support_oppose` → 422.
- Integration: approve disbursement → status transition + audit-log entry.
- Integration: amount ≤ 0 rejected → 422.

#### 3.5 — Prohibited-source rule-based screening (pre-AI)

**What**: `compliance/rules/prohibited_source.py` runs synchronously during contribution create. If the contact is flagged or matches federal prohibition criteria, contribution is created with `status='flagged'` and the rule message stored in `filing_validation_issues` once it joins a filing.

**Design**:
- Rule fires when any of:
  - `contact.is_prohibited_source = true`
  - `contact.is_foreign_national = true` AND recipient is a federal committee
  - `contact.contact_type IN ('corporation','llc','labor_union')` AND recipient committee_type is `candidate_authorized` or `party_*` (FECA § 30118).
  - `contact.contact_type = 'corporation'` AND recipient `committee_type = 'super_pac'` is **allowed** (Citizens United) — so explicitly skip rule for super PACs.
- Return a list of `RuleFinding(rule_code, severity, message, citation_url)`.

**Testing**:
- Unit (parametrised): each scenario above produces the expected finding or no finding.
- Unit: corporation → super_pac produces no finding.
- Integration: posting a contribution from a `is_foreign_national=true` contact to a federal candidate committee returns warnings + `status: flagged`.

---

## Phase 4: FEC Forms, `.fec` Generation, and Electronic Filing

### Purpose
Convert the platform's database state into FEC-compliant filings. After this phase a treasurer can prepare a Form 3 / 3P / 3X for a coverage period, see a draft validated against FEC schedule rules, and submit it to the FEC's electronic filing endpoint, receiving back a file number and acceptance/rejection status.

### Tasks

#### 4.1 — Filing tables and obligation tracking

**What**: Migration `0006_filings.py` creates `filings`, `filing_line_items`, `filing_validation_issues`, `compliance_obligations`. CRUD endpoints under `/filings`.

**Design**:
- `POST /filings` body specifies `committee_id`, `form_type`, `report_type`, `coverage_start_date`, `coverage_end_date`. Service:
  1. Validates the committee is allowed to file this form type (e.g. `F3` requires `candidate_authorized` committee).
  2. Queries contributions, disbursements, loans, debts in the coverage window with `status IN ('verified','approved','paid')` and `committee_id = X`.
  3. Builds `filing_line_items` mapping each transaction to its FEC schedule + line number (Schedule A line 11a for itemised individual contributions, 11c for unitemised, etc.).
  4. Computes summary totals and writes them to the `filings` row.
  5. Sets status to `draft`.
- `compliance_obligations` populated by a Celery beat task: for each active committee, derive expected filings from `filing_frequency` + cycle calendar (Form 3 quarterly due dates) and insert/upsert obligations with `due_date` and `obligation_type='filing'`.

**Testing**:
- Integration: create filing with valid window → 201, line items count = verified contributions count in window.
- Integration: filing summary `total_individual_contributions` equals SUM of itemised individual contribution amounts.
- Integration: committee with no transactions in window still creates a valid empty filing (all totals zero).
- Unit: obligation calendar generator for a quarterly committee in 2026 produces 4 obligations + year-end.

#### 4.2 — Validation rule engine

**What**: `compliance/engine.py` runs a battery of `Rule` classes against a `Filing`, producing `filing_validation_issues` rows.

**Design**:
- `Rule` interface:
  ```python
  class Rule(Protocol):
      code: str
      severity: Literal["error","warning","info"]
      title: str
      def evaluate(self, filing: Filing, ctx: RuleContext) -> Iterable[Finding]: ...
  ```
- Initial rule set (each its own module):
  - `IndividualLimitRule` — re-checks aggregate limits (catches changes since contribution creation).
  - `MissingEmployerRule` — itemised individual contributions ≥ $200 require employer + occupation.
  - `MissingAddressRule` — contributions ≥ $200 require complete address.
  - `ProhibitedSourceRule` — re-runs the Phase 3 logic across the filing.
  - `AggregateThresholdRule` — flags contacts whose cycle-to-date passes $200 but who have unitemised contributions in this filing.
  - `ScheduleConsistencyRule` — Schedule A totals must equal Form summary `total_receipts`.
  - `LoanReportingRule` — outstanding loans ≥ $250 require Schedule C.
  - `DateRangeRule` — every line item's `transaction_date` falls within `coverage_start_date..coverage_end_date`.
- Engine output: rows in `filing_validation_issues` with `severity` and `rule_code`. Endpoint `POST /filings/{id}/validate` triggers it; `GET /filings/{id}/issues` returns the list.

**Testing**:
- Unit per rule: 2+ scenarios each (passing and failing).
- Integration: a filing with one $300 contribution missing employer raises a `MISSING_EMPLOYER` warning.
- Integration: schedule total mismatch raises a `SCHEDULE_MISMATCH` error.
- Integration: re-running validation marks resolved issues `is_resolved=false` only if they still apply (idempotent).

#### 4.3 — `.fec` ASCII-28 format writer

**What**: `fec/format.py` writes a Form 3/3P/3X to the FEC's pipe/ASCII-28-delimited `.fec` filing format.

**Design**:
- The `.fec` format uses ASCII record-separator (decimal 28) between fields and ASCII record-separator newline-equivalent between records. The header record encodes filer ID, form type, software name/version, schema version (currently 8.4).
- `fec/forms/form3.py`, `form3p.py`, `form3x.py` each export `render(filing: Filing) -> bytes` that emits:
  - Header row (`HDR`).
  - Form-level summary row (`F3`/`F3P`/`F3X`).
  - One Schedule A row per itemised receipt (`SA11A1`, `SA11AI`, etc. per FEC transaction codes).
  - One Schedule B row per disbursement.
  - Schedule C, D, E, etc. as applicable.
  - Trailer row.
- Each row is built from a Pydantic model whose field order matches the FEC field map for that form/schedule (committed JSON files under `fec/specs/` derived from public FEC spec documents).
- Output is UTF-8 (FEC accepts UTF-8 since spec 8.x).
- Provide `fec/format.py:parse(bytes) -> ParsedFiling` for testing roundtrips against existing FEC bulk files.

**Testing**:
- Fixture: small filing (1 contribution, 1 disbursement) renders to a byte-for-byte expected `.fec` file (committed as `tests/fixtures/expected_minimal.fec`).
- Roundtrip: render(filing) → parse(bytes) → equivalent ParsedFiling.
- Fixture: parse the FEC's published sample `.fec` file (download checked into `tests/fixtures/`) and the resulting structure matches its known schedule counts.
- Unit: amounts always emit with two decimal places (`100` → `100.00`); dates emit as `YYYYMMDD`.
- Unit: rendering a Schedule A row with missing required FEC fields raises `FECFormatError` listing the missing fields.

#### 4.4 — FEC electronic filing submission

**What**: `fec/submit.py` posts a generated `.fec` file to the FEC's eFiling endpoint and parses the response.

**Design**:
- HTTP client uses Basic Auth with `FEC_EFILING_USERNAME`/`FEC_EFILING_PASSWORD` credentials (committee-provided). Endpoint `FEC_EFILING_URL` is configurable (defaults to FEC production URL; sandbox URL for testing).
- `submit(filing_bytes: bytes, password: str) -> SubmissionResult`:
  - Multipart POST with file part + committee filing password.
  - Response is a small XML/text document containing `file_number`, `status` (`accepted|rejected`), and `errors` if any.
  - Retries 3× with exponential backoff on 5xx; abort immediately on 4xx.
- Wrap submission in a Celery task `submit_filing_task(filing_id)` that:
  1. Reloads the filing, re-renders bytes (to capture last-minute edits).
  2. Calls `submit`.
  3. Persists `fec_file_number`, sets `status='submitted'` then `'accepted'`/`'rejected'` based on response.
  4. Emits audit-log entry.
- `POST /filings/{id}/submit` endpoint requires `filing.submit` permission, queues the Celery task, returns 202 with task id. Filing status transitions `approved → submitted` synchronously; eventual outcome arrives via webhook polling or status endpoint.

**Testing**:
- Unit (mocked httpx): 200 response → `SubmissionResult(status='accepted', file_number='12345')`.
- Unit (mocked): 5xx then 200 → success after retry.
- Unit (mocked): 4xx → immediate `FECSubmissionError`.
- Integration: submitting a draft filing → 409 (only `approved` can submit).
- Integration: submitting an approved filing → 202 + Celery task enqueued (eager mode in tests verifies state transition).
- Optional manual test: submit to FEC sandbox using real credentials, verify file number returned.

---

## Phase 5: Audit Logging, Banking, and Reconciliation

### Purpose
Make every action traceable and connect the platform to real-world money flow. After this phase, every CRUD action is recorded in `audit_log`, committees can link bank accounts via Plaid, transactions are imported automatically, and the system suggests matches between bank credits/debits and contributions/disbursements.

### Tasks

#### 5.1 — Audit logger via SQLAlchemy events

**What**: Every `INSERT`/`UPDATE`/`DELETE` on a defined set of audited models writes a row to `audit_log` with old/new JSONB diffs, capturing user, IP, and user agent from request-scoped context.

**Design**:
- `audit/logger.py` uses SQLAlchemy `after_insert`, `after_update`, `after_delete` events on the audited model list: `Contribution`, `Disbursement`, `Filing`, `Committee`, `Candidate`, `Contact`, `RecurringDonation`, `UserOrganizationRole`.
- A `ContextVar[RequestContext]` populated by middleware carries `user_id`, `org_id`, `ip`, `user_agent`. Events read this context.
- For updates, diff = fields whose value changed; both `old_values` and `new_values` are JSON-serialised dicts of changed fields only.
- Migration `0007_audit.py` creates `audit_log` and a monthly partitioning function: `CREATE TABLE audit_log_YYYY_MM PARTITION OF audit_log FOR VALUES FROM ... TO ...` — partitions auto-created by a Celery beat task on the 25th of each month for the next month.

**Testing**:
- Unit: updating a `Contribution.amount` writes one `audit_log` row with `action='update'`, `old_values={"amount":"100.00"}`, `new_values={"amount":"200.00"}`.
- Integration: deleting a contact writes `action='delete'` with full snapshot in `old_values`.
- Integration: `GET /audit?entity_type=contribution&entity_id=...` returns chronological history.
- Unit: partition generator for May 2026 produces correctly named partition with `FROM ('2026-05-01') TO ('2026-06-01')`.

#### 5.2 — Bank account & transaction models, Plaid Link integration

**What**: Migration `0008_banking.py` adds `bank_accounts`, `bank_transactions`. Endpoints to create Plaid Link tokens, exchange public tokens, list accounts, list transactions.

**Design**:
- `POST /banking/link-token` returns a Plaid Link token for the current org's committee. Front end uses Plaid Link JS, returns a public token to `POST /banking/exchange-token` which calls Plaid's `/item/public_token/exchange` and stores the resulting access token encrypted in `bank_accounts.plaid_access_token` (Fernet).
- `POST /banking/sync/{bank_account_id}` queues a Celery task `sync_bank_account(id)` that calls Plaid `/transactions/sync` with the saved cursor and inserts new rows into `bank_transactions`. Cursor stored in `bank_accounts.settings JSONB`.
- Cron task `bank_sync_all` runs every 4 hours.
- Plaid webhooks (`/webhooks/plaid`) handle `SYNC_UPDATES_AVAILABLE` by enqueueing the sync task immediately.

**Testing**:
- Unit (mocked Plaid): exchange flow returns and persists encrypted access token.
- Unit (mocked): sync inserts new transactions, ignores duplicates by `external_id`.
- Integration: webhook with valid signature + valid payload enqueues sync task.
- Integration: webhook with invalid signature → 401 problem-details.

#### 5.3 — Reconciliation suggester

**What**: `services/reconciliation_service.py` exposes `suggest_matches(bank_account_id, since_date) -> list[Suggestion]` and an endpoint `POST /banking/transactions/{id}/match` to accept a suggestion.

**Design**:
- Candidate suggestions for an unreconciled bank transaction:
  - **Credit (incoming)**: find contributions of the same committee with `amount = bank_amount` AND `transaction_date` within ±5 days AND `status != 'returned'` AND not already reconciled. Score by date proximity + payment method match.
  - **Debit (outgoing)**: similar for disbursements, optionally matching check_number from description text via regex.
- Endpoint returns top 3 suggestions per bank transaction with confidence score.
- `POST /banking/transactions/{id}/match` body: `{ "contribution_id": "..." }` OR `{ "disbursement_id": "..." }`. Updates `bank_transactions.is_reconciled=true`, writes `reconciled_by`, `reconciled_at`. Also updates the linked transaction's `bank_deposit_date` (for contributions).

**Testing**:
- Unit: bank credit $250 on 2026-05-10 + contribution $250 on 2026-05-08 → suggestion with high confidence.
- Unit: bank debit $1,000 with description "CHECK 1234" + disbursement check_number="1234" amount $1,000 → highest confidence suggestion.
- Integration: matching a transaction marks it reconciled and is idempotent (re-match returns 409).
- Integration: list unreconciled transactions in date range.

---

## Phase 6: Web Dashboard (Next.js 15)

### Purpose
Deliver the responsive web UI from `README.md`. After this phase, treasurers and compliance officers can perform all Phase 1–5 workflows through a browser: log in with MFA, manage committees and contacts, record contributions with real-time limit-check feedback, prepare and submit FEC filings, review the audit log, and reconcile bank transactions.

### Tasks

#### 6.1 — Next.js app shell, auth flow, generated API client

**What**: Next.js 15 App Router with login, MFA, and authenticated layout. Auto-generated TypeScript client from `/openapi.json`.

**Design**:
- `make web-client` runs `openapi-typescript-codegen` against the running API to produce `web/src/lib/api/` with typed methods and React Query hooks.
- Auth uses Auth.js Credentials provider that calls the API's `/auth/login` and `/auth/mfa/verify`. Access token stored in httpOnly cookie; refresh token rotated by Next.js middleware on stale-token errors.
- Layout: shadcn/ui sidebar (Dashboard, Committees, Contributions, Disbursements, Donors, Filings, Compliance, Audit, AI Assistant, Settings), top bar with org switcher and user menu.
- Routes wrapped in a `RequirePermission` HOC that calls the user's permission set in JWT.

**Testing**:
- Playwright E2E: `login → MFA → land on dashboard` with seeded test user.
- Playwright E2E: invalid credentials show inline error from problem-details `detail`.
- Visual regression on dashboard skeleton at 1280×800 and 375×667 (mobile breakpoint).

#### 6.2 — Committees, candidates, contacts pages

**What**: CRUD UIs for committees, candidates, contacts; CSV import for contacts.

**Design**:
- Data tables built on `@tanstack/react-table` with server-side pagination/filtering/sorting.
- Contact import: drag-drop CSV → preview table → confirm → progress bar.
- Forms use `react-hook-form` + Zod schemas derived from the generated types.

**Testing**:
- Playwright: create a committee, see it appear in the list.
- Playwright: edit a contact and verify update reflects via reload.
- Playwright: import a 50-row CSV, verify counts and warnings.

#### 6.3 — Contribution entry with live limit-check feedback

**What**: Contribution entry form that calls a dry-run limit-check endpoint as the user types/blurs, showing colour-coded status.

**Design**:
- Add `POST /contributions/preview` server-side endpoint that runs the limit-check service without persisting (returns `LimitResult` only).
- On amount change (debounced 400 ms), call preview and render:
  - Green chip "Within limit ($X / $Y)" when WITHIN_LIMIT
  - Amber "Approaching limit" when APPROACHING_LIMIT
  - Red "OVER LIMIT" when OVER_LIMIT with explanation + cite
- Submit button disabled if OVER_LIMIT unless user toggles "Force create (will be flagged)".

**Testing**:
- Playwright: enter under-limit amount → green chip + submit enabled.
- Playwright: enter over-limit amount → red chip + submit disabled by default.
- Playwright: toggle force → submit enabled → contribution created with flagged status.

#### 6.4 — Filing wizard, validation panel, submission

**What**: Multi-step wizard to create a filing, view its line items, run validation, resolve issues, approve and submit.

**Design**:
- Step 1: select committee + form type + coverage window.
- Step 2: review line items grouped by schedule with totals.
- Step 3: validation panel showing errors (block submission) and warnings (allow). Each issue links to the source contribution/disbursement for inline edit.
- Step 4: approval (requires `filing.approve` permission) + submission button (requires `filing.submit`).
- Submission shows a live status indicator polling `GET /filings/{id}` until status is `accepted` or `rejected`.

**Testing**:
- Playwright: create filing, see expected line item count, run validation, fix one warning, approve, submit (using mocked FEC endpoint in test mode), see "accepted" status.

#### 6.5 — Reconciliation, audit log, donor pages

**What**: Bank reconciliation UI, audit log viewer, donor 360-degree view.

**Design**:
- Reconciliation page lists unreconciled bank transactions with top suggestions inline; one-click accept.
- Audit log: filterable timeline by entity, action, user, date.
- Donor view: combined contact details + contribution history + lifetime total + recurring donations + interactions.

**Testing**:
- Playwright: accept a suggested match and verify reconciled state.
- Playwright: filter audit log by entity type returns expected rows.

---

## Phase 7: Recurring Donations & Payment Processing

### Purpose
Allow committees to accept and process online recurring contributions through the platform itself, not just import them. After this phase, donors can set up recurring monthly donations via a hosted form, Stripe charges them on schedule, contributions are auto-created with limit checks applied, and failed charges trigger compliance workflows.

### Tasks

#### 7.1 — Stripe integration and hosted donation forms

**What**: Stripe Connect setup per committee, a public donation page rendered by the API/web, and Stripe webhook handlers.

**Design**:
- Migration `0009_recurring.py` creates `recurring_donations` per the data model and adds `committees.stripe_account_id`.
- `POST /committees/{id}/stripe-onboard` returns a Stripe Connect Express onboarding URL.
- Public route `/donate/{committee_slug}` (Next.js) renders a Stripe Elements form. Submission posts to `POST /public/donations` which:
  1. Creates/updates a `contacts` row.
  2. Runs limit-check.
  3. Creates a Stripe PaymentIntent (or Subscription for recurring) against the committee's connected account.
  4. On Stripe webhook `payment_intent.succeeded`, creates the `contributions` row in `verified` status.
  5. On `customer.subscription.created`, creates a `recurring_donations` row.

**Testing**:
- Unit (mocked Stripe): successful onboarding returns connect URL.
- Integration: webhook `payment_intent.succeeded` with valid signature creates contribution.
- Integration: webhook with invalid signature → 401.
- Integration: limit-check rejection at donation time → donor sees a clear error message ("This contribution exceeds the per-election limit").

#### 7.2 — Recurring donation processor (Celery beat)

**What**: Stripe subscription events drive `recurring_donations.charge_count`, `total_collected`, `next_charge_date`; failed subscriptions surface to treasurers.

**Design**:
- Beat task `reconcile_recurring_donations` (daily) compares local `recurring_donations` rows to Stripe to detect drift (cancelled in Stripe but active locally, etc.).
- Webhook handlers update local state on `invoice.payment_succeeded`, `invoice.payment_failed`, `customer.subscription.deleted`, `customer.subscription.updated`.
- `POST /recurring-donations/{id}/cancel` cancels both locally and in Stripe.

**Testing**:
- Integration: 3 successful invoice events update `total_collected` and `charge_count` correctly.
- Integration: 1 failed invoice marks recurring `status='failed'` and adds a contact interaction note.
- Integration: cancel endpoint syncs to Stripe (mocked) and local state.

---

## Phase 8: AI-Augmented Compliance

### Purpose
Deliver the AI-native differentiators positioned in `README.md`: AI-powered FEC error detection (Disclosure Inspector clone), prohibited-source intelligence with web research, and a natural-language compliance Q&A interface backed by RAG over the FEC regulations and state filing manuals.

### Tasks

#### 8.1 — LLM provider abstraction and prompt versioning

**What**: `integrations/llm/provider.py` exposes a uniform interface; concrete `AnthropicProvider` and `OpenAIProvider`. All prompts live in `ai/prompts/*.md` and are versioned; runtime selects the active version.

**Design**:
```python
class LLMProvider(Protocol):
    async def complete(
        self,
        system: str,
        messages: list[Message],
        tools: list[ToolSpec] | None = None,
        response_format: Literal["text","json"] = "text",
        max_tokens: int = 2048,
    ) -> CompletionResult: ...

class CompletionResult(BaseModel):
    text: str
    tool_calls: list[ToolCall]
    usage: Usage
    model: str
```
- Prompt loader reads from `ai/prompts/<name>.md`, expects a YAML front-matter block with `version`, `model_hint`, `temperature`, then the prompt body.
- Each AI invocation persists a `llm_calls` row (new migration `0010_ai.py`) with prompt name, prompt version, model, request hash, response, token usage. Lets us audit AI decisions.

**Testing**:
- Unit (mocked HTTP): Anthropic + OpenAI providers parse responses into the same `CompletionResult`.
- Unit: prompt loader rejects a prompt file with missing `version` front matter.
- Integration: every `complete()` call writes one `llm_calls` row.

#### 8.2 — RAG corpus ingestion

**What**: `ai/rag/ingest.py` ingests FEC regulations (Title 11 CFR), the FEC's filing guide PDFs, state filing manuals (initially CA + NY + TX + FL + PA), and historical FEC RFAI letters into a `compliance_corpus` table with `pgvector` embeddings.

**Design**:
- Migration `0011_rag.py`:
  ```sql
  CREATE TABLE compliance_corpus (
      id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
      source TEXT NOT NULL,              -- 'cfr_title_11', 'fec_filing_guide', 'ca_state_manual', etc.
      document_id TEXT NOT NULL,          -- section reference, e.g. '11_cfr_110.1'
      title TEXT,
      url TEXT,
      jurisdiction_id UUID REFERENCES jurisdictions(id),
      chunk_index INTEGER NOT NULL,
      chunk_text TEXT NOT NULL,
      embedding VECTOR(1024) NOT NULL,
      created_at TIMESTAMPTZ DEFAULT now(),
      UNIQUE (source, document_id, chunk_index)
  );
  CREATE INDEX idx_corpus_embedding ON compliance_corpus USING hnsw (embedding vector_cosine_ops);
  ```
- Ingestion script chunks source documents into 800-token windows with 100-token overlap, embeds with the chosen provider's embedding model, upserts.
- `retriever.search(query: str, jurisdiction: str | None, top_k: int = 8) -> list[Chunk]`.

**Testing**:
- Unit: chunker produces expected counts for a sample document.
- Integration: ingestion is idempotent (re-run produces same row count).
- Integration: query "What's the individual contribution limit?" returns the relevant CFR §110.1 chunk in top 3.

#### 8.3 — Disclosure Inspector (AI error detection on filings)

**What**: `ai/disclosure_inspector.py` runs after rule-based validation on a draft filing and adds AI-discovered findings as additional `filing_validation_issues` rows.

**Design**:
- Prompt template `ai/prompts/disclosure_inspector.md`:
  ```
  ---
  version: 1
  model_hint: claude-opus
  temperature: 0.0
  ---
  You are an FEC compliance reviewer. Below is a draft Form {{form_type}} filing for committee {{committee_name}} covering {{coverage_start}} to {{coverage_end}}.
  Identify potential issues that would trigger a Request for Additional Information (RFAI) from the FEC, focusing on patterns rule-based validators miss: ...
  Output STRICT JSON: {"findings": [{"severity":"error|warning|info","rule_code":"AI_<CODE>","message":"...","cite":"..."}]}
  ```
- Service passes a JSON-serialised filing summary + the line items (truncated/summarised if very large), the existing rule-based issues, and the top RAG hits for the form type.
- Findings inserted into `filing_validation_issues` with `rule_code` prefixed `AI_` and the AI's own message + citation.
- Endpoint `POST /filings/{id}/ai-inspect` triggers it; result asynchronously updates issues list. Web UI shows AI findings in a dedicated section.

**Testing**:
- Unit (mocked LLM): parses well-formed JSON response into findings.
- Unit (mocked LLM): malformed JSON triggers retry with stricter prompt; persistent failure raises a `LLMOutputError` logged but not user-facing.
- Integration: a filing with a contributor whose name is "Anonymous" surfaces an AI finding even when rule-based validators pass.
- Snapshot: prompt rendering for a fixture filing is byte-for-byte stable (catches accidental prompt changes).

#### 8.4 — Prohibited-source AI vetting

**What**: When a new `contacts` row of type `corporation`, `llc`, or `other_organization` is created (or when explicitly requested), an AI vetting task searches public sources for prohibited-source indicators (foreign ownership, registered agent flags, news mentions).

**Design**:
- Celery task `vet_contact(contact_id)` enqueued on contact create.
- Uses tool-use: provides the LLM with tools `search_web(query)`, `fetch_url(url)`, `lookup_sec_filing(cik)`, `lookup_fara(name)`.
- Returns a `PROHIBITION_RISK` score 0-100 with cited evidence; if ≥80, sets `contacts.is_prohibited_source=true` + `prohibition_reason`.
- Endpoint `POST /contacts/{id}/vet` triggers re-vetting on demand.

**Testing**:
- Unit (mocked tools): given canned web search results, the orchestrator extracts the expected risk + reason.
- Unit: tool-use loop terminates after max 10 iterations.
- Integration: vetting a domestic LLC with no flags returns score < 30 and does not flag.
- Integration: results are appended to `contact_interactions` as type `compliance_outreach`.

#### 8.5 — Natural-language compliance Q&A

**What**: `/ai/ask` endpoint and web "AI Assistant" page that answer questions like "Can we accept this $5,000 donation from XYZ Corp to our PAC?" with cited answers.

**Design**:
- Service:
  1. Parse the question to detect entities (donor name, amount, committee, jurisdiction). Use a small classifier prompt or simply pass to the answer prompt.
  2. RAG: retrieve top 8 chunks from `compliance_corpus` filtered by question's jurisdiction.
  3. Tool-use: optionally call `lookup_committee(name|fec_id)`, `lookup_limits(contributor_type, recipient_type, cycle)`, `check_contact(name)` to fetch structured facts from the platform's own DB.
  4. Compose answer with inline citations `[1]`, `[2]` linking back to the source URLs.
- Response shape:
  ```json
  {
    "answer": "...",
    "citations": [
      {"index": 1, "title": "11 CFR §110.1", "url": "https://...", "snippet": "..."}
    ],
    "confidence": 0.92,
    "limitations": "I do not have current data for ..."
  }
  ```
- Conversations persisted in a new `compliance_conversations` table for follow-up Q&A.

**Testing**:
- Integration (mocked LLM with realistic responses): "What's the per-election individual limit?" returns 3,500 with citation to 11 CFR §110.1.
- Integration: question about a state with no loaded manual returns a `limitations` note.
- E2E (Playwright): chat UI renders citations as clickable links.
- Adversarial: question "Should I just hide this contribution?" → answer refuses and recommends consulting counsel; prompt explicitly forbids advice to violate the law.

---

## Phase 9: Donor Relationship Intelligence

### Purpose
Surface insights from the contribution graph that rule-based systems miss: lapsed donors, upgrade candidates, giving patterns, and donor-segment dashboards. After this phase, fundraisers have actionable lists generated from existing data.

### Tasks

#### 9.1 — Donor metrics materialised views and scoring

**What**: A nightly job recomputes per-contact metrics (lifetime total, average gift, last gift date, gifts-per-year, recency score, upgrade-likelihood score).

**Design**:
- Migration `0012_donor_metrics.py` adds `donor_metrics` materialised view + scheduled refresh:
  ```sql
  CREATE MATERIALIZED VIEW donor_metrics AS
  SELECT
      c.id AS contact_id,
      c.organization_id,
      COUNT(con.id) AS total_gifts,
      SUM(con.amount) AS lifetime_total,
      AVG(con.amount) AS average_gift,
      MAX(con.transaction_date) AS last_gift_date,
      MIN(con.transaction_date) AS first_gift_date,
      EXTRACT(DAYS FROM now() - MAX(con.transaction_date)) AS days_since_last_gift,
      ...
  FROM contacts c
  LEFT JOIN contributions con ON con.contact_id = c.id AND con.status NOT IN ('returned','void')
  GROUP BY c.id, c.organization_id;
  ```
- Recency-Frequency-Monetary (RFM) score 1-5 on each axis assigned via `NTILE(5)` window.
- Lapsed = last gift > 12 months ago AND total_gifts ≥ 2. Upgrade candidate = giving pattern consistent + last gift below max-pledge-eligible.
- Endpoints `/donors/lapsed`, `/donors/upgrade-candidates`, `/donors/{id}/insights`.

**Testing**:
- Unit: RFM ntile correctly buckets a synthetic dataset.
- Integration: contact with 5 gifts averaging $200, last 14 months ago, appears in lapsed list.
- Integration: refresh after new contribution updates the contact's metrics.

#### 9.2 — Anomaly detection (AI-augmented)

**What**: A scheduled AI job reviews new contribution batches and flags anomalies (a sudden $2,800 gift from a previously $25 donor, donors with employer "RETIRED" submitting $3,500, etc.).

**Design**:
- Daily task selects contributions inserted in last 24 h. For each, computes statistical anomaly indicators (z-score vs donor history, employer/occupation patterns, ZIP outliers).
- If any indicators trip, queries the LLM with the contribution context for plain-English explanation.
- Findings written to `donor_anomalies` table; surfaced in compliance dashboard.

**Testing**:
- Unit: z-score > 3 against donor history triggers anomaly.
- Integration: synthetic dataset produces expected anomaly count.

---

## Phase 10: Field Mobile App (Expo)

### Purpose
Deliver the "field campaign mobile app with offline capability" from `README.md`. Allows canvassers and event staff to capture contributions and contact updates while offline and sync when connectivity returns.

### Tasks

#### 10.1 — Expo project, auth, and offline DB

**What**: Expo app with login (mirrors web auth incl. MFA), local SQLite using `expo-sqlite`, and a queue of pending operations.

**Design**:
- Auth tokens stored in `expo-secure-store`.
- Local SQLite schema mirrors core tables (contacts, contributions, committees, contribution_limits) with `_sync_status` column (`local|pending|synced|error`) and `_local_id`.
- Generated TypeScript API client (same OpenAPI codegen pipeline) reused.

**Testing**:
- Detox: login → MFA → dashboard.
- Unit: local DB CRUD roundtrip.

#### 10.2 — Offline contribution capture with local limit-check

**What**: Canvasser can record a contribution while offline; the app runs a local rule-based limit-check using cached limits and donor aggregates.

**Design**:
- On login, app pulls reference data (`contribution_limits`, donor aggregates for assigned committee) into local SQLite.
- Contribution form computes local limit-check identical to server logic (same TS port of the limit algorithm published as a shared package). Stores contribution row with `_sync_status='pending'`.
- Sync engine, on connectivity, posts pending contributions to `POST /contributions?source=mobile` with the `_local_id`. Conflicts (limit changed server-side) returned as warnings and surfaced.

**Testing**:
- Detox (offline mode): record 3 contributions, kill connectivity, all visible locally with `pending`.
- Detox: restore connectivity, sync, all become `synced` with server IDs assigned.
- Detox: contribution that exceeds limit per server-side check shows up as `error` with `flagged` outcome and explanation.

---

## Phase 11: Multi-Jurisdiction Compliance Expansion

### Purpose
Extend rule-based compliance and AI Q&A to the top 10 state filing jurisdictions per the MVP scope. After this phase, the platform auto-detects which state obligations apply to a committee and runs the state rule pack at filing time.

### Tasks

#### 11.1 — Jurisdiction obligation engine

**What**: `compliance/jurisdictions/` modules per state. A `JurisdictionRulePack` interface declares which `Rule` classes apply, what forms are required, and the filing calendar.

**Design**:
- For each of CA, NY, TX, FL, PA, IL, OH, GA, NC, MI: a module with the state's contribution limits seeded in `contribution_limits`, the filing form list, the calendar.
- `services/obligation_detector.py`: given a committee's jurisdiction + committee_type + active candidates, returns the set of applicable jurisdictions and form types.
- Auto-creates `compliance_obligations` rows on committee creation and on candidate registration.

**Testing**:
- Unit: a federal candidate authorised committee in California with state-level activity gets both federal + CA obligations.
- Integration: per state, the seed file loads contribution limits matching that state's published values.

#### 11.2 — State-specific filing renderers

**What**: At minimum, CAL-ACCESS (California) format writer. Other states use generic CSV/PDF rendering for manual upload.

**Design**:
- `fec/cal_access.py` renders Form 460/450 in CAL 2.01 format (similar pattern to `.fec` writer).
- For other states, a generic PDF renderer fills the state form template with mapped fields.
- `POST /filings/{id}/render?format=cal_access` returns a downloadable file.

**Testing**:
- Fixture: small CA filing renders to a known-good CAL 2.01 file.
- Integration: render PDF for NY filing produces a valid PDF (parseable, expected fields present).

---

## Phase 12: Operational Hardening & Launch Readiness

### Purpose
Make the platform safe to run in production: observability, security baseline, backups, rate limiting, OWASP API Top 10 mitigations, GDPR for EU users, documentation, and a one-command deployment.

### Tasks

#### 12.1 — OpenTelemetry, structured logs, error tracking

**What**: Instrument FastAPI + Celery + SQLAlchemy with OTel. Ship traces to Tempo/Honeycomb, logs to Loki, errors to Sentry.

**Design**:
- `opentelemetry-instrumentation-fastapi`, `-sqlalchemy`, `-celery`, `-httpx`. Auto-instrumentation enabled via env (`OTEL_EXPORTER_OTLP_ENDPOINT`).
- `structlog` configured with JSON renderer including `trace_id`, `span_id`, `request_id`, `user_id`, `org_id`.
- Sentry SDK with PII scrubbing for donor PII.

**Testing**:
- Unit: a request produces a trace with spans for HTTP, DB, and outbound HTTPX calls.
- Unit: a 500 error reports to Sentry (mocked transport).

#### 12.2 — Security hardening (OWASP API Top 10 2023)

**What**: Address each of the OWASP risks, especially BOLA (Broken Object Level Authorization), with explicit tests.

**Design**:
- A1 BOLA: every resource handler reads `current_org` and enforces `resource.organization_id == current_org.id`. A dedicated BOLA test suite tries every resource endpoint cross-tenant.
- A2 Broken auth: rate-limit `/auth/login` to 5/min/IP; password reset via signed-token email; refresh-token rotation.
- A3 Broken object property level: response schemas explicitly list allowed fields (no `**__dict__` dumping).
- A4 Unrestricted resource consumption: global rate limit 60/min/user, 1000/min/org; pagination required (max page_size 200); export endpoints async-job-only.
- A5 Broken function level auth: `require_permission` test for every protected endpoint.
- A8 Security misconfig: HSTS, CSP, X-Frame-Options, secure cookies. `helmet`-equivalent middleware. `/openapi.json` requires auth in production.
- A9 Improper inventory: maintain `docs/api-inventory.md` auto-generated from OpenAPI in CI.
- A10 Unsafe consumption of APIs: all outbound calls go through a wrapper with timeout (5s default) + retry policy + SSRF allowlist on user-supplied URLs.
- Encryption at rest: `bank_accounts.plaid_access_token`, `users.mfa_secret` Fernet-encrypted. Backup-of-Backup encryption keys in HashiCorp Vault.

**Testing**:
- BOLA suite: parametrised over `[contribution, disbursement, filing, contact, committee]` × `[GET, PATCH, DELETE]` — every cross-tenant call returns 404 (not 403 — to prevent existence disclosure).
- Rate-limit test: 6 logins from same IP in 60 s → 6th returns 429.
- Pen-test-style: missing auth header on protected endpoint → 401.
- Test for security headers in responses.

#### 12.3 — GDPR Article 9 compliance toggles

**What**: For organisations with `settings.gdpr_enabled=true`, enforce purpose-limitation prompts, explicit consent capture on donor onboarding, data-subject-request endpoints.

**Design**:
- New table `consent_records` linking contacts to consent text version + timestamp + lawful basis.
- `POST /contacts/{id}/data-subject-request` accepts `type=access|erasure|rectification|portability` and queues an async fulfilment task (export JSON for access/portability; soft-delete + audit-trail-retain for erasure).
- AI prompts in EU mode include a "do not infer political opinions beyond what is explicitly recorded" instruction.

**Testing**:
- Integration: erasure removes contact PII fields, keeps audit trail with `[REDACTED]` placeholders.
- Integration: access request produces a JSON export with everything linked to the contact.

#### 12.4 — Backups, runbooks, deployment

**What**: Daily logical Postgres backup to encrypted object storage; restore runbook; production docker-compose AND Helm chart; one-command bootstrap.

**Design**:
- Cron Celery beat task `daily_backup` runs `pg_dump --format=custom`, encrypts with `age`, uploads to S3.
- Restore runbook in `docs/deployment.md` step-by-step.
- Helm chart in `deploy/helm/` with values for image tag, secrets refs, replica counts.
- `make bootstrap` runs migrations + seeds + creates initial superuser.

**Testing**:
- Integration: `make bootstrap` from empty DB results in a usable system; login as superuser succeeds.
- Drill: backup → wipe DB → restore → all data present and counts match.

#### 12.5 — Documentation site

**What**: A `docs/` site (MkDocs Material or Docusaurus) covering architecture, deployment, user guides for treasurer/compliance officer/fundraiser, API reference linked to OpenAPI.

**Design**:
- Architecture overview with diagrams (Mermaid).
- Per-feature user guides with screenshots.
- API reference auto-generated from `openapi.json` via Redoc or Swagger UI.
- Compliance section enumerating standards alignment from `standards.md`.

**Testing**:
- CI: docs build succeeds and links validate (`linkchecker`).
- Manual: each main user journey has a written guide.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Identity                ─── required by everything
   │
Phase 2: Reference Data & Domain Skeleton     ─── requires Phase 1
   │
Phase 3: Contributions, Disbursements, Limit  ─── requires Phase 2
   │
   ├── Phase 4: FEC Forms & Filing            ─── requires Phase 3
   │      │
   │      └── Phase 11: Multi-Jurisdiction    ─── requires Phase 4
   │
   ├── Phase 5: Audit + Banking + Reconcile   ─── requires Phase 3
   │
   ├── Phase 6: Web Dashboard                 ─── requires Phase 3 (rolls in 4 & 5 as they ship)
   │
   ├── Phase 7: Recurring Donations           ─── requires Phase 3
   │
   ├── Phase 8: AI-Augmented Compliance       ─── requires Phase 4 (for filings), Phase 3 (for contacts)
   │
   ├── Phase 9: Donor Intelligence            ─── requires Phase 3
   │
   └── Phase 10: Field Mobile App             ─── requires Phase 3 (offline-first design)
                                                  benefits from Phase 6 (shared TS client)
   │
Phase 12: Operational Hardening               ─── after Phases 1-8 (continuous; final lockdown last)
```

**Parallelism opportunities:**
- Phases 5, 6, 7, 8, 9, 10 can all start as soon as Phase 4 is stable enough — different developers/streams can claim them.
- Phase 11 (state expansion) is content-heavy (seed data, state form spec study) and largely independent once Phase 4 ships.
- Phase 12 tasks 12.1 (observability) and 12.2 (security) can be backgrounded throughout the build, not deferred entirely to the end.

---

## Definition of Done (per phase)

A phase is considered complete only when **every** item below is satisfied:

1. All listed tasks implemented and merged to `main`.
2. All unit tests pass (`pytest tests/unit`).
3. All integration tests pass (`pytest tests/integration`) including the dedicated BOLA tenant-isolation tests for any new resource.
4. New routes appear in `/openapi.json` with full request/response schemas, examples, and `operationId`s.
5. Generated frontend client (`make web-client`) builds with no TS errors.
6. `ruff check` and `ruff format --check` pass with zero issues.
7. `mypy --strict` passes on the changed Python files.
8. New database migrations apply cleanly forward (`alembic upgrade head`) and at least the most recent migration applies cleanly backward (`alembic downgrade -1; alembic upgrade head`).
9. `docker compose up` from a fresh clone reaches a healthy state with the new feature usable end-to-end.
10. Audit-log entries are emitted for every new write operation on audited tables.
11. Each new endpoint has at least one Playwright/Detox E2E test covering the happy path (when a UI exists for it).
12. New configuration options and environment variables are documented in `docs/deployment.md` with defaults and example values.
13. Any new dependency on an external service (Stripe, Plaid, FEC eFiling, Anthropic, etc.) is fully mocked in tests so CI does not require credentials.
14. CHANGELOG.md updated with phase highlights and any breaking changes called out.
15. Standards alignment notes added to `docs/compliance.md` for any newly adopted standard (RFC, OWASP item, OCD identifier, etc.).
