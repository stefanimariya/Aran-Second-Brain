---
status: proposed
updated: 2026-12-09
tags: [aran]
---

---
title: ARAN Database
brd_version: "1.5"
source_date: 2026-12-09
status: logical-design-defined
tags:
  - aran
  - database
  - postgresql
  - supabase
  - entity-framework
  - data-integrity
---

# Database

## Overview

ARAN uses Supabase PostgreSQL as its current documented database direction, with Entity Framework Core providing backend database access.

The database supports shared account functionality, NearFix commercial operations and RescueLink LK humanitarian operations.

Commercial and humanitarian records, permissions and financial information must remain separate.

Current requirements baseline: ARAN BRD v1.5.

Actual database schema, ERD, physical tables, relationships, migrations, hosting configuration and runtime persistence remain unverified.

This note defines logical data requirements and design references, not a verified physical database schema.

## 1. Database Technology

| Component | Current Direction |
|---|---|
| Database platform | Supabase |
| Database engine | PostgreSQL |
| Backend | ASP.NET Core Web API |
| Backend language | C# |
| Data access | Entity Framework Core |
| Client access | Authorized backend APIs |
| Database hosting configuration | Pending verification |
| Migration status | Pending verification |

The earlier project direction used Dart Shelf REST API with PostgreSQL.

BRD v1.5 replaces Dart Shelf with ASP.NET Core Web API and Entity Framework Core and identifies Supabase PostgreSQL as the current database direction.

Actual backend migration completion requires verification.

## 2. Database Access Architecture

Flutter Mobile / Web
→ ASP.NET Core Web API
→ Authentication and Authorization
→ Business Validation
→ Entity Framework Core
→ Supabase PostgreSQL
→ Authoritative API Response

Angular administrator requests follow the same authorized backend architecture.

### Access Rules

- Clients must access application records through authorized server APIs.
- Database access must respect account ownership and permissions.
- Business rules must be enforced on the backend.
- Database credentials must remain protected.
- Actual persisted records must determine frontend status.
- Commercial and humanitarian records must remain separate.

See [[Architecture]] and [[APIs]].

## 3. Logical Database Structure

The following groups describe required application information.

They do not represent confirmed physical schemas or tables.

```mermaid
flowchart TD
    DB["Supabase PostgreSQL"]
    DB --> SH["Shared Account Data"]
    DB --> NF["NearFix Commercial Data"]
    DB --> RL["RescueLink Humanitarian Data"]
    DB --> AU["Audit and Access Records"]

    SH --> U["Accounts and Roles"]
    SH --> G["Guest Identity and Quota"]
    SH --> E["Emergency Contacts"]

    NF --> P["Providers and Service Categories"]
    NF --> B["Bookings and Quotations"]
    NF --> J["Job Lifecycle"]
    NF --> F["Payments and Commission"]
    NF --> R["Reviews and Complaints"]

    RL --> S["SOS and Location"]
    RL --> H["Relief Requests"]
    RL --> D["Donations and Quantities"]
    RL --> Q["Pickup Credentials and Collection"]
    RL --> C["Donation Centre Receipts"]
    RL --> I["Disaster Information and Shelters"]
```

This diagram represents logical data groups only.

Actual relationships and physical table names require inspection.

## 4. Shared Account Data

References: MF-03–09, MF-50.

| Logical Data Group | Required Information |
|---|---|
| Account | Account identity and applicable personal information. |
| Contact verification | Verified email and applicable phone information. |
| Authentication | Secure authentication and applicable session records. |
| Role | Authorized operational role information. |
| Role application | Applicable provider and volunteer approval information. |
| Agreement | Applicable terms, guest and donor acceptance records. |
| Profile | Approved personal and profile information. |
| Language preference | English, Tamil or Sinhala preference. |
| Emergency contacts | Account-owned emergency contact information. |

These are logical data requirements.

### Operational Roles

- Normal User.
- NearFix Provider.
- RescueLink Donor.
- RescueLink Volunteer.
- Administrator.
- Guest.

### Role Integrity

- Role switching must not create duplicate accounts.
- Provider privileges require administrator approval.
- Donor activation requires the approved donor agreement, not administrator approval.
- Volunteer privileges require administrator approval.
- New volunteer development remains on hold.
- Administrator access requires separately authorized credentials.
- Pending and rejected applications must not grant restricted privileges.

