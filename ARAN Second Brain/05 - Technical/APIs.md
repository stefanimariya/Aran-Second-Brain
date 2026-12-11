---
status: unverified
updated: 2026-12-09
tags: [aran]
---

---
title: ARAN APIs and Integrations
brd_version: "1.5"
source_date: 2026-12-09
status: requirements-defined
tags:
  - aran
  - api
  - integrations
  - backend
  - openapi
---

# APIs

## Overview

ARAN uses authorized backend APIs to connect the Flutter mobile and web application and the Angular administrator application to the backend and PostgreSQL database.

Current technical direction:

- ASP.NET Core Web API.
- C#.
- Entity Framework Core.
- Supabase PostgreSQL.
- OpenAPI documentation.
- JWT authentication reported by the team.
- Server-side role-based authorization.

Current requirements baseline: ARAN BRD v1.5.

The earlier Dart Shelf REST API direction is superseded by ASP.NET Core Web API in the current review-draft architecture.

Actual endpoints, HTTP methods, providers, credentials, dependencies, environment configuration and test results remain unverified.

This note describes logical API requirements rather than a verified endpoint inventory.

## 1. API Architecture

Flutter Mobile / Web
→ Authorized API Request
→ ASP.NET Core Web API
→ Authentication
→ Server-Side Authorization
→ Business Validation
→ Business Logic
→ Entity Framework Core
→ Supabase PostgreSQL
→ Authoritative API Response
→ Frontend Status Update

Angular administrator requests follow the same authorized backend architecture.

### Mandatory Rules

- Clients must use authorized server APIs.
- Restricted operations require backend permission checks.
- Validate account ownership.
- Validate request data.
- Enforce business rules on the server.
- Persist actual records.
- Return authoritative operation results.
- Prevent duplicate operations.
- Protect sensitive information.
- Never fabricate successful API responses.

See [[Architecture]].

## 2. API Classification

| API Category | Responsibility |
|---|---|
| Shared Account APIs | Identity, authentication, roles and profiles. |
| Guest APIs | Stable guest identity and qualifying request quota. |
| NearFix APIs | Commercial service discovery, booking and job operations. |
| Financial APIs | Customer payments, commission and settlement records. |
| RescueLink APIs | Disaster information, SOS and relief operations. |
| Donation APIs | Donor activation, offers, collection and centre receipt. |
| Administrator APIs | Authorized operational administration. |
| External Integrations | Maps, authentication providers, notifications, AI and payment services. |
| Deferred APIs | Operations whose new development remains on hold. |

These are logical API categories.

They are not confirmed controllers, routes or independently deployed services.

## 3. Shared Account APIs

References: MF-03–09, MF-50.

| Logical Operation | Intended Responsibility |
|---|---|
| Registration | Validate registration and create authorized accounts. |
| Email OTP generation | Initiate applicable email verification. |
| Email OTP verification | Verify authorized registration credentials. |
| OTP resend | Apply approved resend behavior. |
| Login | Authenticate account credentials. |
| Google Sign-In | Support applicable external authentication. |
| Apple Sign-In | Support applicable external authentication. |
| Password recovery | Initiate approved password recovery. |
| Password reset | Securely update credentials. |
| Session restoration | Restore applicable authorized sessions. |
| Token refresh | Refresh authorized sessions where supported. |
| Logout | End the applicable authorized session. |
| Profile retrieval | Retrieve authorized account information. |
| Profile update | Persist approved account changes. |
| Role retrieval | Retrieve authorized operational roles. |
| Role switching | Access permitted operational roles. |
| Emergency contact retrieval | Retrieve own emergency contacts. |
| Emergency contact management | Add, update or remove authorized contacts. |
| Language preferences | Retrieve and persist applicable language settings. |

Actual endpoint paths, HTTP methods and request schemas require verification.

### Shared Account Rules

- Do not create duplicate accounts during role switching.
- Do not grant unapproved operational roles.
- Preserve account ownership.
- Protect authentication credentials.
- Prevent unauthorized cross-account access.
- Maintain commercial and humanitarian data separation.

