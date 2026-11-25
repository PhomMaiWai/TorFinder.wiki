# TorFinder Software Design Documents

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
