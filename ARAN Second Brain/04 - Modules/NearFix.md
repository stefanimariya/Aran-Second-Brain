---
status: proposed
updated: 2026-12-09
tags: [aran]
---

---
title: NearFix
module: NearFix
brd_version: "1.5"
source_date: 2026-12-09
status: requirements-defined
tags:
  - aran
  - nearfix
  - commercial-services
  - booking
---

# NearFix

## Overview

NearFix is the commercial nearby professional services module of ARAN.

It connects customers with eligible nearby professionals and supports service discovery, booking, itemized quotations, customer authorization, job completion, payment, commission reconciliation and feedback.

NearFix commercial records and finances must remain separate from RescueLink LK humanitarian operations.

Current requirements baseline: ARAN BRD v1.5, MF-11–31.

Actual implementation and runtime behavior remain unverified unless supported by separate evidence.

## 1. Service Categories

Previously documented service categories include:

- Mechanics.
- Plumbing.
- Electricians.
- AC repair.
- Locksmiths.
- Cleaning.
- Carpentry.
- Phone repair.

The final configured service categories must be verified against actual application and database records.

Optional urgent services are commercial services, not official emergency response.

## 2. User Roles

| Role | Responsibility |
|---|---|
| Normal User / Customer | Discover professionals, create bookings, approve quotations, authorize work, confirm completion and submit feedback. |
| NearFix Provider | Manage professional information, accept bookings, prepare quotations, perform services and maintain job records. |
| Administrator | Review provider applications, manage service categories, labor pricing, bookings, complaints and financial records. |
| Guest | Access eligible functionality under approved shared guest restrictions. |

Provider operational privileges require administrator approval.

See [[Shared Features]] for common authentication, guest quota and role-switching rules.

## 3. Complete Customer Journey

Customer Login
→ Common ARAN Home
→ Select NearFix
→ Select Service Category
→ Retrieve GPS or Manual Location
→ Discover Eligible Providers
→ View Provider Details
→ Select Booking Type
→ Complete Booking Form
→ Submit Booking
→ Provider Accepts or Rejects
→ Provider Navigation
→ Arrival Confirmation
→ Receive Itemized Quotation
→ Review and Approve Quotation
→ Receive Work-Start Authorization Request
→ Authorize Work
→ Job In Progress
→ Provider Requests Completion
→ Customer Confirms Completion
→ Provider Availability Released
→ Customer Payment
→ Eligible Commission Assessment
→ Rating and Feedback
→ Booking History

Every successful operation must reflect authoritative backend records.

## 4. Complete Provider Journey

Normal User Registration
→ Common Profile
→ Become a Provider
→ Submit Provider Application
→ Pending Administrator Approval
→ Administrator Approves Application
→ Retrieve Updated Role Status
→ Switch to Provider Role
→ Provider Dashboard
→ Receive Booking
→ Accept or Reject
→ Navigate to Customer Location
→ Confirm Arrival
→ Prepare Itemized Quotation
→ Receive Customer Approval
→ Request Work-Start Authorization
→ Receive Authorization
→ Start Work
→ Job In Progress
→ Request Completion
→ Customer Confirms Completion
→ Availability Released
→ Payment Status
→ Earnings and Commission Records
→ Job History

## 5. Provider Registration

Reference: MF-11

### Registration Workflow

Normal User Login
→ Common Profile
→ Become a Provider
→ Complete Registration Form
→ Accept Provider Agreement
→ Submit Application
→ Pending Administrator Approval

### Required Information

Applicable approved fields include:

- Personal information.
- Professional information.
- Service categories.
- Skills and experience.
- Service location and coverage.
- Required identity documents.
- Profile photograph.
- Applicable email verification.
- Provider agreement.

Use the actual approved registration fields.

Identity documents and personal information must remain protected.

Related requirement: FR-08.

## 6. Provider Approval

Reference: MF-12

Provider Application
→ Backend Validation
→ PostgreSQL Persistence
→ Angular Administrator Review
→ Approve or Reject
→ Update Application Status
→ Update Authorized Provider Role
→ Flutter Retrieves Updated Status

### Approval Rules

- Only approved providers may access restricted provider operations.
- Pending applicants must not receive approved provider privileges.
- Rejected applicants must not receive approved provider privileges.
- Existing normal-user access must remain available.
- Approval must not create duplicate roles.
- Approval decisions must be auditable.
- Frontend status must reflect actual backend records.

Related requirements: FR-08, RULE-14, AC-14.

## 7. Provider Dashboard

