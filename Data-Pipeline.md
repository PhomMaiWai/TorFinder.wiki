The import pipeline is part of the backend process: there is no separate worker or command to start. Three import jobs pull from three sources on their own timers and write into one `tors` collection, and a fourth job reads the PDF behind each new TOR with Gemini. The jobs never call each other; the AI job just asks the database what is new and unread each time it wakes up.

## The jobs

| Job | Source | How it reads | Default interval | On startup | Run it now |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `egp` | Bangkok e-GP (`egp2.bangkok.go.th`) | Public JSON API, searched per announcement type, then each project's detail | 6 h (`EGP_POLL_MINUTES=360`) | Yes | `POST /api/egp/sync` or the admin button |
| `mea` | MEA procurement site | HTML pages | 6 h (`MEA_POLL_MINUTES=360`) | Yes | `POST /api/mea/sync` or the admin button |
| `gproc` | National e-GP (process5) | Project pages and document bundles by project number | 3 h (`GPROC_POLL_MINUTES=180`) | Yes | `POST /api/gproc/capture` with project numbers |
| AI extraction | The PDFs on stored TORs | Gemini on Vertex AI | 1 h (`AI_POLL_MINUTES=60`) | **No** (`AI_POLL_ON_STARTUP=false`) | `POST /api/ai/extract` |

The AI job stays off at boot on purpose: every run spends real model calls, and a dev machine that restarts ten times a day shouldn't pay ten times. With `VERTEX_PROJECT_ID` empty it does nothing at all.

A data.go.th importer existed until 26 Nov 2026. It was removed because the dataset stops at 2019 and never passed the 2022 cutoff (FR-04 on [[Requirements Status]]).

## What happens to each record

```mermaid
flowchart TD
    A["Record from a source"] --> B{"isSoftwareProject?<br/>(keyword rule)"}
    B -- no --> N["Near miss if it still looks like IT work"]
    B -- yes --> C{"BMA agency?<br/>since TOR_LISTED_SINCE (2022-01-01)?"}
    C -- no --> X["Dropped"]
    C -- yes --> D{"Same project stored?<br/>project number + stage,<br/>then close title"}
    D -- "yes, from a better source" --> S["Skipped"]
    D -- "yes, from a worse source" --> R["Superseded: this copy replaces it"]
    D -- no --> I["Inserted"]
    R & I --> U["Upsert by sourceRef<br/>lockedFields untouched"]
    U --> M["Budget flags, match alerts"]
    U --> P["Purge: stored records that no longer<br/>pass the rules are removed"]
```

- **Software filter.** `common/software-filter.ts` is a keyword rule, not AI. Bangkok e-GP is also searched with software keywords for award notices, because awards are published daily and drafts rarely.
- **Bangkok check.** MEA and the national e-GP add a locality check (`tor/thai-locality.ts`); Bangkok e-GP only carries BMA agencies.
- **Trust order.** `manual (4) > egp (3) > gproc (2) > mea (1)` (`tor/tor.constants.ts`). Bangkok e-GP wins because it carries the actual files and contracts; the national feed beats MEA because it has the same announcement with less attached. An admin's record is never overwritten or deleted.
- **Provisional fields.** A value an import could only guess at (a listing link instead of the real document, an unresolved agency name) is written on insert only, so a later, better run fills the gap and a worse one can't overwrite a good value.
- **Purge.** After each sync the scope rules run again over stored records, so tightening a rule also cleans up old data. Records an admin corrected are skipped.

## One sync, step by step

Each source has a scheduler built on `SyncScheduler`. Bangkok e-GP and MEA run every 6 hours, the national e-GP every 3 hours, AI extraction every hour. An admin's "sync now" joins a run already in progress instead of starting a second one.

```mermaid
sequenceDiagram
    autonumber
    participant S as EgpScheduler
    participant E as EgpService
    participant P as Bangkok e-GP API
    participant I as TorImportService
    participant M as MatchingService
    participant N as NotificationsService
    participant X as ExtractionService
    participant V as Vertex AI (Gemini)
    participant DB as MongoDB

    S->>E: sync() (joins a run already in flight)
    E->>P: search projects per announcement type
    P-->>E: projects
    E->>E: keep software work only
    E->>P: details for records not yet enriched (time budget)
    E->>I: import("egp", records)
    I->>I: drop records before 2022, collapse duplicates
    I->>DB: find the same project from other sources
    I->>I: trust order manual > egp > gproc > mea
    I->>DB: upsert by sourceRef, keep lockedFields
    I->>M: refresh budget flags, notifyMatches(new ids)
    M->>DB: approved companies with alerts on
    M->>M: score each company, compare with its threshold
    M->>DB: matchAlerts (once per project and phase)
    M->>N: create match notification
    N-->>N: in-app, plus email / LINE if turned on
    E->>DB: syncRuns.insertOne
    alt run failed 3 times, or some feeds did not answer
        S->>N: alert every admin once
    end

    Note over X,V: Separately, only when VERTEX_PROJECT_ID is set
    X->>DB: next unread TORs with documents (max 25 per run)
    loop each TOR
        X->>X: download the PDFs from the portal
        X->>V: PDFs + instruction + JSON schema
        V-->>X: fields + confidence
        X->>DB: tors.extraction = result
        X->>M: notifyMatches([tor])
    end
```

