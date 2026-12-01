# Technical Q&A: Interview Questions

[← Back to case study](../README.md)

The questions people ask about this system in interviews, with my answers. Each answer
starts with the short version, then the detail. Code snippets are **simplified
illustrations written for this page**, not the production source. New to a term? See the
[glossary](glossary.md).

**Jump to:** [The basics](#the-basics) · [Matching & offers](#matching--offers) ·
[Concurrency](#concurrency) · [Identity & Singpass](#identity--singpass) ·
[Sessions & security](#sessions--security) · [Messaging](#messaging) ·
[Documents & AI](#documents--ai) · [Scale & reliability](#scale--reliability) ·
[Judgement](#judgement)

---

## The basics

### Q1. Explain the system in one minute.
It's a loan referral marketplace. A borrower applies once, optionally pre-filling verified
data from Singpass, Singapore's national digital ID. The system shows the application to
every licensed lender whose lending rules it fits. Lenders send offers, by hand or
automatically. The borrower compares them, accepts one, books an appointment and checks in
at the lender's office with a QR scan plus Singpass. Lenders don't know who the borrower is
until they accept, and the borrower sees only the lender's area until then. The platform
earns a referral fee on every loan that's paid out.

### Q2. Why is it called a "referral" system?
Because the platform doesn't lend money itself. It **refers** borrowers to lenders and gets
paid a percentage of each loan that's disbursed. That business model shapes the design: the
platform must be able to prove that each loan came through it (anonymity until acceptance,
check-in through the platform, an audit trail), or lenders could skip it and avoid the fee.

### Q3. What does the architecture look like?
Three parts:
- a **static Next.js frontend** on a CDN (three portals: borrower, lender, admin);
- a **stateless Express API** in a container on Cloud Run;
- **managed Postgres** (Supabase) for data, plus private file storage.

The browser only ever talks to the API. The API holds every secret, checks identity and
ownership, and calls the database. The important state changes run as **database
functions**, so each is one atomic transaction.

### Q4. What were you responsible for?
I am the only engineer, so everything: data model and migrations, the API, the three portals, the Singpass,
WhatsApp and AI integrations, document redaction, background jobs, security hardening and
the CI/CD pipeline.

---

## Matching & offers

### Q5. How does a lender's application list get built?
Each lender stores typed criteria: loan amount range, tenure range, borrower age range,
minimum income, and whether existing loans are allowed. An application is shown to a lender
only if it falls inside all of them and is still open. There is **one definition** of
"matches" in the database, used by every query and by the auto-offer engine. An earlier
version had the rule in two places, and they drifted apart; consolidating it removed a
whole class of "why can't I see this application?" bugs.

### Q6. How do you enforce the legal limits on interest and fees?
Twice. The API validates the offer with a schema, so the lender gets a clear error. Then
the **database function that writes the offer** checks again and refuses anything over the
cap: 4% interest per month, 4% late interest per month, a $60 late fee per month, and an
admin fee up to 10% of the loan. The database check is the one that matters: no screen, no
script and no future bug in the API can write an illegal offer.

```ts
// Simplified: the API-side check. The database repeats it.
const offerTerms = z.object({
  loanAmount:       z.number().positive(),
  interestRate:     z.number().min(0).max(4,  'Interest cannot exceed 4% per month'),
  lateInterestRate: z.number().min(0).max(4,  'Late interest cannot exceed 4% per month'),
  lateFee:          z.number().min(0).max(60, 'Late fee cannot exceed $60'),
  adminFee:         z.number().min(0),
}).refine(t => t.adminFee <= t.loanAmount * 0.10, 'Admin fee cannot exceed 10% of the loan');
```

### Q7. How does auto-offer work?
1. When an application arrives, find every lender with auto-offer turned on whose general
   **and** auto-offer criteria match, and whose preset terms are complete.
2. Pick up to *N* of them (3–8, default 5) with a **weighted random draw without
   replacement**.
3. Schedule their offers **staggered**: 30 seconds, then 1, 2, 3, 5 minutes and so on.
4. A background worker sends each offer when it's due, **re-checking everything first**:
   the application may have closed, or the lender may have switched auto-offer off.

### Q8. Why a random draw instead of "best rate first"?
It's a business decision I implemented: fair exposure for every participating lender, with
weights as a lever, and no single lender winning every application. It doesn't hurt the
borrower, because they still see and compare all offers.

```ts
// Simplified weighted draw without replacement
function pick<T extends { weight: number }>(pool: T[], n: number): T[] {
  const chosen: T[] = [];
  const left = [...pool];
  while (chosen.length < n && left.length) {
    let r = Math.random() * left.reduce((s, x) => s + x.weight, 0);
    const i = left.findIndex(x => (r -= x.weight) < 0);
    chosen.push(left.splice(i === -1 ? left.length - 1 : i, 1)[0]);
  }
  return chosen;
}
```

### Q9. Why stagger the auto-offers?
Two reasons. Five WhatsApp messages in the same second feels like spam. And if every offer
went out at once, the same lenders would always appear "first". Spreading them out fixes
both.

### Q10. Why copy borrower details onto each offer?
An offer is a **record** of what was offered to whom. If the borrower later edits their
profile, the offer, the invoice and the audit trail must still show the original values.
That's a snapshot: deliberately duplicated, never updated.

---

## Concurrency

### Q11. A borrower taps "accept" on two offers at almost the same time. What happens?
Accepting runs as one database function that:
1. **locks** the application row (`SELECT … FOR UPDATE`);
2. checks the application is still waiting for a decision;
3. marks the chosen offer accepted and **closes every other open offer**;
4. writes an audit record.

The second request waits for the lock, then sees the application is no longer waiting and
fails cleanly. There can never be two accepted offers.

```sql
-- Simplified
select status into v_status from applications where id = p_app for update;
if v_status <> 'OFFERS_OPEN' then raise exception 'Application already decided'; end if;
update offers set status = 'ACCEPTED' where id = p_offer and application_id = p_app;
update offers set status = 'EXPIRED'  where application_id = p_app and id <> p_offer and status = 'PENDING';
update applications set status = 'ACCEPTED' where id = p_app;
```

### Q12. Why put that logic in the database instead of the API?
The database client used by the API talks to the database over HTTP, **one statement per
call**, so the API can't hold a multi-statement transaction open. A database function runs
as one transaction and can take locks. "Check, change, audit" then happens all-or-nothing.
It also means the rule can't be bypassed by any other code path.

### Q13. What stops one lender sending two offers on the same application?
A **unique constraint** on (lender, application). Code checks are good for friendly error
messages, but only a constraint holds under a double click.

### Q14. Tell me about a race condition you actually fixed.
The cap on "new offer" messages per borrower per hour. The first version read "how many
have we sent this hour?", then sent, then recorded the send. Five offers arriving together
all read **0**, so five messages went out. I replaced it with one atomic database
operation, "check the count and claim a slot", under a lock scoped to that borrower and
application. If that check fails for any reason, **no message is sent** (fail closed); the
offer is still visible in the app, so nothing is lost.

---

## Identity & Singpass

### Q15. How does the Singpass integration work?
Singpass is an **OpenID Connect** provider. The flow is Authorization Code with **PKCE**:
1. The backend creates a random verifier, a nonce and a state value, and sends the user to
   Singpass.
2. The user approves in the Singpass app; Singpass redirects back with a one-time code.
3. The backend exchanges the code for tokens, proving who we are with a **signed JWT**
   (a private-key client assertion) instead of a shared secret.
4. It verifies the ID token against Singpass's published keys (issuer, audience, nonce).
5. Personal data arrives **encrypted to our public key**; we decrypt it and verify
   Singpass's signature inside.

### Q16. Why sign a JWT instead of using a client secret?
A shared secret has to live on both sides and can leak. With a private key, only we hold
it, and Singpass checks our signature with the public key we publish. Rotating it just
means publishing a new public key.

### Q17. The form shows "verified by Singpass" fields. How do you stop someone faking them?
The browser's label is never trusted. After Singpass, the server stores its own copy of
the data and gives the browser a **server-signed proof**. On submission, the server checks
the proof, then compares each "verified" field with its stored copy. Anything that doesn't
match is replaced with the stored value or downgraded to "entered manually". A lender can
only ever see "verified" on data Singpass actually returned.

### Q18. How is personal data protected in the database?
Identity fields and two-factor secrets are encrypted **inside the application** with
AES-256-GCM: a random IV for every value, and authenticated, so tampering is detected.
That's on top of the provider's disk encryption. Disk encryption only protects a stolen
disk. Application encryption also protects a leaked backup or someone browsing the database
console. The API won't start in production without the key, and the key is backed up
separately from the database, or restored backups would be unreadable.

---

## Sessions & security

### Q19. How do sessions work?
- **Access token:** a JWT that lasts 15 minutes and carries the user, role and token type.
- **Refresh token:** lasts 30 days, is **rotated on every use**, and is recorded on the
  server so it can be revoked.
- **Reuse detection:** if an already-used refresh token appears again, a copy was probably
  stolen, so the whole session family is revoked. A short grace window covers several tabs
  refreshing at once.
- **Logout** revokes on the server. Every request re-checks that the account is still
  active.
- **Two-factor:** lender admins use TOTP. A correct password only gives a short-lived
  "challenge" token, which must be exchanged together with a valid code for a session.

### Q20. Tell me about a security bug you found.
Every token the API issued was signed with the same secret, and the verifier checked only
the signature and expiry, not **what kind** of token it was. In principle, a short-lived
token meant for one step could have been accepted where a full session was expected. Refresh
tokens also never expired.

The fix:
- an explicit **type** on every token, validated with a strict schema, algorithm pinned;
- a **separate signing key per token kind**, so a token for one purpose can't even verify
  as another;
- ownership checks that **fail closed** (missing user ID = deny);
- expiring, rotating, revocable refresh tokens;
- tests that try every *other* token type against each verifier and expect rejection.

The deploy logged everyone out once, on purpose: any old tokens stopped working.

**What I learned:** write tests for "this must be rejected", not only for the happy path.

### Q21. Authentication vs authorisation here?
**Authentication** is who you are: tokens and two-factor. **Authorisation** is what you can
touch, checked on the server for every request: your role, whether the record is yours,
and for lender staff, whether it belongs to *your* company. The most important state
changes check again inside the database. The database itself refuses all direct client
access.

### Q22. Map the design to the OWASP Top 10.
- **Broken access control:** typed tokens, fail-closed ownership checks, lender scoping,
  file-ownership checks.
- **Cryptographic failures:** AES-GCM at rest; only hashes stored for codes and links.
- **Injection:** parameterised queries and typed database function parameters.
- **Insecure design:** atomic state changes, the legal caps in the database.
- **Identification & authentication failures:** rotation, reuse detection, two-factor.
- **Software & data integrity failures:** verified webhook signatures.
- **Security logging failures:** audit and message logs.

---

## Messaging

### Q23. Why WhatsApp, and why go direct to Meta?
In Singapore almost everyone uses WhatsApp, and it's cheaper than SMS. Going **direct** to
Meta's Cloud API instead of through a reseller means lower cost per message and one less
vendor. The cost is building logging, retries and the reply inbox myself.

Rules worth knowing: starting a conversation needs a **pre-approved template**; templates are
categorised (Utility, Authentication, Marketing), which changes price; free-form replies are
allowed only within 24 hours of the user's last message.

### Q24. Why not just put a link to the offer in the WhatsApp message?
A permanent link in a chat works like a password that gets forwarded and screenshotted.
Instead each message carries a **single-use, short-lived magic link**. Only its hash is
stored, and redeeming it is atomic, so two taps racing can't both use it.

### Q25. How do you make sure an incoming webhook really came from Meta?
Meta signs each delivery with an **HMAC** of the raw body. The API verifies that signature
before doing anything, returns 200 quickly, and **deduplicates by message ID**, because Meta
retries deliveries.

---

## Documents & AI

### Q26. How does document redaction work?
1. Uploads go to **private** storage; every view uses a short-lived signed link.
2. Each upload becomes a job in a redaction queue. A worker claims a job with an
   optimistic-concurrency update, so two workers never process the same file.
3. **PDFs:** each page is rendered to an image. If the page has a usable text layer, it's
   used; if it's a scan, **OCR** (Tesseract) reads it.
4. **Matching:** fuzzy matching that tolerates OCR mix-ups (O/0, I/1, S/5, B/8),
   masked-ID formats, and **label-based** detection ("Date of Birth:", "Address").
5. Black boxes are painted and the document is **rebuilt from the images**.
6. If the borrower's name can't be found at all, the file goes to **human review** instead
   of to the lender.

### Q27. Why rebuild the document from images instead of drawing black boxes on the PDF?
A box drawn on top of a PDF leaves the text underneath. Anyone can copy-paste it out. This
is the classic redaction failure. Rebuilding from images means no hidden text or metadata
survives. The cost is larger files and no text search, which lenders don't need.

### Q28. How does the help assistant avoid making things up?
- **Exact answers first:** greetings and loan estimates use plain maths, no AI.
- **Questions about your own account** ("any offers?") are answered from the database,
  scoped to the signed-in user. The AI never sees anyone's account data.
- **Hybrid search** (vector similarity + keyword search, merged with reciprocal rank
  fusion) finds the relevant FAQ entries. A near-exact match returns the **approved answer
  word for word**.
- Otherwise a small, cheap model answers **only from those sources**, at low temperature.
- **A check in code:** every number in the answer must appear in the sources or the user's
  own messages, and promise words ("guaranteed approval") are blocked. A failed answer
  becomes "please contact us".
- Past assistant replies are **signed**, so a user can't plant fake "the bot said you're
  approved" messages in the chat history.

---

## Scale & reliability

### Q29. What breaks first at 10× the traffic?
1. **Message throughput.** WhatsApp has per-number rate limits. Sends today are direct API
   calls; at 10× I'd move them to a **durable queue** (an outbox table) with workers,
   retries with exponential backoff and jitter, a dead-letter list, and an idempotency key
   per message.
2. **Auto-offers.** Up to 5 per application; a single worker falls behind. Parallel workers
   claiming jobs with `FOR UPDATE SKIP LOCKED`.
3. **OCR.** It's CPU-heavy and shares the API's machine. It should be a separate worker
   service that scales on its own.
4. **The database** is fine with the right indexes; large admin tables would move to
   keyset pagination.

### Q30. The API runs on several instances. Don't background jobs run on every one?
They would, so each job that sends messages or bills takes a **lease lock** in the
database first. Only the holder runs; the lease expires on its own if that instance dies.
If the lock can't be checked (database down), the job is **skipped**, because a skipped
reminder is better than a duplicate invoice. Jobs that message users or write billing data
also launch in **dry-run** mode, logging what they *would* do, until someone has checked
the output. A blank setting always means "safe".

```ts
// Simplified
const run = await withLease('monthly-invoices', 10 * MINUTE, () => issueInvoices());
if (!run.ran) log('Another instance is already running this job');
```

### Q31. What happens when each outside service goes down?

| Down | What happens |
|---|---|
| Singpass | Clear message; the borrower can still apply by hand |
| WhatsApp | The action still succeeds; the send is logged as failed; everything is visible in the app |
| AI model | Fallback model → FAQ match → "please contact us" |
| Database | Everything stops; managed backups and point-in-time recovery |

---

## Judgement

### Q32. What's the weakest part, honestly?
- **Messaging isn't on a durable queue yet.** It's fine at current volume, but a failed
  send is logged rather than retried.
- **Tests focus on the riskiest pure logic** (token validation, Singpass reconciliation,
  redaction matching, the AI answer check). The next step is integration tests against a
  real local database and concurrency tests that fire parallel requests.
- **OCR shares a machine with the API.**

### Q33. What would you do differently from day one?
1. Typed, rotating, revocable sessions in httpOnly cookies from the start.
2. One durable outbox for every message and scheduled offer.
3. Scheduling and OCR outside the API.
4. Every multi-table write in a database function, with a constraint behind every rule.
5. Integration, concurrency and "this must be rejected" tests early.

### Q34. What are you most proud of?
That the system can be trusted by **both** sides. Lenders can trust "verified" data because
the browser can't forge it. Borrowers can trust that their payslip won't leak their name
because redaction rebuilds the file and falls back to a human. And nobody, including a
future bug, can write an illegal offer, because the rule lives in the database.
