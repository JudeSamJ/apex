# Apex — Complete Application Walkthrough & Build Rationale

This document explains what Apex is, how it was built, what every file in the repository is for, and why each major technology choice was made. It's written to be readable end-to-end by someone who has never seen the codebase.

---

## 1. The problem this application solves

Companies that give employees spending power — corporate cards, vendor payments, expense reimbursements — run into the same operational gaps as they grow:

- **No real-time visibility.** By the time finance sees a transaction, it already happened. There's no way to cap spend *before* it's made.
- **Manual bookkeeping.** Someone has to manually match receipts to transactions and code each one to the right general ledger (GL) account.
- **No approval trail.** A $50,000 vendor payment and a $12 coffee purchase go through the same (usually nonexistent) review process.
- **Compliance is bolted on, not built in.** KYB (Know Your Business) verification, sanctions screening, and audit trails are usually separate tools that don't talk to the spend data.
- **Fragmented tooling.** A typical mid-size company stitches together a card provider, a bill-pay tool, an expense app, and a spreadsheet for reconciliation — none of which share data.

Apex is a single platform that solves all of the above at once: it issues cards with programmable limits, routes every dollar through configurable approvals, keeps a real-time double-entry ledger, auto-codes transactions to the GL, and gives compliance/admin staff one place (the **Ops Center**) to see and act on everything that needs attention.

---

## 2. Complete application walkthrough (what a user actually experiences)

