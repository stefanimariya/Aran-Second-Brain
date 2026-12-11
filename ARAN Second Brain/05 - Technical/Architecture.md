---
status: team-reported
updated: 2026-12-09
tags: [aran]
---

---
title: ARAN System Architecture
brd_version: "1.5"
source_date: 2026-12-09
status: architecture-defined
tags:
  - aran
  - architecture
  - technical
  - backend
  - frontend
  - database
---

# Architecture

## Overview

ARAN is an integrated software platform comprising two operational modules:

- NearFix — commercial nearby professional services.
- RescueLink LK — free disaster and humanitarian assistance.

Both modules use shared account functionality while maintaining separate commercial and humanitarian workflows, permissions, sensitive records and financial information.

Current architecture baseline: ARAN BRD v1.5, Section 13, dated 9 December 2026.

Actual repository configuration, deployment topology, installed dependencies, API routes, database schema and runtime behavior remain unverified.

## 1. Current System Architecture

The current technical direction consists of:

| Component | Technology | Responsibility |
|---|---|---|
| Mobile and web frontend | Flutter / Dart | Normal-user, provider, donor and applicable guest interfaces. |
| Administrator frontend | Angular / TypeScript | NearFix and RescueLink administration. |
| Backend | ASP.NET Core Web API | Authentication, authorization, validation and business logic. |
| Backend language | C# | Server-side application development. |
| Data access layer | Entity Framework Core | Backend database access and persistence. |
| Database | Supabase PostgreSQL | Authoritative application records. |
| Authentication | JWT reported by team | Authorized identity and session management; actual configuration unverified. |
| Authorization | Role-Based Access Control | Server-side role, ownership and permission enforcement. |

This architecture replaces the historical Dart Shelf backend direction.

## 2. System Architecture Diagram

```mermaid
flowchart TD
    U["Normal User / Guest"]
    P["NearFix Provider"]
    D["RescueLink Donor"]
    V["Volunteer - New Development On Hold"]
    A["Administrator"]

    U --> F["Flutter Mobile / Web"]
    P --> F
    D --> F
    V --> F

    A --> ANG["Angular Admin Panel"]

    F --> API["ASP.NET Core Web API"]
    ANG --> API

    API --> AUTH["Authentication and Authorization"]
    AUTH --> BL["Business Logic and Validation"]

    BL --> NF["NearFix Commercial Operations"]
    BL --> RL["RescueLink Humanitarian Operations"]
    BL --> SH["Shared Account Operations"]

    NF --> EF["Entity Framework Core"]
    RL --> EF
    SH --> EF

    EF --> DB["Supabase PostgreSQL"]
```

This is a logical architecture diagram based on the current requirements direction.

It does not represent verified source-code classes, physical deployment services or database table names.

## 3. Request and Data Flow

Current required request path:

Flutter or Angular Client
→ API Request
→ Authentication
→ Server-Side Authorization
→ Business Validation
→ Application Business Logic
→ Entity Framework Core
→ PostgreSQL Persistence
→ Authoritative API Response
→ Frontend Status Update

### Architecture Rules

- Frontend clients must access application records through authorized server APIs.
- Restricted operations require backend authorization.
- Frontend route guards alone are insufficient.
- Validate account ownership and operational permissions.
- Database records must remain authoritative.
- Successful frontend states require actual backend confirmation.
- Do not fabricate API responses.
- Keep commercial and humanitarian data logically separated.

## 4. Flutter Frontend

Repository:

https://github.com/dakshana2005-droid/Aran-Flutter_Frontend

Technology direction:

- Flutter.
- Dart.
- Mobile application.
- Web application.

### Common Functionality

- Application entry.
- Registration and email OTP.
- Authentication and session management.
- Guest identity.
- Shared ARAN home.
- Common profile.
- Role switching.
- Emergency contacts.
- Notifications.

### NearFix Functionality

- Provider registration.
- Provider dashboard.
- Customer service discovery.
- Booking.
- Itemized quotations.
- Work-start authorization.
- Job lifecycle.
- Payment and commission records.
- Reviews and history.

### RescueLink Functionality

- Disaster information.
- Shelter discovery.
- Safety guidance.
- Help requests.
- Online SOS.
- Donor activation.
- Donation management.
- Pickup verification.
- Existing authorized volunteer functionality.

New volunteer development, recipient delivery verification and offline SOS development remain on hold.

Actual supported Flutter platforms, screen inventory and implemented functionality require verification.

See [[Shared Features]], [[NearFix]] and [[RescueLink LK]].

## 5. Angular Administrator Frontend

Repository:

https://github.com/anojanselvarathinam/Aran-Angular-Frontend.git

Technology direction:

- Angular.
- TypeScript.
- Authorized administrator application.

### NearFix Administration

Applicable responsibilities:

- User management.
- Provider approval.
- Service categories.
- Labor pricing.
- Booking and job management.
- Exceptional cancellation review.
- Complaints.
- Payment and commission management.
- Reports and audit.

### RescueLink Administration

Applicable responsibilities:

- SOS management.
- Relief request management.
- Donor and donation records.
- Pickup verification.
- Donation centre receipt.
- Existing volunteer and delivery records.
- Existing inventory.
- Disaster information.
- Shelter management.
- Reports and audit.

Angular and Flutter must display matching authoritative backend records.

Actual administrator pages and operations require verification.

See [[Admin Panel]].

## 6. ASP.NET Core Backend

Repository:

https://github.com/anojanselvarathinam/Aran-Backend

Current technology direction:

- ASP.NET Core Web API.
- C#.
- Entity Framework Core.
- Supabase PostgreSQL.

### Backend Responsibilities

The backend is responsible for:

- Authentication.
- Session and role validation.
- Server-side authorization.
- Account ownership validation.
- Guest quota enforcement.
- Provider and volunteer approval restrictions.
- Service discovery and booking rules.
- Quotation approval.
- Work-start authorization.
- Job completion.
- Financial calculations and reconciliation.
- Emergency SOS persistence.
- Relief and donation operations.
- Secure pickup verification.
- Donation centre receipt.
- Quantity tracking.
- Audit and privileged decisions.

These are required responsibilities, not verified controller or service implementations.

Exact ASP.NET Core version, project structure, controllers, routes and middleware require source-code inspection.

Do not assume the existence of specific classes or endpoints.

## 7. Entity Framework Core

Entity Framework Core is the current database access technology specified in BRD v1.5.

Required data access responsibilities include:

- Authorized database queries.
- Application record persistence.
- Transaction management.
- Concurrency-safe operations.
- Duplicate prevention.
- Relationship integrity.
- Approved schema migrations.

Actual EF Core configuration, mapped entities, relationships and migrations require verification.

Do not confuse:

- EF Core mapped entities.
- DbSet declarations.
- Database migrations.
- Actual PostgreSQL tables.

These are different technical inventory categories.

No database migration may be applied without required owner approval.

## 8. Supabase PostgreSQL

Supabase PostgreSQL is the current database direction.

PostgreSQL records must provide authoritative persisted application state.

### Logical Data Groups

| Data Group | Representative Information |
|---|---|
| Accounts and roles | Identity, verified contacts, languages, role approvals and session ownership. |
| Guest identity | Stable guest identifier and qualifying request quota. |
| Providers and categories | Skills, coverage, availability, provider approvals and protected identity evidence. |
| Labor pricing | Approved service prices and pricing history. |
| Bookings | Customer, provider, schedule, location, references and booking status. |
| Quotations and jobs | Itemized charges, approved quotation versions, work authorization and status timestamps. |
| Payments and commission | Eligible labor, materials, payment states, commission obligations, settlements and adjustments. |
| SOS and emergency contacts | Emergency category, urgency, affected count, location provenance, acknowledgement and notification evidence. |
| Disaster information and shelters | Sources, publication dates, expiry, verification, location and capacity. |
| Relief and donations | Requests, offers, allocation, collection, centre receipt, delivery and remaining quantities. |
| Assignments and credentials | Authorized assignment, donation binding, purpose, expiration, attempts and consumption. |
| Audit and complaints | Actor, action, time, reason, linked references and applicable evidence. |

These are logical data requirements.

They are not confirmed physical database table names.

Actual Supabase project configuration, connection settings, schema, relationships, migration history and hosting arrangements require verification.

See [[Database]].

## 9. Shared Identity and Module Separation

ARAN uses a shared authorized account direction.

Current operational roles:

- Normal User.
- NearFix Provider.
- RescueLink Donor.
- RescueLink Volunteer.
- Administrator.
- Guest.

These operational roles are distinct from the five primary stakeholder categories.

### Role Activation

| Role | Authorization Requirement |
|---|---|
| Normal User | Registration and verification. |
| Provider | Administrator approval. |
| Donor | Self-activation after agreement. |
| Volunteer | Administrator approval; new development on hold. |
| Administrator | Separately authorized credentials. |
| Guest | Stable authorized guest identity. |

Shared account identity must not allow unrestricted access to unrelated module records.

### Commercial Data Boundary

NearFix records include:

- Bookings.
- Quotations.
- Jobs.
- Customer payments.
- Provider earnings.
- Commission obligations and collections.

### Humanitarian Data Boundary

RescueLink records include:

