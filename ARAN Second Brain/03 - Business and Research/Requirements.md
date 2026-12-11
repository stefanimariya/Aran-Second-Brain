---
status: reference
updated: 2026-12-09
tags: [aran]
---

---
title: ARAN Requirements
brd_version: "1.5"
source_date: 2026-12-09
status: draft-for-review
tags:
  - aran
  - requirements
  - business-analysis
---

# Requirements

## Document Authority

- Current requirements baseline: ARAN BRD v1.5, 9 December 2026.
- Document ID: OLY-RLK-BRD-001.
- Previous baseline: BRD v1.3, 29 October 2026.
- Revenue authority: Commission-Only Revenue Model, 6 November 2026.
- BRD v1.5 remains a draft for review.
- Implementation, runtime testing and final approval are not verified unless separately recorded.

This is a concise traceability register, not a replacement for the original BRD.

## BO — Business Objectives

| ID | Requirement / latest annotation |
|---|---|
| BO-01 | Structured SOS reporting with urgency and affected-person details. |
| BO-02 | Source-attributed disaster, shelter and evacuation guidance. |
| BO-03 | Accessible Sinhala, Tamil and English interfaces. |
| BO-04 | Traceable free relief requests, donated supplies and fulfilment. |
| BO-05 | Relevant nearby professional discovery and booking responses. |
| BO-06 | Approved prices, recorded completion and separate payment and commission states. |
| BO-07 | Role-based access, privacy, consent and auditable decisions. |

## BR — Business Requirements

| ID | Priority | Requirement / latest annotation |
|---|---|---|
| BR-01 | P1 | Separate commercial and humanitarian workflows, permissions and finances. |
| BR-02 | P1 | Structured SOS with corrected location and honest delivery state. |
| BR-03 | P1 | Source and verification state for disaster guidance. |
| BR-04 | P1 | Sinhala, Tamil and English emergency access. |
| BR-05 | P1 | Reliable booking, quotation and customer consent. |
| BR-06 | P1 | Restrict sensitive data by ownership, role and purpose. |
| BR-07 | P1 | Separate commission calculated, due, collected and reversed. |
| BR-08 | P2 | Record donated quantities and fulfilment within authorized scope. |
| BR-09 | P2 | Auditable administration, review and complaints. |
| BR-10 | P2 | Low-data and offline SOS with explicit Not sent state. Offline development is on hold. |
| BR-11 | P3 | Future consent-based recovery referrals without automatic data transfer. |
| BR-12 | P1 | Shared account with approved role activation and stable guest quota. |
| BR-13 | P1 | Secure single-use pickup verification bound to assignment and donation. |
| BR-14 | P1 | Authoritative database-backed records and honest test/demo states. |

BR-12 to BR-14 are proposed new identifiers introduced in BRD v1.5.

## FR — Functional Requirements

| ID | Requirement / latest annotation | Master Flow |
|---|---|---|
| FR-01 | Registration, email OTP, login, session management and authorized roles. Actual authentication configuration requires verification. | MF-03–09 |
| FR-02 | SOS category, urgency, affected count, GPS/manual pin, landmark and timestamp. | MF-51 |
| FR-03 | Durable encrypted offline queue, explicit Not sent state and idempotent synchronization — ON HOLD. | MF-52–54 |
| FR-04 | Attributed disaster updates, shelters and safety guidance. | MF-33–35 |
| FR-05 | Location permission, accuracy, correction and provenance. | MF-10, MF-21, MF-51 |
| FR-06 | Relief request, authorized review, donor offers and allocation within approved scope. | MF-36–43, MF-49 |
| FR-07 | Volunteer assignments and pickup verification. New volunteer development and recipient delivery are ON HOLD. | MF-44–49 |
| FR-08 | Provider registration, administrator approval, skills and availability. | MF-11–14 |
| FR-09 | Eligible nearby provider discovery and ranking. | MF-15 |
| FR-10 | Booking, acceptance, rejection, cancellation and notifications. | MF-16–20 |
| FR-11 | Itemized labor, materials and parts with explicit customer approval of revisions. | MF-22–23 |
| FR-12 | Arrival, separate work-start authorization, job progress and customer-confirmed completion. | MF-21, MF-24–26 |
| FR-13 | Booking-linked reviews, complaints and history. | MF-29, MF-31 |
| FR-14 | Progressive labor-only commission after job completion and payment, with separate ledger reconciliation. | MF-27–28 |
| FR-15 | Authorized administration, audit and reports. | MF-30–31, MF-55 |
| FR-16 | Sinhala, Tamil and English critical interfaces. | MF-03, MF-35 |
| FR-17 | RETIRED — optional premium plans removed by the November commission-only policy. | MF-28 |
| FR-18 | Stable guest quota and guest-to-account transition. | MF-06 |
| FR-19 | Secure pickup QR/OTP and atomic quantity verification. | MF-47 |
| FR-20 | Donation centre receipt and humanitarian quantity tracking. | MF-42–43, MF-49 |
| FR-21 | Emergency contacts and account isolation. | MF-50 |
| FR-22 | Separate customer payment status and provider availability release. | MF-14, MF-26–28 |