Actual account and role relationships require verification.

See [[Shared Features]] and [[Stakeholders]].

## 5. Guest Identity and Quota Data

Reference: MF-06.

Required logical information:

- Stable authorized guest identity.
- Applicable guest agreement acceptance.
- Qualifying ordinary request usage.
- Successfully persisted request references.
- Applicable account conversion information.

### Quota Integrity Rules

- Maximum three successfully persisted qualifying ordinary requests.
- Failed submissions must not consume quota.
- Duplicate submissions must not consume additional quota.
- Browsing must not consume quota.
- Viewing service providers must not consume quota.
- Module switching must not reset quota.
- SOS must never consume ordinary guest quota.
- Essential humanitarian access must remain available.

Quota enforcement and qualifying request persistence must prevent concurrent duplicate consumption.

Exact qualifying request types and guest-to-account history conversion require approved policies.

Related requirements: FR-18, RULE-11, AC-13.

## 6. NearFix Provider Data

References: MF-11–15.

| Logical Data Group | Required Information |
|---|---|
| Provider application | Applicant information and submitted professional details. |
| Approval record | Pending, approved or rejected status and applicable decisions. |
| Provider profile | Authorized professional information. |
| Identity evidence | Protected identity document references. |
| Skills | Approved professional skills. |
| Service category | Applicable service categories. |
| Service coverage | Approved locations and coverage information. |
| Availability | Actual availability and active accepted booking information. |
| Rating information | Applicable verified customer feedback. |
| Labor pricing | Approved service pricing information. |

### Provider Integrity

- Only approved providers may perform restricted provider operations.
- Preserve actual provider approval history.
- Protect identity documents.
- Prevent duplicate provider role creation.
- Provider ranking must follow approved eligibility and ranking policies.

### Booking Availability Constraint

One provider may have only one active accepted booking unless an approved exception exists.

Concurrent booking acceptance must not create conflicting accepted bookings.

The exact database constraint and transaction implementation require verification.

Related requirements: FR-08, FR-22, RULE-12, AC-14.

## 7. NearFix Booking Data

References: MF-16–21.

Required logical information:

- Booking reference.
- Customer account.
- Selected provider.
- Service category.
- Booking type.
- Requested date and time.
- Customer service location.
- Problem description.
- Applicable contact information.
- Optional attachment references.
- Booking creation timestamp.
- Booking acceptance or rejection.
- Cancellation request.
- Applicable cancellation reason.
- Administrator decision where required.
- Arrival confirmation.
- Booking status history.

### Booking Integrity

- Validate customer and provider ownership.
- Preserve actual booking references.
- Prevent duplicate submissions.
- Enforce provider availability.
- Preserve approved booking status changes.
- Protect customer locations and contact information.
- Do not fabricate arrival evidence.
- Clearly distinguish simulated arrival.

Proposed scheduling, cancellation and response timing policies require confirmation where applicable.

See [[NearFix]].

## 8. Quotation and Pricing Data

References: MF-22–23.

### Logical Quotation Information

- Quotation reference.
- Associated commercial booking.
- Provider information.
- Quotation version.
- Approved labor pricing information.
- Itemized labor charges.
- Separately itemized materials.
- Separately itemized replacement parts.
- Applicable quantities.
- Total quoted amount.
- Submission timestamp.
- Customer approval or correction request.
- Approval timestamp.

### Historical Pricing Integrity

- Preserve approved quotation versions.
- Preserve historical service prices.
- Do not overwrite approved pricing history.
- Revised quotations require renewed customer approval.
- Preserve the applicable commission policy version for financial traceability.

Materials and replacement parts must remain separately itemized.

The exact implementation of pricing history and policy versioning remains unverified.

## 9. Job Lifecycle Data

References: MF-24–26.

Required logical information:

- Associated booking.
- Approved quotation reference.
- Work-start authorization request.
- Customer authorization decision.
- Authorization timestamp.
- Actual work-start timestamp.
- Job progress.
- Completion request.
- Customer confirmation.
- Completion timestamp.
- Applicable complaint or dispute record.
- Provider availability release.

### State Separation

The following are separate business events:

