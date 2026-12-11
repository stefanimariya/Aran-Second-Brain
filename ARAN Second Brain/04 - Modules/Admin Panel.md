
---
title: ARAN Admin Panel
module: Administration
brd_version: "1.5"
source_date: 2026-12-09
status: requirements-defined
tags:
  - aran
  - admin-panel
  - angular
  - administration
  - role-management
---

# Admin Panel

## Overview

The ARAN Admin Panel is the Angular-based administration application responsible for authorized operational management of NearFix and RescueLink LK.

The administration application must maintain separate commercial and humanitarian workflows, permissions, sensitive records and financial information.

Current requirements baseline: ARAN BRD v1.5.

Primary references: MF-30, MF-31, MF-55, MF-62.

NearFix and RescueLink Angular administration are current development priorities.

Actual implemented pages, backend connectivity and runtime behavior remain unverified unless supported by separate evidence.

## 1. Technical Architecture

| Component | Current Technical Direction |
|---|---|
| Frontend | Angular |
| Frontend language | TypeScript |
| Backend | ASP.NET Core Web API |
| Backend language | C# |
| Data access | Entity Framework Core |
| Database | Supabase PostgreSQL |
| Authentication | Authorized administrator session; JWT reported by team |
| Authorization | Server-side role and permission enforcement |

Repository:

https://github.com/anojanselvarathinam/Aran-Angular-Frontend.git

The repository was supplied by the team. Its actual source code and configuration require verification.

The current ASP.NET Core architecture replaces the historical Dart Shelf direction.

See [[Architecture]] and [[Technology Stack]].

## 2. Administrator Authentication

Reference: MF-30

Open Angular Administrator Application
→ Enter Authorized Administrator Credentials
→ Backend Authentication
→ Verify Administrator Permissions
→ Create Authorized Session
→ Administrator Dashboard
→ Select Authorized Administration Module

### Authentication Rules

- Administrator access requires separately authorized credentials.
- Backend authentication is mandatory.
- Backend administrator permission checks are mandatory.
- Frontend route guards alone are insufficient.
- Unauthorized users must not access restricted administrator operations.
- Do not expose authentication credentials.
- Actual authentication configuration requires verification.

Related requirements: FR-01, FR-15, BR-06, NFR-01.

## 3. Administration Structure

The administration application supports two operational areas:

1. NearFix Administration.
2. RescueLink LK Administration.

Shared administrator authentication does not permit unrestricted access to all sensitive records.

Commercial and humanitarian records must remain separate.

Administrators may only perform operations permitted by their authorized roles.

## 4. NearFix Administration

Reference: MF-31

NearFix administration manages commercial marketplace operations.

### Required Functionality

| Function | Purpose |
|---|---|
| Dashboard statistics | Display actual commercial operational records and statistics. |
| User management | Manage authorized customer and account information. |
| Provider applications | Retrieve submitted provider applications. |
| Provider application review | Review professional and identity information. |
| Provider approval and rejection | Persist authorized provider application decisions. |
| Service category management | Manage approved service categories. |
| Labor pricing management | Manage approved labor pricing. |
| Booking management | Retrieve and manage authorized booking records. |
| Job management | Review actual job lifecycle records. |
| Exceptional cancellation review | Review cancellation requests after applicable deadlines. |
| Complaint management | Review booking-linked complaints and disputes. |
| Customer payment records | Retrieve actual payment information. |
| Provider earnings | Retrieve authorized provider earning records. |
| Commission due | Display assessed and outstanding commission obligations. |
| Commission collected | Display actually reconciled commission collection. |
| Commission outstanding | Display commission amounts not yet collected. |
| Reports | Retrieve authorized operational and financial reports. |
| Audit records | Retrieve recorded privileged actions and decisions. |

Actual dashboard pages and operations require verification.

## 5. Provider Application Review

References: MF-12, MF-31

Provider Submits Application
→ Backend Validation
→ PostgreSQL Persistence
→ Angular Administrator Retrieves Application
→ Administrator Reviews Application
→ Approve or Reject
→ Backend Persists Decision
→ Update Authorized Provider Role
→ Flutter Retrieves Updated Application Status

### Mandatory Rules

- Only approved providers receive restricted provider privileges.
- Pending or rejected applicants retain their normal-user access.
- Approval must not create duplicate roles.
- Identity documents must remain protected.
- Approval and rejection decisions must be auditable.
- Flutter must display the authoritative application status.