- Emergency SOS.
- Relief requests.
- Donated supplies.
- Donor and volunteer records.
- Pickup verification.
- Donation centre receipt.
- Humanitarian quantities.

SOS, donated aid and humanitarian coordination must remain free.

No humanitarian data or activities may be treated as commercial sales.

## 10. Transaction and Concurrency Requirements

The backend and database must support transaction-safe operations.

| Operation | Required Protection |
|---|---|
| Guest request submission | Consume quota only for successfully persisted qualifying ordinary requests. |
| Provider booking acceptance | Prevent concurrent conflicting accepted bookings. |
| Quotation approval | Preserve the approved quotation version and customer decision. |
| Job completion | Record actual confirmed completion and release provider availability. |
| Commission assessment | Prevent duplicate financial ledger creation. |
| Pickup QR/OTP verification | Atomically consume credential and persist actual collected quantities. |
| Donation centre receipt | Prevent duplicate receipt and inventory updates. |
| Offline synchronization | Idempotent retry and duplicate prevention; development on hold. |

Exact transaction implementation and database constraints require verification.

Related requirements: NFR-07, NFR-09, FR-19, AC-14, AC-16, AC-17.

## 11. External Integration Architecture

The current BRD identifies the following technology and integration direction.

| Integration | Purpose | Current Evidence / Boundary |
|---|---|---|
| Geolocator | Device GPS | Installed configuration unverified. |
| OpenStreetMap | Map data | Actual configuration unverified. |
| flutter_map | Flutter map display | Installed version unverified. |
| Haversine | Straight-line distance | Actual implementation unverified. |
| Routing service | Road navigation | Specific external provider unconfirmed. |
| Geocoding service | Address lookup | Specific external provider unconfirmed. |
| Open Location Code | Local Plus Code generation | Offline SOS workflow on hold. |
| url_launcher | Navigation and native SMS composer | Actual package configuration unverified; new emergency SMS on hold. |
| Email OTP | Account verification | Integration unverified. |
| Google and Apple Sign-In | Optional authentication | Integration unverified. |
| Push notifications | Operational updates | Delivery capability unverified. |
| Speech-to-text | Applicable request input | Implementation unverified. |
| Text-to-speech | Accessible safety guidance | Implementation unverified. |
| Payment gateway | Commercial payment testing | Sandbox or simulation only until live approval. |
| AI services | Matching and request credibility analysis | Proposed; actual integration unverified. |
| Disaster information services | Attributed disaster information | Live government integration unconfirmed. |
| NGO and responder systems | Conditional humanitarian coordination | No confirmed live participation. |
| Secure QR/OTP | Donation pickup verification | Current development priority. |
| X-Y positioning | Historical positioning research | Experimental; not a reliable GPS replacement. |

See [[APIs]] for detailed integration records.

## 12. Security Architecture

The system must enforce:

- TLS.
- Secure credential handling.
- Password hashing.
- Backend authentication.
- Server-side role authorization.
- Account ownership validation.
- Account isolation.
- Purpose-limited data access.
- Protection of identity documents.
- Protection of sensitive location information.
- Protection of emergency contacts.
- Protection of financial records.
- Guest quota enforcement.
- Secure QR/OTP handling.
- Auditable privileged operations.

Do not expose passwords, OTPs, API keys or database credentials.

Do not weaken authentication, TLS or CORS restrictions to make integration tests pass.

Actual security controls and enforcement require verification.

See [[Security and Privacy]].

## 13. Authoritative Data and State Integrity

The frontend must display actual application state obtained through the authorized backend.

### NearFix

Keep separate:

- Booking acceptance.
- Provider arrival.
- Quotation approval.
- Work-start authorization.
- Job completion.
- Customer payment.
- Commission due.
- Commission collected.

### RescueLink

Keep separate:

- SOS submission.
- Server acknowledgement.
- Authorized human review.
- Emergency notification status.
- Donation offered.
- Donation collected.
- Donation centre receipt.
- Recipient delivery.
- Relief fulfilment.

Server acknowledgement does not establish emergency responder dispatch.

Donation collection and centre receipt do not establish recipient delivery.

Simulated, demonstration and real records must remain distinguishable.

## 14. Current Development Priorities

Source: BRD v1.5, MF-71.

1. Pickup QR and OTP integration.
2. NearFix Angular administration.
3. RescueLink Angular administration.
4. Essential integration corrections.
5. Actual customer and provider browser journeys.
6. Approved bug identification and correction.
7. End-to-end testing.
8. Regression testing.
9. Final owner acceptance.

Prioritize actual frontend, backend and database integration.

Do not restart completed development unnecessarily.

## 15. Architecture Boundaries and Development Holds

Source: BRD v1.5, MF-72.

The following development areas remain on hold:

- New volunteer registration.
- Volunteer dashboard.
- New volunteer assignment.
- Volunteer transport.
- Recipient delivery QR and OTP.
- Offline SOS.
- Durable offline SOS storage.
- Automatic offline synchronization.
- New emergency SMS functionality.
- Advanced inventory and allocation.

Preserve existing implementation and original requirements.

Existing authorized functionality may be inspected or tested without restarting deferred development.

Separate owner approval is required before resuming deferred development.

## 16. Historical Architecture Decisions

Earlier project documents recorded different technology proposals.

| Historical Source / Direction | Technologies | Current Status |
|---|---|---|
| Earlier NearFix proposal | Firebase / Firestore | Historical alternative. |
| Earlier RescueLink master proposal | React / FastAPI / PostgreSQL | Historical alternative. |
| BRD v1.3 and previous team-reported direction | Flutter / Angular / Dart Shelf / PostgreSQL | Superseded technical direction. |
| Earlier Angular sender client | Donor-facing functionality | Historical interface direction; actual implementation unverified. |
| ARAN BRD v1.5 | Flutter / Angular / ASP.NET Core / C# / EF Core / Supabase PostgreSQL | Current architecture direction; draft for review. |

The earlier Second Brain recorded that no development-stage technology change had been reported at that time.

BRD v1.5 now explicitly replaces the Dart Shelf architecture direction.

The exact date of the actual backend migration and whether all migration work has been completed remain unverified.

Do not describe historical technologies as part of the current architecture unless actual repository evidence establishes their continued use.

See [[Decision History]].

## 17. Deployment and Runtime Configuration

The following details require verification:

| Configuration | Current Status |
|---|---|
| Flutter version | Unverified. |
| Angular version | Unverified. |
| ASP.NET Core version | Unverified. |
| C# target framework | Unverified. |
| EF Core version | Unverified. |
| PostgreSQL version | Unverified. |
| Supabase connection configuration | Unverified. |
| Backend hosting provider | Pending confirmation. |
| Flutter deployment | Pending confirmation. |
| Angular deployment | Pending confirmation. |
| Frontend URLs | Pending verification. |
| Backend URL and port | Pending verification. |
| OpenAPI endpoint | Pending verification. |
| Environment configuration | Pending verification. |
| Database migration status | Pending verification. |

Do not invent ports, deployment URLs, package versions or connection strings.

Never record live credentials in the Second Brain.

See [[Setup Guide]].

## 18. Technical Verification Checklist

- [ ] Inspect Flutter repository configuration.
- [ ] Verify supported mobile and web platforms.
- [ ] Inspect Angular repository configuration.
- [ ] Inspect ASP.NET Core backend project configuration.
- [ ] Verify C# target framework.
- [ ] Verify Entity Framework Core configuration.
- [ ] Verify authorized Supabase PostgreSQL connectivity.
- [ ] Verify actual authentication mechanism.
- [ ] Verify server-side role enforcement.
- [ ] Verify account isolation.
- [ ] Verify actual API routes and operations.
- [ ] Verify OpenAPI documentation.
- [ ] Verify actual EF Core mapped entities.
- [ ] Verify authorized PostgreSQL schema.
- [ ] Verify migration status.
- [ ] Verify frontend and backend connectivity.
- [ ] Verify Flutter and Angular authoritative state consistency.
- [ ] Verify transaction and duplicate-prevention behavior.
- [ ] Verify actual external integrations.
- [ ] Verify deployment and startup configuration.

Unchecked items indicate outstanding evidence collection.

No successful runtime verification is claimed in this note.

## Source References

- ARAN BRD v1.5, pages 4–5: Scope and operational roles.
- Pages 10–11: Common GPS and location technology direction.
- Pages 23–24: Secure pickup verification.
- Pages 29–30: Architecture, logical data requirements and integrations.
- Pages 30–31: Non-functional and security requirements.
- Page 32: Acceptance criteria.
- Pages 33–43: Technical verification and handover requirements.
- Pages 44–45: Development priorities, holds and restrictions.
- BRD v1.3: Historical architecture direction.
- Earlier NearFix and RescueLink master documents: Historical technology alternatives.
- Offline X-Y Tracking Formal English Guide: Historical positioning research.
- Team-supplied repository references and technical information.

## Related Knowledge

- [[Architecture Canvas]]
- [[Technology Stack]]
- [[Database]]
- [[APIs]]
- [[GitHub Repositories]]
- [[Security and Privacy]]
- [[Setup Guide]]
- [[Requirements]]
- [[Shared Features]]
- [[NearFix]]
- [[RescueLink LK]]
- [[Admin Panel]]
- [[Testing]]
- [[Decision History]]
- [[Source Register]]