See [[Shared Features]].

## 4. Guest Identity and Quota APIs

Reference: MF-06.

Required logical operations:

- Create authorized guest identity.
- Record applicable guest agreement.
- Retrieve guest permissions.
- Retrieve qualifying request usage.
- Validate ordinary request eligibility.
- Enforce guest request quota.
- Support approved guest-to-account transition.

### Guest Business Rules

- A guest may submit up to three successfully persisted qualifying ordinary requests.
- Browsing must not consume the quota.
- Viewing service providers must not consume the quota.
- Failed requests must not consume the quota.
- Duplicate submissions must not consume additional quota.
- Switching modules must not reset the quota.
- Emergency SOS must never consume the ordinary guest quota.
- Essential humanitarian and emergency access must remain available.

Quota validation and qualifying request persistence must be protected against concurrent duplicate consumption.

Exact qualifying request types and guest history conversion require approved policies.

Related requirements: FR-18, RULE-11, AC-13.

## 5. NearFix Provider APIs

References: MF-11–15.

| Logical Operation | Intended Responsibility |
|---|---|
| Provider application | Submit professional registration information. |
| Provider application status | Retrieve pending, approved or rejected status. |
| Provider profile | Retrieve authorized professional information. |
| Provider profile update | Update approved professional information. |
| Service categories | Retrieve applicable service categories. |
| Provider skills | Manage applicable approved skills. |
| Service coverage | Manage approved service locations. |
| Provider availability | Retrieve or update authorized availability. |
| Nearby provider discovery | Retrieve eligible nearby professionals. |
| Provider ranking | Apply approved filtering and ranking. |
| Provider dashboard | Retrieve actual provider operational records. |

### Provider Rules

- Restricted provider operations require administrator approval.
- Pending or rejected applications must not grant provider privileges.
- Prevent unauthorized access to identity documents.
- Provider ranking and first-two-order opportunity require approved policies.
- Actual availability must reflect authoritative accepted booking records.

See [[NearFix]].

## 6. NearFix Booking and Job APIs

References: MF-16–26.

| Logical Operation | Intended Responsibility |
|---|---|
| Booking submission | Validate and persist a customer booking. |
| Booking retrieval | Retrieve authorized booking records. |
| Booking acceptance | Persist eligible provider acceptance. |
| Booking rejection | Persist actual provider rejection. |
| Booking cancellation | Apply approved cancellation policies. |
| Exceptional cancellation | Submit applicable reason for administrator review. |
| Booking response reminder | Apply approved timing policy. |
| Customer location retrieval | Provide authorized booking location. |
| Arrival confirmation | Record actual provider arrival confirmation. |
| Quotation submission | Persist itemized quotation. |
| Quotation revision | Preserve revised quotation versions. |
| Quotation approval | Record actual customer approval. |
| Quotation correction | Record applicable correction request. |
| Work-start request | Submit separate work authorization request. |
| Work-start authorization | Persist actual customer authorization. |
| Job start | Record actual work-start timestamp. |
| Job progress | Retrieve applicable authoritative job state. |
| Completion request | Record provider completion request. |
| Completion confirmation | Persist actual customer-confirmed completion. |
| Availability release | Release provider after approved completion or other authorized operation. |
| Complaint submission | Record applicable booking-linked complaint. |

These logical operations do not imply one separate endpoint per operation.

Actual implementation may organize operations differently.

### Critical Business Rules

- A provider may have only one active accepted booking unless an approved exception exists.
- Prevent concurrent conflicting booking acceptance.
- Quotation approval and work-start authorization are separate.
- Revised quotations require renewed customer approval.
- Provider completion request is not customer-confirmed completion.
- Provider availability must not remain locked solely because payment is pending.
- Do not automatically complete jobs because a customer has not responded.
- Booking deadlines and cancellation timing must follow approved policies.

Related requirements: FR-10–12, FR-22, RULE-12, AC-14, AC-15.

## 7. NearFix Payment and Commission APIs

References: MF-27–29.

Required logical operations:

- Retrieve final approved job amount.
- Record approved payment method.
- Initiate approved sandbox payment where supported.
- Verify actual payment status.
- Record authorized cash payment.
- Calculate eligible labor commission.
- Record commission due.
- Record actual commission collection.
- Retrieve outstanding commission.
- Record approved financial adjustments.
- Retrieve provider earnings.
- Retrieve authorized payment history.
- Submit rating and feedback.
- Retrieve booking and job history.

### Commission Authority

Commission-Only Revenue Model, 6 November 2026.

Commission applies only to the final eligible labor amount of a completed and paid NearFix job.

| Labor Portion | Commission Rate |
|---|---|
| First LKR 10,000 | 10% |
| Next LKR 40,000 | 15% |
| Portion above LKR 50,000 | 20% |

Separately itemized materials and replacement parts are excluded.

### Financial API Rules

- Calculate commission on the backend.
- Prevent duplicate commission assessment.
- Do not assess commission on incomplete or unpaid jobs.
- Keep job completion and customer payment separate.
- Keep commission due and commission collected separate.
- Preserve actual financial records.
- Clearly label simulated payments and settlements.
- No live financial transactions during academic testing.
- No humanitarian fees or commissions.
- No subscription, paid listing or sponsorship revenue.

Actual payment gateway, settlement integration and reconciliation mechanisms remain unverified.

See [[Revenue Model]].

## 8. RescueLink Information APIs

References: MF-32–35.

| Logical Operation | Intended Responsibility |
|---|---|
| Disaster update retrieval | Retrieve attributed published disaster information. |
| Disaster update details | Retrieve applicable source and verification details. |
| Shelter discovery | Retrieve approved shelter records. |
| Shelter details | Retrieve location, capacity and applicable availability information. |
| Safety guidance | Retrieve approved disaster safety content. |
| Language selection | Retrieve supported language content. |

### Information Integrity

- Identify information sources.
- Distinguish official, administrator-published, demonstration and outdated information.
- Do not fabricate disaster events or shelter records.
- Do not guarantee shelter availability or safe navigation.
- Do not claim live government integration without evidence.

Actual external disaster feeds and institutional integrations remain unconfirmed.

## 9. RescueLink Help Request and SOS APIs

References: MF-36–38, MF-51.

| Logical Operation | Intended Responsibility |
|---|---|
| Help request submission | Validate and persist applicable assistance requests. |
| Emergency classification | Apply approved emergency classification. |
| Relief classification | Apply approved relief classification. |
| My Requests retrieval | Retrieve authorized own requests. |
| Request details | Retrieve authoritative request information. |
| SOS submission | Persist actual emergency reports. |
| SOS acknowledgement | Return actual server receipt information. |
| SOS status retrieval | Retrieve authorized emergency status. |
| Location correction | Record approved location correction. |
| Emergency notification | Support approved emergency contact notification where available. |

### SOS API Rules

- Emergency SOS must always remain free.
- SOS must not consume ordinary guest quota.
- SOS must not require donor or volunteer approval.
- SOS must not require payment.
- SOS must not require pickup or delivery QR/OTP.
- AI must never automatically reject emergency SOS.
- Actual server acknowledgement is required.
- Server acknowledgement is not emergency dispatch.
- Notification creation is not proof of message delivery.
- Never guarantee rescue.
- Do not fabricate emergency records.

Protect emergency locations, contact details and sensitive information.

See [[RescueLink LK]].

## 10. Donor and Donation APIs

References: MF-39–43.

Required logical operations:

- Activate donor role.
- Record donor agreement.
- Retrieve donor profile.
- Retrieve eligible donor-visible relief needs.
- Retrieve requested supply quantities.
- Submit donation offer.
- Select volunteer pickup method.
- Select donation centre drop-off method.
- Retrieve actual donation status.
- Retrieve approved donation centre details.
- Record authorized centre receipt.
- Retrieve donation history.

### Donor API Rules

- Donor activation does not require administrator approval.
- Reuse the authorized ARAN account.
- Protect private recipient and emergency information.
- Donation offered does not mean collected.
- Donation collected does not mean delivered.
- Centre receipt does not mean recipient delivery.
- Donors cannot independently confirm official centre receipt.
- Prevent duplicate donation and receipt records.
- Centre drop-off must not create a volunteer pickup assignment.

