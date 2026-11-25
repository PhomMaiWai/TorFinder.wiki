The quickest way to run TorFinder is Docker: one command starts the frontend, the backend and the database, on macOS and Windows alike. Only one value has to be filled in. The [README](https://github.com/PhomMaiWai/TorFinder#getting-started) has the same steps with Windows commands and more troubleshooting.

## 1. What you need

| | Notes |
| :--- | :--- |
| Git | Any recent version |
| Docker Desktop | With at least 4 GB of memory (Settings → Resources). On Windows, the WSL 2 backend |
| Node.js 22+ | Only for running without Docker, or for the tests |
| Internet access | For the importers to fetch new TORs. Everything else works offline |

## 2. Get the code

```bash
git clone https://github.com/PhomMaiWai/TorFinder.git
cd TorFinder
cp .env.example .env          # Windows PowerShell: Copy-Item .env.example .env
```

`.env` is ignored by git. Never commit it.

## 3. Fill in `.env`

Only `SESSION_SECRET` is required. For a local run, also turn on the demo accounts:

```bash
SESSION_SECRET=<32+ random characters>
SEED_DEMO_DATA=true
```

Make the secret with `openssl rand -base64 32` and paste it with no quotes. The backend refuses to start with an empty, short or example secret.

Everything else is optional; leaving a value empty just leaves that feature off:

| Variable | Turns on |
| :--- | :--- |
| `GOOGLE_CLIENT_ID`, `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Google sign-in (already set to the team's client ID) |
| `RESEND_API_KEY`, `NOTIFY_EMAIL_FROM` | Email alerts and account emails |
| `LINE_CHANNEL_ACCESS_TOKEN`, `LINE_CHANNEL_SECRET`, `LINE_BOT_ID` | LINE alerts (the webhook needs a public HTTPS address) |
| `VERTEX_PROJECT_ID`, `VERTEX_CREDENTIALS_FILE` | AI reading of TOR PDFs, proposal drafts, AI find similar. The credentials file stays outside the repository |
| `FRONTEND_ORIGIN` | The site's public address, only on a server |

Where to get each value: [README → Getting each `.env` value](https://github.com/PhomMaiWai/TorFinder#getting-each-env-value). Every setting with its default: [configuration.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/operations/configuration.md).

## 4. Start it

```bash
docker compose up -d --build
```

The first start takes a few minutes: it builds both images, makes the internal TLS certificates and the database password, and loads a snapshot of real TORs. Then open <http://localhost:3000>.

| What | Where |
| :--- | :--- |
| Web app | http://localhost:3000 |
| API | http://localhost:4000/api |
| Health check | http://localhost:4000/health |

The ports are bound to `127.0.0.1`, so nothing is reachable from other machines.

```bash
docker compose ps                  # every service should be running
docker compose logs -f backend     # follow the backend log
docker compose down                # stop, keep the data
docker compose down -v             # stop and wipe the data; the next start loads the snapshot again
```

After you change `.env`, run `docker compose up -d` again (add `--build` for `NEXT_PUBLIC_…` values, which are built into the frontend).

### What runs

| Service | What it is |
| :--- | :--- |
| `frontend` | Next.js on port 3000 |
| `backend` | NestJS on port 4000, with the importers and the AI job inside |
| `db` | MongoDB 7, TLS with client certificates only |
| `certs`, `db-secrets`, `db-users` | One-shot helpers: make the certificates, the root password and the backend's database account, then exit |
| `mailpit` | Optional, `docker compose --profile mail up -d`: catches every email at http://localhost:8025 |

## 5. Demo accounts

Created when `SEED_DEMO_DATA=true`. The passwords are public, so only turn this on for your own machine.

| Role | Email | Password | Sign in at |
| :--- | :--- | :--- | :--- |
| Administrator | `admin@bma.go.th` | `Admin-Demo-2026!` | `/login/admin` |
| Administrator (second) | `admin2@bma.go.th` | `Admin2-Demo-2026!` | `/login/admin` |
| Company (approved) | `contact@arundigital.co.th` | `Arun-Demo-2026!` | `/login/organization` |
| Company (approved) | `sales@siamnetwork.co.th` | `Siam-Demo-2026!` | `/login/organization` |
| Company (pending) | `contact@techworks.co.th` | `Tech-Demo-2026!` | refused until approved |

- A pending company is refused until an admin approves it at `/admin/accounts`.
- The public signs in with Google at `/login/public` and becomes a **Viewer**.
- There are two admins because granting or removing the admin role needs a second admin's approval.
- Staff can add a passkey at `/account`. On a real server, `STAFF_PASSKEYS_REQUIRED=true` makes it required.

The full list (five approved companies, two pending) is in the README.

## 6. Running without Docker

Needs Node.js 22+ and a MongoDB 7 server.

```bash
# terminal 1: API on http://localhost:4000
cd backend
npm install
cp .env.example .env
npm run dev

# terminal 2: web app on http://localhost:3000
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

- `MONGODB_URI` in `backend/.env` must point at your database. For your own MongoDB without a password: `mongodb://localhost:27017/torfinder`. To use the Docker database instead, export its client certificate first (`docker compose run --rm certs export`); the steps are in [configuration.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/operations/configuration.md).
- `SESSION_SECRET` must be **the same** in `backend/.env` and `frontend/.env.local`, or every signed-in request fails. Both example files already share a development value.
- `npm run dev` creates the demo accounts by default.

## 7. Turning things off

| To turn off | Set |
| :--- | :--- |
| One importer's timer | `EGP_POLL_MINUTES=0`, `MEA_POLL_MINUTES=0`, `GPROC_POLL_MINUTES=0` (the admin buttons still work) |
| Import on startup | `EGP_POLL_ON_STARTUP=false` (same for `MEA_`, `GPROC_`) |
| AI | Leave `VERTEX_PROJECT_ID` empty |
| Demo accounts | `SEED_DEMO_DATA=false` (the default on a server) |

## 8. Tests

```bash
cd backend
npm ci && npm run build
export NODE_ENV=development MONGODB_URI=mongodb://localhost:27017/torr_test \
  SESSION_SECRET=test-secret SEED_DEMO_DATA=true VERTEX_PROJECT_ID= \
  EGP_POLL_MINUTES=0 EGP_POLL_ON_STARTUP=false MEA_POLL_ON_STARTUP=false GPROC_POLL_ON_STARTUP=false \
  THROTTLE_LIMIT=300 AUTH_THROTTLE_LIMIT=300 E2E_BASE_URL=http://localhost:4000
node dist/main.js &
npm run test:e2e
```

Use a database you can throw away. The rate limits are raised because the whole suite shares one backend process. Frontend tests and the security checks: [testing.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/process/testing.md) and the README's "Running the security checks".

## 9. If something goes wrong

| Symptom | Cause |
| :--- | :--- |
| *Port is already allocated* | Something else uses 3000, 4000 or 27017. Stop it or change the left-hand port in `docker-compose.yml` |
| Backend exits with *SESSION_SECRET must be a private random value…* | The secret is empty, too short or the example value |
| Everyone is signed out after a change | `SESSION_SECRET` changed. Sign in again |
| No open TORs and no matches right after the first start | The snapshot's deadlines have passed. The importers add new TORs within a few minutes; reload after about 3 minutes |
| Windows: `\r: not found` | The clone predates `.gitattributes`. Run `git rm --cached -r . -q` then `git reset --hard` |
| Database restarts with *No space left on device* | Docker's disk is full. `docker builder prune`, or raise the disk size |
