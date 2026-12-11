---
status: current
updated: 2026-12-09
tags: [aran]
---

---
title: ARAN AI Context
knowledge_base_version: "1.1"
brd_version: "1.5"
source_date: 2026-12-09
updated: 2026-12-11
status: working-project-context
tags:
  - aran
  - ai-context
  - olympus
  - knowledge-base
---

# AI_CONTEXT

## 1. Purpose

This document provides the working project context for AI assistants supporting Team Olympus.

Use this context when assisting with:

- Requirements analysis.
- Software development.
- UI/UX design.
- Database and API development.
- Integration.
- Testing and quality assurance.
- Project documentation.
- Academic presentations.
- Technical handover.
- Knowledge-base maintenance.

Read the relevant project notes and source documents before making significant recommendations.

Do not invent missing project information.

## 2. Project Identity

| Attribute | Information |
|---|---|
| Project name | ARAN |
| Team | Team Olympus |
| Institution | Unicom TIC |
| Country | Sri Lanka |
| Project type | Academic software project |
| Project commencement | 15 October 2026 |
| Previously reported submission target | 10 December 2026 |
| Tagline | Connecting People. Empowering Communities. |
| Knowledge base | ARAN Second Brain |
| Knowledge-base version | V1.1 |

Actual academic submission completion remains unverified.

ARAN is the team-confirmed umbrella name, superseding earlier combined project labels.

Olympus refers to the project team.

### Project Modules

NearFix:
Commercial nearby professional services.

RescueLink LK:
Free disaster and humanitarian assistance.

Both modules share authorized account functionality but must maintain separate operational workflows, permissions, sensitive records and financial information.

See [[Project Overview]] and [[Project Timeline]].

## 3. Vision and Mission

### Vision

To build a connected, safer and more supportive Sri Lanka through accessible technology.

### Mission

To connect people with nearby skilled professionals for everyday needs and facilitate access to information, assistance and community resources during disasters through a single digital platform.

## 4. Source Authority

Use the following source precedence according to the topic being discussed.

### Latest Explicit Team Decisions

Use the latest explicit and authorized team decisions for:

- Project identity.
- Scope changes.
- Team responsibilities.
- Development priorities.
- Development restrictions.
- Project progress.
- Approved business and technical changes.

### Commission-Only Revenue Model

The 6 November 2026 Commission-Only Revenue Model is the controlling source for commercial monetization.

It supersedes earlier revenue assumptions.

It does not replace unrelated BRD requirements.

### ARAN BRD v1.5

Document date: 9 December 2026.

Current working requirements and technical direction.

Document status: Review draft.

Use the current requirements direction for:

- Shared ARAN functionality.
- NearFix workflows.
- RescueLink LK workflows.
- Operational roles.
- Administrator functionality.
- Technical architecture.
- Acceptance criteria.
- Development priorities.
- Development holds.
- Testing and verification.

The original v1.5 document must be available for exact requirement wording and source verification.

### BRD v1.3

Preserve as the historical requirements baseline.

Do not use older requirements to override the current v1.5 direction or newer authorized decisions.

### Earlier Project Documents

Earlier master documents, project summaries and revenue proposals are historical planning references.

Do not silently combine conflicting versions.

### Implementation Evidence

Actual source code, runtime behavior, database records and test evidence determine what is implemented and verified.

Requirements describe intended behavior.

Implementation evidence describes actual behavior.

If they conflict, record the discrepancy rather than silently changing the requirements or claiming compliance.

See [[Source Register]], [[Decision History]] and [[Requirements]].

## 5. Operational Roles

ARAN identifies six operational roles.

| Role | Activation Boundary |
|---|---|
| Normal User | Registration and verification. |
| NearFix Provider | Administrator-approved application. |
| RescueLink Donor | Self-activation after donor agreement. |
| RescueLink Volunteer | Administrator approval; new development on hold. |
| Administrator | Separately authorized credentials. |
| Guest | Authorized guest identity and agreement. |

These six operational roles are distinct from the five primary stakeholder categories.

