# Anscom — Software Engineering Portfolio 2026

Case studies of production systems I have designed and built. For each project I describe the
problem, the architecture, what I personally built, and the engineering decisions behind it.

> Most of this work was done for employers or clients, so the source code is not public.
> These pages are sanitised write-ups with illustrative mock-ups. See [DISCLAIMER.md](DISCLAIMER.md).

---

## Projects

| # | Project | Summary | Stack |
|---|---|---|---|
| 01 | [**Multi-Outlet Inventory & Procurement System**](project-01-inventory-system/) | Production inventory platform for a multi-outlet retail business: batch and expiry tracking, purchasing, warehouse-to-outlet stock requests, stocktakes and discrepancy resolution. Built solo, in daily use. | TypeScript · React · Node.js/Express · Firestore · Google Cloud Run |
| 02 | [**Referral System**](project-02-referral-system/) | Loan referral marketplace: one application is referred to every licensed lender it matches; lenders send offers (manual or automatic), the borrower accepts one and checks in at the office. Verified Singpass data, anonymity until acceptance, automatic document redaction, WhatsApp notifications. | TypeScript · Next.js · Node.js/Express · PostgreSQL (Supabase) · Google Cloud Run |

*More projects will be added.*

---

### 01 · Multi-Outlet Inventory & Procurement System

[![Inventory system: animated stock request walkthrough](project-01-inventory-system/images/stock-request-flow.gif)](project-01-inventory-system/)

The warehouse would say *"we sent 5"* and the outlet would say *"we received 4"*, and nobody
could prove where the missing item went. I built a system where every handover (packed,
dispatched, received) is recorded, and every gap has to have a reason before it can be closed.

- **Role:** sole engineer, from requirements to production support
- **Impact:** used daily by ~30 staff · delivery disputes eliminated · PO entry 4 min → 1.5 min ·
  product page database reads 100 → 4
- **Scale:** ~180k lines of TypeScript · ~130 REST endpoints · 7 user roles · 500+ commits in 7 months
- **Highlights:** transactional stock reservations · in-transit and partial deliveries ·
  stocktake variance control · on-device OCR purchase-order import · layered access control

**[Read the case study →](project-01-inventory-system/)** ·
[Technical Q&A](project-01-inventory-system/docs/technical-qa.md) ·
[Architecture](project-01-inventory-system/docs/architecture.md) ·
[Design decisions](project-01-inventory-system/docs/design-decisions.md)

---

### 02 · Referral System

[![Referral system: animated walkthrough of the referral journey](project-02-referral-system/images/referral-flow.gif)](project-02-referral-system/)

Borrowers used to visit lender after lender and hand each one their full details before
seeing a single offer. I built a marketplace where a borrower applies **once**, every
licensed lender whose rules fit sees the application **without the borrower's identity**,
and offers come to the borrower. The platform earns a referral fee on each loan paid out.

- **Role:** sole engineer, from data model and API to three portals, integrations, security and CI/CD
- **Scale:** ~100k lines of TypeScript and SQL · ~145 REST endpoints · 3 portals (borrower,
  lender, admin) · ~45 database migrations · ~100 commits in 4 months
- **Highlights:** Singpass (OIDC + PKCE) verified data the browser can't fake · legal fee caps
  enforced in the database · atomic, lock-based state changes · automatic document redaction
  with OCR · auto-offers with a weighted draw · WhatsApp notifications · RAG help assistant

**[Read the case study →](project-02-referral-system/)** ·
[Requirements](project-02-referral-system/docs/requirements.md) ·
[Technical Q&A](project-02-referral-system/docs/technical-qa.md) ·
[Architecture](project-02-referral-system/docs/architecture.md)

---

## How each case study is organised

Every project folder follows the same layout:

```
project-XX-name/
├── README.md        Overview · Tech stack · Architecture · Key contributions · Engineering challenges
├── docs/            Deeper write-ups: architecture, decisions & trade-offs, lessons learned
└── images/          Illustrative mock-ups (sample data, watermarked)
```