Things to know:
- MEA and the national e-GP go through the same `TorImportService.import`. Only how they fetch differs.
- A company gets **one alert per project and phase**. A new announcement of the same project does not alert it again for the same phase.
- The model is called with `temperature: 0`, so the same PDF gives the same fields. A TOR that fails is retried after 24 hours, at most 3 times.
- The confidence level is shown on the TOR page. It does not hold a TOR back from the public site.


## What every job guarantees

All four are built on one class, `backend/src/common/sync-scheduler.ts`:

- **Staggered start.** Each job has its own start delay, so they don't all hit their source in the same second.
- **No overlapping runs.** A tick or an admin click that lands while the same job is running joins that run instead of starting a second one.
- **Retry with backoff.** A run that throws is retried up to 3 times, 5 s then 10 s apart. Only then does it give up for this tick and alert the admins.
- **Partial failure is reported.** A run can save results and still list feeds that didn't answer (`failedFeeds`); that alerts admins too.
- **`*_POLL_MINUTES=0`** turns a timer off. The manual endpoint still works.

## The AI queue

`ExtractionService.pickPending()` picks TORs that are all of:

- listed (not hidden, not marked not-software),
- with at least one document it can fetch (or a national e-GP record it can fetch by project number),
- never read, or read by an older `EXTRACTION_VERSION`,
- not cooling down after a failure (24 h between tries, 3 tries at most),
- created in the last 90 days, at any stage (an award's bundle names the winner and the price).

They are taken **newest first**, at most **25 per run**. Each call uses `temperature: 0`, a 120 s timeout per document, 3 documents at a time and a 10-minute budget for the whole run; what doesn't finish waits for the next run.

**Confidence** (`ai/extraction-confidence.ts`) combines the model's own confidence, how many of the expected fields it found, and whether its budget and reference price agree with what the portal published (each mismatch costs 25%). The result is `high` (0.8 or more), `medium` (0.6 or more) or `low`, shown on the TOR page. It is a label, not a gate: a low reading is still shown, marked as worth checking against the PDF. An admin can correct the fields or confirm them (`PATCH /api/tor/:id/extraction`), and the job then stops re-reading that TOR.

Bumping `EXTRACTION_VERSION` re-queues every TOR that was read before, each one a real model call. Do it on purpose, when the prompt or schema changes.

## Running it by hand

You need an admin session token. In the browser, the `torr_session` cookie is that token; from a terminal, sign in as shown on [[API Reference]].

```bash
TOKEN=<admin session token>

curl -X POST localhost:4000/api/egp/sync   -H "Authorization: Bearer $TOKEN"
curl -X POST localhost:4000/api/mea/sync   -H "Authorization: Bearer $TOKEN"
curl -X POST localhost:4000/api/ai/extract -H "Authorization: Bearer $TOKEN"
curl -X POST localhost:4000/api/ai/extract/<torId> -H "Authorization: Bearer $TOKEN"   # one TOR, now

# National e-GP: capture given projects (11-digit numbers, 1-100 at a time)
curl -X POST localhost:4000/api/gproc/capture -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"projectNumbers":["68000000000"]}'
curl localhost:4000/api/gproc/capture/<runId> -H "Authorization: Bearer $TOKEN"     # poll until done

curl localhost:4000/api/ai/status    # no sign-in: is Vertex AI configured, which model
```

`egp/sync` and `mea/sync` answer `{ fetched, imported, updated, skipped, superseded, failed[] }`. `gproc/capture` answers `202` with a run id straight away; poll it until `status` is `done` or `failed`.

## Reading what happened

| Where | What it shows |
| :--- | :--- |
| `/admin/audit` | Every sync, scheduled or manual, with its one-line result, in the same feed as admin actions |
| `/admin` pipeline card (`GET /api/egp/metrics`) | Last run, imported today, success and failure history |
| `GET /api/egp/near-misses` | Titles the software filter turned down on the latest sync that still read like IT work |
| Admin notifications | One unread alert per failing source; it doesn't repeat while unread |
| `syncRuns` collection | One row per Bangkok e-GP run with its counts and error |
| Backend log | `docker compose logs -f backend` |

### What's normal

| You see | It means |
| :--- | :--- |
| A high `skipped` count | Those projects already exist from a source this one doesn't outrank |
| `superseded` | This sync's copy replaced a worse one |
| A run retried once or twice, then passed | Normal backoff |
| A "partial" alert | Some feeds didn't answer; the rest were saved |
| `near-misses` not empty | Check them: a real software TOR there means the keyword list needs a word |
| An extraction pending for a long time | The hourly run hasn't come yet, or the TOR is outside the queue (older than 90 days, failed 3 times, no fetchable document) |
| `low` confidence | Expected for short or scanned documents; check the PDF |

## Maintenance commands

After changing the scope rules, count and then remove older records that no longer fit:

```bash
npm run build --prefix backend
npm run scope-cleanup --prefix backend             # count only
npm run scope-cleanup --prefix backend -- --apply  # remove
```

Refresh the seed snapshot that an empty Docker database loads (once a semester):

```bash
mongodump --uri mongodb://localhost:27017/torfinder --collection tors --gzip \
  --archive=docker/mongo-seed/tors.archive.gz
```

Every number above is from `backend/src/config/env.ts` and the source's own `*.constants.ts`. Full reference: [pipeline.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/operations/pipeline.md); plainer walkthrough: [pipeline-guide.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/operations/pipeline-guide.md).
