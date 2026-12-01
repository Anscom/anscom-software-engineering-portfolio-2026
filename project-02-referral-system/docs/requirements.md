# Requirements

[← Back to case study](../README.md)

This page lists what the referral system must do (**functional requirements**) and how
well it must do it (**non-functional requirements**). Each requirement has an ID and a note
on how the system meets it.

> **Functional** = a feature you can see or use ("a borrower can accept an offer").
> **Non-functional** = a quality the whole system must have ("two clicks at the same time
> must never produce two accepted offers").

**Jump to:** [Actors](#actors) · [Borrower](#borrower) · [Lender](#lender) ·
[Platform & admin](#platform--admin) · [Notifications](#notifications) ·
[Non-functional](#non-functional-requirements) · [Business rules](#business-rules) ·
[Out of scope](#out-of-scope)

---

## Actors

| Actor | Who they are | What they want |
|---|---|---|
| **Borrower** | A member of the public who needs a personal loan | The best offer, quickly, without handing their details to every lender |
| **Lender admin** | Manager at a licensed moneylender | Only relevant applicants; control over criteria, staff and terms |
| **Loan officer** | Lender staff | Review applications, send offers, meet borrowers, record outcomes |
| **Platform admin** | Staff running the platform | Onboard lenders, keep data clean, collect fees, handle support |
| **External services** | Singpass, WhatsApp, the AI model | Called by the system; may be slow or down |

---

## Functional requirements

### Borrower

| ID | Requirement | How it's met |
|---|---|---|
| **FR-B1** | A borrower can create an account while applying, without a separate sign-up step. | The account is created on submission with a random password nobody sees; the borrower is signed in straight away and can later use a reset link. |
| **FR-B2** | A borrower can **pre-fill** the application from Singpass (name, ID, address, employer, income history, tax assessment, housing). | Singpass consent flow; each field is tagged *verified* or *entered manually*. |
| **FR-B3** | Verified fields **cannot be edited** by the borrower. | Locked in the form, **and** re-checked on the server against the stored Singpass copy (see NFR-S4). |
| **FR-B4** | A borrower can apply **without** Singpass by entering details by hand. | Manual path; lenders see those fields labelled *manual*. |
| **FR-B5** | A borrower must **verify their phone number** with a one-time code. | 6-digit code sent by WhatsApp; expires in 5 minutes; limited attempts. |
| **FR-B6** | A borrower can upload payslips and a credit-bureau report. | Uploaded to private storage and queued for redaction (FR-P3). |
| **FR-B7** | A borrower can have only **one active application** at a time. | Checked when submitting; the next step is a database constraint (see lessons learned). |
| **FR-B8** | A borrower can see all offers for an application and **compare** them side by side. | Offers page shows amount, tenure, interest, fees and estimated repayment. Lender shown by **area only**. |
| **FR-B9** | A borrower can **accept exactly one** offer or decline offers. | Acceptance is one database function; all other open offers on that application close in the same step. |
| **FR-B10** | A borrower can **book** an appointment at the accepted lender's office within its opening hours. | Slots generated from the lender's operating hours. |
| **FR-B11** | A borrower can **reschedule up to 3 times**, and **rebook** after a missed appointment. | Counter checked inside the booking function. |
| **FR-B12** | A borrower can **check in** at the office by scanning the lender's QR code and confirming with Singpass. | The server matches the Singpass identity to a booked appointment at that lender and writes an audit record. |
| **FR-B13** | A borrower can track every application's status and history. | "My applications" page with live updates. |
| **FR-B14** | A borrower can ask a **help assistant** questions about loans and their own application. | Retrieval-augmented assistant; account questions answered from the database, scoped to that user. |
| **FR-B15** | A borrower gets a **loan estimate** (monthly repayment) before applying. | Exact maths, no AI. |
| **FR-B16** | A borrower can leave **feedback** after the loan is paid out. | Feedback link sent after disbursement. |

### Lender

| ID | Requirement | How it's met |
|---|---|---|
| **FR-L1** | A lender admin can set **matching criteria**: loan amount range, tenure range, borrower age, minimum income, whether existing loans are allowed. | Typed criteria columns; one shared matching definition is used everywhere. |
| **FR-L2** | Lender staff see **only applications that match** their criteria. | Matching query filters by criteria and application status. |
| **FR-L3** | Lender staff see applications **without the borrower's identity** until acceptance. | Responses exclude name and ID; documents are served as redacted copies only. |
| **FR-L4** | Lender staff can **send an offer**: amount, tenure, interest, late interest, admin fee, late fee, repayment period, guarantor. | Validated in the API and again in the database function (FR-L5). |
| **FR-L5** | An offer **above the legal caps** must be rejected. | See [Business rules](#business-rules). |
| **FR-L6** | A lender can send **only one offer per application**. | Unique constraint on (lender, application). |
| **FR-L7** | A lender can turn on **auto-offer** with preset terms and extra criteria. | Auto-offer engine (FR-P2). |
| **FR-L8** | Lender staff can view and manage **appointments**, including marking a missed appointment. | Appointment list per lender; status changes are atomic. |
| **FR-L9** | Lender staff can see when a borrower has **checked in**. | Check-in status shown live on the appointment. |
| **FR-L10** | Lender staff can record the result: **disbursed** or **rejected**, and correct a disbursement within a short window. | Database function with an edit window and an audit record. |
| **FR-L11** | A lender can print its **office QR code** for check-in. | QR code page in the lender portal. |
| **FR-L12** | A lender admin can **invite staff** and assign positions (lender admin, loan officer). | Email invitation; position stored per staff member. |
| **FR-L13** | Lender admins must use **two-factor authentication**. | TOTP (authenticator app) required at sign-in. |
| **FR-L14** | A lender can view **invoices** and upload **proof of payment**. | Payments page with image upload and notes. |
| **FR-L15** | A lender can set **office hours** and receive **after-hours alerts** about new applications. | Operating hours per lender; scheduled alert job. |

### Platform & admin

| ID | Requirement | How it's met |
|---|---|---|
| **FR-P1** | The system finds all matching lenders for each new application. | One shared matching definition in the database. |
| **FR-P2** | **Auto-offer:** pick up to *N* eligible lenders (3–8, default 5) by **weighted random draw**, send their offers **staggered** over a few minutes, and **re-check** eligibility just before each send. | Background worker processes a queue of scheduled offers. |
| **FR-P3** | **Redact** personal details (name, ID, date of birth, address, phone, email, account and reference numbers) from payslips and credit reports before lenders see them. | OCR + fuzzy matching + rebuild from images; files that can't be matched confidently go to **human review**. |
| **FR-P4** | **Re-redact** older files automatically when the rules improve. | Each redacted file carries a rules version. |
| **FR-P5** | **Invoice** each lender monthly as a percentage of loans disbursed. | Monthly billing job; one invoice per lender per period. |
| **FR-P6** | An admin can **approve or reject** a lender's proof of payment, with a required note on every status change. | Admin payment review screen. |
| **FR-P7** | Send **reminders** for unpaid invoices. | Scheduled job. |
| **FR-P8** | An admin can manage lenders, staff, borrowers and other admins. | Admin portal. |
| **FR-P9** | An admin can see an **activity log** of important actions. | Audit log written by the state-change functions. |
| **FR-P10** | An admin can **reply to WhatsApp messages** from users. | Inbox inside the 24-hour reply window allowed by WhatsApp. |
| **FR-P11** | An admin can review disbursed loans and **refer** selected ones to a partner platform. | Referral record per disbursed loan with send status and outcome. |
| **FR-P12** | The help assistant's answers must stay in step with the approved FAQ content. | A scheduled job re-indexes the FAQ content for search. |

### Notifications

| ID | Event | Who is told |
|---|---|---|
| **FR-N1** | New offer received | Borrower |
| **FR-N2** | Offer accepted, appointment booked or rescheduled | Borrower and lender |
| **FR-N3** | Appointment reminder (about 1–2 hours before) | Borrower |
| **FR-N4** | "Please check in" prompt at appointment time | Borrower |
| **FR-N5** | New matching application (including after hours) | Lender |
| **FR-N6** | Loan disbursed: thank-you and feedback request | Borrower |
| **FR-N7** | Invoice issued / unpaid reminder | Lender |
| **FR-N8** | One-time code for phone verification | Borrower |

All messages use **pre-approved WhatsApp templates** and carry only what's needed: the
lender's *area*, not its name; no loan amounts.

---

## Non-functional requirements

### Privacy (P)

| ID | Requirement | How it's met |
|---|---|---|
| **NFR-P1** | The borrower's identity is never visible to a lender before acceptance. | Excluded from lender responses; redacted documents only; area-only in messages. |
| **NFR-P2** | Identity data and two-factor secrets are **encrypted at rest** inside the application, not just on disk. | AES-256-GCM with a random IV per value; the API refuses to start in production without the key. |
| **NFR-P3** | Redaction must not leave **recoverable hidden text**. | Documents are rebuilt from images, not boxed over. |
| **NFR-P4** | When unsure, **over-redact** and send to a human, rather than leak. | Name-not-found → human review queue. |
| **NFR-P5** | Collect and keep only what the purpose needs (Singapore PDPA). | Data minimisation in messages and to partners; assistant logs purged on a schedule. |

### Integrity & consistency (I)

| ID | Requirement | How it's met |
|---|---|---|
| **NFR-I1** | Concurrent actions can never create an invalid state (two accepted offers, two offers from one lender, accept-and-reject at once). | Row lock + status re-check + update inside one database function; unique constraints. |
| **NFR-I2** | Offers keep a **snapshot** of the borrower's details at the time of the offer. | Snapshot copied onto the offer; later profile edits don't rewrite history or billing. |
| **NFR-I3** | Time is stored in UTC and shown in Singapore time. | `timestamptz` columns; formatting at the edges. |

### Security (S)

| ID | Requirement | How it's met |
|---|---|---|
| **NFR-S1** | The browser can never reach the database directly. | Database denies all client access; only the API (server role) connects. |
| **NFR-S2** | Sessions are short-lived and revocable. | 15-minute access tokens; 30-day refresh tokens rotated on every use, stored server-side, with reuse detection. |
| **NFR-S3** | One kind of token can never be used as another. | Explicit type claim, strict schema validation, pinned algorithm, a separate signing key per token kind. |
| **NFR-S4** | The server never trusts what the browser says about identity or verification. | Server-signed Singpass proof + field-by-field reconciliation. |
| **NFR-S5** | Every request checks **ownership** and **fails closed**. | A missing user ID means "deny", never "skip the check". |
| **NFR-S6** | Incoming webhooks must be authentic. | HMAC signature on the raw body, verified before processing; duplicates ignored by message ID. |
| **NFR-S7** | Links sent by message can't be reused or shared forever. | Single-use, short-lived magic links; only a hash is stored; redeemed atomically. |
| **NFR-S8** | Public actions are rate-limited by **what they target** (e.g. a phone number), not just by IP. | Rate limit keys based on the target. |
| **NFR-S9** | Users can only attach files they own. | Ownership check on every file reference. |

### Reliability (R)

| ID | Requirement | How it's met |
|---|---|---|
| **NFR-R1** | A third-party failure must not break the user's action. | Notifications sent without blocking the request; failures logged. |
| **NFR-R2** | Background jobs that send messages or bill must run **once**, even with several servers. | A lease lock per job; if the lock can't be checked, the job is skipped (fail closed). |
| **NFR-R3** | The help assistant degrades gracefully. | Timeout → fallback model → FAQ match → "please contact us"; a failing model gets a cooldown. |
| **NFR-R4** | Data is recoverable. | Daily backups + point-in-time recovery; the encryption key backed up separately. |

### Usability (U)

| ID | Requirement | How it's met |
|---|---|---|
| **NFR-U1** | All borrower pages work on a phone. | Responsive layouts; QR scanning in the browser. |
| **NFR-U2** | A borrower receives at most a small number of "new offer" messages per hour per application. | Atomic message cap (see challenge 3). |
| **NFR-U3** | Errors are shown in plain language; technical detail stays in server logs. | Central error handling. |

### Compliance (C)

| ID | Requirement | How it's met |
|---|---|---|
| **NFR-C1** | Legal caps on moneylender charges are enforced **by the database**, not just the UI. | Checks inside the offer function; same limits shown in forms. |
| **NFR-C2** | WhatsApp messages follow Meta's template categories. | Utility templates point at a specific transaction; wording reviewed. |
| **NFR-C3** | NRIC (national ID) is collected only where identity must be verified, and exposed as little as possible. | Hidden from lenders until acceptance; masked when shown. |

### Operability & cost (O)

| ID | Requirement | How it's met |
|---|---|---|
| **NFR-O1** | Jobs that message users or write billing data launch in **dry-run** (log only). A blank setting must mean "safe". | Explicit opt-in per job. |
| **NFR-O2** | No deploy if lint, type-check or tests fail; deploy only the part that changed. | GitHub Actions gates. |
| **NFR-O3** | Database changes are forward-only and backward compatible. | Timestamped migrations; expand → migrate → contract. |
| **NFR-O4** | Running costs stay low at low traffic. | Static frontend on a CDN; containerised API; cheapest capable AI model; exact answers before AI. |

---

## Business rules

| Rule | Value |
|---|---|
| Maximum interest | **4% per month** |
| Maximum late interest | **4% per month** |
| Maximum late fee | **$60 per month** |
| Maximum admin fee | **10% of the loan amount** |
| Reschedules per appointment | **3** |
| Auto-offer lenders per application | **3–8**, default **5** |
| Auto-offer stagger | 30 s, then 1, 2, 3, 5 minutes… |
| Phone code | 6 digits · 5-minute expiry · limited attempts |
| Platform revenue | Monthly invoice: a percentage of each loan **disbursed** |

*The interest and fee caps come from public Singapore moneylending rules.*

---

## Out of scope

- Moving money. Loans are paid out by the lender at its office, and invoices are paid
  outside the system.
- Credit scoring or approval decisions. Each lender decides for itself.
- A native mobile app. The web app is mobile-friendly instead.
