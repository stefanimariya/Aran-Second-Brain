---
status: reference
updated: 2026-12-09
tags: [aran]
---

---
title: ARAN Security and Privacy
brd_version: "1.5"
source_date: 2026-12-09
status: requirements-defined
tags:
  - aran
  - security
  - privacy
  - authentication
  - authorization
  - data-protection
---

# Security and Privacy

## Overview

ARAN must protect user identities, personal information, sensitive locations, commercial financial records and humanitarian assistance records.

Security and privacy requirements apply to:

- Flutter mobile and web applications.
- Angular administrator application.
- ASP.NET Core Web API.
- Entity Framework Core data access.
- Supabase PostgreSQL.
- External integrations.
- Local application storage.

Current requirements baseline: ARAN BRD v1.5.

Actual security implementation, configuration, enforcement and runtime test results remain unverified.

No production security certification, legal compliance or operational approval is claimed.

## 1. Security Principles

- Enforce authentication and authorization on the backend.
- Apply role and account ownership checks.
- Apply minimum necessary data sharing.
- Protect sensitive information.
- Use secure communication.
- Protect authentication credentials.
- Prevent unauthorized operations.
- Prevent duplicate and conflicting operations.
- Maintain auditable privileged decisions.
- Keep commercial and humanitarian records separate.
- Never fabricate successful security-sensitive operations.

Original security references include BR-01, BR-06, NFR-01, NFR-02, NFR-07 and NFR-08.

See [[Requirements]].

## 2. Security Architecture

```mermaid
flowchart TD
    F["Flutter Mobile / Web"]
    A["Angular Admin Panel"]

    F --> TLS["Secure API Communication"]
    A --> TLS

    TLS --> AUTH["Authentication"]
    AUTH --> RBAC["Role Authorization"]
    RBAC --> OWN["Ownership and Permission Checks"]
    OWN --> VAL["Business Validation"]
    VAL --> BL["Authorized Business Logic"]

    BL --> EF["Entity Framework Core"]
    EF --> DB["Supabase PostgreSQL"]

    BL --> AUDIT["Applicable Audit Records"]
```

This diagram represents the required logical security architecture.

Actual middleware, authentication services, authorization policies and database configuration require inspection.

See [[Architecture]].

## 3. Authentication Security

JWT-based authentication was reported by the team.

Actual JWT implementation and configuration remain unverified.

### Required Authentication Controls

- Secure account registration.
- Applicable email OTP verification.
- Secure password handling.
- Authorized login.
- Valid session management.
- Secure token handling.
- Applicable token expiration.
- Approved token refresh.
- Secure password recovery.
- Secure logout.
- Account switching with appropriate isolation.

### Password Security

- Use salted password hashing.
- Never store plaintext passwords.
- Never expose passwords in API responses.
- Never record passwords in logs.
- Never include passwords in shared documentation.

The exact password hashing algorithm and authentication libraries require source-code inspection.

### Email OTP Security

- Verify OTP ownership.
- Validate applicable expiration.
- Apply approved resend behavior.
- Prevent unauthorized verification.
- Protect OTP secrets.
- Do not display successful verification before backend confirmation.

Actual email delivery provider and OTP configuration remain unverified.

## 4. Role-Based Access Control

Role-Based Access Control is required for restricted ARAN functionality.

### Operational Roles

| Role | Security Boundary |
|---|---|
| Normal User | Own account and authorized user operations. |
| NearFix Provider | Approved commercial provider operations. |
| RescueLink Donor | Authorized donation operations. |
| RescueLink Volunteer | Approved and assigned operations; new development on hold. |
| Administrator | Separately authorized management operations. |
| Guest | Eligible guest operations under approved restrictions. |

### Authorization Rules

- Enforce permissions on the backend.
- Do not trust frontend role selection alone.
- Frontend route guards alone are insufficient.
- Reject unauthorized API requests.
- Validate ownership of affected records.
- Prevent unauthorized privilege escalation.
- Prevent duplicate role creation.
- Protect sensitive role application information.

