Thai and project words used across this wiki, A to Z.

| Term | Meaning |
| :--- | :--- |
| **Alert phase** | `early` (plan, draft, reference price) or `invitation`. A company is alerted once per project per phase. See [[Matching and Insights]] |
| **Audit log** | The record of admin actions and sync runs at `/admin/audit` |
| **Bid insight** | From past awards of similar work: the usual discount under the reference price and how many companies usually compete |
| **BMA (กรุงเทพมหานคร)** | Bangkok Metropolitan Administration. Only its agencies are in scope |
| **Budget flag (`budgetStatus`)** | `สูงกว่าปกติ` (higher than usual), `ต่ำกว่าปกติ` (lower) or `ปกติ`, compared with at least 5 similar TORs |
| **Classification** | `software` (default) or `not-software`, an admin's override that takes a TOR out of listings and matching |
| **Confidence** | How far to trust what the AI read: `high` (0.8 or more), `medium` (0.6 or more), `low` |
| **Coverage** | For one TOR, which of its requirement lines a company's library can answer: `ready`, `partial`, `missing`, `manual` |
| **e-GP** | Electronic Government Procurement. "Bangkok e-GP" is BMA's own portal; "national e-GP" (process5) is run by the Comptroller General's Department |
| **Eligibility** | Each bidder requirement (capital, past contract, certificates) checked against a profile: `pass`, `fail` or `unknown` |
| **Find similar** | Ranks TORs by how alike the work is to a pasted text, a TOR or a company's past work; `ai` with Vertex embeddings, `keyword` without |
| **gproc** | The code name of the national e-GP importer |
| **Growth path** | For a company: agencies that often award jobs its size, and open jobs up to twice its largest past contract |
| **`lockedFields`** | Fields an admin corrected on a TOR. No import overwrites them |
| **Match score** | 0-100 from fixed rules: work type 50%, eligibility 35%, budget fit 15%. Never stored |
| **MEA (การไฟฟ้านครหลวง)** | Metropolitan Electricity Authority, a Bangkok state enterprise with its own procurement site |
| **Near miss** | A title the software filter turned down that still looks like IT work |
| **Organization (`org`)** | A software company account. Needs email verification and admin approval |
| **Passkey** | A WebAuthn credential on the user's device; required for staff on a real server |
| **PDPA** | Thailand's Personal Data Protection Act |
| **Project number (เลขที่โครงการ)** | The 11-digit e-GP number shared by every announcement of one project |
| **Reference price (ราคากลาง)** | The price the agency worked out. Rare in the data, so insights fall back to the budget |
| **Soft delete (`deletedAt`)** | Hiding a TOR. Nothing is ever removed |
| **`sourceRef`** | Where a record came from, `egp:…`, `gproc:…` or `mea:…`. None means an admin typed it in |
| **Stage** | One of five: plan, draft for comment, reference price, invitation, winner. See [[TOR Lifecycle]] |
| **Starter pack** | A ZIP with a readiness checklist and the certificate and past-project files cited as evidence |
| **Step-up** | A fresh passkey check (within 10 minutes) before a sensitive admin action |
| **Sync** | One run of an importer |
| **Threshold** | A company's own alert level, 40-95, 70 by default |
| **TOR (ขอบเขตของงาน)** | Terms of Reference: what an agency wants, the budget and who may bid. In TorFinder, also one stored announcement |
| **Viewer (`viewer`)** | A member of the public signed in with Google, to keep bookmarks and saved searches |
| **Work type** | One of 19 kinds of contract a company does, such as `development`, `web`, `erp`, `network`, `security`, `gis` |
| **สตง. (State Audit Office)** | Audits public spending. Was the Auditor role's user before that role was removed |