Reference: MF-13

Applicable required functionality:

- Provider profile.
- Availability management.
- Incoming booking requests.
- Booking details.
- Accept or reject booking.
- Active booking.
- Customer navigation.
- Arrival confirmation.
- Quotation preparation.
- Work-start authorization.
- Current job progress.
- Completion request.
- Earnings.
- Customer payment status.
- Commission records.
- Notifications.
- Job history.

Actual implemented dashboard functionality requires verification.

## 8. Provider Availability Rule

Reference: MF-14

A provider may have only one active accepted booking at a time.

This restriction includes accepted future bookings unless an approved exception exists.

### Mandatory Rules

- Validate availability through the backend.
- Prevent concurrent acceptance of conflicting bookings.
- Prevent duplicate acceptance.
- Release provider availability after actual customer-confirmed completion or another approved release operation.
- Do not keep the provider unnecessarily unavailable until customer payment is completed.

Job completion and customer payment are separate states.

Related requirements: FR-08, FR-22, RULE-12, AC-14, AC-15.

## 9. Customer Service Discovery

Reference: MF-15

Customer Selects NearFix
→ Selects Required Service
→ Retrieves Location
→ Finds Eligible Nearby Providers
→ Applies Approved Ranking
→ Views Provider List
→ Views Provider Details
→ Selects Provider
→ Proceeds to Booking

### Provider Ranking Factors

Applicable factors include:

- Nearby-location filtering.
- Provider approval status.
- Availability.
- Relevant service category.
- Ratings.
- Approved opportunities for newly registered providers.

### New Provider Opportunity

Newly approved providers should receive the approved first-two-order opportunity.

The exact interpretation of accepted versus completed orders and the final ranking formula require confirmation.

Do not invent ranking weights or automatically prioritize ineligible providers.

Related requirements: FR-09, AC-05, USP-06.

## 10. Booking Types

Reference: MF-16

| Booking Type | Description |
|---|---|
| Instant Booking | Immediate service request. |
| Same-Day Booking | Service scheduled for the same day. |
| Next-Day Booking | Service scheduled for the following day. |

These booking types are proposed in the current BRD.

### Scheduling Rules

- Customers may submit multiple bookings within the approved rolling 48-hour scheduling window.
- Provider eligibility and availability must be checked.
- The single-active-accepted-booking restriction remains applicable.
- Exact scheduling and timing policies require confirmation where specified.

Related requirement: FR-10.

## 11. Customer Booking Form

Reference: MF-17

Applicable booking fields:

- Selected provider.
- Booking type.
- Requested date and time.
- Service location.
- Problem description.
- Required contact details.
- Optional images where supported.
- Applicable service pricing.
- Required customer consent.

### Booking Submission

Complete Booking Form
→ Review Details
→ Confirm Booking
→ Backend Validation
→ Persist Booking
→ Return Authoritative Booking Reference
→ Create Provider Notification

### Backend Validation

- Customer authorization.
- Provider eligibility.
- Valid booking time.
- Required service information.
- Applicable booking restrictions.
- Successful database persistence.

Never display successful booking confirmation without actual backend confirmation.

## 12. Booking Acceptance and Rejection

Reference: MF-18

### Acceptance

Provider Receives Booking
→ Reviews Booking Details
→ Accepts Booking
→ Backend Checks Availability
→ Prevents Conflicting Acceptance
→ Persists Acceptance
→ Updates Customer Status
→ Updates Provider Dashboard
→ Creates Applicable Notifications

### Rejection

Provider Reviews Booking
→ Rejects Booking
→ Backend Persists Rejection
→ Customer Receives Updated Status
→ Approved Alternative Booking Options

Booking fallback must follow the approved policy.

Automatic reassignment must not be introduced without approval.

## 13. Booking Response Deadlines

Reference: MF-19

Previously discussed next-day booking response policy:

| Elapsed Time | Expected Action |
|---|---|
| 0 minutes | Send booking request. |
| 60 minutes | Remind provider if no response. |
| 75 minutes | Offer customer resend or close option. |
| 90 minutes | Apply approved unresolved-booking closure policy where applicable. |

### Policy Status

Previously discussed; final confirmation required.

- Do not automatically apply these timings to all booking types.
- Final resend behavior requires confirmation.
- Final booking closure policy requires confirmation.
- Provider warning behavior requires confirmation.

## 14. Booking Cancellation Rules

Reference: MF-20

Previously discussed cancellation windows:

| Booking Type | Cancellation Window | Reminder |
|---|---|---|
| Next Day | 2 hours | 15 minutes before deadline |
| Same Day | 30 minutes | 10 minutes before deadline |
| Instant | 5 minutes | No reminder |

The exact policy, particularly instant-booking cancellation, requires final confirmation.

### Exceptional Cancellation

After the approved cancellation deadline:

Customer or Provider
→ Exceptional Cancellation Request
→ Submit Reason
→ Administrator Review
→ Approved Decision
→ Actual Booking Status Update

After provider arrival, interruption or cancellation requires applicable administrator review.

### Unconfirmed Financial Policies

Do not invent:

- Transport reimbursement amounts.
- Penalties.
- Fine amounts or distribution.
- Commission offsets.
- Refund amounts or policies.

All privileged decisions must be auditable.

Related requirements: FR-10, RULE-10.

## 15. Provider Navigation and Arrival

Reference: MF-21

Provider Accepts Booking
→ Views Authorized Customer Location
→ Opens Approved Navigation
→ Travels to Service Location
→ Confirms Arrival
→ Customer Receives Actual Arrival Status

### Rules

- Protect customer location.
- Share location only with authorized parties.
- Distinguish physical arrival from manual confirmation.
- Clearly label simulated arrival.
- Never fabricate GPS evidence.
- Do not guarantee provider arrival.

Related requirements: FR-05, FR-12, AC-12.

## 16. Itemized Quotation

Reference: MF-22

Provider Arrives
→ Inspects Customer Problem
→ Prepares Itemized Quotation
→ Reviews Total
→ Sends Quotation to Customer

### Quotation Components

- Labor charges.
- Materials.
- Replacement parts.
- Applicable quantities.
- Total amount.

### Example

| Item | Amount (LKR) |
|---|---:|
| Labor | 10,000 |
| Materials | 2,000 |
| Replacement parts | 4,000 |
| Total | 16,000 |

This is an illustrative BRD example.

Labor pricing must follow the approved administrator-managed service price architecture.

Materials and replacement parts must remain separately itemized.

Related requirements: FR-11, RULE-04.

## 17. Customer Quotation Approval

Reference: MF-23

Customer Receives Quotation
→ Reviews Labor
→ Reviews Materials and Parts
→ Reviews Total
→ Approves or Requests Correction
→ Backend Persists Decision

### Approval Rules

- Customer approval is mandatory.
- Additional quotation changes require renewed approval.
- Preserve historical quotation versions.
- Preserve historical pricing information.
- Do not start work without approved quotation and separate work-start authorization.
- Do not introduce unauthorized charges.

Related requirements: FR-11, RULE-04, AC-06.

## 18. Work-Start Authorization

Reference: MF-24

Quotation Approved
→ Provider Requests Work Start
→ Customer Receives Authorization Request
→ Customer Authorizes Work Start
→ Provider Starts Actual Work
→ Backend Records Actual Start Timestamp
→ Job Status Changes to In Progress

Quotation approval and work-start authorization are separate operations.

### Previously Approved Timing

| Elapsed Time | Expected Action |
|---|---|
| 10 minutes | Work-start reminder. |
| 15 minutes | Unanswered authorization request expires according to approved policy. |

Verify the final applicable timing configuration.

Expiration of a work-start request must not automatically cancel the entire booking.

Related requirements: FR-12, RULE-04, AC-06.

## 19. Job In Progress

Reference: MF-25

During the job:

- Customer can view actual job status.
- Provider can view the approved quotation.
- Additional quotation changes require renewed customer approval.
- Approved interruption and complaint operations remain available.

### Eight-Hour Follow-Up

If eight hours pass after actual work start without a provider completion request, trigger the approved continuing-work or complaint follow-up.

Do not automatically complete or cancel the job.

## 20. Job Completion

Reference: MF-26

Provider Finishes Work
→ Requests Completion
→ Customer Receives Request
→ Customer Reviews Work
→ Customer Confirms Completion
→ Backend Persists Completion
→ Provider Availability Released
→ Customer Proceeds to Payment

### Completion Rules

- Provider completion request is not customer-confirmed completion.
- Provider availability is released after confirmed completion.
- A completed job is not automatically a paid job.
- Payment failure must not automatically reverse confirmed completion.
- Follow approved dispute and exception policies.

### Customer Non-Response

Previously approved follow-up period: 10 minutes.

If the customer does not respond, apply the approved reason-submission and administrator-review workflow.

Do not automatically mark the job completed.

Related requirements: FR-12, FR-22, AC-15.

## 21. Customer Payment

