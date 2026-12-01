# Referral System

**Sole engineer · August 2026 – present · a loan referral marketplace connecting borrowers with licensed lenders**

`TypeScript` `Next.js` `React` `Node.js` `Express` `PostgreSQL` `Supabase` `Google Cloud Run` `Singpass` `WhatsApp Cloud API` `Gemini`

> **TL;DR:** A borrower fills in **one** loan application. The system **refers** it to every
> licensed lender whose lending rules it fits. Lenders send offers, the borrower compares
> them and accepts one, then visits the lender's office to collect the loan. The platform
> earns a **referral fee** on each loan paid out. Both sides stay anonymous to each other
> until the borrower accepts.
>
> **Engineers:** start with the [Technical Q&A](docs/technical-qa.md) (race conditions,
> security, what breaks at 10×) and the [Requirements](docs/requirements.md).

<sub>Source code is private (client system). Images are illustrative mock-ups with sample
data; see [DISCLAIMER](../DISCLAIMER.md).</sub>

![Animated walkthrough: apply → lenders matched → offers → accept → office check-in → loan disbursed](images/referral-flow.gif)

<sub>▶ The referral journey in six steps (mock-up, sample data)</sub>

**Contents:** [In plain words](#in-plain-words) · [Requirements](#requirements-summary) ·
[Tech stack](#tech-stack) · [Architecture](#architecture) · [Key contributions](#key-contributions) ·
[Engineering challenges](#engineering-challenges) · [How it evolved](#how-it-evolved) ·
[Screens](#screens) · [Deeper docs](#deeper-docs)

---

## In plain words

**Who it's for.** People in Singapore who need a small personal loan, and the licensed
moneylenders who provide them.

**The problem.**
- **For borrowers:** to compare loans, you had to visit or call lender after lender, and
  give each of them your full personal details before seeing a single offer.
- **For lenders:** most enquiries don't fit what they lend (wrong amount, income too low),
  and they can't easily tell whether the income or employment details they're given are
  true.

**What the system does.** It works like a matchmaker:

```
Borrower applies once  →  system finds the lenders whose rules fit  →  lenders send offers
   →  borrower compares and accepts one  →  books a visit  →  checks in at the office
   →  lender pays out the loan  →  platform bills the lender a referral fee
```

**Three ideas make it work:**

| Idea | What it means in practice |
|---|---|
| **Verified data** | Borrowers can fill in their income, employer and government contribution history straight from **Singpass** (Singapore's national digital ID). Those fields are locked and labelled *verified*, so lenders can trust them. |
| **Anonymous until accepted** | Lenders see an application with **no name or ID number**, and payslips with the personal details **blacked out automatically**. The borrower sees only the lender's *area*. Identities are revealed to one lender only, once the borrower accepts its offer. |
| **Rules the system enforces** | Singapore law caps what moneylenders can charge. Offers above the caps are **rejected by the database itself**, so no screen or bug can let one through. |

**Three portals, one system:**

| Portal | Used by | Main jobs |
|---|---|---|
| **Borrower** (web, mobile-friendly) | Members of the public | Apply, upload documents, compare offers, book and manage appointments, check in, ask the help assistant |
| **Lender** | Lender admins and loan officers | Set lending criteria, review matching applications, send offers (manually or automatically), manage appointments, record payouts, pay invoices |
| **Admin** | Platform staff | Manage lenders and users, review redacted documents, review lender payments, see the activity log, reply to WhatsApp messages |

---

## Requirements summary

The full list, with an ID for every requirement and how each one is met, is in
**[docs/requirements.md](docs/requirements.md)**. The short version:

### Functional requirements (what the system must *do*)

| # | Requirement |
|---|---|
| F1 | A borrower can submit **one** loan application, optionally pre-filled with verified Singpass data, and verify their phone number by a one-time code. |
| F2 | The system shows each application **only to lenders whose criteria it matches** (amount, tenure, age, income, existing loans). |
| F3 | Lenders can send offers **by hand** or turn on **auto-offer** to send preset terms automatically. |
| F4 | Every offer must be **within the legal caps** on interest and fees. |
| F5 | The borrower can compare offers and **accept exactly one**; the rest close automatically. |
| F6 | The borrower can **book, reschedule (up to 3 times) and rebook** an appointment at the lender's office. |
| F7 | The borrower **checks in at the office** by scanning a QR code and confirming with Singpass. |
| F8 | The lender records the result (**disbursed** or **rejected**). |
| F9 | Personal details on uploaded payslips and credit reports are **blacked out** before lenders see them. |
| F10 | Borrowers and lenders get **WhatsApp notifications** for each important event. |
| F11 | Lenders are **invoiced monthly** for disbursed loans, upload proof of payment, and an admin approves it. |
| F12 | A **help assistant** answers common questions and "where is my application?" |
| F13 | Lender admins and platform admins sign in with **two-factor authentication**; staff have roles. |

### Non-functional requirements (how *well* it must do it)

| Quality | Requirement |
|---|---|
| **Privacy** | Identity hidden from lenders until acceptance; identity data encrypted in the database; documents redacted so hidden text can't be recovered. |
| **Integrity** | Two people acting at the same moment can never produce a wrong state (two accepted offers, two offers from one lender, too many messages). |
| **Compliance** | Legal fee caps enforced in the database; personal-data handling follows Singapore's PDPA. |
| **Security** | Short-lived, typed, revocable sessions; verified third-party callbacks; server never trusts the browser's claims. |
| **Reliability** | A failed WhatsApp send or AI call never breaks the user's action; background jobs run exactly once even with several servers. |
| **Usability** | Works on a phone; applying takes minutes; no message floods. |
| **Operability** | Risky jobs ship in a safe "dry-run" mode; every deploy is gated by automated checks. |
| **Cost** | Scales down when quiet; cheapest capable AI model; free paths (exact answers) tried before paid ones. |

---

## Tech stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js (static export) · React · TypeScript · TanStack Query · Zustand · Tailwind CSS · shadcn/ui |
| **Backend** | Node.js · Express · TypeScript · Zod validation · JWT sessions · TOTP two-factor auth |
| **Database** | PostgreSQL (Supabase): database functions for every state change, row locks, partial unique indexes, pgvector + full-text search |
| **Storage** | Private object storage with short-lived signed links |
| **Integrations** | Singpass (OpenID Connect + Myinfo), WhatsApp Business Cloud API, Google Gemini (help assistant), Tesseract OCR |
| **Infrastructure** | Google Cloud Run (API container) · Firebase Hosting / CDN (frontend) · GitHub Actions (checks + deploys) |

---

## Architecture

```mermaid
flowchart LR
  subgraph Users
    B["Borrower<br/>(phone / desktop)"]
    L["Lender staff"]
    A["Platform admin"]
  end

  subgraph Web["Static frontend on a CDN"]
    FE["Next.js app<br/>3 portals"]
  end

  subgraph API["Express API on Cloud Run"]
    R["REST API<br/>auth · validation · ownership checks"]
    J["Background jobs<br/>auto-offers · reminders · invoices · redaction"]
  end

  subgraph Data["Managed Postgres (Supabase)"]
    DB[("Postgres<br/>tables + state-change functions")]
    ST[("Private file storage")]
  end

  SP["Singpass"]
  WA["WhatsApp Cloud API"]
  AI["Gemini"]

  B & L & A --> FE
  FE -->|"HTTPS + access token"| R
  R --> DB
  R --> ST
  J --> DB
  J --> WA
  R <-->|"login + verified data"| SP
  R --> WA
  WA -->|"signed webhook"| R
  R --> AI
```

**Key points, in plain words:**
- **The browser never talks to the database.** Everything goes through the API, which
  checks who you are and whether the thing you're asking for is yours.
- **Every important change runs inside the database as one step.** "Accept this offer",
  "submit this offer", "book this appointment" each run as a database function that locks
  the record, checks it's still allowed, and makes the change, all or nothing.
- **Slow or risky work happens in the background.** Sending auto-offers, reminders and
  invoices, and blacking out documents, are background jobs, so users never wait on them.

More detail and diagrams: [docs/architecture.md](docs/architecture.md).

---

## Key contributions

I am the only engineer on this project, so I built everything below, from requirements to
production support.

- **Moved the platform onto Postgres.** Migrated an earlier version from a document
  database to managed Postgres, then redesigned the data from JSON blobs into typed,
  indexed tables with constraints (~45 forward-only migrations).
- **The referral engine.** Lender matching, manual offers, auto-offers with a fair
  weighted draw and staggered sending, acceptance, appointments, check-in, disbursement.
  All state changes are atomic database functions.
- **Singpass integration.** OpenID Connect with PKCE and signed client assertions,
  encrypted personal data, and reconciliation so the browser can't fake "verified" fields.
- **Automatic document redaction.** OCR plus fuzzy matching to black out names, ID numbers,
  addresses and reference numbers, then rebuild the document from images.
- **WhatsApp messaging.** Template messages for every lifecycle event, an admin inbox for
  replies, a per-borrower message cap, single-use magic links.
- **Help assistant.** Retrieval-augmented answers with exact maths first and an automatic
  check of every number the AI writes.
- **Security hardening.** Typed, rotating, revocable sessions; two-factor auth; separate
  signing keys per token type; encrypted identity data; verified webhooks.
- **Delivery.** CI that blocks deploys on failing checks and only deploys the part that
  changed; locked background jobs; dry-run defaults.

**By the numbers:** ~100k lines of TypeScript and SQL · ~145 API endpoints · ~50 pages
across 3 portals · ~45 database migrations · ~100 commits in 4 months.

---

## Engineering challenges

### 1. Keeping borrower and lender anonymous, but only until the right moment
**Problem:** lenders need enough detail to decide, but if they can see who the borrower is,
they can contact them directly and skip the platform. Borrowers also don't want their
details spread across many lenders.
**Solution:** lenders see an application number, age, income and area, never a name or ID.
Uploaded payslips are **redacted automatically**: OCR finds the personal details, boxes are
painted over them, and the document is **rebuilt from images** so no hidden text survives.
The identity is released to one lender only, inside the same database step that accepts
the offer. → [Deep dive](docs/engineering-challenges.md#1-anonymous-until-accepted)

### 2. Two people clicking at the same moment
**Problem:** a borrower accepts offer A while also tapping offer B; a lender rejects while
the borrower accepts; five lenders reply in the same second.
**Solution:** each state change is a database function that **locks the row**, re-checks
the status and updates it in one transaction, so the second action sees the new state and
fails cleanly. Unique constraints back up the rules (one offer per lender per application).
→ [Deep dive](docs/engineering-challenges.md#2-race-conditions)

### 3. Not flooding the borrower's phone
**Problem:** with auto-offer, five lenders could message a borrower in the same second.
The first message cap had a race: five parallel offers all read "0 sent" before any of them
recorded a send.
**Solution:** auto-offers are **staggered** (30 s, 1 min, 2 min…), and the "check the cap
and claim a slot" step became **one atomic database operation** under a lock. If the check
itself fails, no message is sent (fail closed); the offer is still visible in the app.
→ [Deep dive](docs/engineering-challenges.md#3-the-message-cap-race)

### 4. Data from Singpass that the browser can't fake
**Problem:** the form marks some fields "verified by Singpass". A tampered browser could
mark its own edits as verified.
**Solution:** the server keeps its own copy of what Singpass returned and gives the browser
a **server-signed proof**. On submit, every "verified" field is compared with the stored
copy; anything that doesn't match is replaced or downgraded to "entered manually".
→ [Deep dive](docs/engineering-challenges.md#4-verified-data-the-browser-cant-fake)

### 5. A security bug I found and fixed: one kind of token accepted as another
**Problem:** every token the API issued was signed the same way, and the verifier checked
only signature and expiry, not *what kind* of token it was. A short-lived token meant for
one step could have been accepted somewhere else.
**Solution:** every token now has an explicit type, is validated against a strict schema,
and each kind is signed with its **own key**. Refresh tokens rotate, expire and can be
revoked; tests try every wrong token type and expect rejection.
→ [Deep dive](docs/engineering-challenges.md#5-token-type-confusion)

---

## How it evolved

| Aug | Sep | Oct | Nov | Dec |
|---|---|---|---|---|
| Move to Postgres, new auth | Lender portal, offers, QR check-in, WhatsApp, invoices | Auto-offers, WhatsApp inbox, credit reports, help assistant | OCR redaction, retrieval pipeline, CI gates, security hardening | Polish, verified-data display |

---

## Screens

*Illustrative mock-ups with sample data. The real UI differs.*

| | |
|---|---|
| ![Borrower application](images/01-borrower-application.png) **Apply once:** Singpass fields are locked and labelled *verified*; manual fields are labelled too | ![Compare offers](images/02-compare-offers.png) **Compare offers:** lenders shown by area only; every offer is within the legal caps |
| ![Lender applications](images/03-lender-applications.png) **Lender view:** only matching applications, with no names | ![Document redaction](images/04-document-redaction.png) **Redaction:** personal details blacked out before a lender sees the payslip |
| ![Lender criteria and auto-offer](images/05-lender-criteria-auto-offer.png) **Lender settings:** matching criteria and auto-offer terms; values over the legal cap are refused | ![Mobile](images/06-mobile-whatsapp-checkin.png) **Mobile:** WhatsApp updates and office check-in by QR + Singpass |

---

## Deeper docs

| Document | What's inside |
|---|---|
| [**Requirements**](docs/requirements.md) | Every functional and non-functional requirement, with IDs and how each is met |
| [Architecture](docs/architecture.md) | Components, request pipeline, data model, lifecycle diagrams |
| [Engineering challenges](docs/engineering-challenges.md) | The five problems above in depth |
| [Design decisions & trade-offs](docs/design-decisions.md) | Why Postgres functions, a static frontend, WhatsApp direct, RAG… and what each cost |
| [Lessons learned](docs/lessons-learned.md) | What worked, what I'd do differently, what's next |
| [**Technical Q&A: interview questions**](docs/technical-qa.md) | 34 questions an interviewer would ask, answered in plain language |
| [Glossary](docs/glossary.md) | Short definitions of every technical term used here |