Shared account identity must not grant unrestricted access to all operational roles.

Related references: MF-08, FR-01, RULE-14.

## 5. Role Activation Security

### NearFix Provider

- Administrator approval is mandatory.
- Pending applicants must not receive provider privileges.
- Rejected applicants must not receive provider privileges.
- Existing normal-user access must remain available.

### RescueLink Donor

- Donor activation follows the approved donor agreement.
- Administrator approval is not required.
- Backend role activation must be validated.
- Use the existing authorized account.

### RescueLink Volunteer

- Administrator approval is mandatory.
- Only authorized volunteers may access restricted assigned operations.
- New volunteer development remains on hold.

### Administrator

- Use separately authorized administrator credentials.
- Enforce server-side administrator permissions.
- Restrict access to authorized operational records.

External NGO, responder and donation centre receiving roles require approved permissions.

No confirmed live institutional participation is assumed.

## 6. Account Ownership and Isolation

Required protections:

- Restrict profiles to authorized account access.
- Restrict bookings to authorized participants.
- Restrict quotations to authorized participants.
- Restrict financial records to authorized users.
- Restrict SOS and relief records to authorized users.
- Restrict donations to authorized participants.
- Restrict volunteer assignments to authorized assigned volunteers.
- Restrict emergency contacts to their owning accounts.
- Prevent previous-account cached data from appearing after account switching.
- Maintain appropriate account-specific local storage.

Changing an account identifier in a request must not permit unauthorized access to another account's records.

Actual ownership enforcement requires security testing.

## 7. Guest Identity and Quota Protection

Reference: MF-06.

A guest may submit up to three successfully persisted qualifying ordinary requests.

### Mandatory Rules

- Maintain a stable authorized guest identity.
- Enforce quota through the backend.
- Failed submissions must not consume quota.
- Duplicate submissions must not consume additional quota.
- Browsing must not consume quota.
- Viewing providers must not consume quota.
- Module switching must not reset quota.
- Prevent concurrent duplicate quota consumption.
- SOS must never consume ordinary guest quota.
- Essential humanitarian access must remain available.

Exact qualifying request types and guest-to-account conversion policies require confirmation.

Related requirements: FR-18, RULE-11, AC-13.

## 8. Network and API Security

### Required Controls

- Use TLS for secure network communication.
- Authenticate applicable API requests.
- Authorize restricted operations.
- Validate incoming request data.
- Validate account ownership.
- Enforce business rules on the server.
- Return accurate operation results.
- Protect sensitive response information.
- Maintain approved CORS restrictions.

### Development Restrictions

- Do not disable authentication to resolve integration failures.
- Do not disable TLS security checks as an integration workaround.
- Do not introduce unrestricted CORS policies.
- Do not expose database credentials to frontend clients.
- Do not fabricate successful API responses.

Actual TLS configuration, CORS configuration and API security enforcement require verification.

See [[APIs]].

## 9. NearFix Booking Security

References: MF-14, MF-16–26.

### Required Protections

- Validate customer ownership.
- Validate provider eligibility.
- Validate provider approval.
- Validate booking information.
- Enforce authorized booking status transitions.
- Protect customer contact information.
- Protect precise service locations.
- Prevent duplicate booking submissions.
- Prevent unauthorized booking acceptance.

### Concurrent Booking Acceptance

A provider may have only one active accepted booking unless an approved exception exists.

Concurrent acceptance requests must not create conflicting active bookings.

### Job Authorization

- Quotation approval is separate from work-start authorization.
- Revised quotations require renewed customer approval.
- Provider completion request is separate from customer-confirmed completion.
- Provider availability must not remain locked solely because payment is pending.
- Do not automatically complete a job because a customer has not responded.

Related requirements: FR-22, RULE-12, AC-14, AC-15.

See [[NearFix]].

## 10. Commercial Financial Security