Related requirements: FR-08, RULE-14, AC-14.

## 6. Service Categories and Labor Pricing

References: MF-22, MF-31

Authorized administrators manage applicable service categories and approved labor prices.

### Rules

- Persist actual approved category and pricing changes.
- Preserve historical pricing information.
- Preserve previously approved quotation records.
- Materials and replacement parts remain separately itemized.
- Do not introduce unauthorized customer charges.
- Exact labor pricing architecture requires confirmation.

See [[NearFix]] for the quotation workflow.

## 7. Booking and Job Management

References: MF-18–26, MF-31

Authorized administrators may review applicable:

- Booking references.
- Customer and provider relationships.
- Booking acceptance and rejection.
- Booking schedules.
- Arrival confirmation.
- Approved quotations.
- Work-start authorization.
- Actual work-start timestamps.
- Job progress.
- Completion requests.
- Customer-confirmed completion.
- Provider availability.
- Payment status.
- Booking complaints.

### Important Business Rules

- One active accepted booking per provider unless an approved exception exists.
- Quotation approval and work-start authorization are separate.
- Provider completion request is not customer-confirmed completion.
- Provider availability must be released after confirmed completion.
- Payment must remain separate from job completion.
- Do not automatically complete a job because a customer has not responded.

Related requirements: FR-10, FR-11, FR-12, FR-22, AC-14, AC-15.

## 8. Exceptional Cancellation and Complaints

References: MF-20, MF-25–26, MF-31

Customer or Provider
→ Submit Exceptional Cancellation or Applicable Complaint
→ Provide Reason
→ Authorized Administrator Review
→ Approved Decision
→ Persist Actual Decision
→ Update Applicable Booking or Job Status

### Rules

- Follow approved cancellation policies.
- Record actor, time and reason for privileged decisions.
- Preserve applicable booking and job history.
- Do not invent penalty amounts.
- Do not invent transport reimbursement amounts.
- Do not introduce unauthorized commission offsets.
- Refund and dispute adjustments require approved policies.

See [[NearFix]] for previously discussed booking deadlines and cancellation windows.

## 9. NearFix Financial Administration

References: MF-27–29, MF-31

Revenue authority:

Commission-Only Revenue Model, 6 November 2026.

Commission applies only to the final eligible labor amount of a completed and paid NearFix job.

| Eligible Labor Portion | Commission |
|---|---|
| First LKR 10,000 | 10% |
| Next LKR 40,000 | 15% |
| Portion above LKR 50,000 | 20% |

Separately itemized materials and replacement parts are excluded.

### Financial Records

Maintain separate records for:

- Job completion.
- Customer payment.
- Commission calculated.
- Commission due.
- Commission collected.
- Commission outstanding.
- Commission reversals and adjustments.
- Provider earnings.

### Financial Integrity Example

For a completed cash job:

| Record | Amount |
|---|---:|
| Eligible labor | LKR 5,000 |
| Customer payment | LKR 5,000 |
| Commission due | LKR 500 |
| Commission collected before reconciliation | LKR 0 |
| Commission outstanding | LKR 500 |

Customer payment does not automatically establish platform commission collection.

This is an illustrative calculation, not an actual financial record.

### Financial Rules

- Retrieve actual backend financial records.
- Do not display hardcoded financial values as actual revenue.
- Prevent duplicate commission assessment.
- Preserve financial history.
- Reconcile actual commission collection.
- Clearly label simulated payments and settlements.
- No commission on incomplete or unpaid jobs.
- No humanitarian commission.
- No subscriptions, paid listings or sponsorship revenue.

See [[Revenue Model]].

Related requirements: BR-07, FR-14, RULE-06, RULE-07, AC-08, AC-09.

## 10. RescueLink LK Administration

Reference: MF-55

RescueLink administration manages authorized humanitarian operations.

### Required Functionality

