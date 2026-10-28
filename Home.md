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
| [Retrospective](Retrospective) | Sprint 1–8 retrospectives: what shipped, what went wrong, what changed as a result, and the team's action items |

## Quick links

- Repository: [PhomMaiWai/TorFinder](https://github.com/PhomMaiWai/TorFinder)
- [README](https://github.com/PhomMaiWai/TorFinder/blob/main/README.md) — quickest way to get the app running locally
- Live demo accounts and Docker quick-start are documented in the README, not duplicated here

## Team

| Member | GitHub | Has worked on |
|---|---|---|
| Sai Khun Main | [@SKlv1ain](https://github.com/SKlv1ain) | Auth (email/password + Google OAuth), route protection, TOR soft delete, dark mode, TOR dedup, company profile CRUD, saved TORs, notifications, access-gap fixes, owner and auditor roles, five-stage TOR model, glass redesign, market overview with charts, audit trail and audit-log filters, saved-search UI, TOR owner linking and the owner page, feedback deadline, error reports (form and admin review) |
| Bhumipat Kusalatham | [@OverCatX](https://github.com/OverCatX) | Base API structure, TOR CRUD, login page, e-GP and process5 ingestion, data.go.th and MEA sources, AI extraction and confidence, match scoring and match alerts, AI proposal drafts and bid insight, notification channels, password reset and email verification, admin user editing, TOR corrections, saved-search and owner APIs |
| Nisara Ploysuttipol | [@fcxbsyo](https://github.com/fcxbsyo) | MongoDB Atlas setup, i18n (TH/EN), theme toggle, CI/CD, end-to-end test coverage, admin company-approval flow, admin dashboard on real data, 2022/BMA scope filter, status timeline, deadline filter, security hardening, failed-sync alerts, auditor price/competition flagging, project docs (SRS, plan, iteration backlog) |

## Project status

Sprints 1–8 are done and merged into `main` (as of Oct 28, 2026). Still open: AI
software/not-software classification, MOL/DGA source research, and most of the client
review items (larger text, accessibility audit, find similar, proposal library) — see
[Retrospective](Retrospective) for what shipped in each sprint and the
[repo's open issues](https://github.com/PhomMaiWai/TorFinder/issues) for what's left.
