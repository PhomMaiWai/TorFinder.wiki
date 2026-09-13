# Project Overview & Architecture

## The problem

Thai government software-procurement announcements (TOR) are published across
scattered government portals in a format built for compliance, not discovery. A small
software company has no practical way to find the announcements that actually fit what
it builds, and has to manually re-check portals for updates.

## What TorFinder does

1. **Imports** TOR announcements from the official **e-GP** portal (no scraping — a
   real public API), filtered to software/IT work.
2. **Extracts** structured facts (scope, budget, qualifications, deadlines) out of the
   linked announcement PDFs using Vertex AI, when a document is available.
3. **Matches** each announcement against a company's profile (services offered, size,
   specialty) with a deterministic scoring algorithm — not just keyword search.
4. **Curates**: an admin team reviews TOR entries, moderates public comments, and
   approves which companies get an account.
5. **Surfaces** all of this through role-specific dashboards: an organization sees TORs
   ranked for its own profile; an admin sees the full pipeline (accounts to approve,
   e-GP sync status, extraction status, moderation queue).

## Tech stack

| | |
|---|---|
| Frontend | Next.js 16 (App Router, Turbopack), React 19, Tailwind CSS 4, next-intl (TH/EN) |
| Backend | NestJS 11, official `mongodb` driver (no ODM) |
| Database | MongoDB 7 |
| Auth | HMAC-signed session token in an httpOnly cookie — not JWT, not a session store |
| AI | Google Vertex AI (`gemini-2.5-flash` by default) for PDF extraction |
| External data | Bangkok e-GP public API (`egp2.bangkok.go.th`) |
| Deployment | Docker Compose — three services: `frontend`, `backend`, `db` |

Two services, each with its own `package.json`, deployed independently. No shared code
between them — the "API contract" is the DTOs on the NestJS side and hand-written
TypeScript types on the Next.js side.

## System architecture

```mermaid
flowchart LR
    subgraph Browser
        UI[Next.js App Router pages]
    end

    subgraph "Frontend service (Next.js)"
        Proxy["proxy.ts — session gate"]
        Routes["/api/** route handlers"]
    end

    subgraph "Backend service (NestJS)"
        Auth[AuthModule]
        Accounts[AccountsModule]
        Tor[TorModule]
        Egp[EgpModule]
        Ai[AiModule]
        Matching[MatchingModule]
        Feedback[FeedbackModule]
        SavedTors[SavedTorsModule]
    end

    DB[(MongoDB)]
    Vertex[Vertex AI]
    EgpApi[Bangkok e-GP API]

    UI --> Proxy --> Routes
    Routes -->|"Bearer token"| Auth
    Routes --> Accounts
    Routes --> Tor
    Routes --> Matching
    Routes --> Feedback
    Routes --> SavedTors

    Auth --> DB
    Accounts --> DB
    Tor --> DB
    Matching --> DB
    Feedback --> DB
    SavedTors --> DB
    Egp --> DB
    Ai --> DB

    Egp -->|scheduled + admin-triggered sync| EgpApi
    Ai -->|extract announcement PDFs| Vertex
```

Every route the browser calls goes through `frontend/src/proxy.ts` first. It is one
gate for both pages and API routes: pages redirect to `/login` without a valid session,
API routes answer `401` — because a `fetch` call needs a status code to act on, not the
HTML of a login screen.

## Backend module breakdown (`backend/src/`)

| Module | Responsibility |
|---|---|
| `auth/` | Signup, login, Google OAuth (+ account linking, + the two-step "needs company info" flow), session token issuance |
| `accounts/` | Admin review of org sign-ups; self-service `GET/PATCH /accounts/me` for a company's own profile |
| `tor/` | TOR CRUD, soft delete/restore, duplicate detection |
| `egp/` | e-GP portal import — search, per-project enrichment, scheduling |
| `ai/` | Vertex AI extraction pipeline (scope/budget/qualifications out of announcement PDFs) |
| `matching/` | Deterministic company↔TOR scoring, budget-fit assessment |
| `feedback/` | Public comments on announcements, with moderation |
| `saved-tors/` | A logged-in company's bookmarked TORs |
| `common/` | Password hashing, session token (HMAC), `SessionGuard`, `AdminGuard`, Thai phone/tax-id validators |
| `database/` | Single `DatabaseService` — the Mongo connection, every collection, every index, demo-data seeding |
| `config/` | `env.ts` — all environment variable parsing, with production fail-fast on missing secrets |

