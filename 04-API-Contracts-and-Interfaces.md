## 1. Conventions

| | Value |
| :--- | :--- |
| Base URL (local) | `http://localhost:4000/api` |
| Base URL (inside Docker) | `http://backend:4000/api` |
| Health check | `GET /health` (no `/api` prefix), answers `{ ok: true }` |
| Format | JSON in and out, except file routes, which return the file |
| Auth | `Authorization: Bearer <session token>`. The backend accepts no cookies |
| Validation | DTOs with `whitelist: true`: unknown fields are dropped, types are checked |
| Errors | NestJS shape, messages in Thai: `{ "statusCode": 400, "message": ["อีเมลไม่ถูกต้อง"], "error": "Bad Request" }` |

**Only the Next.js server calls this API.** The browser does not know `BACKEND_URL`. Pages and Server Actions call the backend from the server; client components go through thin route handlers in `frontend/src/app/api/`, which forward the session cookie as the Bearer header. A new feature the browser needs gets a route handler or a Server Action, never a public backend URL.

### 1.1 Guards

Each protected route has exactly one guard, and a role guard admits one role.

| Guard | Who passes | When refused |
| :--- | :--- | :--- |
| none | Anyone | — |
| `Session` | Any signed-in account | 401 |
| `Admin` | `role: admin` | 401 without a token, 403 for another role |
| `Org` | `role: org` (a software company) | 401 / 403 |
| `Admin + StepUp` | An admin with a passkey check in the last 10 minutes | 403 with a code that makes the frontend ask for the passkey and retry |

Every guard also refuses a token issued before the account's last logout, password reset, role change or suspension (page 02, §4.2).

### 1.2 Status codes

| Status | Meaning here |
| :--- | :--- |
| 200 / 201 / 204 | OK / created / done with no body |
| 202 | Accepted, still running (`POST /gproc/capture`) |
| 400 | Validation failed, or a business rule refused it |
| 401 | No valid session |
| 403 | Wrong role, revoked token, account not allowed to sign in, step-up needed |
| 404 | Not found, or not a valid ObjectId |
| 409 | Duplicate (email, saved search name, similar TOR) or the record changed under you |
| 413 / 415 | Upload too large (over 5 MB) / wrong file type, judged by the file's bytes |
| 429 | Rate limit hit |
| 503 | Vertex AI is not configured |

### 1.3 Rate limits

| Applies to | Default |
| :--- | :--- |
| Every route | 100 requests per 60 s per IP (`THROTTLE_LIMIT`) |
| Sign-in, sign-up, password and email routes, problem reports | 5 per 60 s (`AUTH_THROTTLE_LIMIT`) |
| Login failures per email | 10 in 15 minutes locks that email |
| `POST /tor/similar` | 30 per 60 s |
| `POST /ai/proposal-draft/:torId` | 5 per 60 s, and 20 per account per day |
| `POST /line/webhook` | 300 per 60 s |

---

## 2. Endpoints

Paths are relative to `/api`. Only the main routes are listed; the full list with every body and field is in [api.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/design/api.md).

### 2.1 Auth (`/auth`)

| Method | Path | Guard | Notes |
| :--- | :--- | :--- | :--- |
| POST | `/auth/signup` | none | Company sign-up. Creates a `pending` account and sends a verification email |
| POST | `/auth/login` | none | `{ email, password }` → `{ user, token }`, or `{ status: "passkey-required", options }` for staff with a passkey |
| POST | `/auth/passkey/login` | none | Second step of a staff sign-in |
| POST | `/auth/google` | none | `{ credential, as?: "viewer" }` → token, `needs-company-info` or `pending` |
| POST | `/auth/google/complete` | none | Finishes a new company's Google sign-up |
| POST | `/auth/logout` | Session | Revokes every token of this account |
| POST | `/auth/password/forgot`, `/auth/password/reset` | none | Reset by email link. `forgot` answers the same whether or not the email exists |
| POST | `/auth/email/verify`, `/auth/email/resend` | none | Email verification |
| GET | `/auth/sessions` | Session | Own open sessions (device, last seen) |
| POST | `/auth/sessions/:id/end`, `/auth/sessions/end-others` | Session | End one or all other sessions |
| GET / POST / DELETE | `/auth/passkeys…` | Session | Manage own passkeys |
| POST | `/auth/step-up/options`, `/auth/step-up` | Session | Passkey check before a sensitive action |