Authority: Commission-Only Revenue Model, 6 November 2026.

### Commission Rules

Commission applies only to the final eligible labor amount of a completed and paid NearFix job.

| Eligible Labor Portion | Rate |
|---|---|
| First LKR 10,000 | 10% |
| Next LKR 40,000 | 15% |
| Portion above LKR 50,000 | 20% |

Separately itemized materials and replacement parts are excluded.

### Financial Integrity

- Calculate commission on the backend.
- Do not assess commission on incomplete or unpaid jobs.
- Preserve approved quotation history.
- Preserve applicable commission policy information.
- Prevent unauthorized financial changes.
- Prevent duplicate payment recording.
- Prevent duplicate commission assessment.
- Preserve applicable financial adjustments and reversals.
- Reconcile actual commission collection.

### Financial State Separation

Maintain separate records for:

- Job completion.
- Customer payment.
- Commission calculated.
- Commission due.
- Commission collected.
- Commission outstanding.
- Commission reversals and adjustments.

Customer payment is not proof of platform commission collection.

### Testing Boundary

- Clearly label simulated payments.
- Clearly label simulated settlements.
- Use approved sandbox environments.
- Do not trigger live financial transactions during academic testing.

See [[Revenue Model]] and [[Database]].

## 11. Commercial and Humanitarian Separation

ARAN contains two distinct operational modules.

### NearFix

Commercial services involving:

- Providers.
- Customer bookings.
- Quotations.
- Jobs.
- Customer payments.
- Provider earnings.
- Commission records.

### RescueLink LK

Free humanitarian assistance involving:

- Emergency SOS.
- Relief requests.
- Donated supplies.
- Donor participation.
- Authorized volunteer coordination.
- Donation collection.
- Donation centre receipt.

### Mandatory Separation

- Keep financial and humanitarian records separate.
- Do not apply commercial fees to SOS or relief operations.
- Do not grant emergency priority in exchange for payment.
- Do not introduce premium humanitarian access.
- Do not apply commission to donated supplies.
- Do not expose private humanitarian records through commercial interfaces.
- Shared identity does not authorize unrestricted cross-module access.

## 12. Personal Information Protection

Protect applicable:

- Names.
- Phone numbers.
- Email addresses.
- Account information.
- Profile information.
- Identity documents.
- Customer addresses.
- Donor addresses.
- Recipient information.
- Emergency contacts.
- Medical or emergency information.

### Minimum Necessary Sharing

- Share only information required for the authorized operation.
- Limit access according to role, ownership and purpose.
- Avoid unnecessary exposure of sensitive fields.
- Do not publish private beneficiary information.
- Do not expose identity documents to unrelated users.

Exact data retention, consent and deletion policies require legal and owner review.

## 13. Location Privacy

References: MF-10, MF-21, MF-51.

Protect precise location information.

### NearFix Location

- Share customer service location only with authorized participants.
- Restrict unrelated provider access.
- Protect customer address and contact information.

### RescueLink Location

- Protect precise SOS locations.
- Protect affected-person and recipient locations.
- Restrict donor pickup locations to authorized participants.
- Restrict volunteer access to approved assignment information.
- Permit authorized emergency location correction where applicable.

### Location Integrity

- Never fabricate GPS coordinates.
- Preserve location accuracy where available.
- Preserve location capture timestamps.
- Support approved manual location.
- Distinguish actual GPS from manually entered location.
- Do not represent simulated location as actual device GPS.

See [[Shared Features]].

## 14. Emergency SOS Security and Safety

Reference: MF-51.

Emergency SOS must remain accessible to eligible registered users and guests.

### Mandatory Rules

- SOS is always free.
- SOS must not consume ordinary guest quota.
- SOS must not require donor registration.
- SOS must not require volunteer registration.
- SOS must not require payment.
- SOS must not require pickup or delivery QR/OTP.
- AI must never automatically reject SOS reports.
- Protect sensitive emergency information.
- Require actual server acknowledgement before displaying successful receipt.
- Preserve authorized review history.