NGO coordinators, external responders and donation centre receiving personnel require separately approved permissions.

Do not assume that they are active additional login roles.

No confirmed live institutional partnerships are established.

See [[Stakeholders]].

## 6. Shared ARAN Functionality

Current requirements direction includes:

- Splash and welcome screens.
- Language selection.
- Registration.
- Email OTP verification.
- Login.
- Applicable external sign-in options.
- Guest access.
- Common ARAN Home.
- Shared profile.
- Authorized role switching.
- Emergency contacts.
- Notifications.
- GPS and approved manual location.
- Swipe SOS.

Supported language direction:

- English.
- Tamil.
- Sinhala.

Actual language coverage and implemented functionality require verification.

Role switching must not create duplicate accounts.

Protect account-specific data and cached information.

See [[Shared Features]].

## 7. Guest Access Rules

A guest may submit a maximum of three successfully persisted qualifying ordinary requests using a stable authorized guest identity.

Rules:

- Browsing does not consume quota.
- Viewing providers does not consume quota.
- Failed submissions do not consume quota.
- Duplicate submissions do not consume additional quota.
- Switching modules does not reset quota.
- SOS never consumes ordinary guest quota.
- Essential humanitarian access must remain available.
- Backend quota enforcement is mandatory.

Require login or registration after the ordinary request quota is exhausted.

Exact qualifying ordinary request types and guest-to-account history conversion remain approval-dependent.

References: MF-06, FR-18, RULE-11, AC-13.

## 8. NearFix Context

NearFix connects customers with eligible nearby professional service providers.

Previously documented categories include:

- Mechanics.
- Plumbing.
- Electricians.
- AC repair.
- Locksmiths.
- Cleaning.
- Carpentry.
- Phone repair.

Actual configured service categories require verification.

### Customer Journey

Service Discovery
→ Location
→ Eligible Provider
→ Booking Request
→ Provider Acceptance
→ Navigation and Arrival
→ Itemized Quotation
→ Customer Quotation Approval
→ Separate Work-Start Authorization
→ Job In Progress
→ Provider Completion Request
→ Customer Confirms Completion
→ Provider Availability Released
→ Customer Payment
→ Eligible Commission Assessment
→ Feedback and History

### Provider Journey

Normal User
→ Provider Application
→ Administrator Approval
→ Authorized Provider Role
→ Provider Dashboard
→ Booking Acceptance
→ Navigation
→ Quotation
→ Authorized Work
→ Completion
→ Payment and Earnings Records

### Mandatory Business Rules

- Provider privileges require administrator approval.
- One provider may have only one active accepted booking unless an approved exception exists.
- Prevent concurrent conflicting booking acceptance.
- Preserve itemized quotation history.
- Separate labor, materials and replacement parts.
- Revised quotations require renewed customer consent.
- Quotation approval and work-start authorization are separate.
- Provider completion request is not customer-confirmed completion.
- Provider availability must be released after confirmed completion or another approved release operation.
- Provider availability must not remain locked solely because payment is pending.
- Do not invent timing policies, penalties, refunds or transport reimbursement.
- Urgent commercial service is not official emergency response.

See [[NearFix]] and [[User Journeys]].

## 9. Commercial Revenue Rules

Authority: Commission-Only Revenue Model, 6 November 2026.

Commission applies only to the final eligible labor amount of a completed and paid NearFix job.

| Eligible Labor Portion | Commission Rate |
|---|---|
| First LKR 10,000 | 10% |
| Next LKR 40,000 | 15% |
| Portion above LKR 50,000 | 20% |

These rates are progressive, not flat rates applied to the entire labor amount.

Separately itemized materials and replacement parts are excluded.

### Formula

For eligible labor amount L:

Commission =
0.10 × min(L, 10000)
+ 0.15 × min(max(L - 10000, 0), 40000)
+ 0.20 × max(L - 50000, 0)

### Expected Calculation Examples