### 2.2 Accounts (`/accounts`)

| Method | Path | Guard | Notes |
| :--- | :--- | :--- | :--- |
| GET / PATCH | `/accounts/me` | Session | Own account and company profile. `companyName` and `taxId` can only be filled once |
| GET | `/accounts?status=` | Admin | Company accounts by status |
| GET | `/accounts/directory` | Admin | Every account |
| PATCH | `/accounts/:id` | Admin + StepUp | `{ status: approved \| rejected }`; notifies the company and writes the audit log |
| PATCH | `/accounts/:id/details` | Admin (+ StepUp for a role) | Rename, or change a non-company role. To or from `admin` files an approval request |
| PATCH | `/accounts/:id/suspend`, `/reactivate` | Admin + StepUp | Suspending revokes the account's sessions |
| POST | `/accounts/admin-approvals/:id/approve`, `/reject` | Admin + StepUp | A second admin decides a role request |
| POST | `/accounts/:id/password-reset`, `/:id/sessions/end`, `/:id/passkeys/reset` | Admin + StepUp | Send a reset link, end sessions, clear passkeys |

### 2.3 TORs (`/tor`)

| Method | Path | Guard | Notes |
| :--- | :--- | :--- | :--- |
| GET | `/tor` | none | `?source=&q=&page=&pageSize=` (max 100). Listed TORs only, mixed across stages, with `bidding`, `currentStage`, `timeline` |
| GET | `/tor/:id` | none | One TOR with `extraction` and its confidence, `documents[]`, `timeline` |
| POST | `/tor` | Admin | Add a TOR by hand. 409 if a similar title from the same agency exists. Sends match alerts |
| PATCH | `/tor/:id` | Admin | Edit. Changed fields go into `lockedFields` |
| PATCH | `/tor/:id/extraction` | Admin | Correct or confirm what the AI read |
| DELETE | `/tor/:id`, POST `/tor/:id/restore` | Admin (+ StepUp to delete) | Soft delete and restore |
| GET | `/tor/deleted`, `/tor/not-software` | Admin | Hidden TORs, TORs marked not software |
| POST | `/tor/similar` | none | `{ text }` or `{ torId }` → `{ method: "ai" \| "keyword", basedOn, results }` |
| GET | `/tor/:id/documents/:index` (`/entries`, `/entries/:entry`) | none | Streams a file recorded on the TOR, or a file inside its ZIP |
| GET | `/tor/:id/egp-documents/:kind` | none | National e-GP invitation and TOR bundle |

### 2.4 Matching, insights and AI

| Method | Path | Guard | Notes |
| :--- | :--- | :--- | :--- |
| GET | `/matching/opportunities` | Session | Up to 100 TORs for the caller's company, with `match`, `reasons`, `gaps`, `eligibility` |
| GET | `/matching/tor/:id/companies` | Admin | Approved companies ranked for one TOR |
| POST | `/matching/tor/:id/score` | none | Score a profile sent in the body |
| GET | `/matching/tor/:id/budget` | none | `{ status, budget, median, peerCount, ratio }` |
| GET | `/matching/tor/:id/bid-insight` | none | Suggested discount and competition from past awards |
| POST | `/matching/budget/refresh` | Admin | Recompute every budget flag |
| GET | `/insights/market?year=` | none | Top winners, discounts, competition per agency |
| GET | `/insights/growth` | Org | The company's growth path (agencies and jobs that fit its size) |
| GET | `/ai/status` | none | `{ configured, model, location }`; no model call, no secrets |
| POST | `/ai/extract`, `/ai/extract/:torId` | Admin | Run extraction now |
| POST | `/ai/proposal-draft/:torId` | Org | `{ previousProposal }` → `{ sections, gaps }` |

