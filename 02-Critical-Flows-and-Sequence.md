## 1. Main flows

"Next.js" below means the frontend server (pages, Server Actions and `/api/*` route handlers). The browser never talks to the backend directly.

| # | Flow | Who starts it | Main code |
| :--- | :--- | :--- | :--- |
| 2 | Scheduled import, AI extraction and match alerts | A timer or an admin | `egp/`, `mea/`, `gproc/`, `tor/tor-import.service.ts`, `ai/extraction.service.ts`, `matching/` |
| 3 | A company opens its matched TORs | Company | `matching/matching.service.ts`, `matching.scoring.ts` |
| 4 | Sign in and call a protected route | Anyone with an account | `auth/`, `common/token.ts`, `frontend/src/proxy.ts` |
| 5 | Company sign-up and admin approval | Company, then admin | `auth/`, `accounts/` |
| 6 | Problem report and "Fix this TOR" | Any reader, then admin | `reports/`, `tor/tor.service.ts` |
| 7 | Sensitive admin action with a passkey check | Admin | `common/step-up.guard.ts`, `auth/passkeys` |

---

## 2. Import, extraction and match alerts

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
- MEA and the national e-GP go through the same `TorImportService.import`. Only how they fetch differs (page 08).
- A company gets **one alert per project and phase**. A new announcement of the same project does not alert it again for the same phase.
- The model is called with `temperature: 0`, so the same PDF gives the same fields. A TOR that fails is retried after 24 hours, at most 3 times.
- The confidence level is shown on the TOR page. It does not hold a TOR back from the public site.

---

## 3. A company opens its matched TORs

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

The score is never stored on the TOR. It is computed from the profile every time, so a profile change shows up straight away. How the score is made is on page 09.

---

## 4. Authentication and sessions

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

### 4.1 What is in the token, and how long it lasts

The token is a payload signed with HMAC-SHA-256 and `SESSION_SECRET` (`backend/src/common/token.ts`). It carries `sub` (user id), `email`, `name`, `role`, `iat`, `exp`, `sid` (the session record), `act` (last activity), `amr` (how the user signed in: `pwd`, `google`, `passkey`) and `pkt` (time of the last passkey check).

- **Idle timeout:** 30 minutes without activity (`SESSION_IDLE_MINUTES`).
- **Absolute lifetime:** 7 days after sign-in, whatever the activity.
- The frontend checks the signature itself on every navigation, so **both services must have the same `SESSION_SECRET`**. A mismatch looks like everyone being signed out.

### 4.2 Revocation

A signed token can't be taken back by itself, so every guard also asks `SessionRevocationService`:
- `users.sessionMinIssuedAt`: tokens issued before it are refused. Logout, password reset, role change and suspension move it forward.
- `sessions[sid].revokedAt`: ends one session. A user can list and end their own sessions on `/account`; an admin can end all of an account's sessions.

The answer is cached for 30 seconds, so a revoked session stops working within 30 seconds.

### 4.3 Cookie names

| Environment | Cookie |
| :--- | :--- |
| Development | `torr_session` |
| Production | `__Host-torr_session` (Secure, path `/`, no domain) |

Both are httpOnly and `SameSite=Lax`. The backend itself accepts only the Bearer header, never cookies.

### 4.4 Google sign-in

`POST /api/auth/google` checks the ID token's signature, audience, expiry and nonce, and links an account only when Google says the email is verified.
- A **Viewer** (public user) signs in at `/login/public` and gets an account straight away.
- A **company** that is new to TorFinder gets `{ status: "needs-company-info" }` and finishes with `POST /api/auth/google/complete` (company name, tax id, contact). The account then waits for approval like any other.

---

## 5. Company sign-up and admin approval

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

A pending, rejected or unverified company cannot sign in (flow 4 returns 403).

---

## 6. Problem report and "Fix this TOR"

```mermaid
sequenceDiagram
    autonumber
    actor R as Reader
    participant Rep as ReportsService
    actor Ad as Admin
    participant T as TorService
    participant DB as MongoDB

    R->>Rep: POST /api/tor/:torId/reports { reason, message } (5 per minute)
    Rep->>DB: torReports (open, reporter if signed in)
    Ad->>Rep: GET /api/reports?status=open
    Ad->>T: "Fix this TOR" → PATCH /api/tor/:id { fields }
    T->>DB: update fields, add them to lockedFields
    T->>DB: audit log entry
    Ad->>Rep: PATCH /api/reports/:id { status: resolved, fixed: true }
```

Because the fields are locked, the next import does not overwrite the fix. Reasons are `wrong-info`, `not-software`, `broken-link`, `duplicate` and `other`.

---

## 7. Sensitive admin actions (step-up)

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

All seven flows in full: [sequence-diagrams.md](https://github.com/PhomMaiWai/TorFinder/blob/main/docs/design/sequence-diagrams.md).