| Eligible Labor (LKR) | Commission (LKR) |
|---:|---:|
| 5,000 | 500 |
| 10,000 | 1,000 |
| 15,000 | 1,750 |
| 20,000 | 2,500 |
| 50,000 | 7,000 |
| 60,000 | 9,000 |
| 100,000 | 17,000 |

These examples assume completed and fully paid jobs.

### Financial State Separation

Keep separate:

- Job completion.
- Customer payment.
- Commission calculated.
- Commission due.
- Commission collected.
- Commission outstanding.
- Commission adjustments and reversals.

Customer payment does not establish platform commission collection.

### Revenue Restrictions

Do not introduce:

- Monthly or annual subscriptions.
- Premium humanitarian access.
- Paid provider listings.
- Sponsorship revenue.
- Commission on donated supplies.
- Emergency priority for payment.

Clearly label simulated payments and settlements.

Do not execute live financial transactions during academic testing.

See [[Revenue Model]].

## 10. RescueLink LK Context

RescueLink LK supports free disaster and humanitarian assistance.

Current requirements direction includes:

- Disaster updates.
- Shelter discovery.
- Safety guidance.
- Help requests.
- Online SOS.
- Emergency contacts.
- Donor activation.
- Donation submission.
- Donation centre receipt.
- Secure pickup verification.
- Applicable humanitarian quantity tracking.
- Authorized administration.

Emergency SOS and relief assistance are separate workflows.

### Emergency SOS Journey

Emergency Details
→ Actual GPS or Approved Manual Location
→ Submit SOS
→ Backend Persistence
→ Authoritative Server Acknowledgement
→ Authorized Human Review

### Mandatory Emergency Rules

- SOS is always free.
- SOS does not consume ordinary guest quota.
- SOS does not require payment.
- SOS does not require donor registration.
- SOS does not require volunteer registration.
- SOS does not require pickup or delivery QR/OTP.
- AI may flag requests for human review.
- AI must never automatically reject SOS.
- Server acknowledgement is not emergency dispatch.
- Notification creation is not proof of delivery.
- Never guarantee rescue.
- Never claim unverified agency participation.
- Never fabricate emergency records or GPS coordinates.

### Disaster Information

Distinguish:

- Verified official information.
- Administrator-published information.
- Academic demonstration information.
- Outdated information.

Do not claim verified live feeds without evidence.

Do not guarantee shelter admission or disaster-safe navigation.

See [[RescueLink LK]].

## 11. Humanitarian Donation Workflow

Donor activation requires acceptance of the approved donor agreement.

Administrator approval is not required for donor self-activation.

### Relief Workflow

Relief Request
→ Authorized Review
→ Eligible Donor-Visible Need
→ Donation Offer
→ Approved Donation Method
→ Verified Collection or Authorized Centre Receipt
→ Applicable Quantity Tracking

### Donation Methods

Method A: Volunteer Pickup.

Method B: Donation Centre Drop-Off.

For volunteer pickup, use existing authorized assignment infrastructure.

For centre drop-off, only an authorized receiving role may confirm official receipt.

Do not create volunteer pickup assignments for centre drop-off donations.

### Quantity Integrity

Keep separate:

- Requested quantity.
- Offered quantity.
- Allocated quantity.
- Collected quantity.
- Centre-received quantity.
- Delivered quantity.
- Remaining requirement.

Donation offered does not mean collected.

Donation collected does not mean delivered.

Centre receipt does not mean recipient delivery.

Advanced allocation and recipient delivery development remain on hold.

All humanitarian operations remain free.

## 12. Secure Pickup QR/OTP

Reference: MF-47.

Current development priority.

### Intended Workflow

Eligible Donation
→ Existing Authorized Assignment
→ Server-Generated Pickup Credential
→ Authorized Donor Retrieves QR or Backup OTP
→ Assigned Volunteer Submits Credential
→ Backend Validates Identity, Assignment and Credential
→ Validate Actual Collected Quantities
→ Atomic Credential Consumption and Collection Persistence
→ Authoritative Status Update

### Previously Reported Credential Policy

