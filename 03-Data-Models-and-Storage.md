## 1. Storage

All data is in one MongoDB 7 database (`torr` in Docker). The backend uses the official `mongodb` driver with no ORM. The type of every collection and every index is in one file, `backend/src/database/database.service.ts`, and the indexes are created when the backend starts (`onModuleInit`), so there are no migration scripts.

We picked MongoDB because each source gives different fields and the AI adds a nested `extraction` object, so the shape of a TOR kept changing (ADR-002 on page 05). The price is that the database checks nothing: DTOs and tests have to.

MongoDB has no foreign keys. A "relationship" below is an `ObjectId` field that points at another collection's `_id`, and the code keeps it consistent. Things that only make sense inside their parent, such as a company profile inside a user or the documents of a TOR, are embedded sub-documents.

In Docker the backend connects with its own client certificate over TLS, and the database is not exposed outside the machine.

---

## 2. ER diagram

The main collections. Small helper collections are listed in §3.6.

```mermaid
erDiagram
    users {
        ObjectId _id PK
        string email UK
        string role "admin | org | viewer"
        string status "pending | approved | rejected"
        string passwordHash "scrypt"
        string googleId UK "sparse"
        bool emailVerified
        bool suspended
        date sessionMinIssuedAt
    }
    company_profile {
        string companyName
        string taxId "13 digits, set once"
        string_array workTypes
        int registeredCapital
        int largestPastContract
        int preferredBudgetMin
        int preferredBudgetMax
        bool matchAlerts
        int matchThreshold "40-95"
    }
    tors {
        ObjectId _id PK
        string title
        string agency
        int budgetAmount
        int referencePrice
        string stage "one of 5"
        string budgetStatus
        string classification "software | not-software"
        string sourceRef UK "egp:id:type"
        string sourceUrl
        string projectNumber
        string_array lockedFields
        date deletedAt "soft delete"
    }
    tor_extraction {
        string scope
        string_array qualifications
        string_array deliverables
        int budgetAmount
        string deadline
        float confidence
        string model
        int version
    }
    tor_document {
        string label
        string url
        date publishedAt
    }
    torReports {
        ObjectId _id PK
        ObjectId torId FK
        string reason
        string status "open | resolved"
    }
    savedTors {
        ObjectId userId FK
        ObjectId torId FK
    }
    savedSearches {
        ObjectId userId FK
        string name "unique per user"
        object filters
    }
    notifications {
        ObjectId userId FK
        string type "match | approval | system"
        ObjectId torId FK
        int score
        bool read
    }
    matchAlerts {
        ObjectId userId FK
        string projectKey
        string phase "early | invitation"
    }
    sessions {
        string _id PK "sid"
        ObjectId userId FK
        string_array amr
        date revokedAt
        date expiresAt "TTL"
    }
    torEmbeddings {
        ObjectId torId FK
        string model
        string textHash
        array vector
    }

    users ||--o| company_profile : "embedded (org only)"
    users ||--o{ sessions : "signed in as"
    tors ||--o| tor_extraction : "embedded"
    tors ||--o{ tor_document : "embedded documents[]"
    tors ||--o{ torReports : "reported in"
    users ||--o{ savedTors : bookmarks
    tors ||--o{ savedTors : "bookmarked as"
    users ||--o{ savedSearches : keeps
    users ||--o{ notifications : receives
    tors |o--o{ notifications : about
    users ||--o{ matchAlerts : "already alerted"
    tors ||--o{ torEmbeddings : "embedded as"
```

---

## 3. Collections

### 3.1 `tors`

One document per announcement (a project can have one per stage). The fields come from three places, and the code keeps them apart:

| Group | Fields | Comes from |
| :--- | :--- | :--- |
| Published | `title`, `agency`, `budget`, `budgetAmount`, `referencePrice`, `awardedAmount`, `deadline`, `feedbackDeadline`, `stage`, `projectNumber`, `procurementMethod`, `documents[]`, `contracts[]`, `sourceRef`, `sourceUrl` | The portal |
| Read by AI | `extraction`: `scope`, `objectives`, `qualifications`, `deliverables`, `budgetAmount`, `referencePrice`, `deadline`, `feedbackDeadline`, `evaluationCriteria`, `confidence`, `model`, `version`, `documentUrl`, `extractedAt` | Gemini, kept separate on purpose so the reader can tell what was published from what was inferred |
| Ours | `budgetStatus`, `classification`, `lockedFields`, `extractionFailure`, `deletedAt`, `importedAt`, `enrichedAt` | TorFinder's own rules and admin actions |