### Emergency Status Integrity

Server acknowledgement means the server has acknowledged receipt of the SOS.

It does not establish:

- Emergency responder dispatch.
- Emergency contact message delivery.
- Government agency acceptance.
- Guaranteed rescue.

Do not claim confirmed partnerships or live emergency agency participation without evidence.

See [[RescueLink LK]].

## 15. Emergency Contact Privacy

Reference: MF-50.

Required protections:

- Emergency contacts must belong to the correct account.
- Restrict contact retrieval to authorized access.
- Restrict contact creation, editing and deletion.
- Protect phone numbers and contact names.
- Emergency contacts remain optional.
- Emergency reporting must remain available without configured contacts.

Adding, editing or removing an emergency contact must not automatically send emergency communications.

Notification creation does not prove notification delivery.

Related requirement: FR-21.

## 16. Relief Request and Donor Privacy

References: MF-36–43.

### Private Humanitarian Records

Protect:

- Private SOS reports.
- Medical information.
- Recipient contact information.
- Precise recipient addresses.
- Private relief request information.
- Donor personal information.

### Donor Visibility

Donors may access only approved necessary information associated with eligible donor-visible needs.

Do not expose complete private emergency reports through donor listings.

### Relief Review

- Authorized human review must determine applicable relief publication.
- AI-generated credibility flags may support review.
- AI flags must not establish final emergency decisions.
- Humanitarian assistance must remain free.

## 17. Volunteer and Assignment Security

References: MF-44–47.

Required protections:

- Validate approved volunteer status.
- Validate authorized assignment ownership.
- Restrict access to assigned operations.
- Restrict donor pickup information to authorized participants.
- Prevent unauthorized assignment acceptance.
- Prevent unauthorized collection confirmation.

New volunteer registration, dashboard, assignment and transport development remain on hold.

Existing authorized assignment infrastructure may support the current pickup verification priority.

If required assignment infrastructure is missing, record the blocker.

Do not bypass authorization or restart deferred development without approval.

## 18. Secure Donor Pickup QR and OTP

Reference: MF-47.

Status: CURRENT DEVELOPMENT PRIORITY.

Actual implementation remains unverified.

### Credential Policy

Previously reported values:

| Property | Previously Reported Policy |
|---|---|
| Primary method | Secure server-generated QR token |
| Alternative method | Six-digit backup OTP |
| Validity | Five minutes |
| Failed attempts | Five |
| Reissue cooldown | Sixty seconds |
| Usage | Single-use |
| Purpose | Pickup verification only |
| Binding | Specific donation and authorized assignment |

Final policy and configuration require confirmation.

### Credential Retrieval

- Only authorized participants may retrieve applicable credentials.
- Validate donor ownership.
- Validate donation eligibility.
- Validate existing assignment prerequisites.
- Prevent unauthorized credential retrieval.

### Credential Verification

The backend must validate:

- Authenticated identity.
- Authorized volunteer role.
- Correct assigned volunteer.
- Correct donation.
- Correct assignment.
- Credential purpose.
- Credential validity.
- Credential expiration.
- Applicable failed-attempt limits.
- Previous credential consumption.
- Actual collected quantities.

### Credential Invalidation

- QR and OTP are alternative methods.
- Successful QR verification invalidates the corresponding OTP.
- Successful OTP verification invalidates the corresponding QR.
- Reissue invalidates previous credentials.
- Pickup credentials cannot verify recipient delivery.
- Delivery credentials cannot verify donor pickup.

### Credential Storage

- Do not store plaintext credential secrets.
- Do not expose credential secrets in logs.
- Do not expose secrets in administrator reports.
- Protect credential generation and verification.
- Prevent unauthorized credential reuse.

Actual credential storage and verification mechanisms require inspection.

Related requirements: BR-13, FR-19, RULE-13, AC-16, AC-17.

