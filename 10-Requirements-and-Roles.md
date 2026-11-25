What TorFinder is required to do, who can do what, and how much of it is built. Requirement numbers and wording follow **SRS v2.0 (November 2026)**: 32 functional requirements, of which FR-20 and FR-24 were removed with their roles, leaving **30 active**. Status is checked against the code on `main`.

**Status key:** ✅ Built · 🟡 Partial · ❌ Not built (with the reason)

## 1. Roles

| Role | Code | How they get an account | Lands on |
| :--- | :--- | :--- | :--- |
| Public visitor | — | No account needed | `/` |
| Viewer | `viewer` | Google sign-in at `/login/public` | `/dashboard` |
| Organization (software company) | `org` | Sign up at `/signup/organization`, verify the email, wait for admin approval | `/public`, workspace at `/matches` |
| Administrator | `admin` | Seeded, or an admin promotes an account and a second admin approves | `/admin` |

Each backend guard admits exactly one role, so an admin cannot use the company screens and the other way round. A company account's role can't be changed.

### 1.1 What each role can do

**Public visitor**
- Search by keyword and filter by stage, agency, year, budget range and deadline; sort the results (`/search`, `/public`).
- Find similar TORs from a pasted project or a TOR's "find similar" button.
- Open a TOR (`/tor/[id]`): details, the five-stage timeline, the AI summary, the original documents in the page or as a download, the budget flag and a suggested bid range.
- See market insights (`/insights`): who wins most, how far under the reference price, top winners per agency, how contested each agency is.
- See whether a draft is still open for comment, and until when.
- Report a problem with a TOR.
- Switch Thai/English and light/dark.