- `sourceRef` is `<source>:<id>:<type>` (for example `egp:69089649017:D0`). A record with none was typed in by an admin.
- `lockedFields` lists fields an admin corrected. No import touches them again.
- `deletedAt` hides a TOR. Nothing is ever removed, because these are public notices and hiding one must be reversible.
- `classification: not-software` takes a TOR out of listings and matching without deleting it.

### 3.2 `users` and the company profile

One collection for every role. A company (`org`) has an embedded `company` profile with its work types, registered capital, largest past contract, preferred budget range, alert settings (`matchAlerts`, `matchThreshold` 40-95), plus `certificates`, `pastProjects` and `teamMembers` for the proposal library. `notificationChannels` holds the email switch and the linked LINE user id.

Passwords are stored as an scrypt hash and salt. Staff passkeys are embedded as `passkeys[]` (credential id, public key, counter); the private key never leaves the device.

### 3.3 `sessions`

One record per sign-in. Its `_id` is the `sid` in the token. `revokedAt` ends it, and a TTL index removes it when the token would have expired anyway.

### 3.4 `notifications` and `matchAlerts`

`notifications` is the in-app inbox. `matchAlerts` remembers which company was already alerted for which project and phase (unique index), so an alert is never sent twice.

### 3.5 `torReports`, `savedTors`, `savedSearches`, `torEmbeddings`

- `torReports`: problem reports with `reason`, `message`, optional reporter, `status` and who resolved it.
- `savedTors`: bookmarks, unique per `(userId, torId)`. A guest's local bookmarks are merged in at sign-in.
- `savedSearches`: named filter sets, unique name per user, 50 per account.
- `torEmbeddings`: one vector per TOR per embedding model, with a hash of the text so an edited TOR is embedded again.

### 3.6 Others

| Collection | What it holds |
| :--- | :--- |
| `syncRuns` | One row per Bangkok e-GP run: counts, status, failed feeds, error. Feeds the admin pipeline card. |
| `auditLogEntries` | Who did what (actor by email, action, detail, time). Merged with `syncRuns` on `/admin/audit`. |
| `authTokens` | Password-reset and email-verify links, stored as a hash only, with a TTL index. |
| `adminApprovals` | Open requests to grant or remove the admin role, waiting for a second admin. TTL index. |
| `rateCounters` | Login lockout and rate-limit counters, shared by every backend process. TTL index. |
| `locks`, `savedSearchCounts` | Tiny helpers so "last admin" and "50 saved searches" are single atomic checks. |

### 3.7 Indexes worth knowing

| Collection | Index | Why |
| :--- | :--- | :--- |
| `users` | `email` unique, `googleId` unique sparse | One account per email or Google identity |
| `tors` | `sourceRef` unique sparse | Re-importing updates instead of duplicating |
| `tors` | `stage + projectNumber` | Finding the other stages of a project |
| `matchAlerts` | `userId + projectKey + phase` unique | Never alert twice |
| `savedTors` | `userId + torId` unique | No double bookmark |
| `authTokens`, `sessions`, `adminApprovals`, `rateCounters` | `expiresAt` TTL | They clean themselves up |

---

## 4. Seeding

- **TOR snapshot.** When the `db` container starts on an empty volume, `docker/mongo-seed/restore.sh` loads `tors.archive.gz`, a snapshot of real TOR records (2022-2026). The importers then add new ones on startup. The command to refresh the snapshot is at the top of `restore.sh`.
- **Demo accounts.** With `SEED_DEMO_DATA=true` the backend creates two admins and several companies (approved and pending). The list is on page 07. It is off by default and must stay off on any shared server, because the passwords are published.

Full diagram with every field and index: [er-diagram.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/design/er-diagram.md). Domain model and class diagram: [domain-model.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/design/domain-model.md), [class-diagram.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/design/class-diagram.md).