- Quotation approved.
- Work authorized.
- Work started.
- Job in progress.
- Provider requests completion.
- Customer confirms completion.
- Provider availability released.
- Customer payment confirmed.

### Completion Integrity

- Provider completion request is not customer-confirmed completion.
- Do not automatically complete jobs because the customer has not responded.
- Release provider availability after customer-confirmed completion or another approved release operation.
- Provider availability must not remain locked solely because payment is pending.
- Preserve the actual job lifecycle history.

Related requirements: FR-12, FR-22, AC-15.

## 10. Commercial Payment Data

References: MF-27–28.

Required logical information:

- Payment reference.
- Associated commercial booking or job.
- Final approved customer amount.
- Eligible labor amount.
- Separately itemized materials and parts.
- Approved payment method.
- Payment status.
- Payment confirmation evidence.
- Applicable transaction reference.
- Payment confirmation timestamp.
- Simulation or sandbox classification.
- Approved adjustment or reversal information.

### Payment Integrity

- Job completion and customer payment are separate states.
- A completed job is not automatically paid.
- Customer payment must reflect actual approved evidence.
- Simulated payments must be clearly labeled.
- Payment records must remain linked to commercial operations only.
- Preserve applicable payment history.
- Prevent duplicate payment recording.

Actual payment gateway, payment verification and settlement configuration remain unverified.

## 11. Commission Ledger

Authority: Commission-Only Revenue Model, 6 November 2026.

Commission applies only to the final eligible labor amount of a completed and paid NearFix job.

| Eligible Labor Portion | Rate |
|---|---|
| First LKR 10,000 | 10% |
| Next LKR 40,000 | 15% |
| Portion above LKR 50,000 | 20% |

Separately itemized materials and replacement parts are excluded.

### Required Logical Ledger Information

- Commission record reference.
- Associated commercial job.
- Associated customer payment.
- Eligible final labor amount.
- Applicable commission policy version.
- Calculated commission amount.
- Commission due.
- Commission collected.
- Commission outstanding.
- Applicable collection reference.
- Applicable settlement timestamp.
- Approved adjustment or reversal reference.
- Relevant audit information.

These are logical record requirements and suggested design fields, not confirmed database columns.

### Commission Integrity

- Calculate commission on the server.
- Assess commission only after actual job completion and payment confirmation.
- Prevent duplicate commission assessment.
- Maintain separate commission due and collected states.
- Preserve applicable financial history.
- Record approved reversals and adjustments.
- Reconcile actual collection.
- Do not treat customer payment as proof of commission collection.

### Commercial Ledger Boundary

The commercial ledger must reference eligible commercial bookings only.

It must not include:

- Emergency SOS.
- Relief requests.
- Donated supplies.
- Volunteer humanitarian work.
- Humanitarian coordination.

No subscriptions, paid listings or sponsorship revenue are permitted under the current commercial model.

See [[Revenue Model]].

## 12. Financial Data Integrity Example

Illustrative financial records:

| Record | Amount (LKR) |
|---|---:|
| Eligible labor | 60,000 |
| Separately itemized materials | 20,000 |
| Customer payment | 80,000 |
| Commission on first 10,000 | 1,000 |
| Commission on next 40,000 | 6,000 |
| Commission on remaining 10,000 | 2,000 |
| Total commission due | 9,000 |

If no commission has been collected:

| Financial State | Amount (LKR) |
|---|---:|
| Customer payment confirmed | 80,000 |
| Commission due | 9,000 |
| Commission collected | 0 |
| Commission outstanding | 9,000 |

The example assumes the job is completed and fully paid.

This is an illustrative calculation, not an actual financial record.

## 13. Suggested Financial Storage Design

The previous Database note proposed:

- Integer minor units for monetary amounts.
- Unique financial record references.
- Idempotent ledger entries.
- Transactional settlement.
- Policy version references.
- Auditable financial adjustments and reversals.

These suggestions remain design references.

They are not confirmed database implementation decisions.

### Suggested Safeguards

- Avoid floating-point monetary calculations.
- Use a consistent approved monetary representation.
- Apply documented rounding rules.
- Protect financial records from duplicate processing.
- Preserve links between payments, commissions and adjustments.
- Use transactions where multiple financial records must update consistently.

