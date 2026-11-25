## 1. Overview

### 1.1 The problem

Bangkok Metropolitan Administration (BMA) agencies announce what they want to buy on several portals: Bangkok's own e-GP, the national e-GP run by the Comptroller General's Department, and agency sites such as the Metropolitan Electricity Authority (MEA). The requirements, the budget and who is allowed to bid are in the TOR (ขอบเขตของงาน), a long Thai PDF that is often inside a ZIP.

A small software company can't watch all of these. Each portal has its own shape, the same project shows up on more than one of them, a project is announced several times as it moves along (plan, draft for comment, reference price, invitation, winner), and only a small part of what is published is software work. Finding the right TOR means checking portals every day, opening documents and reading pages of Thai to see whether the company even qualifies.

TorFinder does that hunting and reading. It pulls the announcements, keeps the software ones, merges the copies, reads the PDF with AI, scores each TOR against every company profile, and tells a company when one fits. The public can search everything and see how budgets and winners compare.

### 1.2 What the system does

- Imports TORs on a timer from **Bangkok e-GP**, the **national e-GP** and the **MEA procurement site**, and lets an admin add one by hand.
- Keeps only **software work** from **BMA agencies** published in **2022 or later** (keyword filter, Bangkok locality check, date cutoff).
- **Merges duplicates** across sources with a fixed trust order: manual > Bangkok e-GP > national e-GP > MEA.
- Reads the TOR PDF with **Gemini on Vertex AI** (when configured) and stores scope, qualifications, deliverables, budget, dates and a summary, each with a confidence level.
- Gives every visitor **search and filters**, a **TOR detail page** with a five-stage timeline and the original documents, a **budget flag** with a suggested bid range, **find similar** and **market insights**.
- Gives a software company a **matching profile**, a **ranked list of TORs** with reasons and gaps, **alerts** (in-app, email, LINE) above its own threshold, bookmarks, saved searches, a proposal library and **AI proposal drafts**.
- Gives admins account approval, user management, TOR corrections, problem reports, import health and an **audit log**.
- Works in **Thai and English**, light and dark theme.

> **Status.** Everything above runs on `main` and has backend tests. Known gaps: the search has no technology-stack filter (FR-10), `/admin/companies` still shows mock data, AI extraction runs hourly rather than within 5 minutes, and v1.0 ships as a Docker Compose release, not a hosted site. Page 10 has the full requirement status.

### 1.3 Non-goals

- It does not replace e-GP. It never submits a bid and never writes back to a portal.
- It does not store copies of TOR documents. Files are streamed from the portal when someone opens them.
- The match score is not AI. It is a fixed set of rules so a company can see why it got the score it did.
- It is not a system of record. Every TOR links back to the notice it came from.

---

## 2. Tech stack

| Part | Technology | Notes |
| :--- | :--- | :--- |
| Frontend | Next.js 16 (App Router), React 19 | Server Components and Server Actions call the backend from the server |
| UI | Tailwind CSS 4, Recharts 3 | Charts on the dashboard and insights pages |
| Translations | next-intl 4 | `frontend/messages/th.json` and `en.json` |
| Backend | NestJS 11, `class-validator`, `@nestjs/throttler`, Helmet | One folder per feature |
| Database | MongoDB 7, official `mongodb` driver | No ORM; indexes are created in code at startup |
| Auth | HMAC-signed session token in an httpOnly cookie, scrypt passwords, Google sign-in, passkeys for staff | Not JWT; see page 02 |
| AI (optional) | Vertex AI: Gemini 2.5 Flash for PDFs and drafts, `text-multilingual-embedding-002` for find similar | Off when `VERTEX_PROJECT_ID` is empty |
| Notifications | Resend or SMTP for email, LINE Messaging API | Both optional |
| Tests | Node's built-in test runner and `fetch` | Against a real backend and MongoDB, no mocks |
| Run | Node.js 22, Docker Compose | Frontend, backend, MongoDB and a few one-shot helpers |

---

## 3. Architecture

### 3.1 The big picture

TorFinder is three running pieces: the Next.js frontend, the NestJS backend and MongoDB. All three start from one `docker-compose.yml`.

Users only talk to the frontend. The browser never calls the backend and never learns its address: pages, Server Actions and a few thin route handlers under `frontend/src/app/api/` call the backend from the Next.js server and attach the session as `Authorization: Bearer <token>`. The backend is the only thing that reads MongoDB and talks to outside services.

The importers and the AI job are not a separate worker. They are timers inside the backend process, so the whole system is the three containers. The cost is that it assumes **one backend instance** (see ADR-006 on page 05).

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

### 3.2 Inside the backend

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

### 3.3 How a TOR is processed

This is the part that is hardest to see from the code, so here is the path one TOR takes. Cheap checks come first and the paid model call last.

```mermaid
flowchart TD
    A["Scheduler tick<br/>or admin 'sync now'"] --> B["Fetch from source"]
    B --> C{"Software work?<br/>BMA agency?<br/>2022 or later?"}
    C -- no --> X["Dropped<br/>(purged if stored before)"]
    C -- yes --> D["De-duplicate against stored records<br/>manual > egp > gproc > mea"]
    D --> E["Upsert into tors<br/>admin-locked fields kept"]
    E --> F["Recompute budget flags,<br/>score new TORs, send alerts"]
    E --> G{"Vertex AI on?"}
    G -- yes --> H["Gemini reads the PDF<br/>fields + confidence"]
    H --> F
    E --> I["Listed on search<br/>and TOR detail"]
    I --> J["Problem report"] --> K["Admin fixes the TOR<br/>fields get locked"] --> E
```

_The diagrams are simplified. Page 02 has the step-by-step sequences and page 08 has how to run and watch the imports._

---

## 4. Main components

### 4.1 Backend (`backend/src/`)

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

### 4.2 Frontend (`frontend/src/`)

| Path | What it does |
| :--- | :--- |
| `app/` | Pages, Server Actions (`actions.ts`) and route handlers (`app/api/`). Data is fetched on the server. |
| `proxy.ts` | Checks the session cookie and the role before a protected page renders (Next 16's name for middleware). Also sets the nonce CSP. |
| `lib/` | Backend clients (`*-api.ts`), `session-headers.ts` to forward the session, filters and formatting. |
| `components/` | UI by area (`public/`, `admin/`, `insights/`, …) and shared `ui/`. Client components never fetch the backend themselves. |
| `types/` | Shapes of what the backend returns, kept in step with the API reference. |
| `messages/` | Thai and English strings; every visible string has a key in both. |

### 4.3 Pages a user sees

| Area | Pages |
| :--- | :--- |
| Public | `/`, `/dashboard`, `/search`, `/public`, `/tor/[id]`, `/insights` |
| Sign-in | `/login/{organization,public,admin}`, `/signup/organization`, `/forgot-password`, `/reset-password`, `/verify-email` |
| Company | `/matches`, `/profile`, `/library`, `/growth`, `/saved`, `/notifications`, `/account` |
| Viewer | `/saved` |
| Admin | `/admin`, `/admin/{tor,accounts,users,reports,audit,notifications,companies}` |

More detail: [architecture.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/architecture.md) and [system-architecture.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/design/system-architecture.md).