No humanitarian charge or commission is permitted.

Related requirements: FR-20, RULE-14, AC-18.

## 11. Secure Pickup QR and OTP APIs

Reference: MF-47.

Status: CURRENT DEVELOPMENT PRIORITY.

Actual implementation remains unverified.

### Required Logical Operations

| Operation | Responsibility |
|---|---|
| Pickup eligibility validation | Verify donation, authorized assignment and existing prerequisites. |
| Credential generation | Generate secure server-side pickup credentials. |
| Donor credential retrieval | Allow authorized donor to retrieve applicable credentials. |
| QR verification | Verify pickup QR token for the assigned volunteer. |
| OTP verification | Verify backup OTP for the assigned volunteer. |
| Credential reissue | Apply approved reissue policy and invalidate previous credentials. |
| Collection confirmation | Persist actual collected quantities after successful verification. |
| Collection status retrieval | Return authoritative collection records. |

These operations must not be interpreted as confirmed route names.

### Previously Reported Credential Policy

| Property | Previously Reported Value |
|---|---|
| Primary method | Secure pickup QR |
| Alternative method | Six-digit OTP |
| Validity | Five minutes |
| Failed attempts | Five |
| Reissue cooldown | Sixty seconds |
| Usage | Single-use |
| Purpose | Pickup only |
| Binding | Specific donation and authorized assignment |

Final policy and configuration require confirmation.

### Required Verification

The backend must validate:

- Authenticated identity.
- Authorized volunteer role.
- Correct assigned volunteer.
- Correct donation and assignment.
- Credential purpose.
- Credential validity.
- Credential expiration.
- Applicable failed-attempt limits.
- Actual collected quantities.
- Previous credential consumption.

### Atomic Operation

Credential Verification
→ Assignment and Quantity Validation
→ Atomic Credential Consumption
→ Actual Collection Persistence
→ Authoritative Response

Credential consumption and collection persistence must succeed as one atomic operation.

### Security Rules

- QR and OTP are alternative verification methods.
- Successful verification through one invalidates the other.
- Reissue invalidates previous credentials.
- Prevent unauthorized credential retrieval.
- Prevent expired credential use.
- Prevent reuse and concurrent duplicate collection.
- Never expose plaintext credential secrets in logs.
- Never bypass verification using unprotected quantity-only operations.
- Pickup credentials cannot verify recipient delivery.

### Development Boundary

Existing authorized volunteer assignment functionality may be reused.

If the required assignment infrastructure is unavailable, record the blocker.

Do not restart deferred volunteer development or bypass authorization.

Any previously generated pickup database migration requires separate approval before application.

Related requirements: BR-13, FR-19, RULE-13, AC-16, AC-17.

## 12. Humanitarian Quantity APIs

Reference: MF-49.

Maintain separate logical quantities for:

- Requested.
- Offered.
- Allocated.
- Collected.
- Centre-received.
- Delivered.
- Remaining.

### Required Rules

- Do not treat donation offers as delivered supplies.
- Do not treat collection as recipient delivery.
- Do not treat centre receipt as recipient delivery.
- Prevent duplicate quantity updates.
- Preserve verified partial fulfilment.
- Follow approved surplus and closure policies.

Example:

Requested quantity: 100
Verified first delivery: 30
Verified second delivery: 20
Total delivered: 50
Remaining requirement: 50

This is an illustrative requirement example, not an actual database record.

Advanced inventory, allocation and recipient delivery development remain on hold.

Related requirement: AC-19.

## 13. Administrator APIs

References: MF-30–31, MF-55.

### Common Administrator Operations

- Administrator authentication.
- Administrator authorization.
- Authorized user retrieval.
- Dashboard statistics.
- Applicable audit records.
- Authorized operational reports.

### NearFix Administration