Actual monetary data types, currency precision, constraints and transaction boundaries require inspection.

## 14. Emergency SOS Data

References: MF-36–37, MF-51.

Required logical information:

- SOS reference.
- Authorized account or guest identity.
- Emergency category.
- Urgency.
- Affected-person count.
- Applicable description.
- Actual latitude and longitude.
- Location accuracy where available.
- Location capture timestamp.
- Manual location or landmark where applicable.
- Original report timestamp.
- Server acknowledgement.
- Authorized review status.
- Applicable location correction.
- Emergency notification evidence.

Exact approved form fields require verification.

### Emergency Data Integrity

- SOS records must remain separate from commercial operations.
- SOS must remain free.
- SOS must not consume ordinary guest quota.
- SOS must not require donor or volunteer approval.
- SOS must not require payment or pickup credentials.
- AI flags must not automatically reject an SOS.
- Preserve actual server acknowledgement.
- Server acknowledgement does not establish emergency dispatch.
- Notification creation is not proof of delivery.
- Protect emergency locations and sensitive information.

No guaranteed rescue or confirmed live agency participation is claimed.

## 15. Emergency Contact Data

Reference: MF-50.

Required logical information:

- Account ownership.
- Approved contact name.
- Approved phone number.
- Applicable creation and update information.

### Integrity Rules

- Contacts belong to the correct account.
- Unauthorized accounts must not retrieve contacts.
- Adding, editing or removing contacts must not automatically send emergency messages.
- Emergency reporting must remain available without configured contacts.

Related requirement: FR-21.

## 16. Disaster Information and Shelter Data

References: MF-33–35.

| Logical Data Group | Required Information |
|---|---|
| Disaster information | Category, approved content, source and applicable location. |
| Publication information | Publication date, verification and expiry information. |
| Shelter | Approved name, address, coordinates and applicable contact information. |
| Shelter capacity | Approved capacity and availability information where supported. |
| Safety guidance | Approved multilingual safety content. |

### Information Classification

Maintain distinctions between:

- Verified official information.
- Administrator-published information.
- Academic demonstration information.
- Outdated information.

Do not fabricate emergency records, shelter capacity or live disaster information.

Actual external feeds and institutional data integration remain unconfirmed.

## 17. Relief Request Data

References: MF-36–38, MF-49.

Required logical information:

- Relief request reference.
- Authorized requesting account.
- Assistance category.
- Approved location information.
- Required supply items.
- Requested quantities.
- Applicable description.
- Authorized review.
- Approved publication status.
- Donor-visible information.
- Current request status.
- Applicable fulfilment records.

### Privacy Rules

- Keep private SOS records separate from donor-visible needs.
- Protect sensitive recipient information.
- Publish only authorized necessary information.
- Do not expose unrelated emergency records.
- Preserve authoritative request history.

Advanced allocation and recipient delivery development remain on hold.

## 18. Donor and Donation Data

References: MF-39–43.

Required logical information:

- Donor account and authorized role.
- Donor agreement.
- Donation reference.
- Associated eligible relief need where applicable.
- Offered supply items.
- Offered quantities.
- Selected donation method.
- Applicable pickup or centre information.
- Donation submission timestamp.
- Donation status.
- Actual collection record.
- Actual centre receipt where applicable.
- Donation history.

### Donation Methods

| Method | Applicable Logical Records |
|---|---|
| Volunteer pickup | Donation, existing authorized assignment, pickup credentials and verified collection. |
| Centre drop-off | Donation, approved centre and authorized receipt. |

### Donation Integrity

- Donor activation does not require administrator approval.
- Donation offered does not mean collected.
- Donation collected does not mean delivered.
- Centre receipt does not mean recipient delivery.
- Centre drop-off must not create a volunteer pickup assignment.
- Donated supplies must not enter the commercial payment or commission ledger.

All humanitarian operations remain free.

## 19. Volunteer and Assignment Data

References: MF-44–46.

Intended logical information:

- Volunteer application.
- Applicable identity evidence.
- Administrator approval.
- Volunteer authorization.
- Existing assignment reference.
- Associated donation.
- Assigned volunteer.
- Assignment acceptance.
- Applicable pickup location.
- Collection status.
- Applicable delivery information.

### Current Development Boundary

New development remains on hold for:

- Volunteer registration.
- Volunteer dashboard.
- Volunteer assignment.
- Volunteer transport.

Existing authorized assignment records may support the current secure pickup verification priority.

If the required assignment infrastructure does not exist, record the blocker.

Do not create unauthorized assignment records or bypass role validation.

## 20. Secure Pickup Credential Data

Reference: MF-47.

Status: CURRENT DEVELOPMENT PRIORITY.

Required logical information:

- Credential record reference.
- Associated donation.
- Authorized assignment.
- Credential purpose.
- Secure verification representation.
- Credential creation timestamp.
- Expiration information.
- Failed verification attempts.
- Reissue information.
- Consumption status.
- Consumption timestamp.
- Associated collection reference.

These are logical requirements, not verified table or column names.

### Previously Reported Credential Policy

| Property | Previously Reported Value |
|---|---|
| Primary method | Secure QR token |
| Alternative method | Six-digit OTP |
| Validity | Five minutes |
| Failed attempts | Five |
| Reissue cooldown | Sixty seconds |
| Usage | Single-use |
| Purpose | Pickup only |

Final policy and implementation require confirmation.

### Credential Storage Rules

- Do not store plaintext credential secrets.
- Do not expose credential secrets in logs or audit reports.
- Bind credentials to the correct donation and assignment.
- Validate the authorized assigned volunteer.
- Prevent expired credential use.
- Prevent credential reuse.
- Invalidate the alternative credential after successful verification.
- Invalidate previous credentials after reissue.
- Keep pickup and delivery credentials separate.

### Atomic Collection Requirement

Credential consumption and collection quantity persistence must succeed together.

If any validation or persistence operation fails, the system must not produce a partially confirmed collection.

Concurrent QR and OTP verification must not create duplicate collection records.

Related requirements: BR-13, FR-19, RULE-13, AC-16, AC-17.

## 21. Donation Collection Data

References: MF-47, MF-49.

Required logical information:

- Actual collection reference.
- Associated donation.
- Authorized assignment.
- Assigned volunteer.
- Applicable credential reference.
- Actual collected supply items.
- Actual collected quantities.
- Collection confirmation timestamp.
- Authoritative collection status.

### Collection Integrity

- Collection requires successful authorized verification.
- Arrival alone does not establish collection.
- Do not allow unprotected quantity-only collection confirmation.
- Prevent duplicate collection records.
- Preserve actual quantities.
- Collection does not establish recipient delivery.

## 22. Donation Centre Receipt Data

References: MF-42–43.

Required logical information:

- Donation centre reference.
- Approved centre location.
- Associated donation.
- Authorized receiving role.
- Actual received supply items.
- Actual received quantities.
- Receipt reference.
- Receipt timestamp.
- Applicable audit information.

### Receipt Integrity

- Donors must not independently confirm official receipt.
- Only an authorized receiving role may confirm receipt.
- Prevent duplicate receipts.
- Prevent duplicate inventory updates.
- Centre receipt must not be treated as final recipient delivery.
- Receiving-role permissions require confirmation.

Related requirements: FR-20, AC-18.

## 23. Humanitarian Quantity Records

Reference: MF-49.

Maintain separate logical quantities.

| Quantity | Meaning |
|---|---|
| Requested | Supplies required by the relief request. |
| Offered | Supplies proposed by donors. |
| Allocated | Supplies assigned under approved allocation. |
| Collected | Supplies actually verified as collected. |
| Centre-received | Supplies officially received at a donation centre. |
| Delivered | Supplies actually verified as delivered to recipients. |
| Remaining | Outstanding relief requirement. |

### Quantity Integrity Example

| Record | Quantity |
|---|---:|
| Requested | 100 |
| First verified delivery | 30 |
| Second verified delivery | 20 |
| Total verified delivery | 50 |
| Remaining requirement | 50 |
| Fulfilment | 50% |

This is an illustrative requirement example, not an actual donation record.

### Quantity Rules

- Preserve partial fulfilment.
- Prevent duplicate quantity updates.
- Do not count offered supplies as delivered.
- Do not count collected supplies as delivered.
- Do not count centre receipt as recipient delivery.
- Do not automatically close an entire request after one partial delivery.
- Follow approved surplus, allocation and closure policies.