**Viewer** — everything above, plus bookmarks across devices (a guest's bookmarks move into the account) and saved searches at `/saved`.

**Organization** — everything a viewer can do, plus:
- A matching profile: work types, certificates, registered capital, largest past contract, preferred budget range (`/profile`).
- TORs ranked for the company with reasons, gaps and a check of each stated requirement (`/matches`).
- Alerts above its own threshold (40-95), in the app and by email or LINE (`/notifications`).
- A proposal library of certificates, past projects and team members, with per-TOR coverage and a starter pack (`/library`).
- A growth path: agencies and open jobs that fit its size (`/growth`).
- AI proposal drafts from one of its earlier proposals.

**Administrator**
- Approve or reject company sign-ups (`/admin/accounts`).
- Manage users: rename, change a non-company role (a second admin approves admin changes), suspend and reactivate, end sessions, send a reset link (`/admin/users`).
- Add, edit, hide and restore TORs; mark a TOR as not software; correct or confirm what the AI read (`/admin/tor`).
- Work through problem reports and fix the TOR from the report (`/admin/reports`).
- Run an import now; capture national e-GP projects by number; watch import health and near misses (`/admin`).
- See which companies fit a TOR, and read the audit log (`/admin/audit`).

**Automatic** — import on a timer, filter to BMA software work since 2022, merge duplicates, read PDFs with Gemini when configured, recompute budget flags, send match alerts, alert admins when an import fails.

---

## 2. Functional requirements

### 2.1 Authentication and accounts

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-01 | Register and log in by email/password or Google; company accounts need email verification and admin approval | ✅ | Plus passkeys for staff and password reset |
| FR-02 | Profile, bookmarks and notifications only for signed-in users | ✅ | `proxy.ts` and backend guards |
| FR-03 | Admin approves sign-ups, changes roles, suspends accounts | ✅ | Admin role changes need a second admin |
| FR-31 | The public can sign in with Google as a Viewer to keep bookmarks and saved searches | ✅ | `/login/public` |

### 2.2 Data collection

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-04 | Import TORs from the official sources, filtered to BMA agencies | ✅ | Bangkok e-GP, national e-GP, MEA. The SRS also lists data.go.th, which was dropped because its data ends in 2019 (ADR-013) |
| FR-05 | Merge duplicate TORs across sources, trusting manual edits first | ✅ | manual > Bangkok e-GP > national e-GP > MEA |
| FR-06 | Log sync failures and alert admins | ✅ | Run history is kept for Bangkok e-GP; every source alerts |
| FR-26 | Only BMA agencies, only 2022 onward | ✅ | Locality rules and `TOR_LISTED_SINCE`, re-applied after every sync |

### 2.3 Classification and AI extraction

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-07 | Classify each listing as software or not, with admin override | ✅ | Keyword filter at import, not AI |
| FR-08 | AI extracts scope, qualifications, deliverables, price, deadline and a summary | ✅ | Needs `VERTEX_PROJECT_ID`; each reading has a confidence level |

### 2.4 Search and discovery

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-09 | Search by keyword, agency and category | ✅ | Plus stage and year |
| FR-10 | Filter by budget and deadline (and tech stack) | 🟡 | Budget and deadline built; no technology-stack filter |
| FR-11 | Full TOR details; view or download the original documents | ✅ | Files are streamed from the portal, ZIPs opened in the page |
| FR-27 | Find TORs similar to a pasted project, a TOR or the company's past work | ✅ | Vertex embeddings, keyword ranking without them |

### 2.5 Matching, personalization and notifications

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-12 | Company creates and edits a matching profile | ✅ | |
| FR-13 | Match score between a profile and each TOR | ✅ | Rules, not AI (ADR-004) |
| FR-14 | Notify when a new TOR scores above the company's threshold | ✅ | In-app, email, LINE. The SRS also names Slack, which is no longer offered |
| FR-15 | Bookmark a TOR | ✅ | |
| FR-16 | Save and reuse a search, up to 50 per account | ✅ | |
| FR-30 | AI proposal draft from one of the company's earlier proposals | ✅ | 5 per minute, 20 per account per day |

### 2.6 Status tracking and public feedback

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-17 | Show each TOR's stage (plan → draft → price → invite → winner) | ✅ | Five-stage timeline |
| FR-18 | Flag TORs open for public feedback | ✅ | "Open for comment until …", and a search filter |
| FR-19 | Public users submit feedback on a draft TOR | ❌ | The comment form was removed on 26 Nov 2026: comments go to the agency through its own channel (ADR-012) |
| FR-20 | Project Owner sees match count and feedback | Removed | Role removed (ADR-010) |

### 2.7 Quality, oversight and administration

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-21 | Report an error on a TOR | ✅ | Five reasons, admin queue |
| FR-22 | Admin corrects a wrongly classified or wrong TOR | ✅ | Corrected fields are locked against imports |
| FR-23 | Admin hides spam or abusive feedback | ❌ | Nothing to moderate since the comment form was removed (ADR-012) |
| FR-24 | Flag unusual pricing for the Auditor Office | Removed | Role removed; FR-29 covers budgets for everyone |
| FR-25 | Audit trail of admin and audit-relevant actions | ✅ | Admin actions and sync runs in one feed |

### 2.8 Added during development

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-28 | Market insights from past awards | ✅ | `/insights`; MEA publishes prices without winner names |
| FR-29 | Flag unusual budgets and suggest a bid range | ✅ | Needs at least 5 similar TORs |
| FR-32 | Thai and English, light and dark | ✅ | |

FR-27, FR-30 and FR-31 are listed with their areas above.

### 2.9 Summary

| | Count |
| :--- | :--- |
| Specified | 32 |
| Removed with their roles (FR-20, FR-24) | 2 |
| **Active** | **30** |
| Built | 27 |
| Partial (FR-10) | 1 |
| Not built: comment form dropped (FR-19, FR-23) | 2 |

Features built beyond the SRS: the proposal library with coverage and starter pack, certificates as records, the growth path, and bid insight.

---

## 3. Non-functional requirements

| Group | NFRs | Where it stands |
| :--- | :--- | :--- |
| Performance | NFR-01 to NFR-05 | Imports and AI run in the background (NFR-05). AI extraction runs hourly, so the 5-minute target (NFR-03) is not met. Page-load and concurrency targets will be measured once the system is deployed |
| Safety | NFR-06 to NFR-10 | Input validation, rate limits, run history and alerts, duplicate checks are in place. Low-confidence AI readings are shown with a label and can be confirmed by an admin, rather than held back (NFR-10) |
| Security | NFR-11 to NFR-17 | scrypt, 12-character minimum, roles, 30-minute idle and 7-day sessions with revocation, owner-only data, OWASP ASVS Level 2 all 127 applicable items pass, passkeys for staff |
| Quality | NFR-18 to NFR-22 | Responsive on desktop, tablet and phone; a new source is one new backend folder; a source outage is retried and alerted without touching other features. Availability will be measured after deployment |

KPIs with targets and measured values: [kpi.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/requirements/kpi.md). Use cases: [use-case.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/design/use-case.md). Who can do what in full: [roles-and-features.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/project/roles-and-features.md).