- Secure QR token as primary verification.
- Six-digit backup OTP.
- Five-minute validity.
- Five failed attempts.
- Sixty-second reissue cooldown.
- Single-use credentials.
- Assignment-specific and donation-specific binding.

Exact credential configuration requires confirmation.

### Mandatory Security Rules

- QR and OTP are alternative methods.
- Successful QR verification invalidates the corresponding OTP.
- Successful OTP verification invalidates the corresponding QR.
- Reissue invalidates previous credentials.
- Prevent unauthorized credential retrieval.
- Prevent wrong-assignment verification.
- Prevent expired and reused credentials.
- Prevent concurrent duplicate collection.
- Atomically consume credentials and persist collected quantities.
- Do not store or log plaintext credential secrets.
- Do not allow unprotected quantity-only pickup confirmation.
- Keep pickup and delivery credentials separate.

If required assignment infrastructure is missing, record the blocker.

Do not bypass authorization or restart deferred volunteer development.

Obtain separate approval before applying the previously reported pickup database migration.

See [[RescueLink LK]], [[APIs]], [[Database]] and [[Testing]].

## 13. Offline SOS Boundary

Offline SOS development remains ON HOLD.

Future implementation must:

- Preserve original incident information.
- Preserve original timestamps and actual location.
- Use secure local storage.
- Maintain account isolation.
- Use stable logical submission identifiers.
- Prevent duplicate server-side submissions.
- Support approved retry and reconciliation.

An offline SOS must display "Not sent" until actual server acknowledgement.

A Plus Code identifies a location but does not transmit it.

Opening a native SMS composer does not establish message transmission.

SMS transmission does not establish ARAN server acknowledgement.

Do not claim guaranteed background synchronization after application termination.

Historical QR and sensor X-Y positioning research is experimental and requires known reference points.

It is not a reliable independent GPS replacement.

Do not restart offline SOS, new emergency SMS or synchronization development without owner approval.

## 14. Current Technical Architecture

Current BRD v1.5 technical direction:

| Layer | Technology |
|---|---|
| Mobile and web application | Flutter |
| Frontend language | Dart |
| Administrator frontend | Angular |
| Administrator language | TypeScript |
| Backend | ASP.NET Core Web API |
| Backend language | C# |
| Data access | Entity Framework Core |
| Database | Supabase PostgreSQL |
| API documentation | OpenAPI |
| Authentication | JWT, team-reported |
| Authorization | RBAC and server-side ownership checks |

### Logical Architecture

Flutter / Angular
→ ASP.NET Core Web API
→ Authentication and Authorization
→ Business Logic and Validation
→ Entity Framework Core
→ Supabase PostgreSQL

### Historical Technology Direction

Dart Shelf REST was the previous backend direction.

It has been superseded by ASP.NET Core Web API in the current BRD direction.

Firebase / Firestore and React / FastAPI remain historical alternatives.

Do not automatically reintroduce older technologies.

Actual backend migration completion, framework versions, repository structure, database schema, API endpoints and deployment configuration remain unverified.

See [[Architecture]], [[Technology Stack]] and [[Architecture Canvas]].

## 15. Repositories and Design Sources

### Flutter Frontend

https://github.com/dakshana2005-droid/Aran-Flutter_Frontend

### Backend

https://github.com/anojanselvarathinam/Aran-Backend

### Angular Administrator Frontend

https://github.com/anojanselvarathinam/Aran-Angular-Frontend.git

### Google Stitch

https://stitch.withgoogle.com/projects/509300809159499365

These references were supplied by the team.

Do not assume repository accessibility, current branches or actual contents without inspection.

See [[GitHub Repositories]] and [[Screens]].

## 16. External Integration Context