Advanced inventory and allocation development remain on hold.

Related requirement: AC-19.

## 24. Recipient Delivery Data — ON HOLD

Reference: MF-48.

Intended future logical information:

- Authorized delivery reference.
- Associated collection.
- Authorized assignment.
- Recipient authorization.
- Separate delivery credential.
- Actual delivered quantities.
- Delivery confirmation timestamp.
- Applicable fulfilment updates.

### Boundary

- Recipient delivery QR/OTP development remains on hold.
- Pickup credentials cannot verify delivery.
- Delivery credentials cannot verify pickup.
- Do not create fabricated recipient confirmation.
- Do not resume deferred development without owner approval.

## 25. Offline SOS Data — ON HOLD

References: MF-52–54.

Intended future local and server-side information:

- Stable logical submission identifier.
- Authorized account or guest ownership.
- Original emergency information.
- Original timestamp.
- Actual captured coordinates.
- Applicable full Plus Code.
- Local submission status.
- Retry information.
- Server acknowledgement reference.

### Required Safety Rules

- Preserve original incident information.
- Protect locally stored emergency data.
- Maintain account isolation.
- Prevent duplicate server-side submissions.
- Support approved retry and lost-response reconciliation.
- Do not silently discard unresolved reports.
- Display "Not sent" until actual server acknowledgement.

Offline SOS, durable local storage, automatic synchronization and new emergency SMS development remain on hold.

These are future requirements, not confirmed implemented storage structures.

## 26. Audit and Complaint Data

Required logical information:

- Authorized actor.
- Action.
- Timestamp.
- Linked record reference.
- Applicable reason.
- Applicable before-and-after state.
- Approved decision.
- Relevant supporting evidence.

### Applicable Audit Operations

- Provider approval and rejection.
- Volunteer approval and rejection.
- Service pricing changes.
- Exceptional cancellation decisions.
- Complaint review.
- Payment adjustments.
- Commission adjustments and reversals.
- Authorized SOS location correction.
- Relief publication.
- Pickup verification.
- Donation centre receipt.

Preserve appropriate audit history.

Never include passwords, authentication tokens, plaintext OTPs or private API credentials in audit records.

## 27. Transaction and Concurrency Requirements

| Operation | Required Protection |
|---|---|
| Guest request submission | Prevent duplicate quota consumption. |
| Booking acceptance | Prevent conflicting accepted bookings. |
| Quotation approval | Preserve the exact approved version. |
| Job completion | Persist authoritative completion and availability release consistently. |
| Payment recording | Prevent duplicate payment records. |
| Commission assessment | Prevent duplicate commission entries. |
| Commission collection | Preserve consistent settlement records. |
| Pickup verification | Atomically consume credentials and persist collection quantities. |
| Centre receipt | Prevent duplicate receipt and inventory updates. |
| Offline synchronization | Future idempotent submission protection; on hold. |

Exact database constraints, transaction isolation levels and concurrency mechanisms require source-code and database inspection.

## 28. Suggested Database Design Principles

The following are recommended design checks, not confirmed schema features.

- Appropriate primary keys.
- Appropriate foreign keys.
- Referential integrity.
- Unique business references.
- Unique constraints where required.
- Approved status validation.
- Appropriate quantity and monetary validation.
- Idempotency protection.
- Appropriate indexes for verified query patterns.
- Transaction-safe updates.
- Secure audit history.
- Consistent timestamp representation.
- Appropriate retention and deletion policies.

Do not introduce new tables or constraints without checking existing implementation and obtaining required approval.

## 29. Database Security and Privacy

### Required Protections

- Secure database connectivity.
- Appropriate access permissions.
- Backend role and ownership validation.
- Secure credential handling.
- Protection of identity documents.
- Protection of customer locations.
- Protection of emergency locations.
- Protection of emergency contacts.
- Protection of donor and recipient information.
- Protection of financial records.
- Account isolation.
- Commercial and humanitarian data separation.

### Sensitive Information

Do not record the following in the Second Brain:

- Database passwords.
- Private connection strings.
- Supabase secret or service-role keys.
- Live authentication tokens.
- Plaintext OTPs.
- Secure pickup credential secrets.
- Private production user records.

Actual database permissions and access-control configuration require verification.

See [[Security and Privacy]].

