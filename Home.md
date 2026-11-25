# TorFinder Software Design Documents

> TorFinder collects Bangkok government software procurement announcements (TORs) from the official portals, keeps only BMA software work from 2022 on, reads the TOR documents with Gemini on Vertex AI when it is switched on, and matches each TOR to the software companies that could bid on it.
>
> _This wiki describes the code on the `main` branch of [PhomMaiWai/TorFinder](https://github.com/PhomMaiWai/TorFinder). Where a feature is partial or not built, the page says so. The longer reference docs live in the repository's [`docs/`](https://github.com/PhomMaiWai/TorFinder/tree/main/docs) folder and are linked from each page._

Built at Kasetsart University for **01219346 Collaborative Software Process and Project Management** and **01219325 Software Development Security**.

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