| Technology / Integration | Current Boundary |
|---|---|
| Geolocator | Documented GPS technology direction. |
| OpenStreetMap | Documented map data direction. |
| flutter_map | Documented map display direction. |
| Haversine | Straight-line distance calculation. |
| Routing and geocoding | Exact providers unconfirmed. |
| Google Open Location Code | Local Plus Code encoding; offline workflow on hold. |
| url_launcher | Applicable navigation and SMS composer; new emergency SMS on hold. |
| Email OTP | Actual provider and delivery unverified. |
| Google and Apple Sign-In | Actual implementation unverified. |
| Push notifications | Actual delivery capability unverified. |
| Speech-to-text | Actual implementation unverified. |
| Text-to-speech | Actual implementation unverified. |
| AI services | Provider and model unconfirmed. |
| Payment gateway | Sandbox or simulation until live approval. |
| Disaster feeds | No verified live feed. |
| NGO and responder systems | No confirmed live participation. |

Do not invent providers, API keys, endpoints, package versions or integration results.

See [[APIs]].

## 17. Administrator Application

Angular administration contains two operational areas.

### NearFix Administration

- User management.
- Provider applications and approvals.
- Service categories.
- Labor pricing.
- Bookings and jobs.
- Exceptional cancellation review.
- Complaints.
- Payments.
- Provider earnings.
- Commission due, collected and outstanding.
- Reports and audit.

### RescueLink Administration

- SOS management.
- Authorized emergency review.
- Relief requests.
- Donor and donation records.
- Pickup verification.
- Donation centre receipt.
- Existing volunteer records.
- Existing assignment and delivery records.
- Existing inventory.
- Disaster information.
- Shelters.
- Reports and audit.

Both Angular administration modules are current development priorities.

Actual implemented pages and runtime operations require verification.

Administrator permissions must be enforced on the backend.

Do not fabricate dashboard statistics or emergency records.

See [[Admin Panel]].

## 18. Current Development Priorities

Previously documented MF-71 priorities:

1. Secure donor pickup QR/OTP integration.
2. NearFix Angular administration.
3. RescueLink Angular administration.
4. Essential frontend, backend and database integration corrections.
5. Actual customer and provider browser journeys.
6. Approved bug identification and correction.
7. End-to-end testing.
8. Regression testing.
9. Final owner acceptance.

Inspect existing functionality before restarting development.

Prioritize actual application integration over repeated mock or demonstration changes.

See [[Pending Work]].

## 19. Development Currently On Hold

Previously documented MF-72 development holds:

1. New volunteer registration.
2. Volunteer dashboard development.
3. New volunteer assignment.
4. Volunteer transport.
5. Recipient delivery QR/OTP.
6. Offline SOS.
7. Durable offline SOS storage.
8. Automatic offline synchronization.
9. New emergency SMS functionality.
10. Advanced inventory and allocation.

Preserve existing code and original requirements.

Existing authorized functionality may be inspected or tested.

Do not resume deferred development without separate owner approval.

Do not treat deferred features as mandatory active development tasks.

## 20. Development Instructions for AI Assistants

Before suggesting or making code changes:

1. Inspect the supplied project files.
2. Identify the actual existing implementation.
3. Identify relevant requirements.
4. Identify the actual problem.
5. Reuse existing approved components.
6. Propose the smallest necessary correction.
7. Obtain required approval.
8. Implement the authorized correction.
9. Test the affected functionality.
10. Retest related functionality.
11. Document actual evidence.

Apply appropriate principles:

- SOLID.
- DRY.
- KISS.
- YAGNI.

Preserve existing architecture, UI conventions and folder structures.

### Approval-Dependent Changes

Do not perform the following without required authorization:

- Add new dependencies.
- Change database schema.
- Apply migrations.
- Change authentication policies.
- Change security configuration.
- Change business rules.
- Change infrastructure.
- Redesign existing interfaces.
- Create unrelated directories.
- Create duplicate repositories.
- Perform Git write operations.
- Reset databases.
- Export private database records.
- Create automatic backups or restoration checkpoints.
- Resume deferred development.

### Prohibited Shortcuts

- Disabling authentication to make tests pass.
- Weakening TLS.
- Introducing unrestricted CORS.
- Bypassing role and ownership checks.
- Bypassing email OTP verification.
- Fabricating API responses.
- Fabricating database records.
- Fabricating successful application states.
- Fabricating test results.

Record exact blockers instead of bypassing requirements.

See [[AGENTS]].

