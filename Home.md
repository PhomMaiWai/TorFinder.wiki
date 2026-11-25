# TorFinder

Find Bangkok government software TORs, see who they fit, and track them from plan to winner.

```mermaid
flowchart LR
    Sources["Bangkok e-GP<br/>National e-GP<br/>MEA"] --> Import["Import, filter,<br/>de-duplicate"]
    Import --> DB[("MongoDB")]
    DB --> AI["Gemini reads the PDF<br/>(optional)"]
    AI --> DB
    DB --> Match["Match score<br/>per company"]
    Match --> Alert["In-app, email,<br/>LINE alerts"]
    DB --> Web["Search, TOR page,<br/>insights, admin"]
```

## Start here

| Page | Read it to |
| :--- | :--- |
| [[Overview]] | Know what TorFinder does, for whom, and what it doesn't do |
| [[Getting Started]] | Run it on your machine in a few minutes |

## How it works

| Page | Covers |
| :--- | :--- |
| [[System Architecture]] | The three containers, the backend modules, where code lives |
| [[Data Pipeline]] | How TORs get in: sources, filters, de-duplication, AI reading, how to run and watch it |
| [[TOR Lifecycle]] | The five stages, the timeline, open or closed, the comment window, fixing a TOR |
| [[Matching and Insights]] | Match score, alerts, budget flag, find similar, market insights, proposal drafts |
| [[Accounts and Sign-in]] | Roles, sign-up and approval, sessions, Google, passkeys, sensitive admin actions |

## Reference

| Page | Covers |
| :--- | :--- |
| [[Data Model]] | MongoDB collections, ER diagram, indexes, seeding |
| [[API Reference]] | Conventions, guards, rate limits, every main route |
| [[Design Decisions]] | Eight decisions that shaped the system, and what they cost |
| [[Requirements Status]] | Every FR from SRS v2.0 and whether it is built |
| [[Glossary]] | Thai and project terms |

## Team

| Page | Covers |
| :--- | :--- |
| [[Team and Process]] | Who did what, how we worked, CI and tests, keeping it running |
| [[Retrospective]] | Sprint-by-sprint notes |

The full docs are in the repository's [`docs/`](https://github.com/PhomMaiWai/TorFinder/tree/main/docs) folder.