## 19. Atomic Pickup Verification

Successful pickup verification must consume the applicable credential and persist actual collected quantities as one atomic operation.

Required workflow:

Authorized Verification
→ Assignment and Ownership Validation
→ Credential Validation
→ Actual Quantity Validation
→ Atomic Credential Consumption
→ Collection Persistence
→ Authoritative Response

### Security Requirements

- Prevent concurrent duplicate collection.
- Prevent QR and OTP from being consumed independently for the same pickup.
- Prevent partial collection confirmation.
- Prevent unauthorized quantity updates.
- Prevent unprotected quantity-only pickup confirmation.
- Preserve actual collection records.

If collection persistence fails, the system must not display successful collection.

The previously generated pickup database migration requires separate approval before application.

See [[Database]] and [[APIs]].

## 20. Donation Centre Receipt Security

References: MF-42–43.

### Mandatory Rules

- Only an authorized receiving role may confirm actual receipt.
- Donors cannot independently confirm official receipt.
- Validate the correct donation and centre.
- Preserve actual received quantities.
- Prevent duplicate receipts.
- Prevent duplicate inventory updates.
- Centre receipt must not be treated as recipient delivery.
- Centre drop-off must not create a volunteer pickup assignment.

Actual receiving-role permissions require confirmation.

Related requirements: FR-20, AC-18.

## 21. Humanitarian Quantity Integrity

Reference: MF-49.

Maintain separate quantities for:

- Requested.
- Offered.
- Allocated.
- Collected.
- Centre-received.
- Delivered.
- Remaining.

### Protection Rules

- Prevent unauthorized quantity changes.
- Prevent duplicate quantity updates.
- Do not count offered quantities as delivered.
- Do not count collected quantities as delivered.
- Do not count centre receipt as recipient delivery.
- Preserve verified partial fulfilment.
- Do not automatically close an entire relief request after one partial delivery.

Surplus, allocation and final closure policies require approval.

Advanced inventory and allocation development remain on hold.

Related requirement: AC-19.

## 22. AI Security and Safety

AI-assisted matching and humanitarian credibility analysis remain proposed capabilities.

Chatbot development was reported by the team, but actual runtime behavior and external AI configuration remain unverified.

### Mandatory AI Boundaries

- AI may flag duplicate or inconsistent requests.
- AI may support authorized human review.
- AI must never automatically reject an emergency SOS.
- AI must not fabricate emergency information.
- AI must not guarantee rescue.
- AI must not claim confirmed emergency agency participation.
- Protect sensitive personal and emergency information.

### Suggested AI Integration Safeguards

The following are additional recommended design checks:

- Minimize personal information sent to external AI services.
- Keep private credentials out of AI prompts.
- Restrict unnecessary transfer of precise emergency locations.
- Verify AI responses before publishing safety-critical guidance.

These safeguards are design recommendations, not verified implementation.

Actual AI provider, model, configuration and data-handling arrangements require verification.

## 23. Offline SOS Security — ON HOLD

References: MF-52–54.

Future offline SOS functionality must support:

- Secure local persistence.
- Stable logical submission identifiers.
- Account isolation.
- Original emergency timestamps.
- Original location information.
- Approved retry behavior.
- Duplicate prevention.
- Authoritative server acknowledgement.

### Mandatory Safety Boundary

An offline SOS must display "Not sent" until actual server acknowledgement.

### SMS Fallback Boundary

- Opening a native SMS composer does not prove SMS transmission.
- SMS transmission does not establish ARAN server acknowledgement.
- Use only approved recipient information.
- Do not automatically send emergency SMS.
- Protect unnecessary sensitive information.

Offline SOS, durable offline storage, automatic synchronization and new emergency SMS development remain on hold.

Do not resume deferred development without separate owner approval.

## 24. Database Security

Current technology direction:

ASP.NET Core Web API
→ Entity Framework Core
→ Supabase PostgreSQL