| Function | Purpose / Current Boundary |
|---|---|
| SOS management | Retrieve actual emergency reports. |
| Emergency report review | Support authorized human review. |
| SOS location correction | Record authorized location corrections. |
| Relief request management | Retrieve and review humanitarian requests. |
| Relief publication | Publish eligible donor-visible needs. |
| Donor records | Retrieve authorized donor information. |
| Donation management | Track actual offers and donation records. |
| Volunteer application records | Existing records only; new development on hold. |
| Volunteer assignment records | Existing authorized assignments; new development on hold. |
| Pickup verification | Secure QR/OTP collection status; current priority. |
| Delivery records | Existing records only; new delivery development on hold. |
| Donation centre management | Manage approved donation centre records. |
| Centre receipt | Support authorized supply receipt. |
| Inventory | Existing records; advanced inventory development on hold. |
| Shelter management | Manage approved shelter information. |
| Disaster information | Manage attributed disaster information and safety guidance. |
| Humanitarian reports | Retrieve authorized humanitarian records. |
| Audit records | Retrieve recorded privileged decisions and changes. |

Actual administrator pages and operations require verification.

All humanitarian assistance remains free.

## 11. Emergency SOS Management

References: MF-51, MF-55

User Submits Online SOS
→ Backend Validation
→ PostgreSQL Persistence
→ Authoritative Server Acknowledgement
→ Authorized Administrator Retrieves Report
→ Human Review
→ Applicable Authorized Status Update

### Administrator Responsibilities

- Retrieve actual persisted SOS records.
- Review emergency category and affected-person information.
- Review urgency and location information.
- Perform authorized location correction where required.
- Maintain accurate emergency status.
- Protect sensitive emergency records.
- Record applicable privileged actions.

### Emergency Safety Rules

- SOS must remain free.
- No donor or volunteer approval requirement.
- No pickup or delivery verification requirement.
- AI may flag requests for human review.
- AI must never automatically reject SOS reports.
- Server acknowledgement is not emergency dispatch.
- Notification creation is not proof of delivery.
- Never guarantee rescue.
- Never claim unverified government or agency participation.
- Do not display fictional emergency records when actual API retrieval fails.

Related requirements: BR-02, FR-02, AC-01, AC-12.

## 12. Relief Request Administration

References: MF-36–38, MF-55

User Submits Relief Request
→ Backend Persists Request
→ Authorized Administrator Review
→ Eligible Relief Need Approved for Publication
→ Donor-Visible Need
→ Donation Offer
→ Approved Collection or Centre Receipt
→ Quantity Tracking

### Privacy Rules

- Keep emergency SOS separate from ordinary relief requests.
- Publish only approved necessary information.
- Protect private emergency details.
- Protect medical information.
- Protect recipient contact numbers.
- Protect precise recipient locations.

Advanced allocation and recipient delivery development remain on hold.

## 13. Donor and Donation Management

References: MF-39–43, MF-55

Administrators retrieve authorized:

- Donor records.
- Eligible relief needs.
- Donation references.
- Offered supplies.
- Donation quantities.
- Selected donation methods.
- Existing approved assignments.
- Collection status.
- Centre receipt records.
- Donation history.

### Donor Activation Rules

- Donor activation does not require administrator approval.
- Donor role activation uses the existing authorized ARAN account.
- Do not create unnecessary duplicate accounts.
- Backend role checks remain mandatory.

### Donation Rules

- Donation offered does not mean collected.
- Donation collected does not mean delivered.
- Centre receipt does not mean final recipient delivery.
- Do not create volunteer pickup assignments for centre drop-off donations.
- No humanitarian fees or commissions.

Related requirements: FR-06, FR-20, RULE-08, RULE-14.

## 14. Pickup QR and OTP Administration

References: MF-47, MF-55

Status: CURRENT DEVELOPMENT PRIORITY.

The administrator application must retrieve actual pickup verification and collection records.

### Applicable Verification Information

- Donation reference.
- Authorized assignment reference.
- Existing assigned volunteer.
- Collection verification status.
- Actual collected quantities.
- Actual collection record.
- Applicable donor status.
- Applicable volunteer status.

### Security Rules

- Pickup QR and OTP are alternative verification methods.
- Credentials must bind to the authorized assignment and donation.
- Credentials must be single-use.
- Successful QR verification invalidates the corresponding OTP.
- Successful OTP verification invalidates the corresponding QR.
- Reissue invalidates previous credentials.
- Prevent expired and unauthorized credential use.
- Prevent concurrent duplicate collection.
- Consume credentials and persist collection quantities atomically.
- Never expose plaintext credential secrets in logs or reports.

Pickup and delivery credentials must remain separate.

Do not bypass authorization if existing assignment infrastructure cannot support pickup verification.

The previously generated pickup database migration requires separate approval before application.

See [[RescueLink LK]] for the complete pickup verification workflow and previously reported credential policy.

