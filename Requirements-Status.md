What TorFinder is required to do and how much of it is built. Who can do what is on [[Accounts and Sign-in]]. Requirement numbers and wording follow **SRS v2.0 (November 2026)**: 32 functional requirements, of which FR-20 and FR-24 were removed with their roles, leaving **30 active**. Status is checked against the code on `main`.

**Status key:** ✅ Built · 🟡 Partial · ❌ Not built (with the reason)

## Functional requirements

### Authentication and accounts

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-01 | Register and log in by email/password or Google; company accounts need email verification and admin approval | ✅ | Plus passkeys for staff and password reset |
| FR-02 | Profile, bookmarks and notifications only for signed-in users | ✅ | `proxy.ts` and backend guards |
| FR-03 | Admin approves sign-ups, changes roles, suspends accounts | ✅ | Admin role changes need a second admin |
| FR-31 | The public can sign in with Google as a Viewer to keep bookmarks and saved searches | ✅ | `/login/public` |

### Data collection

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-04 | Import TORs from the official sources, filtered to BMA agencies | ✅ | Bangkok e-GP, national e-GP, MEA. The SRS also lists data.go.th, which was dropped on 26 Nov 2026 because its data ends in 2019 |
| FR-05 | Merge duplicate TORs across sources, trusting manual edits first | ✅ | manual > Bangkok e-GP > national e-GP > MEA |
| FR-06 | Log sync failures and alert admins | ✅ | Run history is kept for Bangkok e-GP; every source alerts |
| FR-26 | Only BMA agencies, only 2022 onward | ✅ | Locality rules and `TOR_LISTED_SINCE`, re-applied after every sync |

### Classification and AI extraction

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-07 | Classify each listing as software or not, with admin override | ✅ | Keyword filter at import, not AI |
| FR-08 | AI extracts scope, qualifications, deliverables, price, deadline and a summary | ✅ | Needs `VERTEX_PROJECT_ID`; each reading has a confidence level |

### Search and discovery

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-09 | Search by keyword, agency and category | ✅ | Plus stage and year |
| FR-10 | Filter by budget and deadline (and tech stack) | 🟡 | Budget and deadline built; no technology-stack filter |
| FR-11 | Full TOR details; view or download the original documents | ✅ | Files are streamed from the portal, ZIPs opened in the page |
| FR-27 | Find TORs similar to a pasted project, a TOR or the company's past work | ✅ | Vertex embeddings, keyword ranking without them |

### Matching, personalization and notifications

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-12 | Company creates and edits a matching profile | ✅ | |
| FR-13 | Match score between a profile and each TOR | ✅ | Rules, not AI (see [[Matching and Insights]]) |
| FR-14 | Notify when a new TOR scores above the company's threshold | ✅ | In-app, email, LINE. The SRS also names Slack, which is no longer offered |
| FR-15 | Bookmark a TOR | ✅ | |
| FR-16 | Save and reuse a search, up to 50 per account | ✅ | |
| FR-30 | AI proposal draft from one of the company's earlier proposals | ✅ | 5 per minute, 20 per account per day |

### Status tracking and public feedback

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-17 | Show each TOR's stage (plan → draft → price → invite → winner) | ✅ | Five-stage timeline |
| FR-18 | Flag TORs open for public feedback | ✅ | "Open for comment until …", and a search filter |
| FR-19 | Public users submit feedback on a draft TOR | ❌ | The comment form was removed on 26 Nov 2026: comments go to the agency through its own channel |
| FR-20 | Project Owner sees match count and feedback | Removed | Role removed on 22 Nov 2026 |

### Quality, oversight and administration

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-21 | Report an error on a TOR | ✅ | Five reasons, admin queue |
| FR-22 | Admin corrects a wrongly classified or wrong TOR | ✅ | Corrected fields are locked against imports |
| FR-23 | Admin hides spam or abusive feedback | ❌ | Nothing to moderate since the comment form was removed |
| FR-24 | Flag unusual pricing for the Auditor Office | Removed | Role removed; FR-29 covers budgets for everyone |
| FR-25 | Audit trail of admin and audit-relevant actions | ✅ | Admin actions and sync runs in one feed |

### Added during development

| FR | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| FR-28 | Market insights from past awards | ✅ | `/insights`; MEA publishes prices without winner names |
| FR-29 | Flag unusual budgets and suggest a bid range | ✅ | Needs at least 5 similar TORs |
| FR-32 | Thai and English, light and dark | ✅ | |

FR-27, FR-30 and FR-31 are listed with their areas above.

### Summary

| | Count |
| :--- | :--- |
| Specified | 32 |
| Removed with their roles (FR-20, FR-24) | 2 |
| **Active** | **30** |
| Built | 27 |
| Partial (FR-10) | 1 |
| Not built: comment form dropped (FR-19, FR-23) | 2 |

Features built beyond the SRS: the proposal library with coverage and starter pack, certificates as records, the growth path, and bid insight.


## Non-functional requirements

| Group | NFRs | Where it stands |
| :--- | :--- | :--- |
| Performance | NFR-01 to NFR-05 | Imports and AI run in the background (NFR-05). AI extraction runs hourly, so the 5-minute target (NFR-03) is not met. Page-load and concurrency targets will be measured once the system is deployed |
| Safety | NFR-06 to NFR-10 | Input validation, rate limits, run history and alerts, duplicate checks are in place. Low-confidence AI readings are shown with a label and can be confirmed by an admin, rather than held back (NFR-10) |
| Security | NFR-11 to NFR-17 | scrypt, 12-character minimum, roles, 30-minute idle and 7-day sessions with revocation, owner-only data, OWASP ASVS Level 2 all 127 applicable items pass, passkeys for staff |
| Quality | NFR-18 to NFR-22 | Responsive on desktop, tablet and phone; a new source is one new backend folder; a source outage is retried and alerted without touching other features. Availability will be measured after deployment |

KPIs with targets and measured values: [kpi.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/requirements/kpi.md). Use cases: [use-case.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/design/use-case.md). Who can do what in full: [roles-and-features.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/project/roles-and-features.md).
