Who can have an account, what each role can do, and how signing in, sessions and admin approvals work.

## Roles

| Role | Code | How they get an account | Lands on |
| :--- | :--- | :--- | :--- |
| Public visitor | — | No account needed | `/` |
| Viewer | `viewer` | Google sign-in at `/login/public` | `/dashboard` |
| Organization (software company) | `org` | Sign up at `/signup/organization`, verify the email, wait for admin approval | `/public`, workspace at `/matches` |
| Administrator | `admin` | Seeded, or an admin promotes an account and a second admin approves | `/admin` |

Each backend guard admits exactly one role, so an admin cannot use the company screens and the other way round. A company account's role can't be changed.

## What each role can do

**Public visitor**
- Search by keyword and filter by stage, agency, year, budget range and deadline; sort the results (`/search`, `/public`).
- Find similar TORs from a pasted project or a TOR's "find similar" button.
- Open a TOR (`/tor/[id]`): details, the five-stage timeline, the AI summary, the original documents in the page or as a download, the budget flag and a suggested bid range.
- See market insights (`/insights`): who wins most, how far under the reference price, top winners per agency, how contested each agency is.
- See whether a draft is still open for comment, and until when.
- Report a problem with a TOR.
- Switch Thai/English and light/dark.

**Viewer** — everything above, plus bookmarks across devices (a guest's bookmarks move into the account) and saved searches at `/saved`.

**Organization** — everything a viewer can do, plus:
- A matching profile: work types, certificates, registered capital, largest past contract, preferred budget range (`/profile`).
- TORs ranked for the company with reasons, gaps and a check of each stated requirement (`/matches`).
- Alerts above its own threshold (40-95), in the app and by email or LINE (`/notifications`).
- A proposal library of certificates, past projects and team members, with per-TOR coverage and a starter pack (`/library`).
- A growth path: agencies and open jobs that fit its size (`/growth`).
- AI proposal drafts from one of its earlier proposals.

**Administrator**
- Approve or reject company sign-ups (`/admin/accounts`).
- Manage users: rename, change a non-company role (a second admin approves admin changes), suspend and reactivate, end sessions, send a reset link (`/admin/users`).
- Add, edit, hide and restore TORs; mark a TOR as not software; correct or confirm what the AI read (`/admin/tor`).
- Work through problem reports and fix the TOR from the report (`/admin/reports`).
- Run an import now; capture national e-GP projects by number; watch import health and near misses (`/admin`).
- See which companies fit a TOR, and read the audit log (`/admin/audit`).

**Automatic** — import on a timer, filter to BMA software work since 2022, merge duplicates, read PDFs with Gemini when configured, recompute budget flags, send match alerts, alert admins when an import fails.


## Signing in and sessions

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant N as Next.js
    participant A as AuthController
    participant G as Guard
    participant R as SessionRevocationService
    participant DB as MongoDB

    U->>N: email + password
    N->>A: POST /api/auth/login
    A->>DB: users.findOne({ email })
    A->>A: verify scrypt hash
    alt wrong password
        A-->>N: 401
    else unverified / pending / rejected / suspended
        A-->>N: 403 with the reason
    else staff account with a passkey
        A-->>N: { status: passkey-required, options }
        U->>N: touch the passkey
        N->>A: POST /api/auth/passkey/login
        A-->>N: { user, token }
    else OK
        A->>DB: sessions.insertOne({ sid, device, amr })
        A-->>N: { user, token }
    end
    N-->>U: Set-Cookie torr_session (httpOnly)

    Note over U,N: Later, any protected page
    U->>N: GET /matches
    N->>N: proxy.ts checks the HMAC and the role
    N->>G: backend call with Authorization: Bearer token
    G->>R: is this session still valid?
    R->>DB: sessionMinIssuedAt + sessions[sid] (cached 30 s)
    G-->>N: 401 / 403, or the result
```

### What is in the token, and how long it lasts

The token is a payload signed with HMAC-SHA-256 and `SESSION_SECRET` (`backend/src/common/token.ts`). It carries `sub` (user id), `email`, `name`, `role`, `iat`, `exp`, `sid` (the session record), `act` (last activity), `amr` (how the user signed in: `pwd`, `google`, `passkey`) and `pkt` (time of the last passkey check).

- **Idle timeout:** 30 minutes without activity (`SESSION_IDLE_MINUTES`).
- **Absolute lifetime:** 7 days after sign-in, whatever the activity.
- The frontend checks the signature itself on every navigation, so **both services must have the same `SESSION_SECRET`**. A mismatch looks like everyone being signed out.

### Revocation

A signed token can't be taken back by itself, so every guard also asks `SessionRevocationService`:
- `users.sessionMinIssuedAt`: tokens issued before it are refused. Logout, password reset, role change and suspension move it forward.
- `sessions[sid].revokedAt`: ends one session. A user can list and end their own sessions on `/account`; an admin can end all of an account's sessions.

The answer is cached for 30 seconds, so a revoked session stops working within 30 seconds.

### Cookie names

| Environment | Cookie |
| :--- | :--- |
| Development | `torr_session` |
| Production | `__Host-torr_session` (Secure, path `/`, no domain) |

Both are httpOnly and `SameSite=Lax`. The backend itself accepts only the Bearer header, never cookies.

### Google sign-in

`POST /api/auth/google` checks the ID token's signature, audience, expiry and nonce, and links an account only when Google says the email is verified.
- A **Viewer** (public user) signs in at `/login/public` and gets an account straight away.
- A **company** that is new to TorFinder gets `{ status: "needs-company-info" }` and finishes with `POST /api/auth/google/complete` (company name, tax id, contact). The account then waits for approval like any other.


## Company sign-up and approval

```mermaid
sequenceDiagram
    autonumber
    actor C as Company
    participant Auth as AuthService
    participant Mail as Resend
    actor Ad as Admin
    participant Acc as AccountsService
    participant DB as MongoDB

    C->>Auth: POST /api/auth/signup
    Auth->>Auth: refuse common passwords, hash with scrypt
    Auth->>DB: users (role org, status pending, emailVerified false)
    Auth->>Mail: verification link (hashed, 24 h, single use)
    C->>Auth: open the link → POST /api/auth/email/verify
    Auth->>DB: emailVerified = true

    Ad->>Acc: GET /api/accounts?status=pending
    Ad->>Acc: PATCH /api/accounts/:id { status: approved } (step-up)
    Acc->>DB: status approved, reviewedAt
    Acc-->>C: notification (in-app, email / LINE)
    Acc->>DB: audit log entry
```

A pending, rejected or unverified company cannot sign in (login returns 403).


## Sensitive admin actions (step-up)

Suspending an account, changing a role, reviewing a company, deleting a TOR, ending someone's sessions, sending a password reset and clearing passkeys need a **passkey check from the last 10 minutes** (`STEP_UP_MINUTES`), not just a session.

```mermaid
sequenceDiagram
    autonumber
    actor Ad as Admin
    participant N as Next.js
    participant G as AdminGuard + StepUpGuard
    participant P as PasskeysService
    participant S as AccountsService

    Ad->>N: Suspend a user
    N->>G: PATCH /api/accounts/:id/suspend
    alt last passkey check older than 10 min
        G-->>N: 403 step-up required
        N->>P: POST /api/auth/step-up/options
        Ad->>N: touch the passkey
        N->>P: POST /api/auth/step-up
        P-->>N: session re-signed with pkt = now
        N->>G: retry
    end
    G->>S: suspend, revoke its sessions, audit log
```

Granting or removing the **admin** role also needs a **second admin**: the change is filed as an `adminApprovals` request and another admin approves it. The one who asked cannot, and the last admin cannot be demoted.

All flows in full: [sequence-diagrams.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/design/sequence-diagrams.md).