Related requirements: BR-13, FR-19, RULE-13, AC-16, AC-17.

## 15. Donation Centre Administration

References: MF-42–43, MF-55

Donor Selects Approved Centre
→ Donation Submitted
→ Physical Handover
→ Authorized Receiving Role Confirms Receipt
→ Backend Persists Receipt
→ Update Donation Record
→ Flutter Displays Updated Status

### Mandatory Rules

- Only an authorized receiving role may confirm actual receipt.
- Receiving-role permissions require confirmation.
- Donors cannot independently mark donations officially received.
- Prevent duplicate receipt and inventory updates.
- Centre receipt is not recipient delivery.
- Do not create volunteer pickup assignments for centre drop-off donations.

Related requirements: FR-20, AC-18.

## 16. Humanitarian Quantity Records

References: MF-49, MF-55

Maintain separate quantities for:

- Requested supplies.
- Offered supplies.
- Allocated supplies.
- Collected supplies.
- Received-at-centre supplies.
- Delivered supplies.
- Remaining requirements.

Do not use offered or collected quantities as proof of delivered quantities.

One completed delivery does not automatically complete an entire relief request.

Advanced inventory and allocation development remain on hold.

See [[RescueLink LK]] for the quantity tracking example.

## 17. Shelter and Disaster Information Management

References: MF-33–35, MF-55

Administrators manage applicable approved:

- Disaster updates.
- Published shelters.
- Shelter addresses and coordinates.
- Shelter capacity and availability information.
- Approved contact details.
- Safety guidance.
- Publication and expiry information.
- Source and verification labels.

### Information Integrity

Distinguish:

- Verified official information.
- Manually published administrator information.
- Academic demonstration information.
- Outdated information.

Do not fabricate shelter records, emergency instructions or disaster information.

Do not claim live government integration without verified evidence.

Do not guarantee shelter availability, admission or disaster-safe navigation.

Related requirements: BR-03, FR-04, AC-03.

## 18. Backend and Frontend Synchronization

References: MF-31, MF-55, AC-20

Angular Administrator Action
→ API Authentication
→ Server-Side Authorization
→ Business Validation
→ Database Persistence
→ Authoritative API Response
→ Angular Status Updated
→ Corresponding Flutter Interface Retrieves Actual Record

### Synchronization Rules

- Administrator decisions must persist through the backend.
- Angular and Flutter must display matching authoritative records.
- Do not fabricate successful administrator actions.
- Do not substitute fictional records for failed live API retrieval.
- Synthetic fixtures must remain within authorized tests or explicitly labeled demonstration mode.
- Preserve actual backend identifiers and status history.

Actual API endpoints, database entities and physical table names require verification.

## 19. Security, Privacy and Audit

References: NFR-01, NFR-02, NFR-08, MF-67

### Security Requirements

- Enforce backend administrator authorization.
- Restrict sensitive records by ownership, role and purpose.
- Protect customer locations.
- Protect provider identity documents.
- Protect donor and recipient information.
- Protect emergency contacts.
- Protect SOS records.
- Protect financial information.
- Prevent unauthorized credential retrieval.
- Maintain account and module isolation.
- Do not weaken authentication, TLS or CORS.

### Audit Requirements

Privileged decisions and applicable changes must record:

- Authorized actor.
- Action performed.
- Timestamp.
- Reason.
- Linked record reference.
- Relevant before-and-after state.
- Applicable supporting evidence.

Do not include passwords, OTPs, API keys or database credentials in reports or audit logs.

See [[Security and Privacy]].

## 20. Administrator Testing

Reference: MF-62

Use actual running applications and authorized isolated test infrastructure.

### NearFix Administration Verification

- Authorized administrator login.
- Actual customer account retrieval.
- Actual provider account retrieval.
- Provider application approval.
- Matching booking reference.
- Matching quotation.
- Matching job completion.
- Actual payment status.
- Actual commission records.
- Applicable existing administrator pages.

### RescueLink Administration Verification

- SOS management.
- Relief request management.
- Donor records.
- Donation management.
- Donation centres.
- Pickup verification.
- Shelter management.
- Disaster updates.
- Existing reports.

### Security Verification

- Reject unauthorized administrator access.
- Reject unauthorized cross-account access.
- Verify role approval restrictions.
- Verify financial data protection.
- Verify emergency information protection.
- Verify QR/OTP security.
- Verify duplicate prevention.
- Verify matching Flutter, Angular and backend records.