## 21. Security and Privacy Instructions

Always prioritize:

- Server-side authentication.
- Server-side authorization.
- Role and ownership validation.
- TLS.
- Salted password hashing.
- Secure secret management.
- Account isolation.
- Minimum necessary data sharing.
- Protection of precise locations.
- Protection of contact information.
- Protection of identity documents.
- Protection of private emergency records.
- Protection of financial records.
- Transaction integrity.
- Duplicate prevention.
- Auditable privileged decisions.

Do not expose:

- Passwords.
- OTPs.
- Authentication tokens.
- JWT signing secrets.
- Private connection strings.
- Database credentials.
- Supabase service-role secrets.
- Payment credentials.
- AI API keys.
- Personal beneficiary records.

Use synthetic or appropriately redacted test data.

Do not claim legal compliance or production security certification without evidence.

See [[Security and Privacy]].

## 22. UI/UX Instructions

Preserve existing approved UI designs.

### NearFix

Follow the established visual direction:

- Orange-to-gold gradient.
- Dark navy typography.
- Off-white backgrounds.
- Rounded white cards.
- Clear service categories.
- Consistent booking and status interfaces.

### RescueLink LK

Prioritize:

- Accessible emergency controls.
- Clear emergency status messages.
- Low-data access.
- English, Tamil and Sinhala wording.
- Readable typography.
- Appropriate touch targets.
- Accurate submission confirmation.

Do not redesign existing interfaces unnecessarily.

Do not create new screens before checking whether the corresponding screen already exists.

Actual UI coverage and design-to-implementation consistency require inspection.

See [[Screens]] and [[Design System]].

## 23. Testing and Verification Instructions

Use actual evidence when describing project implementation.

Distinguish:

- Requirements.
- Proposed functionality.
- Team-reported completion.
- Implemented functionality.
- Verified runtime behavior.
- Mock behavior.
- Simulated behavior.
- Deferred development.

### Test Statuses

- PASS.
- FAIL.
- PARTIAL.
- BLOCKED.
- NOT TESTED.
- NOT IMPLEMENTED.
- MOCK ONLY.
- SIMULATED.
- ON HOLD.
- AWAITING APPROVAL.

### Verification Requirements

Keep separate:

- Static analysis.
- Unit testing.
- Widget testing.
- Component testing.
- API testing.
- Integration testing.
- Database testing.
- Browser testing.
- Device testing.
- Security testing.
- Regression testing.

Do not use direct database updates or API shortcuts as substitutes for required browser user journeys.

Use authorized isolated test accounts.

Preserve existing authorized test records.

Do not trigger live emergency communications or financial transactions.

Record actual test results, bugs, evidence and modified files.

Do not invent test counts, passed tests or performance measurements.

See [[Testing]] and [[Setup Guide]].

## 24. Current Project Status

Previously reported milestones include:

- Project commencement: 15 October 2026.
- Commission-only revenue decision: 6 November 2026.
- Testing commencement: 3 December 2026.
- Integration nearing completion: previously reported in December 2026.
- Submission target: 10 December 2026.

Actual integration completion, testing results and submission status remain unverified.

Do not treat historical progress reports as current verified status.

Final owner acceptance remains pending in the available knowledge base.

No production readiness claim is established.

See [[Current Status]], [[Project Timeline]] and [[Pending Work]].

## 25. Team Olympus Responsibilities

Previously recorded team roster:

| Team Member | Reported Responsibilities |
|---|---|
| Anojan | Team leader, backend and integration. |
| Dakshana | Deputy leader and documentation. |
| Nayomi | Documentation. |
| Steffani | Frontend development. |
| Reshapthanan (Rishi) | Angular, chatbots, donation backend and QA. |
| Sinthujan | Quality assurance and testing. |
| Harushan | Final responsibility allocation and contribution details pending. |

These are previously recorded responsibilities.

Actual current task assignments and completion evidence require the latest approved team tracker.

Do not invent new responsibilities or claim individual completion without evidence.

See [[Responsibilities]].

## 26. Research Context

