# TorFinder Software Design Documents

TorFinder finds Thai government software projects for software companies. Bangkok (BMA) agencies announce what they want to buy on several portals, Bangkok e-GP, the national e-GP and the MEA procurement site, and each project is described in a TOR (ขอบเขตของงาน), usually a long Thai PDF. A small company can't check every portal each day and read every document to see whether it qualifies.

TorFinder does that work. It imports the announcements, keeps the software ones, merges copies of the same project, reads the PDF with AI, scores each TOR against every company profile, and alerts a company when one fits. Anyone can search the TORs and see how budgets and winners compare; administrators approve companies and keep the data correct.

**Who uses it**

- **The public**: search TORs, open the details and original documents, see market insights.
- **Software companies**: a matching profile, TORs ranked for them, alerts in the app, by email or LINE.
- **Administrators**: approve companies, curate and import TORs, review reports, read the audit log.

**Where to start**

- New to the project: [[Glossary and TOR Lifecycle|09-Glossary-and-TOR-Lifecycle]], then [[Requirements and Roles|10-Requirements-and-Roles]].
- Running it on your machine: [[Getting Started|07-Getting-Started]].
- Changing the code: [[Architecture Overview|01-Architecture-Overview]], then [[Critical Flows and Sequence|02-Critical-Flows-and-Sequence]].

## Pages

1. [[Architecture Overview|01-Architecture-Overview]]
2. [[Critical Flows and Sequence|02-Critical-Flows-and-Sequence]]
3. [[Data Models and Storage|03-Data-Models-and-Storage]]
4. [[API Contracts and Interfaces|04-API-Contracts-and-Interfaces]]
5. [[Architectural Decision Records|05-Architectural-Decision-Records]]
6. [[Maintenance and Sync Plan|06-Maintenance-and-Sync-Plan]]
7. [[Getting Started|07-Getting-Started]]
8. [[Running the Import Pipeline|08-Running-the-Import-Pipeline]]
9. [[Glossary and TOR Lifecycle|09-Glossary-and-TOR-Lifecycle]]
10. [[Requirements and Roles|10-Requirements-and-Roles]]

Also: [[Retrospective]] (sprint-by-sprint notes written during the project).

## TorFinder in one picture

```mermaid
flowchart LR
    Sources["Bangkok e-GP<br/>National e-GP<br/>MEA"] --> Import["Import, filter,<br/>de-duplicate"]
    Import --> DB[("MongoDB<br/>tors")]
    DB --> AI["Gemini reads the PDF<br/>(optional)"]
    AI --> DB
    DB --> Match["Match score<br/>per company"]
    Match --> Alert["In-app, email,<br/>LINE alerts"]
    DB --> Web["Search, TOR detail,<br/>insights, admin"]
```

## Team

| Member | GitHub |
| :--- | :--- |
| Bhumipat Kusalatham | [@OverCatX](https://github.com/OverCatX) |
| Nisara Ploysuttipol | [@fcxbsyo](https://github.com/fcxbsyo) |
| Sai Khun Main | [@SKlv1ain](https://github.com/SKlv1ain) |

What each person worked on is on page 06.