### Required Controls

- Secure database connections.
- Authorized backend access.
- Appropriate database permissions.
- Secure secret storage.
- Transaction integrity.
- Account ownership validation.
- Commercial and humanitarian data separation.
- Duplicate prevention.
- Auditable privileged changes.

### Migration Security

- Inspect existing migration history.
- Review proposed schema changes.
- Obtain required owner approval.
- Verify the authorized target database.
- Preserve unrelated existing records.
- Verify actual migration outcomes.

Do not perform unauthorized database resets, exports or backups.

Actual database permissions, schema and migration status require verification.

See [[Database]].

## 25. Credential and Secret Management

Never store the following in the shared Second Brain vault, public repositories, screenshots, ordinary documentation or application logs:

- Production passwords.
- Administrator passwords.
- Authentication tokens.
- JWT signing secrets.
- Plaintext OTPs.
- Pickup QR token secrets.
- Database passwords.
- Private database connection strings.
- Supabase secret or service-role keys.
- Email provider secrets.
- Payment gateway secrets.
- AI provider API keys.

### Required Handling

- Use approved secure configuration mechanisms.
- Restrict credential access.
- Avoid exposing credentials in frontend builds.
- Keep secrets outside source-controlled configuration.
- Redact sensitive information from test evidence.

Actual secret-management configuration requires inspection.

## 26. Administrator Security

References: MF-30–31, MF-55.

Required protections:

- Separate authorized administrator credentials.
- Backend administrator authentication.
- Server-side role and permission checks.
- Authorized record retrieval.
- Authorized decision persistence.
- Sensitive information protection.
- Auditable privileged actions.
- Commercial and humanitarian data separation.

### Administrator Restrictions

- Do not rely solely on Angular route guards.
- Do not grant unrestricted access through frontend role changes.
- Do not fabricate dashboard statistics.
- Do not substitute fictional records when live API requests fail.
- Do not expose plaintext authentication or pickup credentials.

See [[Admin Panel]].

## 27. Audit and Accountability

Preserve appropriate audit records for authorized sensitive operations.

### Applicable Operations

- Provider approval and rejection.
- Volunteer approval and rejection.
- Labor pricing changes.
- Exceptional cancellation decisions.
- Complaint review.
- Financial adjustments.
- Commission reversals.
- SOS location correction.
- Relief publication.
- Pickup verification.
- Donation centre receipt.

### Logical Audit Information

- Authorized actor.
- Action performed.
- Timestamp.
- Linked record reference.
- Applicable reason.
- Applicable previous and updated state.
- Relevant supporting evidence.

These are logical audit requirements, not confirmed database column names.

Never record passwords, plaintext OTPs or private credential secrets in audit logs.

## 28. Test Data and Shared Vault Privacy

The ARAN Second Brain is a shared academic knowledge base.

### Allowed Documentation

- Synthetic test data.
- Redacted screenshots.
- Sanitized API examples.
- Approved test account references.
- Non-sensitive technical configuration.
- Actual test results with sensitive information removed.

### Restricted Documentation

- Production credentials.
- Private beneficiary records.
- Real emergency reports containing personal information.
- Unredacted identity documents.
- Private medical information.
- Real payment credentials.
- Unnecessary personal contact information.
- Precise private locations.

Use authorized isolated test environments.

Do not trigger real emergency communications or live financial transactions during academic testing.

## 29. Security Verification Checklist

Reference: MF-67.

### Authentication

- [ ] Verify actual authentication configuration.
- [ ] Verify password hashing.
- [ ] Verify email OTP validation.
- [ ] Verify incorrect and expired OTP handling.
- [ ] Verify authorized sessions.
- [ ] Verify logout behavior.
- [ ] Verify account switching.

### Authorization and Privacy