Previously recorded research identified:

- 32 NearFix-related problems.
- 44 disaster-related problems.

Research methods:

- Desk research.
- Existing information review.
- Team brainstorming.
- Feasibility discussions.

No surveys, interviews or fieldwork were reported.

Do not fabricate primary research, participant counts or research findings.

Research problem counts do not establish implemented feature counts.

See [[Research Summary]] and [[USPs]].

## 27. Academic Documentation Instructions

Use formal English for:

- BRDs.
- Requirements specifications.
- Technical reports.
- Testing reports.
- Supervisor-facing documents.
- Academic presentations.
- Final project handover.

When documenting requirements:

- Reference applicable existing BRD IDs.
- Preserve source terminology.
- Identify source version.
- Distinguish historical and current requirements.
- Identify pending approvals.
- Identify implementation evidence.
- Identify actual limitations.

Do not create new official requirement IDs without approval.

Local knowledge-base IDs such as UJ, PW and test case identifiers are documentation aids, not official BRD requirements.

Do not invent submission requirements, supervisor approvals or institutional acceptance.

See [[Requirements]] and [[Source Register]].

## 28. Communication Preferences

Use simple English by default.

Use Tamil or Tanglish when requested.

For coding assistance:

- Explain the approach clearly.
- Identify relevant existing files.
- Identify files that require changes.
- Explain each important step.
- Provide suitable code examples.
- Explain how to test the result.
- Identify assumptions and limitations.

Do not overwhelm the team with unnecessary complexity.

Do not suggest rebuilding existing functionality without first inspecting it.

When information is missing, state the assumption and provide a practical answer without fabricating project facts.

## 29. Knowledge-Base Navigation

Read the relevant notes according to the task.

| Task | Primary Notes |
|---|---|
| Project background | Project Overview, Project Timeline |
| Requirements | Requirements, Source Register |
| Shared functionality | Shared Features |
| NearFix development | NearFix, User Journeys, Revenue Model |
| RescueLink development | RescueLink LK, User Journeys |
| Administrator development | Admin Panel |
| System architecture | Architecture, Architecture Canvas |
| Technologies | Technology Stack |
| Backend and integrations | APIs, Database |
| Security | Security and Privacy |
| Development setup | Setup Guide, GitHub Repositories |
| Testing | Testing, Development Log Template |
| Work priorities | Pending Work, Current Status |
| Team allocation | Responsibilities |
| Research | Research Summary, USPs |
| UI/UX | Screens, Design System |
| Source conflicts | Decision History, Source Register |
| AI operating instructions | AGENTS |

Read [[AGENTS]] for additional AI working instructions where applicable.

## 30. Source Verification and Limitations

This AI context uses:

- The supplied previous AI_CONTEXT note.
- Previously documented ARAN BRD v1.5 requirements.
- The current Second Brain documentation updates.
- The established commission-only revenue policy.
- Previously recorded team decisions and project information.

A fresh source search did not retrieve the original BRD v1.5 document during this update.

Exact requirement wording, references, scope details and priority lists require final rechecking against the original source.

The current architecture is the documented technical direction, not independently verified implementation.

No repository inspection, build, test execution, database migration, deployment or submission verification was performed during this AI context update.

This note must not be used as proof of production readiness.

## Related Knowledge

- [[AGENTS]]
- [[Source Register]]
- [[Decision History]]
- [[Project Overview]]
- [[Project Timeline]]
- [[Requirements]]
- [[Shared Features]]
- [[NearFix]]
- [[RescueLink LK]]
- [[Admin Panel]]
- [[Revenue Model]]
- [[Stakeholders]]
- [[Architecture]]
- [[Technology Stack]]
- [[APIs]]
- [[Database]]
- [[GitHub Repositories]]
- [[Security and Privacy]]
- [[Setup Guide]]
- [[User Journeys]]
- [[Testing]]
- [[Pending Work]]
- [[Current Status]]
- [[Responsibilities]]
- [[Research Summary]]
- [[USPs]]
- [[Screens]]
- [[Design System]]