FR-18 to FR-22 are proposed extensions introduced in BRD v1.5.

FR-17 remains reserved for historical traceability and is not an active requirement.

## NFR — Non-Functional Requirements

| ID | Requirement / latest annotation |
|---|---|
| NFR-01 | TLS, secure credential handling, password hashing and backend authorization. |
| NFR-02 | Purpose-limited data access, account isolation, consent and controlled retention. |
| NFR-03 | Accessible SOS paths, clear states and actionable error messages. |
| NFR-04 | Readable contrast, appropriate touch targets and assistive labels. |
| NFR-05 | Review Sinhala, Tamil and English critical translations. |
| NFR-06 | Proposed target: 95% of ordinary API responses under two seconds on an agreed test network. |
| NFR-07 | Recoverable queues, idempotency and duplicate prevention. Offline queue development is ON HOLD. |
| NFR-08 | Record actor, time and reason for privileged and financial changes. |
| NFR-09 | Modular APIs, indexed data and agreed concurrency/load testing. |
| NFR-10 | Versioned APIs, automated tests, environment configuration and maintainability. |

Performance targets are proposed acceptance targets, not measured results.

## RULE — Business Rules

| ID | Requirement / latest annotation |
|---|---|
| RULE-01 | SOS, donated aid and humanitarian coordination are always free. |
| RULE-02 | Offline SOS remains Not sent until actual server acknowledgement. Acknowledgement is not emergency dispatch. |
| RULE-03 | Verification labels must reflect checks actually completed. |
| RULE-04 | Customer approval is required for quotations and quotation changes. Work-start authorization is a separate operation. |
| RULE-05 | Feedback must link to completed bookings. Disputed jobs may generate complaints. |
| RULE-06 | Progressive commission applies only to final eligible labor of completed and paid NearFix jobs. Separately itemized materials and parts are excluded. |
| RULE-07 | Commission due is not commission collected. Actual settlement must be reconciled. |
| RULE-08 | Donated goods and volunteer time are not platform sales revenue. |
| RULE-09 | No cross-module disclosure of private location or relief data without specific consent. |
| RULE-10 | Cancellation, reassignment, overrides and privileged decisions require actor, time and reason. |
| RULE-11 | One stable guest identity may submit a maximum of three successfully persisted qualifying ordinary requests across applicable modules. Emergency SOS is excluded. |
| RULE-12 | A provider may have only one active accepted booking, including future bookings unless an approved exception exists. Release availability upon confirmed completion. |
| RULE-13 | Pickup and delivery credentials are purpose-specific and cannot substitute for each other. |
| RULE-14 | Donor activation does not require administrator approval. Provider and volunteer operational access requires administrator approval. |

RULE-11 to RULE-14 are proposed traceability identifiers introduced in BRD v1.5.

### Guest Quota Clarification

- Browsing does not consume quota.
- Viewing service providers does not consume quota.
- Failed requests do not consume quota.
- Duplicate submissions do not consume additional quota.
- Switching modules must not reset quota.
- After three qualifying ordinary requests, registration or login is required for additional ordinary requests.
- Emergency SOS must remain accessible.
- Exact ordinary-request eligibility and guest history conversion policy require confirmation.

### Financial Rules

Progressive commission brackets:

| Eligible labor portion | Commission |
|---|---|
| First LKR 10,000 | 10% |
| Next LKR 40,000 | 15% |
| Portion above LKR 50,000 | 20% |
| Separately itemized materials and parts | 0% |
| Humanitarian assistance | 0% |

Maintain separate records for:

- Job completion.
- Customer payment.
- Commission calculated.
- Commission due.
- Commission collected.
- Commission outstanding.
- Commission reversals and adjustments.

No subscriptions, sponsorship revenue, paid listings or humanitarian fees are permitted.

## AC — Acceptance Criteria

All acceptance conditions are untested in this document unless evidence is recorded separately.

