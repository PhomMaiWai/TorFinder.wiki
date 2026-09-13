# Document

Developer-facing reference: local setup, environment variables, and the full backend
API surface. For the "what and why" of the system, see
[Project Overview & Architecture](Project-Overview-and-Architecture).

## Setup

### Option A — Docker (recommended)

Requires only Docker.

```bash
git clone https://github.com/PhomMaiWai/TorFinder.git
cd TorFinder
docker compose up -d --build
```

This builds and starts three containers — `db` (MongoDB 7), `backend`, `frontend` —
seeds demo data, and creates the indexes the backend needs. Once it's up:

| | URL |
|---|---|
| Web app | http://localhost:3000 |
| API | http://localhost:4000/api |
| Health check | http://localhost:4000/health |

```bash
docker compose logs -f backend   # follow backend logs
docker compose down              # stop (keeps the database volume)
docker compose down -v           # stop and wipe the database — next start re-seeds
```

### Option B — running the services directly

Requires Node.js 22+ and a reachable MongoDB 7 instance (the Docker `db` service alone
works fine for this — `docker compose up -d db`).

**Backend**

```bash
cd backend
npm install
cp .env.example .env      # edit MONGODB_URI if it isn't on localhost
npm run dev                # http://localhost:4000
```

**Frontend** (second terminal)

```bash
cd frontend
npm install
printf 'BACKEND_URL=http://localhost:4000\nSESSION_SECRET=dev-only-insecure-secret-change-me\n' > .env.local
npm run dev                # http://localhost:3000
```

`SESSION_SECRET` **must be identical** in both `.env` files. Sessions are HMAC-signed
tokens (`backend/src/common/token.ts`); the frontend verifies them locally
(`frontend/src/lib/auth.ts`, `frontend/src/proxy.ts`) instead of calling the backend on
every navigation, so a mismatch silently logs everyone out.

### Demo accounts