- Provider application retrieval.
- Provider approval and rejection.
- Service category management.
- Labor pricing management.
- Booking and job management.
- Exceptional cancellation review.
- Complaint management.
- Customer payment records.
- Provider earnings.
- Commission due.
- Commission collected.
- Commission outstanding.

### RescueLink Administration

- SOS retrieval and review.
- Approved SOS location correction.
- Relief request review.
- Approved relief publication.
- Donor and donation management.
- Pickup verification status.
- Donation centre management.
- Authorized centre receipt.
- Disaster information management.
- Shelter management.
- Existing volunteer records.
- Existing assignment and delivery records.
- Existing inventory records.
- Humanitarian reports.

### Administrator API Rules

- Enforce server-side administrator permissions.
- Retrieve actual persisted records.
- Persist authorized administrator decisions.
- Record privileged actions.
- Protect sensitive data.
- Do not fabricate dashboard statistics.
- Do not substitute fictional emergency records when API retrieval fails.
- Keep Flutter and Angular states consistent with authoritative backend records.

Existing deferred operations may be inspected or tested where authorized.

See [[Admin Panel]].

## 14. Maps and Location Integrations

Reference: MF-10.

| Technology | Classification | Intended Purpose | Status |
|---|---|---|---|
| Geolocator | Flutter package | Device GPS capture | Installed configuration unverified |
| OpenStreetMap | Map data | Geographic map information | Configuration unverified |
| flutter_map | Flutter package | Map display | Installed version unverified |
| Haversine | Mathematical calculation | Straight-line distance | Implementation unverified |
| Routing service | External integration | Road-route navigation | Provider unconfirmed |
| Geocoding service | External integration | Address and location lookup | Provider unconfirmed |
| Google Open Location Code | Local encoding | Full Plus Code generation | Offline workflow on hold |
| url_launcher | Flutter package | External navigation and native SMS composer | Configuration unverified |

Not every technology in this table is an external API.

Haversine is a distance calculation.

Geolocator, flutter_map and url_launcher are client-side packages.

Open Location Code may be generated locally without calling an online maps API.

### Location Rules

- Never fabricate GPS coordinates.
- Preserve accuracy and timestamp where applicable.
- Allow approved manual location.
- Distinguish straight-line distance from road distance.
- Protect precise locations.
- Do not guarantee safe disaster routes.

## 15. Authentication and Notification Integrations

| Integration | Intended Purpose | Verification / Boundary |
|---|---|---|
| Email OTP | Account verification | Provider and delivery unverified |
| Google Sign-In | Applicable external authentication | Configuration unverified |
| Apple Sign-In | Applicable external authentication | Configuration unverified |
| Push notifications | Booking and humanitarian updates | Provider and actual delivery unverified |
| Email notifications | Applicable account communications | Provider unconfirmed |
| SMS | Applicable communications | No guaranteed delivery; new emergency SMS on hold |

### Notification Integrity

Distinguish:

- Notification created.
- Notification submitted to provider.
- Notification transmitted.
- Notification delivered.
- Notification delivery failed.
- Notification delivery status unknown.

Use only statuses supported by actual evidence.

Never claim emergency message delivery without confirmation.

## 16. AI and Voice Integrations

| Integration | Intended Purpose | Current Boundary |
|---|---|---|
| NearFix chatbot | Commercial service assistance | Assigned work reported completed; runtime unverified |
| RescueLink chatbot | Humanitarian information assistance | Assigned work reported completed; runtime unverified |
| AI matching | Problem-to-expert recommendations | Proposed; ranking policy requires confirmation |
| AI credibility analysis | Flag duplicate or inconsistent requests | Human review only |
| Speech-to-text | Applicable voice input | Actual integration unverified |
| Text-to-speech | Accessible safety guidance | Actual integration unverified |

Actual AI providers, models, endpoints and configuration remain unconfirmed.

### AI Safety Rules

- Never automatically reject SOS reports.
- Do not guarantee rescue.
- Do not fabricate disaster information.
- Do not claim verified agency involvement.
- Protect sensitive user and emergency information.
- AI flags must remain distinguishable from authorized human decisions.

## 17. Payment Gateway Integration

Intended purpose:

NearFix commercial customer payments and approved settlement operations.

### Current Boundary

- Actual payment gateway provider unconfirmed.
- Sandbox or explicitly simulated payment testing only until live approval.
- Actual settlement capability unverified.
- Actual payment verification mechanism unverified.
- Refund and dispute policies require approval.

### Required Verification

- Actual provider configuration.
- Approved test environment.
- Authorized payment initiation.
- Actual payment verification.
- Duplicate-payment prevention.
- Payment failure handling.
- Matching customer payment records.
- Correct eligible commission assessment.
- Separate commission collection records.

Do not store payment credentials or sensitive payment information in this knowledge base.

See [[Revenue Model]].

## 18. External Disaster and Humanitarian Integrations

| Integration | Intended Purpose | Current Status |
|---|---|---|
| Disaster information services | Attributed warnings and disaster information | No verified live feed |
| Shelter information sources | Approved shelter information | Actual source configuration unverified |
| NGO systems | Conditional relief coordination | No confirmed live partnership |
| Emergency agency systems | Conditional authorized emergency coordination | No confirmed live participation |
| Donation centre systems | Conditional supply receipt and coordination | Permissions and integration unverified |

No live government, NGO or emergency dispatch capability is established by this integration register.

External participants require approved roles, permissions and institutional authorization.

## 19. Offline SOS Integrations — ON HOLD

References: MF-52–54.

### Proposed Local Location Encoding

Actual GPS Coordinates
→ Local Open Location Code Encoder
→ Full Global Plus Code

A Plus Code identifies a location.

It does not transmit an emergency report.

### Proposed SMS Fallback

Internet or Backend Unavailable
→ SOS Status: Not sent
→ Prepare Emergency Message
→ Open Native SMS Composer
→ User Reviews Message
→ User Manually Sends SMS

Opening the SMS composer does not prove transmission.

SMS transmission does not establish ARAN server acknowledgement.

Carrier charges may apply.

### Proposed Synchronization

Local Secure Persistence
→ Stable Submission Identifier
→ Connectivity Restoration
→ Approved Retry
→ Backend Idempotency
→ Actual Server Acknowledgement
→ Local Status Update

### Mandatory Safety Boundary

An offline SOS must remain marked "Not sent" until the server actually acknowledges it.

Offline SOS, durable storage, automatic synchronization and new emergency SMS development remain on hold.

Do not resume these development areas without owner approval.

## 20. Historical QR and Sensor Positioning

Earlier project research considered:

- QR-based reference positioning.
- Device sensors.
- Relative X-Y coordinates.
- Known reference locations.

This is historical experimental research.

It must not be represented as:

- Verified offline SOS implementation.
- Reliable independent citywide positioning.
- A general replacement for GPS.
- Secure donor pickup verification.

Historical positioning QR codes and secure pickup QR credentials are different concepts.

## 21. Development Currently On Hold

Source: MF-72.

New development of the following operations remains on hold:

- Volunteer registration.
- Volunteer dashboard.
- Volunteer assignment.
- Volunteer transport.
- Recipient delivery QR/OTP.
- Offline SOS.
- Durable offline storage.
- Automatic offline synchronization.
- New emergency SMS.
- Advanced inventory and allocation.

Existing authorized functionality may be inspected or tested.

Do not create new endpoints for deferred features without separate owner approval.

## 22. API Security Requirements

All applicable APIs must enforce:

- Authentication.
- Server-side authorization.
- Role validation.
- Account ownership.
- Request validation.
- Purpose-limited access.
- Protection of sensitive personal information.
- Protection of precise locations.
- Protection of emergency reports.
- Protection of financial information.
- Appropriate duplicate prevention.
- Transaction integrity.
- Secure credential handling.
- Auditable privileged decisions.

Never expose:

- Passwords.
- Authentication tokens.
- OTPs.
- Secure QR credential secrets.
- API keys.
- Database credentials.
- Private connection strings.

Do not weaken TLS, authentication or CORS restrictions to resolve integration failures.

See [[Security and Privacy]].

## 23. Actual API Inventory Register