### 2.1 First contact — the login screen
A visitor lands on a full-bleed video background with a translucent glass card in front of it. They can:
- Sign in with an existing email/password (with optional TOTP MFA as a second factor)
- Sign in with enterprise SSO (their company's Okta/Azure AD/Google Workspace, via WorkOS)
- Register a new account against an existing company (lands as `PENDING` until an admin approves it)
- Recover a forgotten password via a single-use emailed reset link
- Use one of four seeded demo profiles (Admin, Manager, Employee, Bookkeeper) to explore instantly

### 2.2 Getting a company onboarded
A brand-new company doesn't exist in Apex until an admin creates it (`POST /api/auth/entities`). If the creating admin belongs to a *root* entity (no parent company), the new company goes live immediately. Otherwise it's created `PENDING`, and a root-entity admin has to approve it in the Ops Center before it can transact — this is the KYB gate: **nothing that moves money works on an unapproved entity**, enforced centrally by `check_active_entity_approved()` on every money-touching endpoint.

### 2.3 The dashboard (landing screen after login)
Shows, at a glance: total settled spend, active card count, pending card requests, a spend-over-time line chart, a spend-by-department breakdown (each department gets its own color), and — for admins/bookkeepers — an "Executive Operations Command" KPI row (auto-audit efficiency, money saved, compliance score, approval turnaround time) plus a department budget-vs-actual table.

Because this is the first thing anyone sees, only the data this screen and the sidebar badges need is fetched immediately; the loading state is a skeleton placeholder (`DashboardSkeleton`) rather than a blank page, and everything else (other tabs' data) loads in the background right after.

### 2.4 Issuing and using cards
An admin first defines a **spend program** — a limit, a limit type (monthly/yearly/one-time), and an optional list of allowed merchant categories. An employee requests a card against that program; once approved, a virtual or physical card is issued with its own masked PAN, and an admin can additionally cap it further (single-transaction limit, max swipes per day) or freeze it instantly.

The **Card Swipe** tab is both a live transaction ledger and a swipe *simulator* — since this is a demo/sandbox platform, "swiping" a card runs the exact same authorization logic a real terminal would trigger: program limit check, card limit check, velocity control check, entity KYB check, then a hold is posted to the double-entry ledger.

### 2.5 Non-card spend: Bill Pay and Reimbursements
Vendor invoices go through **Bill Pay**: create a vendor, create a bill against it, route it through approvals, and once approved it's paid through a mock payment rail (modeled on Stripe/Dwolla webhooks) that flips the bill to `PAID` when the transfer settles.

**Reimbursements** cover money an employee spent personally — travel, mileage — submitted as a claim with a receipt and a department, GL-coded, and routed through the same shared approval engine as everything else.

### 2.6 Approvals
Card requests, bills, and reimbursements all funnel into one **Approvals Inbox**. A manager or admin sees exactly what's pending, with enough context (amount, requester, reason) to approve or reject in one click. This is deliberately one unified engine (`ApprovalEngine`), not three separate approval systems bolted onto three modules.

### 2.7 Keeping the books current — Accounting
The **Accounting** tab holds the chart of accounts (GL accounts an admin defines), auto-coding rules (map a merchant category, vendor, or department to a GL account automatically), custom fields for extra transaction metadata, and a live view of the mock ERP sync queue — every settled transaction, paid bill, and reimbursed claim flows through here on its way to (in a real deployment) QuickBooks Online.

### 2.8 Catching waste — Insights
Runs a spend-leakage/anomaly audit over settled transactions — duplicate subscriptions, price increases on recurring charges, anomalous one-off spend — and tracks how much of that flagged savings has actually been confirmed versus dismissed as a false positive.

### 2.9 The compliance/admin control tower — Ops Center
Visible only to Admins/Bookkeepers. One screen rolling up: pending user approvals, pending company approvals, open card disputes, vendors with sanctions-screening hits, payment-rail reconciliation discrepancies, and unread admin notifications — each as its own KPI tile, each tile's number doubling as a queue you can drill into and clear.

### 2.10 Tax season — Tax Reporting
Rolls up every vendor's total payments for a given year, flags which ones cross the 1099-NEC reporting threshold, and exports a CSV formatted for filing.

### 2.11 Account security — Settings
Enable TOTP-based MFA on your own login. Admins additionally see the SSO configuration panel to connect their company's identity provider.

### 2.12 Mobile
Below 900px viewport width, the sidebar becomes an off-canvas drawer (hamburger toggle, backdrop, auto-closes on navigation) instead of permanently eating two-thirds of a phone screen — every screen was re-verified at 375–390px width for horizontal overflow and cramped form rows.

---

## 3. System architecture

```
┌──────────────────────┐        /api/...  (same-origin)        ┌───────────────────────┐
│   Frontend (Vite)     │ ─────────────────────────────────▶  │   Backend (FastAPI)    │
│   React 19 + TS        │  ◀─────────────────────────────────  │   SQLAlchemy + Alembic │
│   single-page app      │        JSON over HTTPS                │                         │
└──────────────────────┘                                        └───────────┬────────────┘
                                                                              │
                                                        ┌─────────────────────┼─────────────────────┐
                                                        │                     │                     │
                                                 ┌──────▼──────┐     ┌────────▼───────┐     ┌────────▼────────┐
                                                 │  PostgreSQL  │     │     Redis       │     │ Mock/real       │
                                                 │ (or SQLite   │     │ (rate limiting  │     │ integrations:   │
                                                 │  in dev)     │     │  + Celery queue)│     │ Stripe, Dwolla,  │
                                                 └─────────────┘     └────────────────┘     │ Plaid, QBO,      │
                                                                                              │ WorkOS, Didit    │
                                                                                              └─────────────────┘
```

The frontend never talks to the backend cross-origin: it calls `/api/...` on its own origin, and a proxy (Vite dev server locally, a Vercel rewrite in production) forwards that to wherever the backend actually lives. This was a deliberate fix partway through the project (see §5) — an earlier version hardcoded `http://localhost:8000` as the API base, which only ever worked from the developer's own machine.

---

## 4. Why this tech stack

Every choice below was made to solve a specific problem, not by default. Several are recorded in the repo's own `ADR-phase*.md` files as they were decided; the summaries here reflect those decisions plus the reasoning that came up while building.

| Choice | Problem it solves |
|---|---|
| **FastAPI** (backend framework) | Needed a Python framework with native async support, automatic request/response validation, and auto-generated OpenAPI docs — without the boilerplate of Flask+extensions or the weight of Django for an API-only service. Pydantic integration means a malformed request is rejected before it ever reaches business logic. |
| **SQLAlchemy 2.0 + Alembic** | Needed an ORM that works identically against SQLite (zero-setup local dev) and PostgreSQL (production), plus real, versioned schema migrations instead of a fragile `create_all()` that can't evolve a live database safely. |
| **PostgreSQL (prod) / SQLite (dev)** | Postgres for real concurrent writes, schemas, and the durability a financial ledger needs; SQLite so a new contributor can run the whole stack with zero external services. A schema-portability layer (see ADR-phase1) lets the same model code create a `ledger` *schema* on Postgres and an *attached database* on SQLite, so ledger tables are physically isolated from the rest of the app either way. |
| **React 19 + TypeScript + Vite** | TypeScript catches an entire class of "undefined is not a function" bugs at build time rather than in a user's browser — critical when the app is moving money. Vite over Create React App / webpack for near-instant dev server start and hot reload on a single-file, ~4,700-line component. |
| **No frontend router or state library** | The app is a role-gated internal tool with ~10 tabs, not a public multi-page site — a `useState` tab switch is simpler, has zero dependency risk, and was a deliberate choice to avoid pulling in React Router/Redux for a problem that size doesn't need. |
| **Plain SVG charts, not a charting library** (ADR-phase1) | Recharts and similar libraries had peer-dependency conflicts with React 19 + TypeScript 6 at the time this was built. Hand-rolled SVG paths cost more code but zero dependency risk and full control over styling. |
| **JWT access tokens + passlib (`sha256_crypt`)** | Stateless auth that doesn't require a server-side session store. `sha256_crypt` was substituted for `bcrypt` (ADR-phase1) after `bcrypt`'s native compilation broke on the dev host — a pragmatic swap that keeps the same "slow, salted hash" security property. |
| **pyotp (TOTP) + WorkOS (SSO)** | TOTP is the industry-standard second factor with no SMS costs or delivery risk. WorkOS abstracts SAML/OIDC across every major identity provider (Okta, Azure AD, Google Workspace) behind one API, instead of implementing SAML by hand for each. |
| **Celery + Redis, with a synchronous fallback** (ADR-phase1) | Background work (settlement, MCC auto-categorization) needs to be async in production so API requests stay fast, but `task_always_eager=True` when `REDIS_URL` is unset means the exact same code runs synchronously with zero setup for local dev and tests — one code path, two execution modes. |
| **A single unified Approvals engine** (ADR-phase2) | Card requests, bills, and reimbursements originally would have needed three separate approval state machines. One generalized `Approval`/`ApprovalStep`/`ApprovalRule` schema means adding a new approvable thing later doesn't require new schema. |
| **A single mock payment rail + a single ERP sync queue** (ADR-phase2, phase3) | Same reasoning: AP payouts and reimbursement payouts share one disbursement code path; settled card transactions, paid bills, and reimbursed claims share one sync/auto-coding pipeline into the (mock) ERP, rather than three copies of similar logic. |
| **Insights run as a periodic batch, not inline** (ADR-phase3) | Anomaly detection is comparison-heavy (rolling windows, duplicate detection) — running it inline during a card authorization would slow down the one path that has to be fast. It runs on demand/schedule instead, against already-settled data. |
| **`entity_id` denormalized onto every child row** (ADR-phase4) | Defense-in-depth multi-tenancy: any query, report, or permission filter can scope by `entity_id` directly on a line-item table without a join back to its parent, closing off an entire class of accidental cross-company data leak. |
| **Mockable integrations everywhere** (`USE_REAL_*` flags) | Stripe Issuing, Dwolla, Plaid, QuickBooks Online, Didit (KYC), and WorkOS all have a mock client and a real client behind the same interface. The whole app — card issuance, payments, bank linking, accounting sync, KYC, SSO — runs end-to-end with zero third-party accounts, and flipping one flag swaps in the real integration without touching calling code. |
| **GitHub Actions CI** | Every push/PR runs the full backend test suite plus frontend lint/typecheck/build — so a broken build is caught before it reaches `main`, not discovered by a user. |
| **Vercel (frontend + backend)** | Zero-ops deployment for both halves of the app from the same repo, with the frontend's rewrite config keeping API calls same-origin (see §5) instead of juggling CORS across two separately-hosted services. |

---

## 5. What every file is for

### 5.1 Repository root

| File | Purpose |
|---|---|
| `README.md` | Project overview: what Apex does, who it's for, the end-to-end data flow, full feature list, architecture, roles, and a local-dev quickstart. |
| `docker-compose.yml` | Spins up the whole stack locally in containers — Postgres, Redis, the FastAPI backend, a Celery worker, and the Vite frontend — as an alternative to running each piece natively. |
| `ADR-phase1.md` … `ADR-phase4.md` | Architecture Decision Records written as the project progressed through four build phases (core ledger/cards → approvals/bills/reimbursements → accounting sync/insights → hardening/audits/webhooks). Each records a real decision and the problem it solved, not retrofitted justification. |
| `GOING_LIVE.md` | The *business and legal* steps (not code) required to flip each mocked integration to real — Stripe Issuing production approval, Dwolla partner approval, bank licensing considerations, etc. |
| `PRODUCTION_READINESS_REPORT.md` | Running log of what's been hardened for production use — secrets management, schema migrations, rate limiting, and more, added to as each hardening pass happened. |
| `SECURITY_PCI_SCOPE.md` | Notes on PCI-DSS scope — what card data the app does and doesn't touch, and why (it stores masked PANs/tokens, never full card numbers). |
| `.gitignore` | Keeps build output, dependency folders, local databases, and `.env` secret files out of version control. |
| `docs/APPLICATION_WALKTHROUGH.md` | This document. |

### 5.2 Backend (`backend/`)

The backend follows a **feature-module pattern**: nearly every business domain (cards, bills, disputes, …) is its own folder with the same three-file shape — `models.py` (SQLAlchemy tables), `router.py` (FastAPI endpoints), and sometimes `service.py`/`client.py` (business logic or an external-integration wrapper kept separate from the HTTP layer).

| Path | Purpose |
|---|---|
| `app/main.py` | The FastAPI application entry point — wires together every router, CORS/middleware config, and the startup hook that runs database migrations. |
| `app/database.py` | Creates the SQLAlchemy engine and session factory; resolves `DATABASE_URL` (SQLite default, Postgres via env var), and normalizes `postgres://`/`postgresql://` URLs to the `postgresql+psycopg://` dialect this app actually uses. |
| `app/dotenv_bootstrap.py` | Loads `backend/.env` into the process environment before anything else reads config — anchored to the file's own path so it works no matter which directory `uvicorn`/`pytest`/`alembic` is run from. |
| `app/money.py` | A `MoneyOut` type that ensures Decimal money fields serialize as JSON numbers, not strings — the frontend does arithmetic on these values, so this closes off a real class of "amount.toFixed is not a function" bugs. |
| `app/observability.py` | Structured logging setup, optional Sentry error tracking, and request-ID middleware so a single request can be traced through logs end to end. |
| `app/rate_limit.py` | Sliding-window rate limiting (Redis-backed if available, in-memory fallback) — protects the login endpoint and other mutation paths from rapid duplicate submissions. |
| `app/celery_app.py` | Celery app configuration, including the synchronous fallback described in §4. |
| **`app/entities_rbac/`** | Identity core: `models.py` defines `User`, `Role`, `Entity`, `Department`, `UserRole`; `auth.py` handles password hashing, JWT issuance/verification, and the `get_current_user_context` dependency every protected endpoint relies on; `router.py` covers login, registration, password reset, MFA, entity/company creation and approval. |
| **`app/sso/`** | Enterprise SSO — `client.py` wraps WorkOS (with a mock implementation for sandbox use), `models.py` stores each entity's SSO connection, `router.py` exposes connection setup and the login/callback/exchange flow. |
| **`app/cards/`** | Spend programs, card requests, card issuance/freeze, and per-card velocity controls; `partner_client.py` wraps the card-issuing provider (mock/Stripe Issuing). |
| **`app/transactions/`** | The transaction/swipe simulator, receipt upload (`storage.py`), and `pipeline_events.py`/`tasks.py` for the async settlement pipeline. |
| **`app/ledger/`** | The double-entry ledger itself — `models.py` (`LedgerEntry`, `BalanceSnapshot`), `client.py` (idempotent posting logic), `transitions.py` (valid state transitions for a hold → settlement). This is the financial source of truth every reporting number is derived from. |
| **`app/approvals/`** | The unified approval engine described in §4 — `engine.py` contains the actual routing logic, shared by cards, bills, and reimbursements. |
| **`app/bills/`** | Accounts payable — vendors, bills, and `payment_rail.py`/`real_payment_rail.py` (mock vs. real Stripe/Dwolla-style payout). |
| **`app/reimbursements/`** | Employee expense claims and their approval/payout flow. |
| **`app/accounting/`** | Chart of accounts, auto-coding mapping rules, custom fields — feeds the ERP sync queue. |
| **`app/reporting/`** | Dashboard metrics, admin KPIs, and budget-vs-actual aggregation — all read-only rollups over the ledger (per ADR-phase3, no writes here). |
| **`app/insights/`** | The spend-leakage/anomaly detection engine and confirmed-savings tracking. |
| **`app/disputes/`** | Card dispute/chargeback records and their resolution workflow. |
| **`app/screening/`** | AML/OFAC sanctions screening for vendors, with `client.py` wrapping the screening provider and `service.py` holding the matching logic. |
| **`app/reconciliation/`** | Payment-rail reconciliation runs — comparing internal records against the (mock) rail's records to catch discrepancies. |
| **`app/tax_reporting/`** | 1099-NEC eligibility rollup and CSV export. |
| **`app/notifications/`** | In-app notification records and the unread-count logic the sidebar bell relies on. |
| **`app/audit_logs/`** | Every state-changing action writes an entry here — who, what, when — queried (paginated) from the Accounting tab. |
| **`app/ops/`** | The Ops Center's own summary rollup endpoint — the single KPI-count query the sidebar badge and Ops Center page both use. |
| **`app/jobs/`** | Background job status tracking (for the async settlement/sync work Celery runs). |
| **`app/webhooks/`** | Inbound webhook handlers (payment-rail events) with signature verification. |
| **`app/plaid/`, `app/qbo/`, `app/kyc/`, `app/fx/`** | Integration wrappers for bank-account linking (Plaid), accounting sync (QuickBooks Online), identity verification (Didit), and currency conversion — each with a mock implementation so the app runs without real credentials. |
| **`app/idempotency/`** | Shared idempotency-key infrastructure so a retried request (e.g. a flaky network causing a double-submit) can't double-post a financial transaction. |
| **`app/secrets/`** | A pluggable secrets provider — reads from `.env` locally, or from HashiCorp Vault in a real deployment, behind one `get_secret()` call the rest of the app uses instead of raw `os.getenv()`. |
| `app/tests/` | The automated test suite — 52 tests across 7 files covering the ledger, audit logs, webhooks, disputes, screening, reconciliation, SSO, rate limiting, pagination, and more, run against an isolated SQLite database per test module. |
| `alembic/env.py`, `alembic/versions/` | Alembic's migration environment and the single baseline migration that creates the entire schema — `init_db()` runs `alembic upgrade head` on every startup, with a self-healing stamp step for a database that already has tables but no migration history. |
| `alembic.ini` | Alembic's own configuration (points it at `env.py` and the migrations folder). |
| `requirements.txt` | Every Python dependency, pinned to an exact version, grouped by purpose (web framework, database, auth, background jobs, integrations). |
| `Dockerfile` | Builds the backend into a container: Python 3.11, installs `requirements.txt`, runs `uvicorn`. |
| `scripts/cleanup_claude_test_data.py`, `scripts/verify_entity_scoping.py`, `scripts/pre_commit_secrets_check.py` | Operational scripts: targeted removal of test rows from a live database by explicit ID (never a pattern match, to avoid touching real data), a script that verifies every table's entity-scoping is actually enforced, and a pre-commit check that blocks accidentally committing real secrets. |
| `.env.example` | Documents every environment variable the backend reads, with placeholder values — the template a real `.env` is copied from. |

### 5.3 Frontend (`frontend/`)

| Path | Purpose |
|---|---|
| `src/main.tsx` | The actual entry point — mounts the React app (wrapped in `StrictMode`) into the page's root DOM node. |
| `src/App.tsx` | The entire application UI in one file (~4,700 lines): every tab, every form, the login screen, the sidebar, the mobile drawer, hover-hint tooltips, and all the `fetch()` calls to the backend. Deliberately a single component with a tab-switch rather than a router — see §4. |
| `src/index.css` | All styling — the dark theme design tokens (colors, spacing, shadows as CSS custom properties), the login screen, the responsive sidebar/drawer, cards, buttons, tables, badges, skeleton loading states, and every `@media` breakpoint. |
| `src/App.css` | Left over from the original Vite template; effectively unused now that `index.css` holds the real design system. |
| `vite.config.ts` | Vite's build/dev-server config — critically, the `/api` proxy that forwards local dev requests to the backend, keeping the frontend same-origin even in development. |
| `vercel.json` | The production equivalent of that proxy — a Vercel rewrite that forwards `/api/*` requests to wherever the backend is actually deployed. |
| `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json` | TypeScript compiler configuration, split per Vite's convention (app code vs. Node-side config files each get their own strictness/target settings). |
| `.oxlintrc.json` | Configuration for `oxlint`, the fast Rust-based linter used instead of ESLint for speed. |
| `package.json` / `package-lock.json` | Frontend dependencies (React 19, TypeScript, Vite, `lucide-react` for icons) and the exact locked versions installed. |
| `index.html` | The single static HTML shell Vite injects the built JS/CSS bundle into. |
| `assets/` | Static assets bundled into the app — currently the login page's background video. |
| `Dockerfile` | Builds the frontend into a container running the Vite dev server (used by `docker-compose.yml` for local full-stack development). |
| `.env.example` | Documents the (mostly optional) frontend environment variables — by default the app needs none, since it calls same-origin. |

### 5.4 CI/CD

| Path | Purpose |
|---|---|
| `.github/workflows/ci.yml` | Runs on every push to `main` and every pull request: a backend job (`python -m pytest -q`) and a frontend job (`oxlint` + `tsc` typecheck + `vite build`) — both have to pass before code is trusted. |

---

## 6. How the application actually got built

Apex wasn't built in one pass — it went through several distinct phases, each adding a coherent slice of functionality and, where something broke, fixing the actual root cause rather than papering over it:

1. **Core ledger and cards** — entities, users, roles, departments, spend programs, card issuance, the double-entry ledger, and schema portability between SQLite and Postgres (see ADR-phase1).
2. **Approvals, Bill Pay, and Reimbursements** — the unified approval engine and shared payment rail (ADR-phase2).
3. **Accounting sync and Insights** — the ERP sync queue, auto-coding, budgets, admin KPIs, and anomaly detection (ADR-phase3).
4. **Hardening, audits, and webhook rails** — entity-scoping defense-in-depth, rate limiting, signed webhooks, and general-ledger write isolation (ADR-phase4).
5. **Feature completion** — MFA, enterprise SSO, notifications, multi-currency/FX, disputes, sanctions screening, reconciliation, 1099-NEC tax reporting, receipt uploads, per-card velocity controls, and an admin-approval registration workflow.
6. **Production readiness** — real secrets management, Alembic migrations replacing ad-hoc schema creation, a GitHub Actions CI pipeline, and pagination on every previously-unbounded list endpoint.
7. **UI/UX and deployment fixes** — wiring every backend feature into the frontend, fixing a hardcoded `localhost` API URL that meant the deployed app could never reach its backend, making the whole app CORS-safe and same-origin, and a full mobile-responsiveness pass (an off-canvas nav drawer, form rows that wrap instead of overflow).
8. **Production polish** — loading states on sign-in and the post-login data fetch (a skeleton screen instead of a blank one, a "server may be starting up" hint on a slow request), hover reference tooltips on every sidebar feature, and this documentation pass.

Each phase was verified the same way: the automated pytest suite had to stay green, and UI changes were checked in a real running browser (not just assumed from reading code) — including, several times, catching bugs that only showed up under real conditions (a CORS header invisible to `fetch()` despite working in `curl`, a stale closure silently reverting a "Load More" click, a CSS overflow rule clipping a tooltip that was actually present in the DOM).

---

## 7. Who this is for

See `README.md` §1 for the full breakdown, but in short: startups and scale-ups that have outgrown "one shared card and a shoebox of receipts," agencies tracking client-billable spend, e-commerce teams paying overseas vendors, multi-entity/holding companies, bookkeeping firms managing several clients, and any company that needs a real KYB/compliance/audit trail around its spend — without buying a full enterprise finance suite.