Seeded automatically the first time the database starts empty (`backend/src/database/seed-data.ts`).

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@bma.go.th` | `Admin1234!` |
| Organization (approved) | `contact@arundigital.co.th` | `Org12345!` |
| Organization (pending) | `contact@techworks.co.th` | `Tech12345!` |
| Organization (pending) | `hello@datacraft.co.th` | `Data12345!` |

Sign in at `/login/admin` or `/login/organization`. A pending account cannot sign in
until an admin approves it from `/admin/accounts`.

### Scripts

Run inside `backend/` or `frontend/`:

```bash
npm run dev     # development server (backend: nest --watch, frontend: next dev / Turbopack)
npm run build   # production build
npm run lint    # ESLint
```

Backend only:

```bash
npm run test:e2e   # node --test against a running backend (see below)
```

### Running the backend e2e suite locally

The suite (`backend/test/*.e2e.test.mjs`) hits a real, running backend over HTTP — it
is not mocked. To match CI exactly (`.github/workflows/auth.yml`), start the backend
against a **fresh, empty database** with these env vars, then run the suite against it:

```bash
MONGODB_URI="mongodb://<user>:<pass>@localhost:27017/torr_ci_local?authSource=admin" \
SESSION_SECRET=ci-test-secret-not-for-production \
SEED_DEMO_DATA=true \
AUTH_THROTTLE_LIMIT=30 \
node dist/main.js &

E2E_BASE_URL=http://localhost:4000 \
SESSION_SECRET=ci-test-secret-not-for-production \
AUTH_THROTTLE_LIMIT=30 \
npm run test:e2e
```

Two gotchas that look like failures but aren't:

- **Running the suite twice in a row against the same backend process** trips the
  login rate limiter (`AUTH_THROTTLE_LIMIT` requests per 60s) and produces a wave of
  `429` failures unrelated to any real bug. Restart the backend (fresh throttle state)
  or wait out the window.
- **Reusing a non-empty database** across runs can produce false `409 Conflict`s from
  the TOR-dedup check (`backend/src/tor/tor-dedup.ts`) when the suite recreates
  fixtures with the same title. Drop the database between runs.

## Environment variables

**`backend/.env`** (see `backend/.env.example`) — read in `backend/src/config/env.ts`:

| Variable | Default | Notes |
|---|---|---|
| `MONGODB_URI` | `mongodb://localhost:27017/torr` | Required in production |
| `SESSION_SECRET` | dev fallback | Required in production; must match the frontend |
| `PORT` | `4000` | |
| `FRONTEND_ORIGIN` | `http://localhost:3000` | CORS allow-list |
| `SEED_DEMO_DATA` | `true` outside production | Set `false` for an empty database |
| `GOOGLE_CLIENT_ID` | *(empty)* | Empty disables Google sign-in entirely; must match the frontend's `NEXT_PUBLIC_GOOGLE_CLIENT_ID` |
| `THROTTLE_TTL_MS` / `THROTTLE_LIMIT` | `60000` / `100` | General API rate limit |
| `AUTH_THROTTLE_TTL_MS` / `AUTH_THROTTLE_LIMIT` | `60000` / `5` | Tighter limit on signup/login/google routes |
| `VERTEX_PROJECT_ID` | *(empty)* | Empty leaves AI extraction switched off; no key here — credentials come from Application Default Credentials |
| `VERTEX_LOCATION` | `asia-southeast1` | |
| `VERTEX_MODEL` | `gemini-2.5-flash` | |
| `EGP_MAX_PAGES` | `2` | Pages per announcement type per sync |
| `EGP_CONCURRENCY` | `5` | Requests in flight against the e-GP portal |
| `EGP_POLL_MINUTES` | `360` | Background sync interval; `0` disables |
| `EGP_POLL_ON_STARTUP` | `true` | Sync once when the backend boots |
| `EGP_ENRICH_BUDGET_MS` | `45000` | Wall-clock cap on the per-project detail-enrichment phase |

**`frontend/.env.local`**

| Variable | Notes |
|---|---|
| `BACKEND_URL` | Where the API lives (`http://backend:4000` inside Docker) |
| `SESSION_SECRET` | Must match the backend |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Same Google OAuth client id as the backend's `GOOGLE_CLIENT_ID` — baked into the client bundle at build time, so it's also a Docker build ARG (see `frontend/Dockerfile`) |

## API reference

All routes are mounted under `/api`. Three guard levels appear below:

- **Public** — no auth
- **`SessionGuard`** — any signed-in account (org or admin); the handler reads
  `request.session.sub` for "my own" data, never a client-supplied id
- **`AdminGuard`** — signed-in **and** `role === "admin"`

Auth is an HMAC-signed bearer token (`Authorization: Bearer <token>`), not JWT.

### Auth — `backend/src/auth`

| Method | Path | Guard | Body | Notes |
|---|---|---|---|---|
| `POST` | `/api/auth/signup` | Public | `{ email, password, companyName, taxId, contactName, phone, address?, specialty?, size? }` | Creates a `pending` org account. `taxId` must be 13 digits, `phone` a 10-digit Thai number (both validated server-side, not just in the form) |
| `POST` | `/api/auth/login` | Public | `{ email, password }` | `403` if the account is still `pending` or was `rejected` |
| `POST` | `/api/auth/google` | Public | `{ credential }` (Google ID token) | Verifies the token server-side. Returns one of: a session token (existing approved account), `{status:"pending"}` (existing/newly-linked pending account), or `{status:"needs-company-info"}` for an identity never seen before — Google never collects a company profile, so the account isn't created yet |
| `POST` | `/api/auth/google/complete` | Public | `{ credential, companyName, taxId, contactName, phone, address?, specialty?, size? }` | Second half of a brand-new Google sign-up — re-verifies the credential, then creates the `pending` account with the company info just supplied |

### Accounts — `backend/src/accounts`

| Method | Path | Guard | Notes |
|---|---|---|---|
| `GET` | `/api/accounts?status=` | `AdminGuard` | List org accounts, optionally filtered by `pending`/`approved`/`rejected` |
| `GET` | `/api/accounts/me` | `SessionGuard` | The caller's own account + company profile |
| `PATCH` | `/api/accounts/me` | `SessionGuard` | Self-service profile update — `contactName`, `phone`, `address`, `specialty`, `size`, `techStack`, `pastExperience` always editable; `companyName`/`taxId` are editable **only while still blank** (covers Google sign-ups, which never collected them), then lock permanently |
| `PATCH` | `/api/accounts/:id` | `AdminGuard` | `{ status: "approved" \| "rejected" }` — the approval decision |

### TOR — `backend/src/tor`

| Method | Path | Guard | Notes |
|---|---|---|---|
| `POST` | `/api/tor` | Public* | Create a TOR record manually. Rejected with `409` if a likely duplicate already exists (title/agency similarity check, word-boundary aware — see [Architecture](Project-Overview-and-Architecture)) |
| `GET` | `/api/tor?source=&page=&pageSize=` | Public | Paginated list, excluding soft-deleted records. `source` filters to `manual` or `egp` |
| `GET` | `/api/tor/deleted` | `AdminGuard` | Soft-deleted records, for the restore view |
| `GET` | `/api/tor/:id` | Public | One record |
| `PATCH` | `/api/tor/:id` | Public* | Partial update |
| `DELETE` | `/api/tor/:id` | `AdminGuard` | Soft delete — sets `deletedAt`, never removes the document |
| `POST` | `/api/tor/:id/restore` | `AdminGuard` | Clears `deletedAt` |

\* `create`/`update` currently take no session guard — the admin-only UI is the actual
gate today (see the note in `backend/test/tor.e2e.test.mjs`).

### e-GP import — `backend/src/egp`

| Method | Path | Guard | Notes |
|---|---|---|---|
| `POST` | `/api/egp/sync` | Public* | Triggers an import from the Bangkok e-GP public API. Idempotent (keyed on project number + announcement type); the admin button and the background poller share one in-flight sync — a second call while one is running is a no-op, not a duplicate run |

### AI extraction — `backend/src/ai`

| Method | Path | Guard | Notes |
|---|---|---|---|
| `GET` | `/api/ai/status` | Public | Whether Vertex AI is configured, and which model/location — never leaks credential details |
| `POST` | `/api/ai/extract` | Public* | Extracts every unread-document TOR, up to the run's call budget |
| `POST` | `/api/ai/extract/:torId` | Public* | Extract one record immediately |

### Matching — `backend/src/matching`

| Method | Path | Guard | Notes |
|---|---|---|---|
| `GET` | `/api/matching/opportunities` | `SessionGuard` | TORs ranked for the **caller's own** company — identity from the session, never a parameter |
| `GET` | `/api/matching/tor/:id/companies` | Public | Companies ranked against one TOR (the agency's-eye view) |
| `POST` | `/api/matching/budget/refresh` | Public* | Recomputes every record's budget verdict |
| `GET` | `/api/matching/tor/:id/budget` | Public | How one TOR's budget compares with similar ones |
| `POST` | `/api/matching/tor/:id/score` | Public | `{ companyName, specialty?, size? }` — score an ad-hoc profile that isn't a stored account yet |

### Feedback (public comments) — `backend/src/feedback`

| Method | Path | Guard | Notes |
|---|---|---|---|
| `POST` | `/api/tor/:torId/feedback` | Public (throttled) | `{ text, author? }` — files a comment, held as `รอตรวจสอบ` (pending) until moderated |
| `GET` | `/api/tor/:torId/feedback?status=` | Public | Defaults to only approved (`อนุมัติ`) comments |
| `GET` | `/api/feedback/counts` | Public | Approved-comment counts per TOR, for listing badges |
| `GET` | `/api/feedback?status=` | `AdminGuard` | The moderation queue |
| `PATCH` | `/api/feedback/:id` | `AdminGuard` | `{ status }` — approve or reject |

### Saved TORs — `backend/src/saved-tors`

| Method | Path | Guard | Notes |
|---|---|---|---|
| `GET` | `/api/saved-tors` | `SessionGuard` | The caller's saved TOR ids |
| `POST` | `/api/saved-tors/:torId` | `SessionGuard` | Save — idempotent (unique `(userId, torId)` index), `404` if the TOR doesn't exist, `204` on success |
| `DELETE` | `/api/saved-tors/:torId` | `SessionGuard` | Unsave — idempotent, `204` either way |

### Health

| Method | Path | Guard |
|---|---|---|
| `GET` | `/health` | Public |

## Frontend → backend proxying

The frontend never calls the backend directly from the browser. Client components hit
same-origin Next.js route handlers under `frontend/src/app/api/**`, which attach the
session cookie as a bearer token and forward to `BACKEND_URL`. `frontend/src/proxy.ts`
(Next 16 renamed `middleware.ts` → `proxy.ts`) gates every `/api/*` request that isn't
explicitly listed in `PUBLIC_API_ROUTES`, returning `401` before the route handler even
runs if there's no valid session cookie.
