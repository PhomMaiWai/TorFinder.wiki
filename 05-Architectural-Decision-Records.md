Short notes on the main design decisions: what pushed us, what we chose, and what it costs. Dates are when the change was merged, and the PR numbers show where. The repository copy is [adr.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/design/adr.md).

These are design decisions, not retrospectives. How the team changed its way of working is on the [[Retrospective]] page and in [retrospectives.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/process/retrospectives.md).

| ADR | Decision | Date |
| :--- | :--- | :--- |
| 001 | A separate backend the browser never calls | 2026-09-04 |
| 002 | MongoDB without an ORM | 2026-08-29 |
| 003 | Our own signed session token | 2026-09-04 |
| 004 | Match score by rules, not AI | 2026-09-10 |
| 005 | AI is optional | 2026-09-10 |
| 006 | Imports run inside the backend | 2026-09-16 |
| 007 | Fixed source rank for duplicates | 2026-09-16 |
| 008 | Stream documents, don't store them | 2026-10-26 |
| 009 | Docs live in the repo, next to the code | 2026-11-11 |
| 010 | Drop the Auditor and Project Owner roles | 2026-11-22 |
| 011 | Ship as Docker Compose | 2026-11-25 |
| 012 | Comments go to the agency, not through TorFinder | 2026-11-26 |
| 013 | Drop data.go.th as a source | 2026-11-26 |

---

## ADR-001: A separate backend the browser never calls (2026-09-04)

**Context.** Imports, schedulers, matching and AI calls were coming, and none of them belong in page code. Roles also had to be checked in one place.

**Decision.** All logic lives in a NestJS backend. The Next.js app calls it only from the server (Server Components, Server Actions, a few route handlers), so `BACKEND_URL` never reaches the browser (PR #30).

**Trade-offs.**
- One place for every rule and every guard, and the API address stays private.
- A new feature usually touches both services, and some calls need a small proxy route in `frontend/src/app/api`.

## ADR-002: MongoDB without an ORM (2026-08-29)

**Context.** Each source gives different fields and the AI adds a nested `extraction` object, so the shape of a TOR kept changing.

**Decision.** MongoDB with the official driver, no Mongoose. Indexes are created in code when the backend starts (PR #28). Since PR #271 we run the `mongo:7` container from Docker Compose instead of Atlas.

**Trade-offs.**
- New fields need no migration.
- The database checks nothing, so DTOs and tests have to.

## ADR-003: Our own signed session token (2026-09-04)

**Context.** The frontend has to know who is signed in on every page without asking the backend each time.

**Decision.** The backend signs the session with HMAC-SHA-256 and `SESSION_SECRET`. The frontend keeps it in an httpOnly cookie, checks the signature itself and forwards it to the backend as a Bearer token (PR #34). One fixed algorithm, so there is no `alg` to misconfigure.

**Trade-offs.**
- Both services need the same secret.
- A signed token can't be taken back by itself, so logout and suspension needed a revocation check, `sessionMinIssuedAt` (PR #278), and later a `sessions` record per sign-in.

## ADR-004: Match score by rules, not AI (2026-09-10)

**Context.** The score decides which company gets an alert, so it has to be explainable and the same every time.

**Decision.** `scoreMatch()` is a plain function over work type (50%), eligibility (35%: capital, past contracts, certificates) and project size (15%). Alerts go out at the company's own threshold, 70 by default (PR #61, tests in PR #75).

**Trade-offs.**
- Easy to test and explain: every score comes with its reasons and gaps.
- It only knows the work types and requirements we listed.

## ADR-005: AI is optional (2026-09-10)

**Context.** Reading long Thai TOR PDFs by hand doesn't scale, but Vertex AI needs a paid GCP project that laptops and CI don't have.

**Decision.** Vertex AI only reads TOR documents, drafts proposals and ranks "find similar". Without `VERTEX_PROJECT_ID` all three switch off and find similar falls back to keyword ranking (PR #61, PR #314). The AI never decides an import, a score or an approval. Daily caps limit how much visitors can spend.

**Trade-offs.**
- The app, the tests and the demo run without GCP.
- Without AI a TOR has only what its source published.

## ADR-006: Imports run inside the backend (2026-09-16)

**Context.** TORs come from Bangkok e-GP, the national e-GP and MEA, and we had no budget for a separate queue or worker.

**Decision.** Each source has a timer inside the backend process (`SyncScheduler`). A keyword filter keeps only software projects (PR #57, PR #117). A manual sync joins the running one.

**Trade-offs.**
- Three containers are the whole system.
- It assumes one backend instance: two would import twice.

## ADR-007: Fixed source rank for duplicates (2026-09-16)

**Context.** The same project is often published by several sources, and an admin may already have corrected it.

**Decision.** When records overlap, **manual > egp > gproc > mea**. An import never overwrites or deletes an admin's record, and fields an admin edited are locked (PR #72).

**Trade-offs.**
- Admin fixes survive every import.
- A reworded title can slip past the duplicate check.

## ADR-008: Stream documents, don't store them (2026-10-26)

**Context.** People want to open the TOR PDF inside TorFinder, but keeping copies means storage and files we don't own.

**Decision.** The backend fetches the file from the portal and streams it to the reader. Only files already listed on the announcement can be opened, by position, never any URL a caller sends (PR #270).

**Trade-offs.**
- No file storage to run, and no server-side request forgery.
- If the portal is down the file can't be opened.

## ADR-009: Docs live in the repo, next to the code (2026-11-11)

**Context.** The design diagrams have to stay true as the code changes.

**Decision.** The full docs are Markdown with Mermaid diagrams in `docs/`, updated in the same PR as the code they describe (PR #308, PR #309). This wiki is the short, readable layer on top and links to them.

**Trade-offs.**
- Docs are reviewed with the code.
- Two places to keep in step; page 06 says how.

## ADR-010: Drop the Auditor and Project Owner roles (2026-11-22)

**Context.** Each role had one read-only page (`/auditor`, `/owner`) that nobody used, but still added guards, routes and tests.

**Decision.** Remove both. Accounts are now `admin`, `org` or `viewer` (PR #414, PR #416). The public budget flag replaces the auditor's price list.

**Trade-offs.**
- Less code to secure.
- FR-20 and FR-24 are marked removed in SRS v2.0.

## ADR-011: Ship as Docker Compose (2026-11-25)

**Context.** No hosting was chosen and the demo runs on a local copy.

**Decision.** v1.0 is a release that runs with `docker compose up` from a fresh clone. The deployment checklist stays in the repo for a later server deploy.

**Trade-offs.**
- Anyone can run the presented version.
- There is no public URL yet.

## ADR-012: Comments go to the agency, not through TorFinder (2026-11-26)

**Context.** The site had its own comment form on draft TORs, but those comments never reached the agency, which only takes comments through the channel its announcement names. They also needed an admin to moderate them.

**Decision.** Remove the form and its moderation queue. A draft TOR shows whether it is still open for comment and until when, and the search page can filter on it.

**Trade-offs.**
- No moderation work, and no comments that go nowhere.
- FR-19 and FR-23 are no longer built.

## ADR-013: Drop data.go.th as a source (2026-11-26)

**Context.** The Comptroller General's monthly procurement reports on data.go.th stop at fiscal year 2019 and have not been updated since October 2021, so every row fell before the 2022 cutoff.

**Decision.** Remove the importer. The three live sources stay.

**Trade-offs.**
- One less scheduler and parser to maintain.
- If the dataset is updated again, the importer has to be written again.
