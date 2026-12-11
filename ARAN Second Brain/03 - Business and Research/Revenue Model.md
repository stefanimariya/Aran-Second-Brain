---
status: confirmed
updated: 2026-12-09
tags: [aran]
---
# Revenue Model

Current policy: 6 November 2026 commission-only specification, reconfirmed 9 December. Charge only completed, paid commercial jobs, on final eligible labor; genuine separately itemized materials excluded.

| Labor portion (LKR) | Rate |
|---|---:|
| First 10,000 | 10% |
| Next 40,000 | 15% |
| Above 50,000 | 20% |
| Materials and humanitarian assistance | 0% |

`fee = min(L,10000)*0.10 + min(max(L-10000,0),40000)*0.15 + max(L-50000,0)*0.20`

| Labor | Materials | Fee | Provider entitlement before costs |
|---:|---:|---:|---:|
| 5,000 | 0 | 500 | 4,500 |
| 10,000 | 0 | 1,000 | 9,000 |
| 50,000 | 0 | 7,000 | 43,000 |
| 60,000 | 0 | 9,000 | 51,000 |
| 100,000 | 0 | 17,000 | 83,000 |
| 15,000 | 35,000 | 1,750 | 48,250 |

Separate job completion, customer payment, fee due and fee collected. Cash job: 5,000 labor paid directly to provider means 500 due, 0 collected until settlement. No subscriptions, paid listings or sponsorship. SOS, donors, NGOs, volunteers and aid always free. Server-side validation, policy version, integer minor units and idempotent ledger recommended. Refunds, tax/extra charges, rounding and real settlement policy need approval. Demo payments must be labeled simulated; gateway live status unverified.

Full formula, Dart sample, fixtures and ledger specification: [[HelpLink_LK_Commission_Only_Revenue_Model]] (original source). [[Decision History]] · [[Testing]]
