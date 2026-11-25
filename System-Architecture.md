How the pieces of TorFinder run and talk to each other, and where to find the code for each part. How a TOR moves through the system is on [[Data Pipeline]].

## The big picture

TorFinder is three running pieces: the Next.js frontend, the NestJS backend and MongoDB. All three start from one `docker-compose.yml`.

Users only talk to the frontend. The browser never calls the backend and never learns its address: pages, Server Actions and a few thin route handlers under `frontend/src/app/api/` call the backend from the Next.js server and attach the session as `Authorization: Bearer <token>`. The backend is the only thing that reads MongoDB and talks to outside services.

The importers and the AI job are not a separate worker. They are timers inside the backend process, so the whole system is the three containers. The cost is that it assumes **one backend instance** (ADR-006 on [[Design Decisions]]).

```mermaid
flowchart LR
    Browser["Browser<br/>(public, viewer, company, admin)"]

    subgraph Compose["Docker Compose"]
        FE["frontend<br/>Next.js 16 · :3000<br/>proxy.ts checks the cookie"]
        BE["backend<br/>NestJS 11 · :4000<br/>REST API + schedulers"]
        DB[("MongoDB 7 · :27017")]
    end

    subgraph Sources["Procurement sources (read only)"]
        EGP["Bangkok e-GP API"]
        GPROC["National e-GP"]
        MEA["MEA procurement site"]
    end

    subgraph Services["Outside services (optional)"]
        Vertex["Vertex AI"]
        Google["Google Identity"]
        Mail["Resend email"]
        Line["LINE"]
    end

    Browser -- "HTTPS, httpOnly cookie" --> FE
    FE -- "JSON + Bearer token" --> BE
    BE --> DB
    BE --> EGP & GPROC & MEA
    BE --> Vertex & Google & Mail & Line
```

## Inside the backend

Every request passes the same chain: Helmet sets headers, the throttler counts it against the caller's IP, the DTO validator drops unknown fields and checks types, then exactly **one guard** decides who may call the route. Each guard admits one role, so an admin is not automatically a company and the other way round. The guard also checks that the session has not been revoked (logout, password reset, role change, suspension), with a 30-second cache.

Business rules that need no database live in plain files next to the services (`matching.scoring.ts`, `software-filter.ts`, `tor-dedup.ts`, `extraction-confidence.ts` and so on), so they can be unit-tested directly.

```mermaid
flowchart TB
    MW["Helmet, throttler,<br/>DTO validation"] --> Guard["One guard per route<br/>Session / Admin / Org / StepUp"]
    Guard --> Ctrl["Controllers<br/>auth, accounts, tor, matching, similar,<br/>insights, reports, saved, notifications, audit"]
    Ctrl --> Svc["Services"]
    Svc --> Rules["Pure rules<br/>scoring, filter, dedup, confidence"]
    Svc --> DB[("MongoDB")]
    Sched["Schedulers<br/>egp, mea, gproc, AI extraction"] --> Import["TorImportService"]
    Import --> DB
    Import --> Match["MatchingService<br/>budget flags, match alerts"]
    Match --> Notif["NotificationsService<br/>in-app, email, LINE"]
    Svc --> Audit["AuditService"]
```

## Where the code lives

### Backend (`backend/src/`)

| Folder | What it does |
| :--- | :--- |
| `config/` | `env.ts` is the only place `process.env` is read. Every setting has a safe default; production refuses a weak `SESSION_SECRET`. |
| `database/` | The Mongo client, the type of every collection, every index, the demo seed. Also `SessionRevocationService`. |
| `common/` | Guards, the session token (`token.ts`), password rules, the portal HTTP client, the software keyword filter, the base `SyncScheduler`. |
| `auth/` | Sign-up, login, Google sign-in, email verification, password reset, passkeys and step-up checks, session list. |
| `accounts/` | Company profile, approval, roles, suspension, the two-admin rule for granting or removing the admin role. |
| `tor/` | TOR CRUD, the shared import path (`tor-import.service.ts`), de-duplication, the five stages, document streaming. |
| `egp/`, `gproc/`, `mea/` | One importer per source: client, service, scheduler. Each decides what it wants and hands records to `TorImportService`. |
| `ai/` | Vertex client, the PDF extraction queue, extraction confidence, proposal drafts. |
| `matching/` | The match score, match alerts, budget flags and bid insight. |
| `similar/` | Find similar: Vertex embeddings cached in `torEmbeddings`, TF-IDF keyword ranking when Vertex is off. |
| `insights/` | Market insights (who wins, discounts, competition per agency) and a company's growth path. |
| `certificates/`, `library/` | A company's certificates, past projects and team members, and how well they cover a TOR's requirements. |
| `reports/` | "Report a problem" and the admin queue. |
| `saved-tors/`, `saved-searches/` | Bookmarks and saved searches (50 per account). |
| `notifications/` | In-app notifications, email and LINE delivery, admin alerts when an import fails. |
| `audit/` | The audit log of admin actions and sync runs. |
| `scripts/` | One-off maintenance (`scope-cleanup`): counts first, changes only with `--apply`. |