- [ ] Verify server-side role checks.
- [ ] Verify unauthorized administrator access rejection.
- [ ] Verify unauthorized cross-account access rejection.
- [ ] Verify ownership checks.
- [ ] Verify provider approval restrictions.
- [ ] Verify donor self-activation.
- [ ] Verify account cache isolation.
- [ ] Verify identity document protection.
- [ ] Verify customer location protection.
- [ ] Verify emergency contact protection.
- [ ] Verify commercial and humanitarian separation.

### Guest Security

- [ ] Verify three-request quota enforcement.
- [ ] Verify failed requests do not consume quota.
- [ ] Verify duplicate submissions do not consume additional quota.
- [ ] Verify module switching does not reset quota.
- [ ] Verify SOS quota exemption.
- [ ] Verify concurrent quota protection.

### NearFix Security

- [ ] Verify concurrent booking acceptance protection.
- [ ] Verify quotation ownership.
- [ ] Verify quotation approval history.
- [ ] Verify separate work-start authorization.
- [ ] Verify customer-confirmed completion.
- [ ] Verify payment and completion separation.
- [ ] Verify financial record access restrictions.
- [ ] Verify duplicate payment prevention.
- [ ] Verify duplicate commission prevention.
- [ ] Verify separate commission collection records.

### RescueLink Security

- [ ] Verify actual SOS persistence.
- [ ] Verify accurate server acknowledgement.
- [ ] Verify private emergency record protection.
- [ ] Verify donor-visible information restrictions.
- [ ] Verify assigned volunteer authorization.
- [ ] Verify unauthorized pickup credential retrieval rejection.
- [ ] Verify incorrect QR/OTP rejection.
- [ ] Verify expired credential rejection.
- [ ] Verify incorrect assignment rejection.
- [ ] Verify credential reuse prevention.
- [ ] Verify alternative credential invalidation.
- [ ] Verify reissue invalidation.
- [ ] Verify concurrent QR/OTP duplicate protection.
- [ ] Verify atomic collection persistence.
- [ ] Verify unauthorized centre receipt rejection.
- [ ] Verify duplicate receipt prevention.
- [ ] Verify actual quantity integrity.

### Infrastructure Security

- [ ] Verify TLS configuration.
- [ ] Verify approved CORS configuration.
- [ ] Verify secure secret storage.
- [ ] Verify authorized database connectivity.
- [ ] Verify database permissions.
- [ ] Verify migration status.
- [ ] Verify audit records.
- [ ] Verify sensitive information is excluded from logs.
- [ ] Verify test evidence is appropriately redacted.

Unchecked items indicate outstanding verification.

No successful security test is claimed by this checklist.

See [[Testing]].

## 30. Current Development Priorities

Source: MF-71.

Security-sensitive current priorities include:

- Secure donor pickup QR/OTP integration.
- NearFix Angular administration.
- RescueLink Angular administration.
- Essential integration corrections.
- Server-side authorization verification.
- Database persistence verification.
- End-to-end testing.
- Regression testing.
- Final owner acceptance.

Preserve existing approved security controls.

Do not weaken security to achieve successful demonstration results.

## 31. Development Currently On Hold

Source: MF-72.

- New volunteer registration.
- Volunteer dashboard.
- Volunteer assignment.
- Volunteer transport.
- Recipient delivery QR/OTP.
- Offline SOS.
- Durable offline storage.
- Automatic offline synchronization.
- New emergency SMS functionality.
- Advanced inventory and allocation.

Existing authorized functionality may be inspected or tested.

Do not resume deferred development without separate owner approval.

## 32. Development Security Restrictions

Source: MF-73.

- Inspect existing implementation before making changes.
- Reuse existing approved components.
- Preserve existing architecture and project structure.
- Do not create unauthorized duplicate repositories.
- Do not install unapproved dependencies.
- Do not apply unapproved database migrations.
- Do not perform unauthorized Git write operations.
- Do not export private database records without authorization.
- Do not perform unauthorized database resets.
- Do not weaken authentication.
- Do not weaken TLS.
- Do not introduce unrestricted CORS.
- Do not fabricate API responses or test results.

