# Design Decisions & Trade-offs

[← Back to case study](../README.md)

Every choice below had a cost. This page says what I chose, why, and what it cost.

---

### 1. Managed Postgres (Supabase) instead of a document database
**Why:** the data is relational (borrowers → applications → offers → appointments →
invoices) and the rules are relational too ("one offer per lender per application").
Postgres gives constraints, row locks, transactions, partial unique indexes, vector search
and full-text search in one place. Supabase adds auth and storage, which is fast for a small
team.
**Cost:** the client library can't run multi-statement transactions (hence database
functions), some vendor lock-in, and one service everything depends on.

### 2. State changes as database functions
**Why:** atomic "lock → check → change → audit", and rules nobody can bypass.
**Cost:** business logic split between TypeScript and SQL. The risk is the two drifting
apart. I learned this the hard way: after dropping a column, one function still read it.
Now I search database functions as well as application code when changing the schema, and
keep **one** definition of rules like lender matching.

### 3. From JSON columns to typed tables
**Why:** offer terms and criteria started as JSON blobs. Typed columns gave constraints,
indexes for the matching filters, simpler queries and partial updates.
**Cost:** a careful migration (expand → backfill → switch → contract).

### 4. A separate API instead of the browser talking to the database
**Why:** secrets (Singpass keys, WhatsApp token, encryption key) must stay on a server, and
rules like "hide identity until acceptance" and "verified fields can't be forged" need a
trusted layer. Row-level security alone can't express them cleanly.
**Cost:** one more service to run.

### 5. Static frontend on a CDN
**Why:** cheap, fast, nothing to keep alive.
**Cost:** no server-side rendering of authenticated pages, and API calls cross origins, so
session handling needs more care (short-lived access tokens, rotating refresh tokens, and
moving the refresh token into an httpOnly cookie).

### 6. WhatsApp direct to Meta
**Why:** the channel borrowers read; cheaper than SMS; no reseller margin.
**Cost:** I built the logging, the reply inbox, the message cap and the webhook handling
myself, and template wording has to fit Meta's categories. One lender reminder was
classified as *Marketing* because it sounded like engagement; it was reworded to point at a
specific transaction.

### 7. Notifications don't block the user's action
**Why:** accepting an offer shouldn't fail because WhatsApp is slow.
**Cost:** a failed send is logged, not retried. The next step is a durable outbox queue.

### 8. Background jobs inside the API, with lease locks
**Why:** the quickest working option, with no extra infrastructure. Lease locks stop
duplicates when several instances run.
**Cost:** needs an always-on instance, and jobs share CPU with requests. Long-term: a
managed scheduler and separate workers.

### 9. Auto-offer as a weighted lottery
**Why:** fair exposure for lenders, a tunable lever for the business, no "winner takes
all".
**Cost:** harder to explain than "best rate first". The borrower still sees every offer,
so they aren't disadvantaged.

### 10. Redaction by rasterising
**Why:** the only way to guarantee no hidden text survives.
**Cost:** bigger files, no text search, CPU-heavy OCR.

### 11. Help assistant: retrieval, not fine-tuning
**Why:** FAQ content changes often; retrieval picks up changes immediately, can return the
approved wording verbatim, and is cheap. A deterministic number check is cheaper and more
predictable than a second "judge" model.
**Cost:** the check can't catch a wrong statement that contains no numbers. That's covered
by logging and review.

### 12. Dry-run by default
**Why:** a job that messages users or writes invoices can do real damage if it misfires.
Shipping it in log-only mode and switching it on after checking the output is cheap
insurance. After a deploy-config issue silently changed a job's mode, I made "blank" always
mean "safe".
**Cost:** one more step for each new job.
