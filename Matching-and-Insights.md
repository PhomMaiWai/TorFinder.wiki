How TorFinder decides which TORs fit a company, when it sends an alert, and what it tells everyone about budgets, winners and similar work. None of the scoring uses AI; Gemini is only used for find similar (when switched on) and proposal drafts.

## The match score

`scoreMatch()` in `backend/src/matching/matching.scoring.ts` is a plain function of the TOR and the company profile. It gives 0-100 with fixed weights:

| Part | Weight | Question it answers |
| :--- | :--- | :--- |
| Work type | 50% | Does the company do this kind of contract at all? The TOR's title and extracted scope are matched against 19 work types (`development`, `web`, `mobile`, `erp`, `network`, `security`, `gis`, …) |
| Eligibility | 35% | Does it meet what the bidding document asks of a bidder: registered capital, past contract value, certificates? Each check is `pass` (1), `unknown` (0.5) or `fail` (0) |
| Budget fit | 15% | Is the project the size the company wants to bid on (its preferred budget range)? |

Every score comes back with **reasons** and **gaps** in plain Thai, and with the list of eligibility checks. A failed check marks the TOR "not eligible" even when the score is high. A certificate only counts while it is in date.

The score is never stored on the TOR. It is worked out from the profile every time, so a change to the profile shows up at once.

```mermaid
flowchart LR
    T["TOR<br/>title, scope, qualifications, budget"] --> S["scoreMatch()"]
    C["Company profile<br/>work types, capital, past contract,<br/>certificates, budget range"] --> S
    S --> R["score 0-100<br/>reasons, gaps, eligibility"]
    R --> L["/matches list"]
    R --> A{"score ≥ threshold<br/>and eligible?"}
    A -- yes --> N["Alert"]
```

## Alerts

After every import, every admin-added TOR and every AI extraction, `MatchingService.notifyMatches` scores the new TORs against every approved company that has alerts on.

- A company is alerted when the score reaches **its own threshold** (40-95, 70 by default) and it is not ruled out by a failed check.
- Alerts go in the app, and by email or LINE if the company turned them on.
- A company is alerted **once per project and phase**. The phases are `early` (plan, draft, reference price) and `invitation`, so a company can hear about a project at the draft and again when bids open, but never twice for the same step.

## A company opens its matched TORs

```mermaid
sequenceDiagram
    autonumber
    actor C as Company
    participant N as Next.js /matches
    participant M as MatchingService
    participant DB as MongoDB

    C->>N: Open /matches
    N->>M: GET /api/matching/opportunities (Session)
    M->>DB: the caller's company profile (id from the session)
    alt no company profile
        M-->>N: 404
    else
        M->>DB: listed TORs from the last 90 days, not yet awarded
        M->>M: scoreMatch(tor, company) for each
        M->>M: drop closed ones, open first, then by score
        M-->>N: up to 100 TORs with score, reasons, gaps, eligibility
        N-->>C: ranked list
    end
    opt Ask for a proposal draft
        C->>N: Pick an earlier proposal
        N->>M: POST /api/ai/proposal-draft/:torId (Org, 5 per minute)
        Note right of M: TOR + profile + old proposal go to Gemini,<br/>marked as untrusted text
        M-->>N: { sections, gaps }
    end
```

The score is never stored on the TOR. It is computed from the profile every time, so a profile change shows up straight away.

## Budget flag and bid range

Every visitor sees, on the TOR page, whether the budget is unusual (`matching/budget-analysis.ts`):

- The TOR is compared with similar TORs: same kind of work, close enough in content.
- With fewer than **5** similar TORs, nothing is said. A median of three projects says more about the sample than about the price.
- Only the extremes are flagged: above the 90th percentile is `สูงกว่าปกติ` (higher than usual), below the 10th is `ต่ำกว่าปกติ` (lower). Everything else is `ปกติ`.
- The flags are recomputed after every import. An admin can lock one.

The **bid insight** (`bid-insight.ts`) looks at past awards of similar work and suggests a range to bid in: the usual discount under the reference price and how many companies usually compete.

## Find similar

Paste a past project, press "find similar" on a TOR, or (for a company) use its past work, and TorFinder ranks TORs from other agencies by how alike the work is.

| | With Vertex AI | Without it |
| :--- | :--- | :--- |
| Method | Text embeddings (`text-multilingual-embedding-002`), compared by meaning | TF-IDF over Thai word segments |
| Result `method` | `ai` | `keyword` |

- Embeddings are cached per TOR and model in `torEmbeddings`, with a hash of the text so an edited TOR is embedded again. Right after a large import the first searches use keywords while the missing embeddings are made in the background.
- Each result shows a similarity (0-100, only for comparing results of one search) and the words it shares with the query.
- 30 searches a minute per IP, and at most 2,000 query embeddings a day in total.

## Market insights

`/insights` is public and is built from published awards only (`insights/market-insights.ts`):

- Which companies win most, and their share.
- How far under the reference price the winners bid. The reference price is rare in the data, so the budget is used when it is missing.
- For each agency: its top winners, how spread the wins are (`low` / `medium` / `high` competition) and how hard the prices are fought.
- Filterable by year.

No source publishes the losing bids, and MEA publishes the price without the winner's name, so MEA awards count for prices but not for winners.

## For companies: library, growth path, proposal drafts

- **Proposal library** (`/library`): certificates, past projects and team members. For any TOR, **coverage** checks each requirement line the AI extracted against the library and answers `ready`, `partial`, `missing` or `manual`. The **starter pack** is a ZIP with a readiness checklist and the files cited as evidence.
- **Growth path** (`/growth`): agencies that often award jobs the company's size, and open jobs up to twice its largest past contract.
- **AI proposal draft**: pick one of the company's earlier proposals and Gemini drafts sections for this TOR, with the gaps it sees. The TOR and the old proposal are passed to the model marked as untrusted text. 5 a minute and 20 a day per account.

Code: `backend/src/matching/`, `similar/`, `insights/`, `library/`, `ai/proposal.service.ts`.
