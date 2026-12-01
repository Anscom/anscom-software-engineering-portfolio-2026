# Architecture

[← Back to case study](../README.md)

Diagrams here are drawn for this portfolio at a high level. Names of tables, routes and
infrastructure are intentionally generic.

---

## Components

| Component | What it is | Why |
|---|---|---|
| **Frontend** | Next.js app exported as static files, served from a CDN. Three portals: borrower, lender, admin. | Cheap, fast and nothing to run. |
| **API** | Stateless Express + TypeScript service in a container on Cloud Run, autoscaling with one warm instance. | Holds every secret and every rule the browser can't be trusted with. |
| **Database** | Managed Postgres (Supabase). The API is its only client. | Relational data, constraints, row locks, database functions, vector search, all in one. |
| **File storage** | Private buckets; every view goes through a short-lived signed link. | Payslips and credit reports are sensitive. |
| **Background jobs** | Pollers inside the API: auto-offer sender, reminders, check-in prompts, after-hours alerts, invoices, payment nudges, redaction, assistant index refresh. Each protected by a lease lock. | No extra infrastructure; exactly-once per tick. |
| **Singpass** | Government identity (OpenID Connect) and verified personal data (Myinfo). | Trusted data for lenders; identity at check-in. |
| **WhatsApp Cloud API** | Template messages out, user replies in through a signed webhook. | The channel people actually read. |
| **Gemini** | Small, fast language model for the help assistant, plus embeddings for search. | Cheap and good enough when grounded in approved content. |

---

## Request pipeline

Every API request goes through the same steps, all on the server:

```mermaid
flowchart LR
  A[Request] --> B["Security headers<br/>CORS · rate limit"] --> C["Verify access token<br/>(type + signature + expiry)"] --> D["Account still active?"] --> E["Role allowed?"] --> F["Validate input<br/>(Zod)"] --> G["Ownership / company scope<br/>(fail closed)"] --> H["Database function<br/>(lock · check · change · audit)"]
```

The frontend mirrors some of these rules only to hide buttons. It is never the thing that
enforces them.

---

## Data model (simplified)

```mermaid
erDiagram
  BORROWER ||--o{ APPLICATION : submits
  APPLICATION ||--o{ OFFER : receives
  LENDER ||--o{ OFFER : sends
  LENDER ||--o{ LENDER_STAFF : employs
  LENDER ||--|| CRITERIA : "lends to"
  LENDER ||--o| AUTO_OFFER_TERMS : "may set"
  OFFER ||--o| APPOINTMENT : "once accepted"
  APPOINTMENT ||--o| CHECK_IN : "at the office"
  APPLICATION ||--o{ DOCUMENT : "has"
  DOCUMENT ||--o| REDACTION_JOB : "queued for"
  LENDER ||--o{ INVOICE : "billed monthly"
  INVOICE ||--o{ PAYMENT_PROOF : "paid with"
  OFFER ||--o| PARTNER_REFERRAL : "may be referred"
```

Notes:
- **Offer** holds a **snapshot** of the borrower's details at the time of the offer.
- **One offer per lender per application** is a unique constraint.
- Identity fields on the borrower are **encrypted** by the application.
- An **audit log** and a **message log** sit beside these, written by the state-change
  functions and the messaging layer.

---

## The application lifecycle

```mermaid
stateDiagram-v2
  [*] --> Submitted
  Submitted --> OffersOpen: matching lenders notified
  OffersOpen --> Accepted: borrower accepts one offer<br/>(others close)
  OffersOpen --> Closed: borrower cancels / expires
  Accepted --> Booked: appointment booked
  Booked --> Booked: rescheduled (max 3)
  Booked --> Missed: no-show
  Missed --> Booked: rebooked
  Booked --> CheckedIn: QR + Singpass at office
  CheckedIn --> Disbursed: lender pays out
  CheckedIn --> Rejected: lender declines
  Disbursed --> [*]
  Rejected --> [*]
```

Each arrow is one database function that locks the row, checks the current state and
makes the change, or fails cleanly.

---

## Auto-offer flow

```mermaid
sequenceDiagram
  participant B as Borrower
  participant API
  participant DB as Postgres
  participant W as Auto-offer worker
  participant WA as WhatsApp

  B->>API: submit application
  API->>DB: save application
  API->>DB: find eligible auto-offer lenders
  API->>DB: weighted draw → schedule offers at +30s, +1m, +2m…
  loop every tick (lease-locked)
    W->>DB: claim offers that are due
    W->>DB: re-check application open + lender still eligible
    W->>DB: create offer (legal caps checked here)
    W->>DB: atomically claim a message slot for this borrower
    W-->>WA: "new offer" template (if a slot was claimed)
  end
  WA-->>B: notification
```

---

## Singpass flow (simplified)

```mermaid
sequenceDiagram
  participant U as Browser
  participant API
  participant SP as Singpass

  U->>API: start
  API-->>U: redirect (PKCE challenge, state, nonce)
  U->>SP: user approves in Singpass app
  SP-->>U: redirect back with one-time code
  U->>API: code
  API->>SP: exchange code (signed client assertion + PKCE verifier)
  SP-->>API: ID token + encrypted personal data
  API->>API: verify signatures · decrypt · map fields · store encrypted copy
  API-->>U: pre-filled form + server-signed proof
  U->>API: submit application (with proof)
  API->>API: compare every "verified" field with stored copy
```

---

## Delivery

- **GitHub Actions:** lint, type-check and tests on every pull request; deploys to the dev
  environment only if they pass, and only the part (frontend or backend) that changed. The
  frontend waits for the backend.
- **Migrations:** timestamped, forward-only, backward compatible (expand → migrate →
  contract).
- **Rollback:** Cloud Run keeps previous revisions, and the CDN keeps release history.