Reference: MF-27

Confirmed Job Completion
→ View Final Approved Amount
→ Select Approved Payment Method
→ Cash or Online Payment
→ Actual Payment Confirmation
→ Update Payment Record
→ Assess Eligible Commission

### Payment Rules

- Job completion and payment must remain separate.
- Cash payment and online payment must reflect actual evidence.
- Actual gateway integration requires verification.
- Simulated payments and settlements must be clearly labeled.
- Customer payment does not automatically mean commission collected.
- No live financial transactions during academic testing.

Live payment settlement remains conditional on approval.

Related requirements: FR-14, FR-22, RULE-07.

## 22. Commission-Only Revenue Model

Reference: MF-28

Authority: Commission-Only Revenue Model, 6 November 2026.

Commission applies only to the final eligible labor amount of a completed and paid NearFix job.

| Eligible Labor Portion | Commission |
|---|---|
| First LKR 10,000 | 10% |
| Next LKR 40,000 | 15% |
| Portion above LKR 50,000 | 20% |

Separately itemized materials and replacement parts are excluded.

### Formula

For eligible labor L:

C = 0.10 × min(L, 10000)
  + 0.15 × min(max(L - 10000, 0), 40000)
  + 0.20 × max(L - 50000, 0)

### Commission Examples

| Eligible Labor (LKR) | Commission (LKR) |
|---:|---:|
| 5,000 | 500 |
| 10,000 | 1,000 |
| 20,000 | 2,500 |
| 30,000 | 4,000 |
| 50,000 | 7,000 |
| 60,000 | 9,000 |
| 100,000 | 17,000 |

### Materials Exclusion Example

| Description | Amount (LKR) |
|---|---:|
| Eligible labor | 60,000 |
| Separately itemized materials | 20,000 |
| Customer total | 80,000 |
| Platform commission | 9,000 |
| Remaining provider entitlement before expenses | 71,000 |

Provider entitlement is not necessarily net profit.

### Financial Records

Maintain separate records for:

- Job completion.
- Customer payment.
- Commission calculated.
- Commission due.
- Commission collected.
- Commission outstanding.
- Commission reversals and adjustments.
- Provider earnings and entitlement.

### Financial Integrity

- Calculate commission on the server.
- Prevent duplicate commission records.
- No commission assessment for incomplete or unpaid jobs.
- Distinguish commission estimates from actual assessed amounts.
- Reconcile actual settlement.
- Preserve financial history.
- Refund and dispute adjustments require approved policies.
- Use documented monetary rounding rules.

Do not introduce:

- Monthly subscriptions.
- Annual subscriptions.
- Paid provider listings.
- Sponsorship revenue.
- Humanitarian commission.

See [[Revenue Model]] for the complete commercial policy.

Related requirements: BR-07, FR-14, RULE-06, RULE-07, AC-08, AC-09.

## 23. Feedback and History

Reference: MF-29

Customer Confirms Completion
→ Applicable Payment
→ Rating and Feedback
→ Completed Booking History

### Customer History

Applicable actual records:

- Booking reference.
- Service provider.
- Service category.
- Approved quotation.
- Job status.
- Payment status.
- Rating and feedback.

### Provider History

Applicable actual records:

- Completed jobs.
- Customer payment status.
- Earnings.
- Commission due.
- Commission collected.
- Commission outstanding.

### Rules

- Reviews must link to completed bookings.
- Disputed jobs may generate complaints.
- Protect records from unauthorized accounts.
- Do not display fabricated booking or financial history.

Related requirements: FR-13, RULE-05, AC-07.

## 24. NearFix Administration

References: MF-30–31

### Administrator Login

Angular Administrator Application
→ Authorized Credentials
→ Backend Authentication
→ Verify Administrator Permissions
→ Administrator Dashboard
→ NearFix Administration

Frontend route guards alone are insufficient.

### Required Administrator Functionality

- Dashboard statistics.
- User management.
- Provider applications.
- Provider application review.
- Provider approval and rejection.
- Service category management.
- Labor pricing management.
- Booking management.
- Job management.
- Exceptional cancellation review.
- Complaint management.
- Customer payment records.
- Provider earnings.
- Commission due.
- Commission collected.
- Commission outstanding.
- Existing reports.
- Existing audit records.

### Administration Rules

- Enforce server-side administrator authorization.
- Persist actual decisions through the backend and PostgreSQL.
- Reflect approved changes in corresponding Flutter interfaces.
- Record actor, time and reason for privileged decisions.
- Do not display hardcoded financial values as actual revenue.
- Keep commercial and humanitarian records separate.