The following register must be populated only after authorized repository and runtime inspection.

| Method | Path | Controller / Source | Authorized Role | Verification |
|---|---|---|---|---|
| Pending | Pending | Pending | Pending | NOT TESTED |

No actual endpoint path or HTTP method is confirmed by this note.

### Information Required for Each Verified Operation

- API operation name.
- HTTP method.
- Actual route path.
- Controller or source file.
- Authorized roles.
- Ownership restrictions.
- Request parameters.
- Request body.
- Response structure.
- Validation rules.
- Applicable response codes.
- Error handling.
- Database dependencies.
- External integration dependencies.
- Related BRD requirement.
- Test evidence.
- Verification date.
- Current implementation status.

Do not invent routes or methods.

## 24. API Documentation Template

Use the following template when an actual operation has been inspected.

### API Operation: Pending

- Module:
- Operation:
- HTTP method:
- Route:
- Controller:
- Source file:
- Authorized roles:
- Ownership checks:
- Authentication required:
- Request parameters:
- Request body:
- Response structure:
- Validation:
- Error responses:
- Database entities:
- External dependencies:
- BRD reference:
- Implementation status:
- Test evidence:
- Last verified:

Do not include live credentials or private user records in API examples.

## 25. OpenAPI and Technical Inventory

References: MF-56–69.

Verify the actual OpenAPI documentation from the running authorized backend.

Maintain separate technical inventory counts for:

- Backend applications.
- Controllers.
- Defined route paths.
- HTTP method operations.
- Operations listed in OpenAPI.
- Runtime-verified operations.
- EF Core mapped entities.
- Physical PostgreSQL tables.
- Database migrations.

These counts are not interchangeable.

A controller may contain multiple operations.

One route path may support multiple HTTP methods.

An OpenAPI entry does not establish successful runtime behavior.

### Current Inventory

| Metric | Verified Count |
|---|---|
| Backend controllers | Pending |
| Route paths | Pending |
| HTTP method operations | Pending |
| OpenAPI operations | Pending |
| Runtime-verified operations | Pending |
| External integrations | Pending |
| Verified integration tests | Pending |

Pending means unknown, not zero.

## 26. API Testing and Verification

### Shared Account

- [ ] Verify registration.
- [ ] Verify email OTP.
- [ ] Verify authentication.
- [ ] Verify role authorization.
- [ ] Verify account isolation.
- [ ] Verify guest quota.
- [ ] Verify emergency contact ownership.

### NearFix

- [ ] Verify provider approval.
- [ ] Verify eligible service discovery.
- [ ] Verify booking submission.
- [ ] Verify concurrent booking acceptance protection.
- [ ] Verify itemized quotation.
- [ ] Verify quotation approval.
- [ ] Verify separate work-start authorization.
- [ ] Verify customer-confirmed completion.
- [ ] Verify provider availability release.
- [ ] Verify customer payment status.
- [ ] Verify commission calculation.
- [ ] Verify duplicate commission prevention.
- [ ] Verify commission collection records.

### RescueLink

- [ ] Verify donor self-activation.
- [ ] Verify relief request persistence.
- [ ] Verify online SOS acknowledgement.
- [ ] Verify SOS guest quota exemption.
- [ ] Verify donation offer persistence.
- [ ] Verify authorized pickup credential retrieval.
- [ ] Verify correct QR/OTP verification.
- [ ] Verify wrong and expired credential rejection.
- [ ] Verify unauthorized assignment rejection.
- [ ] Verify credential reuse prevention.
- [ ] Verify concurrent duplicate pickup prevention.
- [ ] Verify atomic collection persistence.
- [ ] Verify donation centre receipt.
- [ ] Verify duplicate receipt prevention.

### Administrator and Integration

- [ ] Verify administrator authentication.
- [ ] Verify unauthorized administrator access rejection.
- [ ] Verify actual dashboard records.
- [ ] Verify Flutter and Angular state consistency.
- [ ] Verify PostgreSQL persistence.
- [ ] Verify API failure handling.
- [ ] Verify actual OpenAPI documentation.
- [ ] Verify external integration configuration.
- [ ] Verify notification delivery evidence where supported.