| ID | Requirement / latest annotation |
|---|---|
| AC-01 | SOS includes corrected location and affected count. Actual receipt appears only after server acknowledgement. |
| AC-02 | Offline SOS survives restart, remains Not sent and synchronizes idempotently — ON HOLD. |
| AC-03 | Disaster information displays source, verification and publication/expiry state. |
| AC-04 | Critical SOS and guidance screens operate in Sinhala, Tamil and English. |
| AC-05 | Eligible provider discovery and actual booking acceptance/rejection. |
| AC-06 | Itemized quotation, renewed approval for revisions and separate work-start authorization. |
| AC-07 | Completed bookings support reviews; unresolved jobs support complaints. |
| AC-08 | Progressive commission fixtures produce correct results, including materials exclusion. |
| AC-09 | Cash example shows LKR 500 due and LKR 0 collected until actual reconciliation. |
| AC-10 | Approved relief workflow records zero beneficiary fees. Recipient delivery development is ON HOLD. |
| AC-11 | Unauthorized roles cannot access unrelated location, contact, credential or financial data. |
| AC-12 | No guaranteed rescue, route safety, provider safety or provider arrival claims. |
| AC-13 | Guest quota persists across modules, consumes only successful qualifying requests and never blocks SOS. |
| AC-14 | Provider approval and single-active-booking constraints are enforced by the server, including concurrent acceptance. |
| AC-15 | Confirmed completion releases provider availability before payment. Payment and commission remain separate states. |
| AC-16 | Pickup QR or OTP verifies the same assignment only once. Alternative credentials and old reissued credentials are invalidated. |
| AC-17 | Expired, incorrect or unauthorized credentials and duplicate collection are rejected. Quantities are persisted atomically. |
| AC-18 | Centre receipt requires an authorized receiver, never creates a volunteer pickup assignment and does not imply final delivery. |
| AC-19 | Partial fulfilment uses actual delivered quantities. Delivering 30 and 20 units against a request for 100 leaves 50 outstanding. |
| AC-20 | Flutter and Angular display matching authoritative backend records. No fabricated success states. |

AC-13 to AC-20 are proposed acceptance criteria introduced in BRD v1.5.

### AC-08 — Commission Test Fixtures

| Labor (LKR) | Materials (LKR) | Expected Commission (LKR) |
|---:|---:|---:|
| 5,000 | 0 | 500 |
| 10,000 | 0 | 1,000 |
| 15,000 | 35,000 | 1,750 |
| 50,000 | 0 | 7,000 |
| 60,000 | 20,000 | 9,000 |
| 100,000 | 0 | 17,000 |

These are expected calculation results, not executed test results.

## Current Development Priorities

Source: BRD v1.5, MF-71.

1. Pickup QR and OTP integration.
2. NearFix Angular administration.
3. RescueLink Angular administration.
4. Essential integration corrections.
5. Actual provider and customer browser journeys.
6. Approved bug identification and correction.
7. End-to-end testing.
8. Final regression testing.
9. Final owner acceptance.

## Development Currently On Hold

Source: BRD v1.5, MF-72.

- New volunteer registration development.
- Volunteer dashboard development.
- New volunteer assignment development.
- Volunteer transport development.
- Recipient delivery QR and OTP development.
- Offline SOS development.
- Durable offline SOS storage.
- Offline SOS automatic synchronization.
- New emergency SMS functionality.
- Advanced inventory and allocation development.

Preserve existing code and original requirements.

Existing deferred functionality may be inspected and tested where authorized, but deferred development must not resume without separate owner approval.

## Requirement Status Definitions

| Status | Meaning |
|---|---|
| PASS | Verified successful test. |
| FAIL | Test failed to meet the requirement. |
| PARTIAL | Incomplete implementation or verification. |
| BLOCKED | Cannot proceed because of a dependency. |
| NOT TESTED | No executed test evidence. |
| NOT IMPLEMENTED | Functionality not developed. |
| MOCK ONLY | Mock implementation only. |
| SIMULATED | Operation performed using simulation. |
| ON HOLD | Development explicitly deferred. |
| AWAITING APPROVAL | Required approval remains pending. |

Implementation status and testing status must be maintained separately.

Do not claim project completion or production readiness without supporting evidence.

## Requirement Register Summary

| Category | Previous Count | Current Count |
|---|---:|---:|
| Business Objectives | 7 | 7 |
| Business Requirements | 11 | 14 |
| Functional Requirements | 17 | 22 |
| Non-Functional Requirements | 10 | 10 |
| Business Rules | 10 | 14 |
| Acceptance Criteria | 12 | 20 |
| Total | 67 | 87 |

The total includes retired and deferred requirement identifiers.

## Source References

- ARAN BRD v1.5, pages 3–7: Objectives, scope and requirements.
- Pages 8–27: Detailed master workflows.
- Pages 28–29: Business rules and commission model.
- Pages 30–31: Non-functional requirements and security.
- Pages 32–33: Acceptance criteria and measurable targets.
- Pages 43–45: Current priorities and development holds.
- BRD v1.3: Historical requirements baseline.
- Commission-Only Revenue Model, 6 November 2026: Revenue policy authority.

## Related Knowledge

- [[Decision History]]
- [[USPs]]
- [[Testing]]
- [[Source Register]]
- [[Revenue Model]]
- [[Stakeholders]]
