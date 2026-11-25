How one project moves from a portal announcement to what a reader sees on its TOR page, and how a wrong TOR gets fixed.

## The five stages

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

### How an announcement gets its stage

- **Bangkok e-GP** imports three announcement types: `98` ร่างขอบเขตของงาน (TOR) → draft, `D0` ประกาศเชิญชวน → invitation, `W0` ประกาศรายชื่อผู้ชนะ / ผู้ได้รับการคัดเลือก → winner. Cancellations and quarterly summaries are left out on purpose.
- **Other announcements** on a TOR (its documents) are placed by their title (`stageOfAnnouncement` in `tor/tor-stage.ts`): แผนการจัดซื้อ → plan, ราคากลาง → price, ร่าง → draft, ผู้ชนะ / ผู้ได้รับการคัดเลือก → winner, เชิญชวน → invitation. The order matters: "ร่างประกาศเชิญชวน" is a draft, not an invitation. A title that starts with ยกเลิก (a withdrawal) counts for no stage.

### The timeline on the TOR page

The detail page shows all five stages and marks each one **reached** only when there is evidence: an announcement of that kind, the record's own stage, a published reference price, or the national e-GP's own step for the project. A stage with no evidence is left unreached rather than guessed from the ones around it, because a project can be awarded with its plan never published. Exactly one stage is **current**: the furthest the project is known to have reached, which can be later than the stage this record was imported as.

### Open or closed (`bidding`)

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

### The comment window

A draft shows "open for comment until <date>" while its comment deadline is today or later, or while there is none and the project is still open. Comments themselves go to the agency through the channel its announcement names; TorFinder does not take them (the site's own comment form was removed on 26 Nov 2026). The search page can filter on drafts still open for comment.


## TOR fields worth knowing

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


## When a TOR is wrong: report and fix

```mermaid
sequenceDiagram
    autonumber
    actor R as Reader
    participant Rep as ReportsService
    actor Ad as Admin
    participant T as TorService
    participant DB as MongoDB

    R->>Rep: POST /api/tor/:torId/reports { reason, message } (5 per minute)
    Rep->>DB: torReports (open, reporter if signed in)
    Ad->>Rep: GET /api/reports?status=open
    Ad->>T: "Fix this TOR" → PATCH /api/tor/:id { fields }
    T->>DB: update fields, add them to lockedFields
    T->>DB: audit log entry
    Ad->>Rep: PATCH /api/reports/:id { status: resolved, fixed: true }
```

Because the fields are locked, the next import does not overwrite the fix. Reasons are `wrong-info`, `not-software`, `broken-link`, `duplicate` and `other`.