## 30. Database Migration Management

Entity Framework Core migrations form part of the current technical direction.

Actual migration files and applied migration history remain unverified.

### Required Rules

- Inspect existing schema and migration history.
- Identify the exact proposed database change.
- Review affected entities and relationships.
- Review data integrity and security implications.
- Obtain required owner approval before application.
- Verify the authorized target environment.
- Preserve unrelated existing records.
- Record actual migration outcome.

The previously reported pickup database migration requires separate approval before application.

Do not automatically apply migrations, reset databases, export private data or create unauthorized database backups.

## 31. Physical Schema Verification

The actual database inventory must be established from authorized source-code inspection and PostgreSQL metadata.

Do not confuse:

- Logical data requirements.
- C# model classes.
- Entity Framework Core mapped entities.
- DbSet declarations.
- Database migrations.
- Physical PostgreSQL tables.
- Database views.

These are different technical inventory categories.

An EF Core entity does not automatically establish that a corresponding physical table exists in the current database.

## 32. Database Inventory Register

| Inventory Metric | Verified Count |
|---|---|
| EF Core mapped entities | Pending |
| DbSet declarations | Pending |
| Physical PostgreSQL tables | Pending |
| Database views | Pending |
| Primary keys | Pending |
| Foreign keys | Pending |
| Unique constraints | Pending |
| Indexes | Pending |
| Migration files | Pending |
| Applied migrations | Pending |
| Runtime-verified persistence operations | Pending |

Pending means unknown, not zero.

## 33. Actual Table Documentation Template

Populate only after authorized inspection.

### Database Entity / Table: Pending

- Module:
- Physical schema:
- Physical table name:
- Corresponding EF Core entity:
- Source file:
- Purpose:
- Primary key:
- Foreign keys:
- Relationships:
- Columns and data types:
- Required fields:
- Default values:
- Unique constraints:
- Validation constraints:
- Indexes:
- Access restrictions:
- Sensitive information:
- Associated migrations:
- Related API operations:
- Related BRD requirements:
- Test evidence:
- Last verified:

Do not invent table names or columns.

Do not include actual private user records.

## 34. ERD Verification

The actual Entity Relationship Diagram remains pending.

Before preparing a verified ERD:

1. Inspect the backend data models.
2. Inspect Entity Framework Core mappings.
3. Inspect authorized PostgreSQL schema metadata.
4. Verify actual primary and foreign keys.
5. Verify relationship cardinality.
6. Verify database constraints.
7. Compare actual schema with logical BRD requirements.
8. Record gaps and inconsistencies.
9. Produce an evidence-based ERD.

The logical diagram in this note must not be presented as the actual physical ERD.

## 35. Database Verification Checklist

### Infrastructure

- [ ] Verify authorized Supabase PostgreSQL connection.
- [ ] Verify Entity Framework Core configuration.
- [ ] Verify actual database schema.
- [ ] Verify mapped entities.
- [ ] Verify physical tables.
- [ ] Verify relationships and constraints.
- [ ] Verify migration status.

### Shared Account

- [ ] Verify actual account persistence.
- [ ] Verify role activation and approval.
- [ ] Verify account isolation.
- [ ] Verify guest identity persistence.
- [ ] Verify guest quota integrity.
- [ ] Verify emergency contact ownership.

### NearFix

- [ ] Verify provider registration persistence.
- [ ] Verify provider approval records.
- [ ] Verify booking persistence.
- [ ] Verify concurrent booking protection.
- [ ] Verify quotation history.
- [ ] Verify work-start authorization.
- [ ] Verify customer-confirmed completion.
- [ ] Verify provider availability release.
- [ ] Verify payment persistence.
- [ ] Verify eligible labor commission.
- [ ] Verify duplicate commission prevention.
- [ ] Verify separate commission collection records.

### RescueLink

- [ ] Verify actual SOS persistence and acknowledgement.
- [ ] Verify relief request persistence.
- [ ] Verify donor role activation.
- [ ] Verify donation offer persistence.
- [ ] Verify pickup credential security.
- [ ] Verify expired and reused credential rejection.
- [ ] Verify unauthorized assignment rejection.
- [ ] Verify atomic collection persistence.
- [ ] Verify concurrent duplicate pickup prevention.
- [ ] Verify donation centre receipt.
- [ ] Verify duplicate receipt prevention.
- [ ] Verify actual quantity records.