### Frontend (`frontend/src/`)

| Path | What it does |
| :--- | :--- |
| `app/` | Pages, Server Actions (`actions.ts`) and route handlers (`app/api/`). Data is fetched on the server. |
| `proxy.ts` | Checks the session cookie and the role before a protected page renders (Next 16's name for middleware). Also sets the nonce CSP. |
| `lib/` | Backend clients (`*-api.ts`), `session-headers.ts` to forward the session, filters and formatting. |
| `components/` | UI by area (`public/`, `admin/`, `insights/`, …) and shared `ui/`. Client components never fetch the backend themselves. |
| `types/` | Shapes of what the backend returns, kept in step with the API reference. |
| `messages/` | Thai and English strings; every visible string has a key in both. |

## Pages a user sees

| Area | Pages |
| :--- | :--- |
| Public | `/`, `/dashboard`, `/search`, `/public`, `/tor/[id]`, `/insights` |
| Sign-in | `/login/{organization,public,admin}`, `/signup/organization`, `/forgot-password`, `/reset-password`, `/verify-email` |
| Company | `/matches`, `/profile`, `/library`, `/growth`, `/saved`, `/notifications`, `/account` |
| Viewer | `/saved` |
| Admin | `/admin`, `/admin/{tor,accounts,users,reports,audit,notifications,companies}` |

## Rules that must stay true

A change that breaks one of these is a bug, even if the tests pass.

| Rule | Why | Where it is enforced |
| :--- | :--- | :--- |
| The browser never calls the backend | Keeps the API private; one place attaches the session | `BACKEND_URL` is server-only |
| `SESSION_SECRET` is the same in both services | The frontend checks the cookie itself on every navigation | The deployment checklist |
| Identity comes from the session, never from the body or a parameter | A caller can write anything in a body | Guards set `request.session`; services read the user id from there |
| One guard admits one role | An admin is not automatically a company | `RoleGuard` subclasses |
| A revoked session stops working within 30 seconds | Logout, reset, suspension and role changes must take effect | `SessionRevocationService` |
| Only BMA software work from 2022 on is listed | SRS hard constraint (FR-26) | Each source's filter, re-applied after every sync |
| An admin's fix outlives every import | Otherwise the next sync undoes it | `lockedFields` |
| One project is listed once | The same TOR appears on several portals | Dedup index and source rank |
| Every TOR links to its source | Users must be able to check the original | `sourceUrl` |
| Documents are streamed, never stored or fetched from a caller's URL | No storage burden, no request forgery | `TorDocumentService` |
| The system works with AI off | Vertex costs money and may be unavailable | Empty `VERTEX_PROJECT_ID` switches AI off; matching never calls the model |
| Every admin action is in the audit log | Accountability (FR-25) | `AuditService.record` |
| Visible text exists in Thai and English | The users are Thai; the demo is bilingual | `messages/th.json`, `en.json` |

## How it runs

`docker-compose.yml` starts everything on one machine:

| Container | Port | Role |
| :--- | :--- | :--- |
| `frontend` | 3000 | Next.js; the only one that needs to be public |
| `backend` | 4000 | NestJS API, plus the importers and the AI job as timers |
| `db` | 27017 | MongoDB 7, TLS with client certificates; loads a TOR snapshot on an empty volume |
| `certs`, `db-secrets`, `db-users` | — | One-shot helpers that make the certificates, the root password and the backend's database account |

All ports are bound to `127.0.0.1`. A server deploy puts a reverse proxy in front of port 3000; the steps are in [deployment-checklist.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/operations/deployment-checklist.md).

More detail: [architecture.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/architecture.md), [system-architecture.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/design/system-architecture.md).
