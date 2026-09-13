# TorFinder

TorFinder collects Thai government software-procurement announcements (TOR — Terms of
Reference) published through the official **e-GP** portal, lets administrators curate
them, and helps registered software companies find and match with the opportunities
that fit their work.

Built for **Collaborative Software Process and Project Management (01219346)**,
Kasetsart University.

## Wiki contents

| Page | What's in it |
|---|---|
| [Document](Document) | API reference and a developer setup guide (deeper than the README) |
| [Project Overview & Architecture](Project-Overview-and-Architecture) | What the system does, the tech stack, module breakdown, and how data flows through it |
| [Retrospective](Retrospective) | Sprint 1–3 retrospectives: what shipped, what went wrong, what changed as a result |

## Quick links

- Repository: [PhomMaiWai/TorFinder](https://github.com/PhomMaiWai/TorFinder)
- [README](https://github.com/PhomMaiWai/TorFinder/blob/main/README.md) — quickest way to get the app running locally
- Live demo accounts and Docker quick-start are documented in the README, not duplicated here

## Team

| Member | GitHub | Has worked on |
|---|---|---|
| Sai Khun Main | [@SKlv1ain](https://github.com/SKlv1ain) | Auth (email/password + Google OAuth), route protection, TOR soft delete, dark mode, TOR dedup, company profile CRUD, saved TORs |
| Bhumipat Kusalatham | [@OverCatX](https://github.com/OverCatX) | Base API structure, TOR CRUD, login page, e-GP data source integration, AI extraction, match scoring |
| Nisara Ploysuttipol | [@fcxbsyo](https://github.com/fcxbsyo) | MongoDB Atlas setup, i18n (TH/EN), theme toggle, CI/CD, end-to-end test coverage, admin company-approval flow |

## Project status

Iteration 1 and iteration 2 are complete and merged into `main`. Iteration 3 is in
progress — see [Retrospective](Retrospective) for what's shipped so far and the
[repo's open issues](https://github.com/PhomMaiWai/TorFinder/issues) for what's left.
