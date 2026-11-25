# Retrospective

One section per sprint (sprint = iteration). Dates are from merged PR history, not
memory — see the [merged PR list](https://github.com/PhomMaiWai/TorFinder/pulls?q=is%3Apr+is%3Amerged)
for the primary source.

---

## Sprint 1 — foundation (Aug 31 – Sep 9)

### Scope

Environment/config setup, MongoDB Atlas connection, base API route structure,
email/password auth (signup, login, "pending approval" gating, protected routes), TOR
CRUD (create/read/update/soft-delete), dark mode (color scheme + persistence), i18n
scaffolding (next-intl, TH/EN message extraction, language toggle).

### What shipped

Everything in scope shipped and merged. Work split cleanly by area: infra/i18n/theme
toggle, API structure/TOR CRUD/login page, and auth/soft-delete/dark-mode-colors/theme
persistence were each owned by one person with minimal overlap.

### What went wrong

**The `main`/`dev` architecture fork.** The team had been working across two branches
(`main` and `dev`) that accumulated genuinely different, overlapping implementations of
the same features over the course of the sprint. Reconciling them required a large,
deliberate merge (PR #69) rather than a routine fast-forward — resolving conflicts
issue by issue and discovering that several `dev`-side features had already been
rebuilt, equivalently or better, directly on `main` by other branches.

During that reconciliation, a `git reset --hard origin/main` was run without first
checking for uncommitted work, destroying roughly 40 minutes of conflict resolution.
The merge had to be redone — this time committing immediately after resolving each
conflict, before running any other git command. Worth stating plainly here rather than
glossing over it: this was a process failure (skipping "check `git status` before a
destructive command"), not a merge-conflict problem.

**Docker build breakage from a lockfile mismatch** (PR #70). The `package-lock.json`
had been regenerated locally with npm 11, but the `node:22-alpine` base image ships npm
10, which rejected it. Fixed by regenerating the lockfile *inside* the same Alpine
container the Docker build uses, rather than trusting the host's npm version.

### What changed as a result

**Dropped the `dev` branch entirely.** From iteration 2 onward: `feature/*` branches
off `main` directly, no long-lived integration branch to diverge from `main` again.
This is why every PR from Sprint 2 onward merges straight into `main`.

---

## Sprint 2 — Google OAuth, data integrity, company profiles (Sep 10)

### Scope

Google OAuth sign-in — bundled together as one implementation: sign-in itself, linking
a Google identity to an existing email/password account instead of duplicating it, and
new Google sign-ups defaulting to "pending approval" exactly like a regular sign-up.
TOR normalization/deduplication across e-GP-imported and admin-entered records.
Company-profile CRUD groundwork and the admin approval-flow review. End-to-end test
coverage for the OAuth flow, cross-source TOR data integration, and match-scoring
logic.

### What shipped

All of the above, merged same-day. The new branch-directly-off-`main` policy held —
no repeat of Sprint 1's fork.

### What went wrong

**A CI-only bug in the TOR dedup logic.** The duplicate-detection check used a naive
`longer.includes(shorter)` containment test. The backend's own e2e suite generates test
titles with an incrementing counter (`"...CI #1"`, `"...CI #2"`, ...); once the counter
reached `"...CI #10"`, the string `"...CI #1"` was found as a literal substring inside
it, and the dedup check flagged a false duplicate. CI caught this on the PR, not manual
testing during development — the substring only became a real collision once the
counter crossed into double digits, which a few one-off manual tests never triggered.
Fixed with a boundary check (the match must start/end at a space or string edge, not
mid-token) rather than plain `.includes()`.

**A gap that wasn't caught until Sprint 3: Google sign-up never collected a company
profile.** The regular signup form requires `companyName` and `taxId`; the Google
OAuth path only ever verified an identity and created the account with no company data
at all. This wasn't surfaced during Sprint 2's own testing — it only became visible
once Sprint 3's company-profile-CRUD work made `companyName`/`taxId` read-only-once-set
on the self-service profile page, which meant an approved Google account could be
*permanently* stuck with a blank company name and no way to ever fill it in.

### What changed as a result

Addressed in Sprint 3 — see below. Worth naming as a lesson here: a feature (Google
OAuth) and a later feature (company profile self-service) each individually correct in
isolation combined into a real user-facing dead end. Cross-feature "does this account
state actually make sense downstream" checks aren't something either sprint's testing
scope caught on its own.

---

## Sprint 3 — saved TORs, notifications, more data sources, real admin dashboard (Sep 10 – Sep 16)

### Scope

Six epics, 26 sub-issues: saved TORs and notifications moved onto real backend modules
(FR-14, FR-15); two more data sources, data.go.th and MEA procurement, joined e-GP with
normalisation and dedup across all three (FR-04, FR-05); UI polish (spacing, mobile
layout, empty/loading/error states); the admin dashboard wired off mock data (pipeline
metrics, audit log, user list — FR-03); and a dedicated testing epic on its own QA
branch (`test/iteration-3`, PR #124).

### What shipped

All six epics, 26/26 sub-issues — the heaviest sprint of the project, and the last one
where everything planned merged inside the sprint's own dates:

- **Closed the Google-signup company-info gap**, two parts: (1) a brand-new Google
  identity now has to fill in a company profile before the account is created at all
  (mirrors the regular signup form's fields and validation); (2) accounts that already
  exist with a blank `companyName`/`taxId` (created under the old flow) get a one-time
  fill via `/profile`, which then locks exactly like every other signup path.
- **Saved TORs, backend-wired** (#78/#79/#80, merged via #81) — replaced
  `localStorage`-only persistence with a real `SavedTorsModule`. Also fixed a bug found
  along the way: the dashboard's bookmark button wasn't even using `localStorage` — it
  was bare component state, so a save was lost on every page reload.

- **Notifications, backend-wired** (#83, merged via #87) — replaced the static
  frontend fixture with a real `NotificationsModule` and an unread badge.
- **data.go.th and MEA procurement** (#117) — clients, software-relevance filters, and
  dedup against e-GP records.
- **Admin dashboard on real data** (#118, #120) — pipeline metrics with sync history,
  a real audit log endpoint, and the user directory, replacing the mock fixtures.
- **UI polish** (#121, #122, #123) and **tests** for both new sources, the dedup across
  three sources, and the admin endpoints (#115, #116, #124).

Still on demo data after this sprint: the landing page's preview section reads a
built-in list of showcase TORs, not the database.

### What went well

The self-service pattern built for company profiles (`SessionGuard`, scoped strictly to
the caller's own record via `request.session.sub`, never a client-supplied id) reused
directly for saved TORs — same shape, same guard, no new auth concept needed. That's a
reasonable sign the auth model from Sprint 1 is holding up as the app grows.

### Process notes

- Merging PR #81 with `Closes #78, #79, #80` in the body only auto-closed the epic
  (#78) — the two sub-issues (#79, #80) stayed open and had to be closed manually
  after merge. GitHub's multi-issue closing keyword doesn't reliably close every issue
  listed on the same line; worth checking issue state after a merge rather than
  assuming the PR body handled it.
- The saved-TORs frontend hook uses a module-level singleton store (shared across the
  sidebar, dashboard, and saved-list page, so a toggle anywhere reflects everywhere
  instantly). That pattern has a sharp edge worth flagging for whoever touches it next:
  logging out is a client-side navigation, not a page reload, so the JS module stays
  loaded — the store has to be explicitly reset on logout, or a second account signing
  in on the same tab would briefly see the first account's cached saved list.

---

## Sprints 4–7 — planned week by week, merged in batches (Sep 17 – Oct 14)

These four sprints are written up together because what was planned per week and what
merged per week came apart. The plan for each is in
[`docs/iterations/`](https://github.com/PhomMaiWai/TorFinder/tree/main/docs/project/iterations);
the dates below are merge dates.

### Scope

| Sprint | Dates | Planned |
|---|---|---|
| 4 | Sep 17 – 23 | Close the remaining access gaps (FR-02), AI software/not-software classification (FR-07), finish AI field extraction (FR-08), limit data to BMA agencies from 2022 (FR-26), public feedback, alert admins on failed syncs (FR-06), password recovery and email verification (FR-01), group agencies in search (FR-09), open the original document (FR-11) |
| 5 | Sep 24 – 30 | Match score and match alerts (FR-13, FR-14), research MOL and DGA sources (FR-04), admins edit users and roles (FR-03), feedback moderation (FR-23), complete the audit trail (FR-25), saved searches (FR-16), the five-stage status timeline (FR-17), flag TORs open for feedback (FR-18), deadline filter (FR-10) |
| 6 | Oct 1 – 7 | Project-owner dashboard (FR-20), users report an error on a TOR (FR-21), admins correct a wrong TOR (FR-22), flag unusual price or low competition for the Auditor Office (FR-24) |
| 7 | Oct 8 – 14 | One epic from the client's in-class review (#250, 13 items): sort by time to prepare, dashboard as the signed-in home, larger text, profile progress, find similar, market insights and charts, LINE notifications, proposal library, certificates, growth path, budget-bill research, accessibility audit |

### What shipped, and when

- **Sprint 4 and 5 (Sep 17 – 30): almost nothing merged.** Apart from Sprint 3's last
  three PRs on Sep 17 (#122, #123, #124), the only merge in those two weeks was a
  translation fix (#156). The work was being done on branches, not landed.
- **Oct 7: one large batch.** National e-GP (process5) ingestion, open-TOR status,
  eligibility matching and the TOR detail redesign (#241, #242), the 2022/BMA scope
  filter (#243), the access-gap fixes (#244), public-search polish (#245), the deadline
  in AI extraction (#246), owner and auditor roles (#247) and the five-stage model
  (#248).
- **Oct 19 – 22:** the status timeline on the TOR page (#249) and the deadline filter
  (#266, #267).
- **Sprint 7's client items** started landing only in Sprint 8: sort by time to prepare
  (#269), the dashboard as the signed-in home with charts (#289), and external
  notification channels including LINE (#268).

By the end of Sprint 8 most of Sprints 4–6 had shipped (see below). Still open from
these sprints: AI classification (#137 and its sub-issues), the MOL/DGA source
research (#153), and most of the client-review epic (#250: larger text, accessibility
audit, find similar, proposal library, certificates, growth path, budget-bill research).

### What went wrong

**Work stayed on branches for weeks.** Each sprint was planned as one week of work,
but between Sep 17 and Oct 7 only one PR from those sprints merged. Features were integrated in large
batches, so the board's "Done" column and `main` disagreed for most of a month, review
happened on big diffs instead of small ones, and problems that only show up once
features meet (see Sprint 8) surfaced late.

**The plan kept the shape of a one-week sprint while the work didn't.** Every sprint
carried an estimate of 30 points, yet the delivered work didn't track that: Sprint 7
alone held 13 client items, most of which were still open two weeks later.

### What changed as a result

Smaller PRs, one per issue, opened as soon as an issue was done rather than batched —
that became the pattern in Sprint 8. Writing the iteration plans down in the repo
(`docs/iterations/`, #288) also made the gap between plan and merge visible, which is
how this page could be written from evidence rather than memory.

---

## Sprint 8 — client feedback, admin governance, closing the backlog (Oct 15 – Oct 28)

### Scope

The sprint recap the team presented: **16/16 planned issues done, about 30 hours.**
Match alerts from the plan/draft stage with a per-company threshold; admin tools (edit
user names and roles, correct misclassified TORs with "last updated by/at" and fields
locked against re-imports); in-app alerts to every admin when a sync fails; AI
extraction showing a checked confidence with a "please verify" note; new APIs for saved
searches and for an owner's own TORs. Next sprint's plan was the saved-search UI, the
owner dashboard page, and market insights with charts — which were then delivered in
the same final stretch, together with the remaining Sprint 4–6 backlog.

### What shipped

35 PRs merged in three days, Oct 26 – 28. Grouped by area:

- **Accounts and security:** password reset and email verification (#276), security
  hardening (#278), admins edit users' names and roles with each change audited and the
  last admin protected (#282, tests #283), public Google sign-in for viewers (#270).
- **Matching and alerts:** match alerts per company from the plan/draft stage, with a
  threshold, score and link (#277, tests #280); admin alerts and retries when a sync
  fails or comes back partial (#274, #279).
- **Admin governance:** TOR corrections — classification override, "last edited by/at",
  corrected fields locked against re-imports (#286); flagging unusual prices and low
  competition for the Auditor Office (#281); every admin action now writes an audit
  entry (#290), and the audit log pages and filters by action, actor and day (#291).
- **Owners:** the owner's own TORs with match and feedback counts (#285); admins link a
  TOR to its owner account (#293); `/owner` rebuilt as the owner's own page (#295).
- **Search and saving:** saved searches — API (#284) and the "save this search" UI with
  apply/delete on the saved page (#292); open TORs first, closing soonest by default
  (#287); sort by time to prepare (#269).
- **Public feedback window:** the end of public comment kept as its own field (#296);
  drafts say until when they take comments and stop after that day (#298).
- **Error reports (FR-21):** anyone can report a problem with a TOR (#299), a "Report a
  problem" form on the TOR page (#300), and an admin review list to resolve or reopen
  reports, with audit (#302).
- **UI and dashboards:** the glass redesign of the landing page, navbar and dashboard
  (#272); a public market overview with charts as the signed-in home (#289); AI proposal
  drafts, bid insight and external notification channels (#268); an AI confidence check
  (#273).
- **Docs:** licence, SRS, project plan and the iteration backlog (#288).

### What went wrong

**The npm lockfile broke CI again** — the same failure as Sprint 1 (#70): a lockfile
written by a newer npm than the npm 10 that CI and the Docker image use. It had to be
regenerated twice in two days (`4deef8f`, `9185c2f`). The Sprint 1 fix was a one-off;
nothing stops it happening again.

**Builds failed for reasons outside the code under review.** The frontend build
intermittently failed while Next.js fetched Google Fonts at build time, failing CI on an
unrelated PR (#291) and `next dev` locally; fixed by shipping the fonts in the repo
(#294). A backend race test ("the loser of a concurrent edit gets 409") failed CI on a
frontend-only PR (#301) and passed on rerun: it assumes two requests overlap, which
nothing guarantees.

**Small integration bugs from many PRs landing at once.** A translation key was added
twice in one PR (#298) and collapsed later (#300). The AI proposal-draft form ran in the
browser without its strings being sent there, so it showed `MISSING_MESSAGE` (#301).
Some PRs were stacked on others that hadn't merged yet (#302 on #300), so they had to be
merged in a set order.

**UI PRs went out without screenshots**, so reviewers had to run each branch to see the
change.

### What went well

**APIs first, pages second.** The backend for owners (#285), saved searches (#284) and
reports (#299) landed before their pages, so the UI PRs that followed (#295, #292, #300,
#302) were small and quick to review.

**Tests came with the features.** Most backend PRs carried their own e2e tests, and
Nisara's test PRs (#280, #283, #297) covered threshold boundaries, the user-edit races
and the audit feed.

**Traceability.** PRs link the issue they close and, from late October, follow the PR
template, so it's clear why each change was made.

### Team retrospective

From the retrospective meeting, each member's own view:

- **Bhumipat** — *did well:* finds and fixes problems quickly; finishes tasks on time.
  *Improve:* communicate more with teammates so everyone understands the requirements
  the same way; ask questions when unsure.
- **Nisara** — *did well:* finished tasks in the time the team set; wrote tests after
  each feature, not just the happy path. *Improve:* ask for help sooner instead of
  getting stuck alone; leave more detailed review comments; check product quality more.
- **Sai** — *did well:* delivered the planned next-sprint items (saved-search UI, owner
  page, market overview with charts) and the error-report feature end to end, with
  tests for each backend change. *Improve:* keep PRs independent instead of stacking
  them on unmerged ones; add screenshots to UI PRs; review my own diff more carefully;
  ask for reviews earlier.

**What the team should keep doing:** sharing ideas and solving problems together,
everyone owning their tasks, linking PRs to issues, and writing tests with new features.

**What the team should change:** talk more often, not only when something breaks; hold
more meetings and take notes so decisions and feedback aren't lost; always request a
reviewer on a PR.

### Action items for the next sprint

| Who | What changes | How it's measured |
|---|---|---|
| Bhumipat | Communicate more, take notes in discussions, and confirm the requirements before starting work | Notes are taken in each meeting, and requirements are confirmed with a teammate before work starts |
| Nisara | Read changes more carefully and note what was checked; understand more of the system to explain tasks to teammates | Each approval includes a screenshot of the tests passing or the feature working |
| Sai | Keep each PR small and independent of unmerged PRs; attach a screenshot to every UI PR | Every UI PR next sprint has a screenshot, and no PR waits on another unmerged PR |
| Team | Stop the lockfile and flaky-test failures from recurring | CI pins the npm version (or checks the lockfile), and a flaky test is fixed rather than rerun |

**Shared goal:** deliver the best product for the client, so they get what they need
and expect.
