# Glossary

[← Back to case study](../README.md)

Plain-language definitions of the terms used in this case study.

| Term | Meaning |
|---|---|
| **Referral fee** | The platform's income: a percentage of each loan a lender pays out to a borrower the platform referred. |
| **Licensed moneylender** | A company licensed in Singapore to make personal loans, with legal limits on what it can charge. |
| **Disbursed** | The loan money has actually been paid to the borrower. |
| **Singpass** | Singapore's national digital identity. People log in with an app on their phone. |
| **Myinfo** | The Singpass service that, with the person's consent, shares government-held data (income history, employer, address) with an app. |
| **NRIC** | Singapore's national identity card number. |
| **CPF** | Singapore's mandatory retirement savings scheme; employer contributions are a good proof of income. |
| **PDPA** | Singapore's Personal Data Protection Act. |
| **OpenID Connect (OIDC)** | A standard way for an app to let a trusted provider (here Singpass) confirm who a user is. |
| **PKCE** | An add-on to the login flow that makes a stolen one-time code useless to anyone but the browser that started the login. |
| **JWT** | A JSON Web Token: a small, signed piece of data the server can check without a database lookup. |
| **Access / refresh token** | A short-lived pass for each request, and a longer-lived one used only to get new short-lived passes. |
| **Rotation / reuse detection** | Each refresh token works once. If a used one shows up again, someone probably copied it, so the whole session is cancelled. |
| **TOTP / 2FA** | The 6-digit codes from an authenticator app; a second proof besides the password. |
| **HMAC** | A signature made with a secret key, used to prove a message wasn't forged or changed. |
| **Webhook** | A call another service makes *into* our system to tell us something happened (e.g. a WhatsApp reply). |
| **Magic link** | A link that signs you in or opens something without a password. Here: single-use and short-lived. |
| **AES-256-GCM** | A strong encryption method that also detects tampering. |
| **Transaction** | A group of database changes that all happen, or none do. |
| **Row lock** (`SELECT … FOR UPDATE`) | Makes other changes to a record wait until the current one is finished. |
| **Unique constraint** | A database rule that refuses duplicates, e.g. two offers from the same lender on one application. |
| **Race condition** | A bug that happens only when two things run at the same moment and interfere. |
| **Fail closed** | When a safety check can't run, refuse instead of allowing. |
| **Idempotent** | Doing it twice has the same effect as doing it once. |
| **Lease lock** | A time-limited "I'm running this" marker, so only one server runs a job; it expires on its own if that server dies. |
| **Dry-run** | A mode where a job only logs what it would do, without doing it. |
| **Outbox / queue** | A table of "things to send" processed by workers, so nothing is lost if a send fails. |
| **OCR** | Optical character recognition: reading text from an image. |
| **Redaction** | Permanently removing sensitive text from a document. |
| **Rasterise** | Turn a page into a flat image, so no hidden text remains. |
| **RAG** | Retrieval-augmented generation: look up relevant approved content first, then let the AI answer only from it. |
| **Embedding / vector search** | Turning text into numbers so you can find text with similar *meaning*. |
| **Hybrid search** | Combining meaning-based search with keyword search. |
| **CDN** | A network of servers that delivers static files from near the user. |
| **Cloud Run** | Google's service for running containers that scale up and down automatically. |
| **CI/CD** | Automatic checks and deployments every time code is pushed. |
