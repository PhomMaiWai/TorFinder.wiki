Words and codes used in the project, and how a TOR moves from a portal announcement to what a user sees.

## 1. The life of a TOR

A Thai government project is announced several times as it moves along, and the portals print a title for each announcement, not a stage. TorFinder puts every announcement into one of **five stages** (`TOR_STAGES` in `backend/src/tor/tor.constants.ts`). The stored values are Thai:

| # | Stage (stored value) | In English | What it is |
| :--- | :--- | :--- | :--- |
| 1 | `แผนการจัดซื้อจัดจ้าง` | Procurement plan | The agency says it plans to buy this, this year |
| 2 | `เปิดรับฟังความคิดเห็น` | Draft for public comment | The draft TOR (ร่างขอบเขตของงาน), open for comments for a set period |
| 3 | `ประกาศราคากลาง` | Reference price | The agency publishes the price it worked out (ราคากลาง) |
| 4 | `ประกาศ TOR` | Invitation to bid | ประกาศเชิญชวน: bids are taken until the closing date. Named "ประกาศ TOR" for historical reasons |
| 5 | `ประกาศผู้ชนะ` | Winner announced | Who won and at what price |

```mermaid
flowchart LR
    P["1 Plan"] --> D["2 Draft<br/>open for comment"]
    D --> R["3 Reference price"]
    R --> I["4 Invitation<br/>bids open"]
    I --> W["5 Winner"]
    I -. "cancelled" .-> X["Closed"]
```

### 1.1 How an announcement gets its stage

- **Bangkok e-GP** imports three announcement types: `98` ร่างขอบเขตของงาน (TOR) → draft, `D0` ประกาศเชิญชวน → invitation, `W0` ประกาศรายชื่อผู้ชนะ / ผู้ได้รับการคัดเลือก → winner. Cancellations and quarterly summaries are left out on purpose.
- **Other announcements** on a TOR (its documents) are placed by their title (`stageOfAnnouncement` in `tor/tor-stage.ts`): แผนการจัดซื้อ → plan, ราคากลาง → price, ร่าง → draft, ผู้ชนะ / ผู้ได้รับการคัดเลือก → winner, เชิญชวน → invitation. The order matters: "ร่างประกาศเชิญชวน" is a draft, not an invitation. A title that starts with ยกเลิก (a withdrawal) counts for no stage.

### 1.2 The timeline on the TOR page

The detail page shows all five stages and marks each one **reached** only when there is evidence: an announcement of that kind, the record's own stage, a published reference price, or the national e-GP's own step for the project. A stage with no evidence is left unreached rather than guessed from the ones around it, because a project can be awarded with its plan never published. Exactly one stage is **current**: the furthest the project is known to have reached, which can be later than the stage this record was imported as.

### 1.3 Open or closed (`bidding`)

Whether a company can still act (bid on an invitation, comment on a draft) is worked out by `tor/tor-bidding.ts`. Most e-GP records carry no closing date, so the portal's paper trail is read first:

| Status | Means |
| :--- | :--- |
| `open` | The closing date is today or later, and nothing says it has ended |
| `closed` | A reason below applies |
| `unknown` | No evidence either way. It is not called open |

| Reason for `closed` | Evidence |
| :--- | :--- |
| `awarded` | This record or another one of the same project names a winner |
| `contracted` | The portal shows a signed contract |
| `cancelled` | The portal shows ยกเลิกโครงการ |
| `superseded` | The project moved on (a draft that became an invitation) |
| `deadline` | The closing date has passed |

The closing date comes from the portal, or from the document when the AI read one (`closesAtSource`).

### 1.4 The comment window

A draft shows "open for comment until <date>" while its comment deadline is today or later, or while there is none and the project is still open. Comments themselves go to the agency through the channel its announcement names; TorFinder does not take them (ADR-012 on page 05). The search page can filter on drafts still open for comment.

---

## 2. Other TOR fields

