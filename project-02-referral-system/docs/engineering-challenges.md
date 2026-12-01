# Engineering Challenges

[← Back to case study](../README.md)

Five problems in depth: what made each one hard, what I did, and what I considered instead.

---

## 1. Anonymous until accepted

**Why it matters.** The platform earns a fee only when a loan goes through it. If a lender
can identify a borrower from the application, they can call them directly and skip the
platform. Borrowers, for their part, don't want their name and ID spread across many
lenders.

**What lenders get instead of a name:** application number, age, income, employment,
general area, whether data is Singpass-verified, and **redacted** documents.

**Redaction in detail.**
- Payslips and credit reports come in every format: real PDFs, scanned PDFs, phone photos,
  screenshots.
- Each page is turned into an image. If the page has a usable text layer, that's used for
  word positions; otherwise **OCR** reads it. Images are cleaned first (greyscale, upscaled
  if small, table lines removed).
- What to hide is found three ways:
  1. **Known values** (the borrower's own name, ID, phone, email, address) with fuzzy
     matching that tolerates OCR confusions such as O/0, I/1, S/5, B/8 and one-character
     errors;
  2. **Patterns** such as masked ID numbers;
  3. **Labels** ("Date of Birth:", "Address", "Ref No") using line and table-cell layout
     to find the value next to the label.
- Boxes are painted on the images, and the document is **rebuilt from the images**.
- If the borrower's name isn't found anywhere, that's a sign OCR failed, so the file goes
  to **human review**, not to lenders.
- Each output records its **rules version**; when rules improve, old files are redone.

**Trade-off I chose:** false negatives (a leaked name) are far worse than false positives
(an extra box). Financial figures are deliberately left visible; lenders need them.

**Alternatives considered:** drawing boxes on the PDF (leaves recoverable text); a cloud
document AI (cost, and sending identity documents to another processor).

---

## 2. Race conditions

**The risk.** Several people act on the same application at once: the borrower, several
lenders, background workers.

| Scenario | What would go wrong | Guard |
|---|---|---|
| Borrower accepts two offers in quick succession | Two accepted offers | Row lock + status check inside the accept function |
| Borrower accepts while the lender withdraws | Accepted offer that no longer exists | Same lock; second action sees the new state |
| Lender double-clicks "send offer" | Two offers from one lender | Unique constraint (lender, application) |
| Two workers pick up the same redaction job | Duplicate work, conflicting files | Optimistic claim: update only if still *pending* |
| Two instances run the invoice job | Double billing | Lease lock per job, fail closed |

**Why database functions.** The database client the API uses sends one statement per HTTP
call, so it can't hold a transaction open across statements. Putting "lock, check, change,
audit" into one function makes it one transaction.

---

## 3. The message-cap race

**Goal:** a borrower shouldn't get more than a few "new offer" messages per hour per
application.

**First version:**
```
count = messages sent in the last hour
if count < cap: send; record send
```
Five auto-offers landing together all read `count = 0`. Five messages went out.

**Fix:** "check and claim" became one atomic operation in the database under a lock scoped
to that borrower and application. Only a caller that **claims a slot** sends. If the claim
itself errors, the message is skipped (fail closed). The offer still appears in the app, so
the borrower loses nothing.

**Together with staggering** (30 s, 1, 2, 3, 5 min), borrowers now get a steady trickle
instead of a burst.

**Lesson:** any "read, decide, write" across concurrent callers is a race unless the read
and write are one atomic step.

---

## 4. Verified data the browser can't fake

**The risk.** The form labels fields as *verified by Singpass*. The form runs in the
user's browser, which they control.

**Design:**
1. After Singpass, the server stores its own **encrypted copy** of what Singpass returned.
2. It gives the browser a short-lived **server-signed proof** tying that copy to this
   application session.
3. On submit, the server checks the proof, then compares **each** field marked verified
   with its stored copy.
4. A mismatch is replaced with the stored value, or downgraded to *entered manually*.

**Result:** lenders see *verified* only on data Singpass actually returned.

**Related:** one Singpass identity can link to only one account (database constraint). If
someone tries again, they're told an account exists and shown a masked email to recognise.

---

## 5. Token type confusion

**What I found.** The API issued several kinds of tokens: access, refresh, a two-factor
"challenge" token, a Singpass proof, a link token for offers. All were signed with the
same secret, and the verifier checked only signature and expiry. So a token of one kind
could in principle be presented as another; for example, the short-lived token issued
*between* the password and the two-factor code. Refresh tokens also never expired and
couldn't be revoked.

**Fix:**
- every token carries an explicit **type**, validated with a strict schema; the algorithm
  is pinned;
- **one signing key per token kind**, so a token for one purpose can't verify as another
  even if its claims are edited;
- ownership checks **fail closed**;
- refresh tokens that **expire, rotate on each use, are stored server-side, and can be
  revoked**, with reuse detection;
- unit tests that throw every wrong token type at each verifier.

The deploy logged everyone out once, intentionally.

**Lessons:** type and audience claims matter; separate keys per purpose; test the
rejections, not just the happy path.
