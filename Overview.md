## Why TorFinder exists

Bangkok Metropolitan Administration (BMA) agencies announce what they want to buy on several portals: Bangkok's own e-GP, the national e-GP and agency sites such as the Metropolitan Electricity Authority (MEA). The requirements, the budget and who may bid are in the TOR (ขอบเขตของงาน), a long Thai PDF that is often inside a ZIP.

A small software company can't watch all of that. Each portal has its own shape, the same project shows up on more than one of them, a project is announced several times as it moves along, and only a small part of what is published is software work. Finding the right TOR means checking portals every day and reading pages of Thai to see whether the company even qualifies.

TorFinder does the hunting and the reading. It pulls the announcements, keeps the software ones, merges the copies, reads the PDF with AI, scores each TOR against every company profile, and tells a company when one fits. The public can search everything and see how budgets and winners compare.

## Who uses it

| Who | Account | What they get |
| :--- | :--- | :--- |
| **Public visitor** | None | Search and filters, the TOR page with its documents and timeline, budget flag and bid range, find similar, market insights, report a problem |
| **Viewer** | Google sign-in (`viewer`) | Everything above, plus bookmarks and saved searches kept across devices |
| **Software company** | Sign-up, email check, admin approval (`org`) | A matching profile, TORs ranked for the company, alerts, a proposal library, a growth path, AI proposal drafts |
| **Admin** | Seeded or promoted (`admin`) | Account approval, user management, TOR corrections, problem reports, import health, audit log |

What each role can do in detail is on [[Accounts and Sign-in]] and [[Requirements Status]].

## What it does

**Collect**
- Imports TORs on a timer from Bangkok e-GP, the national e-GP and MEA; an admin can also add one by hand.
- Keeps only software work from BMA agencies published in 2022 or later.
- Merges copies of one project across sources: manual > Bangkok e-GP > national e-GP > MEA.

**Understand**
- Reads the TOR PDF with Gemini on Vertex AI (when switched on): scope, qualifications, deliverables, budget, dates and a summary, each with a confidence level.
- Places every announcement in one of five stages and shows the project's timeline.
- Flags a budget that is unusual next to similar TORs and suggests a bid range from past awards.

**Match**
- Scores every TOR against every company profile with fixed rules, with the reasons and the gaps.
- Alerts a company in the app, by email or LINE when a TOR passes its own threshold.
- Finds TORs similar to a pasted project, a TOR or the company's past work.

**Oversee**
- Admins approve companies, fix TORs (the fix survives every import), work through problem reports and read the audit log.
- Thai and English, light and dark theme.

## What it doesn't do

- It does not replace e-GP. It never submits a bid and never writes back to a portal.
- It does not keep copies of TOR documents. Files are streamed from the portal when someone opens them.
- The match score is not AI, so a company can always see why it got the score it did.
- It is not a system of record. Every TOR links back to the notice it came from.

## Where it stands

Everything above runs on `main` and has backend tests. Known gaps: no technology-stack filter in search, `/admin/companies` still shows mock data, AI extraction runs hourly rather than within 5 minutes, and v1.0 ships as a Docker Compose release rather than a hosted site. The requirement-by-requirement status is on [[Requirements Status]].

## Tech stack

| Part | Technology |
| :--- | :--- |
| Frontend | Next.js 16 (App Router), React 19, Tailwind CSS 4, next-intl, Recharts |
| Backend | NestJS 11, `class-validator`, `@nestjs/throttler`, Helmet |
| Database | MongoDB 7 with the official driver (no ORM) |
| Auth | HMAC-signed session cookie, scrypt passwords, Google sign-in, passkeys for staff |
| AI (optional) | Vertex AI: Gemini 2.5 Flash, multilingual text embeddings |
| Notifications | Resend or SMTP, LINE Messaging API |
| Tests | Node's test runner against a real backend and MongoDB |
| Run | Node.js 22, Docker Compose |