| Term | Values | Meaning |
| :--- | :--- | :--- |
| `budgetStatus` | `สูงกว่าปกติ` (higher than usual), `ต่ำกว่าปกติ` (lower), `ปกติ` (normal) | The budget compared with at least 5 similar TORs. Only the top and bottom 10% are flagged; with fewer than 5 peers nothing is said |
| `classification` | `software` (default), `not-software` | An admin's override. `not-software` takes the TOR out of listings and matching |
| `sourceRef` | `egp:…`, `gproc:…`, `mea:…`, none | Where the record came from. None means an admin typed it in |
| `lockedFields` | field names | Fields an admin corrected; no import overwrites them |
| `deletedAt` | date | Hidden (soft delete). Nothing is ever removed |
| `extraction.confidence` | `high` ≥ 0.8, `medium` ≥ 0.6, `low` | How far to trust what the AI read |
| Reference price (ราคากลาง) | baht | The agency's worked-out price. Rare in the data, so insights compare against the budget when it is missing |
| Bid insight | discount, competition | From past awards of similar work: the usual discount under the reference price, and how many companies usually compete |

---

## 3. Matching terms

| Term | Meaning |
| :--- | :--- |
| **Match score** | 0-100, from fixed rules in `matching/matching.scoring.ts`: work type 50%, eligibility 35%, project size 15%. Never stored; computed from the profile each time |
| **Work type** | One of 19 kinds of contract a company does: `development`, `web`, `mobile`, `erp`, `eservice`, `maintenance`, `helpdesk`, `license`, `consulting`, `hardware`, `peripherals`, `network`, `datacenter`, `security`, `data`, `ai`, `gis`, `health`, `education` |
| **Eligibility** | Each stated bidder requirement (registered capital, past contract value, certificates) checked against the profile: `pass`, `fail` or `unknown`. A failed check can make a TOR "not eligible" even with a good score |
| **Reasons / gaps** | Plain-Thai lines that say why the score is what it is, and what the company is missing |
| **Threshold** | The company's own alert level, 40-95, 70 by default |
| **Alert phase** | `early` (plan, draft, price) or `invitation`. A company is alerted once per project per phase, so it can hear about a project at the draft and again when bids open |
| **Coverage** | For one TOR, which of its requirement lines the company's library can answer: `ready`, `partial`, `missing`, `manual` |
| **Starter pack** | A ZIP with a readiness checklist and the certificates and past-project files cited as evidence |
| **Find similar** | Ranks TORs by how alike the work is to a pasted text, a TOR or the company's past work. `ai` when Vertex embeddings ranked them, `keyword` (TF-IDF over Thai word segments) otherwise |
| **Growth path** | For a company: agencies that often award jobs its size, and open jobs up to twice its largest past contract |

---

## 4. Roles

| Role | Code | Who |
| :--- | :--- | :--- |
| Public visitor | — | Anyone, no account |
| Viewer | `viewer` | A member of the public signed in with Google, to keep bookmarks and saved searches |
| Organization | `org` | A software company. Needs email verification and admin approval |
| Administrator | `admin` | The TorFinder team |

The Project Owner and Auditor Office roles existed until 22 Nov 2026 and were removed (ADR-010).

---

## 5. Other words

| Word | Meaning |
| :--- | :--- |
| **TOR** (Terms of Reference, ขอบเขตของงาน) | The document that says what an agency wants, the budget and who may bid. In TorFinder, also one stored announcement |
| **BMA** (กรุงเทพมหานคร) | Bangkok Metropolitan Administration. Only its agencies are in scope |
| **e-GP** | Electronic Government Procurement. "Bangkok e-GP" is BMA's own portal; "national e-GP" (process5) is run by the Comptroller General's Department |
| **gproc** | The code name of the national e-GP importer |
| **MEA** (การไฟฟ้านครหลวง) | Metropolitan Electricity Authority, a Bangkok state enterprise with its own procurement site |
| **Project number** (เลขที่โครงการ) | The 11-digit e-GP number shared by every announcement of one project |
| **Near miss** | A title the software filter turned down that still looks like IT work |
| **Sync** | One run of an importer |
| **Step-up** | A fresh passkey check (within 10 minutes) before a sensitive admin action |
| **Passkey** | A WebAuthn credential on the user's device; required for staff on a real server |
| **Audit log** | The record of admin actions and sync runs at `/admin/audit` |
| **สตง.** (State Audit Office) | Audits public spending. Was the Auditor role's user before that role was removed |
| **PDPA** | Thailand's Personal Data Protection Act |