Do not trigger real emergency communications or live financial transactions during academic testing.

Existing deferred functionality may be tested without resuming deferred development.

No actual test result is recorded in this note.

See [[Testing]].

## 21. Current Development Priorities

Source: MF-71.

Applicable administrator priorities:

1. Pickup QR and OTP integration.
2. NearFix Angular administration.
3. RescueLink Angular administration.
4. Essential integration corrections.
5. Actual browser journey verification.
6. Approved bug identification and correction.
7. End-to-end testing.
8. Final regression testing.
9. Final owner acceptance.

Do not restart completed development unnecessarily.

Prioritize actual frontend, backend and database integration over repeated demonstration fixture changes.

## 22. Development Currently On Hold

Source: MF-72.

- New volunteer registration development.
- Volunteer dashboard development.
- New volunteer assignment development.
- Volunteer transport development.
- Recipient delivery QR and OTP development.
- Offline SOS development.
- Durable offline SOS storage.
- Offline automatic synchronization.
- New emergency SMS functionality.
- Advanced inventory and allocation development.

Existing authorized administrator pages and deferred functionality may be inspected or tested.

Do not restart deferred development without separate owner approval.

## 23. Implementation Status

| Administrative Area | Current Evidence Status |
|---|---|
| Angular administrator application | Repository reported; runtime unverified. |
| Administrator authentication | Requirements defined; implementation unverified. |
| NearFix dashboard | Current priority; implementation unverified. |
| Provider approval | Requirements defined; runtime unverified. |
| Category and pricing management | Requirements defined; runtime unverified. |
| Booking and job management | Requirements defined; runtime unverified. |
| Payment and commission management | Requirements defined; runtime unverified. |
| RescueLink dashboard | Current priority; implementation unverified. |
| SOS management | Requirements defined; runtime unverified. |
| Relief management | Requirements defined; runtime unverified. |
| Donation management | Requirements defined; runtime unverified. |
| Pickup verification | Current priority; runtime unverified. |
| Donation centre receipt | Requirements defined; runtime unverified. |
| Volunteer administration | Existing functionality unverified; new development on hold. |
| Recipient delivery verification | ON HOLD. |
| Advanced inventory and allocation | ON HOLD. |
| Shelter and disaster information | Requirements defined; actual data unverified. |
| Reports and audit | Requirements defined; runtime unverified. |
| Flutter and Angular synchronization | End-to-end verification pending. |

No administrator page, API operation or database transaction is marked verified without supporting evidence.

## 24. Open Decisions

| Topic | Confirmation Required |
|---|---|
| Administrator permissions | Actual configured roles and access boundaries. |
| Service pricing | Approved labor pricing architecture. |
| Exceptional cancellation | Final policy and permitted decisions. |
| Payment settlement | Actual gateway and reconciliation configuration. |
| Donation centre receiving | Approved receiving-role permissions. |
| Pickup verification | Final credential policy and existing assignment infrastructure. |
| Pickup migration | Separate owner approval before application. |
| Administrator inventory | Actual Angular page and API counts. |
| Reports | Actual available reporting functionality. |
| Runtime readiness | Actual browser, API and database test evidence. |

## Source References

- ARAN BRD v1.5, pages 4–5: Scope and operational roles.
- Pages 11–12: Provider application and approval.
- Pages 14–18: Booking management, financial records and NearFix administration.
- Pages 19–24: Relief, donation and pickup verification workflows.
- Pages 25–27: SOS and RescueLink administration.
- Pages 28–31: Business rules, architecture and security.
- Page 32: Acceptance criteria.
- Page 37: Administrator testing.
- Pages 40–43: Security, owner verification and final reporting.
- Pages 43–45: Current priorities, development holds and open decisions.
- Commission-Only Revenue Model, 6 November 2026.
- Team-supplied Angular repository reference.

## Related Knowledge

- [[NearFix]]
- [[RescueLink LK]]
- [[Shared Features]]
- [[Requirements]]
- [[Stakeholders]]
- [[Revenue Model]]
- [[Architecture]]
- [[Technology Stack]]
- [[APIs]]
- [[Database]]
- [[Security and Privacy]]
- [[Screens]]
- [[User Journeys]]
- [[Testing]]
- [[Decision History]]
- [[Source Register]]