Use authorized isolated test environments.

Do not trigger live emergency communications or financial transactions.

Unchecked items indicate outstanding verification.

See [[Testing]].

## 27. Verification Status Definitions

| Status | Meaning |
|---|---|
| PASS | Actual test completed successfully with evidence. |
| FAIL | Actual test failed with recorded evidence. |
| PARTIAL | Only part of the operation was verified. |
| BLOCKED | Verification prevented by an identified blocker. |
| NOT TESTED | No actual test completed. |
| NOT IMPLEMENTED | Confirmed absent after inspection. |
| MOCK ONLY | Uses mock or fixture behavior only. |
| SIMULATED | Explicitly simulated operation. |
| ON HOLD | New development currently deferred. |
| AWAITING APPROVAL | Requires applicable owner approval. |

Do not mark an operation as PASS based only on its existence in source code or OpenAPI documentation.

## 28. Current Development Priorities

Source: MF-71.

- Secure donor pickup QR/OTP integration.
- NearFix Angular administration.
- RescueLink Angular administration.
- Essential frontend and backend integration corrections.
- Actual database persistence verification.
- End-to-end testing.
- Regression testing.
- Final owner acceptance.

Prioritize existing implementation inspection and approved integration corrections.

Do not create unnecessary duplicate APIs.

## 29. Historical API Direction

Earlier project direction:

Flutter / Angular
→ Dart Shelf REST API
→ PostgreSQL

Current BRD v1.5 direction:

Flutter / Angular
→ ASP.NET Core Web API
→ Entity Framework Core
→ Supabase PostgreSQL

Dart Shelf remains historical architecture information.

Actual backend migration completion and any remaining historical components require repository inspection.

The earlier BRD conditioned or deferred several external integrations.

No confirmed live integration is inferred from the latest requirements direction.

## 30. Open Technical Decisions

| Topic | Required Evidence or Confirmation |
|---|---|
| API base URL | Actual backend configuration. |
| Backend port | Actual startup configuration. |
| OpenAPI location | Actual runtime endpoint. |
| Authentication | Actual JWT and session configuration. |
| API inventory | Source inspection and runtime verification. |
| Email OTP | Actual provider and delivery behavior. |
| Routing | Approved provider and configuration. |
| Geocoding | Approved provider and configuration. |
| Push notifications | Actual provider and delivery evidence. |
| AI | Actual provider, model and configuration. |
| Payment gateway | Approved sandbox and settlement configuration. |
| Disaster information | Actual approved sources. |
| External agencies | Institutional approval and access permissions. |
| Pickup credentials | Final approved credential policy. |
| Pickup migration | Separate owner approval. |
| Donation centre receipt | Authorized receiving-role configuration. |
| Deferred operations | Owner approval before resuming development. |

## Source References

- ARAN BRD v1.5, MF-03–10: Shared account and location requirements.
- MF-11–31: NearFix workflows and administration.
- MF-32–55: RescueLink workflows and administration.
- Section 13: Technical architecture and integrations.
- MF-56–69: Testing, technical inventory and reporting.
- MF-70–73: Verification status, priorities and development restrictions.
- Commission-Only Revenue Model, 6 November 2026.
- Earlier BRD Section 16: Historical integration boundaries.
- Offline X-Y Tracking Formal English Guide: Historical positioning research.
- Team-reported integration information.

Source verification note:
This update uses the previously documented BRD v1.5 requirements and existing Second Brain notes. The latest BRD could not be retrieved through the current source search. Exact source wording and references require rechecking against the original document.

## Related Knowledge

- [[Architecture]]
- [[Technology Stack]]
- [[Database]]
- [[Security and Privacy]]
- [[Shared Features]]
- [[NearFix]]
- [[RescueLink LK]]
- [[Admin Panel]]
- [[Revenue Model]]
- [[Requirements]]
- [[Testing]]
- [[Setup Guide]]
- [[GitHub Repositories]]
- [[Pending Work]]
- [[Decision History]]
- [[Source Register]]
