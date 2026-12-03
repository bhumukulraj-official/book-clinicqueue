# Cost — ClinicQueue

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹28,000
- Total in paise for payment APIs: 2800000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,600 | 560000 |
| Implement the approved pilot workflow | ₹15,400 | 1540000 |
| Acceptance tests and defect corrections | ₹4,200 | 420000 |
| Deployment instructions and handover | ₹2,800 | 280000 |
| **Total** | **₹28,000** | **2800000** |

## Payment schedule
- Advance, on accepted quote: ₹14,000 (1400000 paise)
- Final, on the agreed review gate: ₹14,000 (1400000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Clinical diagnosis, hospital integrations, guaranteed ten-minute estimates. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| CQ-01 token prefix/reset/sequence/open-close/duplicate rule | Client clinic owner | Open — blocker | M1; blocks token issue |
| CQ-02 call/skip/recall/finish/counters/concurrency | Client clinic owner | Open — blocker | M1; blocks reception |
| CQ-03 public fields/ETA/reconnect/stale display | Client clinic owner + Studio lead | Open — blocker | M1; blocks display/notification |
| CQ-04 WhatsApp provider/template/consent/sender/webhook | Client owner + provider | Open — blocker | M1; blocks notification |
| CQ-05 reception roles, queue fixture, acceptance signatory and retention | Client owner | Open — blocker | M2/M3; blocks acceptance |
| CQ-06 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