### 2.5 Company workspace

| Method | Path | Guard | Notes |
| :--- | :--- | :--- | :--- |
| GET / POST / PUT / DELETE | `/certificates…` | Org | Certificates as records, with an optional PDF/PNG/JPG file (5 MB) |
| GET / POST / PUT / DELETE | `/library/:kind…` | Org | Past projects (`projects`) and team members (`team`) |
| GET | `/library/coverage/:torId` | Org | Which of the TOR's requirements the library can answer: `ready`, `partial`, `missing`, `manual` |
| GET | `/library/starter-pack/:torId` | Org | A ZIP with a readiness checklist and the files cited as evidence |
| GET / POST / DELETE | `/saved-tors…` | Session | Bookmarks; `POST /saved-tors/import` merges a guest's local list |
| GET / POST / DELETE | `/saved-searches…` | Session | Up to 50 named searches |
| GET / PATCH | `/notifications…` | Session | Inbox, mark read |
| GET / PUT / POST | `/notifications/channels…` | Session | Email switch, LINE link code, send a test |

### 2.6 Admin, imports and reports

| Method | Path | Guard | Notes |
| :--- | :--- | :--- | :--- |
| POST | `/tor/:torId/reports` | none | Report a problem (5 per minute); the reporter is recorded if signed in |
| GET / PATCH | `/reports`, `/reports/:id` | Admin | The report queue; `fixed: true` logs "TOR corrected for this report" |
| POST | `/egp/sync`, `/mea/sync` | Admin | Run an import now (joins a running one) |
| POST / GET | `/gproc/capture`, `/gproc/capture/:runId` | Admin | Capture national e-GP projects by number; 202, then poll |
| GET | `/egp/metrics`, `/egp/near-misses` | Admin | Pipeline card data, titles the filter turned down |
| GET | `/audit` | Admin | Admin actions and sync runs in one feed, filterable |
| POST | `/line/webhook` | LINE signature | Called by LINE; links or unlinks a LINE user |

---

## 3. Examples

Sign in as the seeded admin and call an admin route (demo data on):

```bash
TOKEN=$(curl -s localhost:4000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"admin@bma.go.th","password":"Admin-Demo-2026!"}' | jq -r .token)

curl -s "localhost:4000/api/accounts?status=pending" -H "Authorization: Bearer $TOKEN" | jq
```

Find TORs like a past project (no sign-in needed):

```bash
curl -s localhost:4000/api/tor/similar -H 'Content-Type: application/json' \
  -d '{"text":"ระบบบริหารจัดการเอกสารอิเล็กทรอนิกส์สำหรับสำนักงานเขต","limit":5}' | jq '.method, .results[].title'
```

Calling the backend from frontend server code:

```ts
import { authHeaders } from "@/lib/session-headers";

const res = await fetch(`${process.env.BACKEND_URL}/api/matching/opportunities`, {
  headers: await authHeaders(), // { Authorization: "Bearer <torr_session cookie>" }
  cache: "no-store",
});
```

---

## 4. Outside interfaces

| System | Direction | How |
| :--- | :--- | :--- |
| Bangkok e-GP (`egp2.bangkok.go.th`) | Read | Public JSON API, searched per announcement type |
| National e-GP (`process5.gprocurement.go.th`) | Read | Project pages and document bundles by project number |
| MEA (`procurement.mea.or.th`) | Read | HTML pages of the procurement site |
| Vertex AI | Out | Gemini for PDFs and drafts, embeddings for find similar |
| Google Identity | In | ID token from the Google button, verified server-side |
| Resend / SMTP | Out | Email alerts and account links |
| LINE Messaging API | Both | Push messages out; webhook in for linking |

Portal hosts are on an allowlist, and a document is fetched only if its URL is already recorded on the TOR, so a caller can never make the backend fetch a URL of its choosing.
