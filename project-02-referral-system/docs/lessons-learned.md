# Lessons Learned

[← Back to case study](../README.md)

## What worked

- **Putting rules in the database.** Legal caps, "one offer per lender" and state changes
  live where they can't be bypassed. Several potential bugs were stopped there instead of
  reaching users.
- **Never trusting the browser.** Server-signed proofs and field-by-field reconciliation
  mean "verified" means something.
- **Fail closed.** When a check can't run (a lock, an ownership lookup, a message cap), the
  answer is "no". It's always been the cheaper mistake.
- **Dry-run first.** Every risky job was watched in log-only mode before going live.
- **Exact answers before AI.** Most assistant questions never reach the model, which keeps
  cost down and answers right.

## What I'd do differently

1. **Typed, separately-signed, revocable tokens from day one.** Fixing token design later
   meant logging everyone out.
2. **A durable outbox for all messages from the start.** Retrofitting retries and
   idempotency is harder than starting with them.
3. **A constraint behind every rule.** Any check done in code ("one active application per
   borrower") should also be a database constraint, because code checks race.
4. **Integration and concurrency tests early.** Unit tests caught logic bugs; the races
   were found by thinking, not by tests. Firing N parallel requests and asserting the rule
   holds should be standard.
5. **One definition of each rule.** Lender matching existed in two places for a while, and
   they drifted.

## What's next

| Next step | Why |
|---|---|
| Outbox queue for messages and auto-offers, with retries, backoff, dead letters | Nothing lost on restart; ready for 10× volume |
| Delivery receipts from WhatsApp into the message log | "Accepted by the API" isn't "delivered" |
| OCR as a separate worker service | Stop OCR competing with API traffic |
| Managed scheduler instead of in-process pollers | Let the API scale to zero |
| Integration tests against a local Postgres | Test the database functions directly: 4.01% rejected, double accept fails, 4th reschedule fails |
| Labelled evaluation set for redaction | Measure recall per field type, not just "looks right" |
| Data-retention jobs | Keep personal data only as long as the purpose needs (PDPA) |