There's no ORM and no repository-per-module abstraction: every service holds a
reference to the one shared `DatabaseService` and queries its collections directly with
the official MongoDB driver.

## Frontend route breakdown (`frontend/src/app/`)

| Route group | Who it's for |
|---|---|
| `/login`, `/signup` | Public — organization and admin sign-in, organization registration |
| `/public`, `/tor/[id]` | Public — TOR search and detail, reachable without an account |
| `/dashboard` | Organization — TORs ranked against the signed-in company's profile |
| `/profile` | Organization — self-service company profile |
| `/saved` | Organization (and an anonymous-visitor variant via `?scope=public`) |
| `/notifications` | Organization — currently frontend-only mock data, no backend yet |
| `/admin/*` | Admin — account approvals, TOR management, e-GP sync trigger, moderation, audit (audit is currently mock data) |
| `/api/**` | Not pages — proxy route handlers that attach the session cookie and forward to the backend |

## Data flow: how a TOR reaches a company's dashboard

```mermaid
sequenceDiagram
    participant Scheduler as EgpScheduler / admin button
    participant Egp as EgpService
    participant Portal as Bangkok e-GP API
    participant DB as MongoDB (tors)
    participant Ai as ExtractionService → Vertex AI
    participant Match as MatchingService
    participant Dash as Org dashboard

    Scheduler->>Egp: trigger sync
    Egp->>Portal: search + per-project detail
    Portal-->>Egp: announcements (agency, budget, doc links)
    Egp->>DB: upsert (keyed on project number + type)
    Note over Ai: separate pass, budget-capped
    Ai->>DB: read TORs missing extraction
    Ai->>Portal: fetch announcement PDF
    Ai-->>DB: store extraction (scope, qualifications, deadlines)
    Dash->>Match: GET /api/matching/opportunities
    Match->>DB: read TORs + caller's own company profile
    Match-->>Dash: ranked, scored list
```

Two things worth calling out because they're easy to get wrong when reading the code
cold:

- **Extraction never overwrites the source fields.** What e-GP published (`title`,
  `budget`, `agency`, ...) and what a model inferred (`extraction`) are kept in
  separate fields on the same document — the difference between "an agency said this"
  and "a model read this out of a PDF" has to survive all the way to the UI.
- **A sync is idempotent and time-boxed.** Records are keyed on `sourceRef` (project
  number + announcement type), so re-running never duplicates. Per-project enrichment
  (the document link, procurement method/type) only runs for records that don't have
  it yet, and the whole enrichment phase has a wall-clock budget
  (`EGP_ENRICH_BUDGET_MS`) — a slow portal degrades the sync's *detail*, never its
  *completion time*.

## Auth model

Session tokens are **HMAC-SHA256-signed JSON, not JWT** (`backend/src/common/token.ts`)
— `base64url(payload).base64url(signature)`. The frontend verifies the signature
locally (`frontend/src/lib/auth.ts`) on every navigation instead of calling the backend,
which is why `SESSION_SECRET` must match exactly between the two services.

Two guards do all the gating on the backend:

- **`SessionGuard`** — any signed-in account. Attaches `request.session` (`{sub, email,
  name, role}`) to the request. Used for "my own data" routes (`/accounts/me`,
  `/saved-tors`, `/matching/opportunities`) — the handler reads the id from the
  session, never from a client-supplied parameter, so one account can't query another's
  data by guessing an id.
- **`AdminGuard`** — `SessionGuard` plus `role === "admin"`.

Google sign-in (`AuthService.googleAuth`) is the one auth path with real branching
logic: a returning Google identity signs in normally; an unrecognized Google identity
that matches an existing email/password account gets **linked** (not duplicated); and a
Google identity seen for the very first time can't be created yet, because Google
verifies *who you are*, never *what company you run* — the caller is sent to fill in a
company-info form first (`googleCompleteSignup`), the same set of fields the regular
signup form requires.

## What's mocked / not backend-wired yet

Not every page reflects real backend state. As of iteration 3:

| Feature | Status |
|---|---|
| Notifications (`/notifications`) | Frontend-only, `data/notifications.ts` fixture — no backend module |
| Admin audit log (`/admin/audit`) | Frontend-only, `data/admin.ts` fixture — no real trail of who approved/deleted/edited what |
| Saved TORs | New featureBackend-wired (iteration 3) |
| Legacy showcase data (`data/opportunities.ts`) | Still the data source for the landing-page preview, the owner page, and the admin TOR create/edit forms — everywhere else (dashboard, public search, TOR detail) reads the real database |
See [Retrospective](Retrospective) for the plan to close these.