Actual administrator pages and operations require verification.

NearFix Angular administration is a current development priority.

Related requirements: FR-15, BR-09, AC-20.

## 25. Proposed NearFix Innovations

| USP | Innovation | Current Boundary |
|---|---|---|
| USP-06 | Smart Problem-to-Expert Matching | Ranking policy and implementation require verification. |
| USP-07 | Intelligent Booking Fallback | Final alternative-provider policy pending. |
| USP-08 | Digital Service Passport | Service and maintenance history; warranty extensions proposed. |

Do not describe proposed innovations as verified functionality.

See [[USPs]].

## 26. Security and Privacy

- Enforce customer, provider and administrator permissions on the backend.
- Restrict bookings to authorized parties.
- Protect identity documents.
- Protect precise customer locations and contact information.
- Verify ownership of quotation, job and payment records.
- Prevent unauthorized financial access.
- Prevent concurrent conflicting booking acceptance.
- Preserve auditable quotation and financial history.
- Never expose passwords, OTPs or API credentials.
- Do not fabricate API responses or successful operations.

See [[Security and Privacy]].

## 27. Current Development Priorities

Applicable priorities from MF-71:

- NearFix Angular administration.
- Essential frontend, backend and database integration corrections.
- Actual customer and provider browser journeys.
- Approved bug identification and correction.
- End-to-end testing.
- Regression testing.
- Final owner acceptance.

Do not restart completed development unnecessarily.

Actual completion status must be verified.

## 28. Open Business Decisions

| Topic | Confirmation Required |
|---|---|
| Provider ranking | Ranking formula and first-two-order interpretation. |
| Booking deadlines | Reminder, resend, closure and warning behavior. |
| Booking cancellation | Final instant-booking policy and exceptions. |
| Scheduling | Exact approved timing configuration. |
| Labor pricing | Administrator-managed pricing architecture. |
| Payment gateway | Actual sandbox capability and approved integration. |
| Commission settlement | Collection and reconciliation policy. |
| Refunds and disputes | Approved adjustment and refund policy. |
| Transport reimbursement | Eligibility and amounts, if approved. |
| Digital Service Passport | Final scope and warranty extensions. |

Do not invent policies for unresolved decisions.

## 29. Implementation Status

| Feature | Current Evidence Status |
|---|---|
| Provider registration | Requirements defined; runtime unverified. |
| Provider approval | Requirements defined; runtime unverified. |
| Provider dashboard | Actual implementation pending verification. |
| Service discovery | Requirements defined; runtime unverified. |
| Booking types | Proposed; runtime unverified. |
| Provider availability | Requirements defined; enforcement unverified. |
| Booking acceptance and rejection | Requirements defined; runtime unverified. |
| Booking deadlines and cancellations | Policy confirmation and implementation verification required. |
| Navigation and arrival | Implementation unverified. |
| Itemized quotation | Requirements defined; runtime unverified. |
| Work-start authorization | Requirements defined; runtime unverified. |
| Job completion | Requirements defined; runtime unverified. |
| Customer payment | Actual integration unverified. |
| Commission calculation | Policy confirmed; implementation and settlement unverified. |
| Feedback and history | Requirements defined; runtime unverified. |
| Angular administration | Current development priority; implementation unverified. |
| Booking fallback | Proposed innovation. |
| Digital Service Passport | Proposed innovation. |
| Chatbot | Assigned work reported completed; runtime behavior unverified. |

No screen, API operation or database record is marked verified without supporting evidence.

## Source References

- ARAN BRD v1.5, pages 11–12: Provider registration, approval and dashboard.
- Pages 12–14: Service discovery, booking and cancellation.
- Pages 15–16: Navigation, quotations, work authorization and completion.
- Pages 16–18: Payments, commission, history and administration.
- Pages 28–29: Business rules and financial integrity.
- Pages 32–36: Acceptance criteria and customer/provider testing.
- Pages 43–45: Current priorities and unresolved decisions.
- Commission-Only Revenue Model, 6 November 2026.
- Previous NearFix project documentation: Historical service categories and proposed innovations.

## Related Knowledge

- [[Shared Features]]
- [[Revenue Model]]
- [[User Journeys]]
- [[Screens]]
- [[Requirements]]
- [[USPs]]
- [[Stakeholders]]
- [[Architecture]]
- [[Security and Privacy]]
- [[Testing]]
- [[Decision History]]  
- [[Admin Panel]]