### Administration

- [ ] Verify actual administrator decisions.
- [ ] Verify applicable audit records.
- [ ] Verify matching Flutter, Angular and PostgreSQL records.
- [ ] Verify account and module access restrictions.

Unchecked items represent outstanding verification.

No successful database test is claimed by this checklist.

## 36. Current Development Priorities

Source: MF-71.

- Secure pickup QR/OTP persistence and transaction integrity.
- NearFix Angular administration.
- RescueLink Angular administration.
- Essential frontend, backend and database integration corrections.
- Actual database persistence verification.
- End-to-end testing.
- Regression testing.
- Final owner acceptance.

Preserve existing implemented structures.

Do not create unnecessary duplicate tables or database infrastructure.

## 37. Development Currently On Hold

Source: MF-72.

- New volunteer registration.
- Volunteer dashboard.
- New volunteer assignment.
- Volunteer transport.
- Recipient delivery QR/OTP.
- Offline SOS.
- Durable offline storage.
- Automatic offline synchronization.
- New emergency SMS functionality.
- Advanced inventory and allocation.

Existing authorized records and functionality may be inspected or tested.

Do not resume deferred database development without separate owner approval.

## 38. Current Verification Status

| Area | Evidence Status |
|---|---|
| PostgreSQL | Reported and documented direction; connection unverified. |
| Supabase | Current BRD direction; configuration unverified. |
| Entity Framework Core | Current BRD direction; implementation unverified. |
| Physical schema | Pending inspection. |
| ERD | Pending verification. |
| Commercial ledger | Logical requirements defined; implementation unverified. |
| Guest quota persistence | Requirements defined; implementation unverified. |
| Pickup credential storage | Current priority; implementation unverified. |
| Atomic pickup transaction | Required; implementation unverified. |
| Donation centre receipt | Requirements defined; implementation unverified. |
| Audit records | Requirements defined; implementation unverified. |
| Database migrations | Pending inspection and applicable approval. |
| Offline SOS storage | ON HOLD. |
| Recipient delivery storage | ON HOLD. |
| Advanced inventory | ON HOLD. |

No physical table, migration or database operation is marked verified without supporting evidence.

## 39. Open Database Decisions

| Topic | Required Confirmation |
|---|---|
| Physical schema | Actual PostgreSQL schema and relationships. |
| Hosting | Actual Supabase project and environment configuration. |
| Financial storage | Approved monetary representation and rounding rules. |
| Pricing history | Actual quotation and policy-version implementation. |
| Guest conversion | Approved account conversion and history policy. |
| Provider availability | Actual concurrency protection mechanism. |
| Pickup credentials | Final approved credential policy. |
| Pickup migration | Separate owner approval. |
| Assignment infrastructure | Actual existing authorized records. |
| Centre receiving roles | Approved permissions. |
| Quantity tracking | Approved surplus and closure policies. |
| Data retention | Approved retention and deletion policies. |
| Database access | Actual permission configuration. |

## Source References

- ARAN BRD v1.5, MF-03–10: Shared account and location requirements.
- MF-11–31: NearFix commercial workflows and administration.
- MF-32–55: RescueLink humanitarian workflows and administration.
- MF-47–49: Pickup verification and quantity integrity.
- Section 13: Architecture and logical data requirements.
- MF-56–69: Testing and technical inventory.
- MF-71–73: Priorities, holds and development restrictions.
- Commission-Only Revenue Model, 6 November 2026.
- Previous Database note: Historical logical entities and suggested financial storage design.

Source verification note:
The current update is based on previously documented BRD v1.5 requirements and existing Second Brain content. The original latest BRD could not be retrieved through the current source search. Exact source wording and references require rechecking against the original document.

## Related Knowledge

- [[Architecture]]
- [[Technology Stack]]
- [[APIs]]
- [[Revenue Model]]
- [[Security and Privacy]]
- [[Shared Features]]
- [[NearFix]]
- [[RescueLink LK]]
- [[Admin Panel]]
- [[Requirements]]
- [[Testing]]
- [[Setup Guide]]
- [[Pending Work]]
- [[Decision History]]
- [[Source Register]]