Record actual blockers instead of bypassing security requirements.

## 33. Legal, Privacy and Operational Review

The following remain pending:

- Applicable legal review.
- Data protection compliance assessment.
- Approved privacy policy.
- Approved terms and consent wording.
- Personal data retention periods.
- Emergency record retention periods.
- Approved account deletion procedures.
- External provider data-handling review.
- Institutional participation approval.
- Production emergency operation approval.
- Live payment processing approval.
- Final owner acceptance.

Do not claim legal compliance or operational readiness without supporting evidence and applicable approval.

## 34. Current Security Verification Status

| Security Area | Evidence Status |
|---|---|
| JWT authentication | Team-reported; implementation unverified. |
| Password hashing | Required; actual configuration unverified. |
| RBAC | Required; actual enforcement unverified. |
| Server-side ownership checks | Required; implementation unverified. |
| TLS | Required; configuration unverified. |
| CORS | Actual configuration unverified. |
| Guest quota protection | Requirements defined; runtime unverified. |
| Booking concurrency | Required; enforcement unverified. |
| Financial integrity | Policy defined; implementation unverified. |
| Personal information protection | Required; enforcement unverified. |
| Location privacy | Required; enforcement unverified. |
| Emergency contact protection | Requirements defined; runtime unverified. |
| Pickup QR/OTP | Current priority; implementation unverified. |
| Atomic pickup transaction | Required; implementation unverified. |
| Donation centre receipt security | Requirements defined; runtime unverified. |
| Administrator security | Current priority; implementation unverified. |
| Database permissions | Pending inspection. |
| Audit records | Requirements defined; implementation unverified. |
| Offline SOS security | ON HOLD. |
| Recipient delivery security | ON HOLD. |
| Legal and operational approval | Pending. |

No security control is marked verified without supporting evidence.

## 35. Open Security Decisions

| Topic | Required Confirmation |
|---|---|
| Authentication | Actual JWT and session configuration. |
| Password protection | Actual hashing algorithm and configuration. |
| Authorization | Actual role policies and ownership checks. |
| API security | Actual TLS and CORS configuration. |
| Guest identity | Approved identity and conversion policy. |
| Pickup credentials | Final credential policy and storage mechanism. |
| Pickup migration | Separate owner approval before application. |
| Donation centres | Approved receiving-role permissions. |
| AI privacy | Actual provider and data-handling arrangements. |
| Data retention | Approved retention and deletion policy. |
| Legal compliance | Applicable legal review. |
| Operational readiness | Actual security and end-to-end test evidence. |

## Source References

- ARAN BRD v1.5, MF-03–10: Shared account and location functionality.
- MF-11–31: NearFix operational and financial requirements.
- MF-32–55: RescueLink operational requirements.
- MF-47–49: Pickup credential and quantity integrity.
- MF-50–54: Emergency contacts, SOS and deferred offline functionality.
- MF-67: Security and privacy verification.
- MF-71–73: Development priorities, holds and restrictions.
- BR-01 and BR-06: Original security-related business references.
- NFR-01, NFR-02, NFR-07 and NFR-08: Original security-related non-functional references.
- Commission-Only Revenue Model, 6 November 2026.
- Previous Security and Privacy note.

Source verification note:
This update uses previously documented BRD v1.5 requirements and the existing Security and Privacy note. The original latest BRD could not be retrieved through the current source search. Exact source wording and requirement references require rechecking against the original document.

Additional suggested safeguards are explicitly identified as design recommendations.

## Related Knowledge

- [[Architecture]]
- [[Technology Stack]]
- [[APIs]]
- [[Database]]
- [[Shared Features]]
- [[NearFix]]
- [[RescueLink LK]]
- [[Admin Panel]]
- [[Requirements]]
- [[Revenue Model]]
- [[Testing]]
- [[Setup Guide]]
- [[Pending Work]]
- [[Decision History]]
- [[Source Register]]
