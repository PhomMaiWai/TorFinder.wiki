## 1. Team

A three-person course team. Everyone worked on both `backend/` and `frontend/`; the areas below are what each person did most, read from the merged pull requests.

- **Bhumipat Kusalatham ([@OverCatX](https://github.com/OverCatX)):** base API structure, TOR CRUD, the Bangkok e-GP and national e-GP importers, MEA, AI extraction and confidence, match scoring and match alerts, AI proposal drafts and bid insight, notification channels, password reset and email verification, find similar, market insights, design docs.
- **Nisara Ploysuttipol ([@fcxbsyo](https://github.com/fcxbsyo)):** database setup, Thai/English and theme toggle, CI, most of the end-to-end tests, admin approval flow and dashboard, the 2022/BMA scope filter, status timeline, deadline filter, security hardening, failed-sync alerts, SRS and project plan.
- **Sai Khun Main ([@SKlv1ain](https://github.com/SKlv1ain)):** email/password and Google sign-in, route protection, soft delete, dark mode, TOR de-duplication, company profile, saved TORs, notifications, the five-stage TOR model, market overview charts, audit log, saved searches, problem reports, retrospectives.

### Who owns which wiki page

| Page | Owner | Reviewer |
| :--- | :--- | :--- |
| 01 Architecture Overview | Bhumipat | Nisara, Sai Khun |
| 02 Critical Flows | Sai Khun | Bhumipat |
| 03 Data Models | Bhumipat | Sai Khun |
| 04 API Contracts | Bhumipat | Nisara |
| 05 Decision Records | Bhumipat | Nisara, Sai Khun |
| 06 Maintenance | Nisara | Bhumipat |
| 07 Getting Started | Nisara | Sai Khun |
| 08 Import Pipeline | Bhumipat | Nisara |
| 09 Glossary | Sai Khun | Bhumipat |
| 10 Requirements | Nisara | Sai Khun |

> The owners follow who wrote that area of the code. The team can reassign them.

---

## 2. Checks

### 2.1 CI

Two GitHub Actions workflows. Actions are pinned to commit SHAs and the token only reads the repository.

`.github/workflows/auth.yml` runs on pull requests and on pushes to `main` that touch `backend/` or `frontend/`:

- **Backend:** `npm ci`, `npm audit` on production dependencies, lint, build, start the backend against a fresh MongoDB, run the whole backend test suite.
- **Frontend:** `npm ci`, `npm audit`, lint, build.
- **Docker images:** builds both deployable images.

`.github/workflows/security.yml` runs on every pull request, on pushes to `main`, and every Monday at 02:00 UTC (new advisories appear without any code change):

- **Dependency audit** of both apps; high or critical advisories fail the build. The one reasoned exception is in `.github/audit-exceptions.json` and expires on 2026-12-31.
- **gitleaks** over the whole git history. Reviewed false positives are in `.gitleaksignore`.
- **eslint-plugin-security** over both apps' sources.
- **Security regression tests** (`security-owasp.e2e.test.mjs`) against a running backend.
- **OWASP ZAP baseline** against a production build of the frontend (weekly and on demand).

CodeQL runs through GitHub's default setup on every pull request. Dependabot opens grouped weekly PRs with a 7-day cooldown on new releases.

`main` is protected: changes go through a pull request, CI has to pass, and one teammate other than the author has to approve (since 3 Nov 2026).

### 2.2 Tests

Both apps use Node's built-in test runner and `fetch`; there is no Jest, Vitest or browser automation. End-to-end tests send real HTTP requests to a running server backed by a real MongoDB and then check the response and the database.

| | Backend | Frontend |
| :--- | :--- | :--- |
| Folder | `backend/test/` | `frontend/test/` |
| Files | 76 | 17 |
| Runs in CI | Yes | No (lint and build only) |

Roughly, the backend files cover:

| Area | Examples |
| :--- | :--- |
| Accounts and sign-in | `auth`, `oauth`, `accounts`, `roles`, `role-guards`, `passkeys`, `sessions`, `session-rotation`, `revocation-immediate`, `admin-approvals`, `password-rehash` |
| TORs and imports | `tor`, `tor-integration`, `tor-stages`, `tor-corrections`, `tor-normalize-dedup`, `scope-filter`, `mea`, `mea-client`, `tender-bundle`, `portal-fetch` |
| AI and matching | `extraction-confidence`, `matching`, `matching-scoring`, `match-alerts`, `bid-insight`, `proposal-draft`, `similar`, `similar-text` |
| Company workspace | `certificates`, `library`, `growth-path`, `saved-tors`, `saved-searches`, `notifications`, `line-link` |
| Insights and admin | `market-insights`, `admin-dashboard`, `reports`, `audit-hooks`, `retention` |
| Security | `security-owasp`, `asvs-l1-regressions`, `asvs-l2-regressions`, `security-logging`, `input-rejected`, `regex-audit`, `virus-scan`, `image-uploads`, `internal-tls`, `crypto-inventory` |

The last full run recorded in the security report (21 Nov 2026) was 909 passed, 0 failed, 3 skipped. The frontend tests cover the CSP, safe redirects, request origin checks, the HTTPS redirect, the backend path builder, search sorting and the deadline filter, the TOR timeline, the comment-window label, and that company and admin pages stay apart.

How to run them: [testing.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/process/testing.md).

### 2.3 Keeping the docs and this wiki up to date

- A PR that changes a route, a collection, a role, an importer or an environment variable updates the matching file in `docs/` in the same PR. The PR template has a checkbox for it, and it is part of the Definition of Done (§3.2).
- Each design page in `docs/` starts with a "Last reviewed against the code" line with the commit it was checked on.
- This wiki is updated when a `docs/` page it summarises changes in a way a reader would notice: a new feature, a removed one, a new source or role. The page owner in §1 does it.
- Once a month, someone reads the API reference against the controllers and the requirement table (page 10) against the board.

---

## 3. How we work

### 3.1 The cycle

We started from Scrum and fitted it to three people: one-week iterations (Thursday to Wednesday, from 27 Aug 2026), a GitHub Projects board, and a short retrospective at the end of each iteration. Thirteen iterations are written up in [docs/project/iterations/](https://github.com/PhomMaiWai/TorFinder/tree/main/docs/project/iterations).

![Team Delivery Cycle](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/process/images/team-delivery-cycle.png?raw=true)

Requirements (the SRS) and client feedback go into one backlog. Each iteration goes **Plan** (Must items first, about 30 points) → **Track** (Todo, In progress, Done) → **Build** (one branch per issue) → **Verify** (pull request with the template and CI) → **Ship** (merge to `main`), then **Review** (show what is Done) and **Learn** (retrospective, carry over what is unfinished).

| Scrum role | How it worked here |
| :--- | :--- |
| Product Owner | The team together, from the SRS and the client's in-class review (epic #250, 13 items) |
| Scrum Master | Shared: whoever planned the iteration kept it moving |
| Developers | All three, full-stack |

Every task on the board belongs to one of twelve deliverables (D1 to D12), each a GitHub milestone. The list, with owners and evidence: [deliverables.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/project/deliverables.md).

### 3.2 Definition of Done

1. Merged into `main` through a PR that fills in the template and links its issue.
2. CI is green.
3. New behaviour has tests where it can be tested.
4. Visible text exists in Thai and English.
5. The docs it affects are updated.
6. A teammate other than the author approved the PR.
7. The card is in Done and the issue is closed.

### 3.3 Branches and commits

- One branch per issue from an up-to-date `main`, named `<type>/<issue>-<short-name>`: `feature/…`, `fix/…`, `test/…`, `chore/…`. A branch named `docs` exists, so doc branches use `chore/docs-…`.
- Commits follow Conventional Commits (`feat(matching): …`, `fix(auth): …`).
- More: [developer-guide.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/process/developer-guide.md).

---

## 4. Running it after release

v1.0 runs as a Docker Compose release (ADR-011). This is what to watch once it runs somewhere other people use.

| Task | How often | Tool |
| :--- | :--- | :--- |
| Is it up? | Every 5 minutes | `GET /health` on the backend and the home page `/` (which fails if the backend or the database is down) |
| Did the imports run? | Daily | Admin notifications, the pipeline card on `/admin` |
| Problem reports | Daily | `/admin/reports` |
| Titles the filter turned down | Weekly | `GET /api/egp/near-misses` |
| Audit log | Weekly | `/admin/audit` |
| Back up the database | Daily, keep 14 | `mongodump` (no job in the repository yet) |
| Dependency updates | Weekly, sooner for security fixes | Dependabot PRs, `npm audit` |
| Refresh the seed snapshot | Once a semester | `docker/mongo-seed/restore.sh` |

**When a source is down,** do nothing at first: the next run retries and stored records stay. Every admin gets one unread alert per source, and it doesn't repeat while unread. If it stays down for more than a day, check whether the portal changed. MEA is read from HTML, so a redesign of its site will break it.

**What a backup must keep:** `users`, `torReports`, `savedTors`, `savedSearches`, `notifications`, `auditLogEntries`, and the admin corrections on `tors`. TORs themselves can be re-imported from the sources, but admin edits would be lost.

**Fix times for security updates:** critical or high within 7 days, medium within 30, low within 90.

**Bug priorities:**

| Priority | Example | Response |
| :--- | :--- | :--- |
| P1 | Site down, sign-in broken for everyone, data leak | Same day |
| P2 | A feature broken for one role, an importer down more than a day | Within 3 days |
| P3 | Wrong data on one TOR, cosmetic issues | Next iteration, or fix the record from `/admin/reports` |

Every bug fix comes with a test that fails without it, where the code can be tested.

Full plan: [maintenance.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/operations/maintenance.md) and [deployment-checklist.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/operations/deployment-checklist.md).
