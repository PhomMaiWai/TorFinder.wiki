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

## Sprint 3 — in progress

### Scope so far

- **Closed the Google-signup company-info gap**, two parts: (1) a brand-new Google
  identity now has to fill in a company profile before the account is created at all
  (mirrors the regular signup form's fields and validation); (2) accounts that already
  exist with a blank `companyName`/`taxId` (created under the old flow) get a one-time
  fill via `/profile`, which then locks exactly like every other signup path.
- **Saved TORs, backend-wired** (#78/#79/#80, merged via #81) — replaced
  `localStorage`-only persistence with a real `SavedTorsModule`. Also fixed a bug found
  along the way: the dashboard's bookmark button wasn't even using `localStorage` — it
  was bare component state, so a save was lost on every page reload.

### Planned, not started yet

Notifications (currently a static frontend fixture with no backend), a real admin
audit log (same — currently a static fixture), retiring the last mock TOR data source
still feeding the landing page/owner page/admin TOR forms, and a README refresh (the
"Project structure" section is stale — it predates the `matching/`, `feedback/`, `ai/`
backend modules and several frontend routes).

### What's gone well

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
