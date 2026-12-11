---
status: team-reported
updated: 2026-12-09
tags: [aran]
---

---
title: ARAN Technology Stack
brd_version: "1.5"
source_date: 2026-12-09
status: technical-direction-defined
tags:
  - aran
  - technology-stack
  - development
  - technical
---

# Technology Stack

## Overview

ARAN uses Flutter, Angular, ASP.NET Core Web API, Entity Framework Core and Supabase PostgreSQL as its current technical direction.

Current authority: ARAN BRD v1.5, dated 9 December 2026.

Actual installed frameworks, package versions, repository configuration and runtime integrations require verification.

The current BRD replaces the historical Dart Shelf backend direction.

## 1. Core Technology Stack

| Layer | Current Technology | Purpose | Verification |
|---|---|---|---|
| Mobile frontend | Flutter | Mobile application interfaces | Repository supplied; not inspected |
| Web frontend | Flutter Web | Applicable web application interfaces | Runtime unverified |
| Flutter language | Dart | Frontend application development | Actual version unverified |
| Admin frontend | Angular | NearFix and RescueLink administration | Repository supplied; not inspected |
| Admin frontend language | TypeScript | Administrator application development | Actual version unverified |
| Backend | ASP.NET Core Web API | Server-side APIs and business logic | Current BRD direction; repository not inspected |
| Backend language | C# | Backend application development | Target framework unverified |
| ORM / Data access | Entity Framework Core | Database access and persistence | Configuration unverified |
| Database | Supabase PostgreSQL | Authoritative application records | Schema and connection configuration unverified |
| API documentation | OpenAPI | API operation documentation and verification | Actual endpoint unverified |
| Authentication | JWT | Authorized identity and sessions | Team-reported; configuration unverified |
| Authorization | RBAC | Role-based access control | Server-side enforcement unverified |

## 2. Frontend Technologies

### Flutter and Dart

Used as the current technical direction for:

- Common ARAN functionality.
- Normal-user interfaces.
- NearFix customer interfaces.
- NearFix provider interfaces.
- RescueLink normal-user interfaces.
- RescueLink donor interfaces.
- Applicable guest interfaces.
- Existing authorized volunteer functionality.

New volunteer development remains on hold.

Actual mobile and web platform support requires verification.

### Angular and TypeScript

Used as the current technical direction for:

- Administrator authentication.
- NearFix administration.
- RescueLink LK administration.
- Operational management.
- Authorized reports and audit records.

Actual administrator pages and functionality require verification.

See [[Admin Panel]].

## 3. Backend Technologies

### ASP.NET Core Web API

Current backend framework specified by BRD v1.5.

Required responsibilities:

- Authentication and authorization.
- Business validation.
- Account and role management.
- Guest quota enforcement.
- NearFix booking and job operations.
- Payment and commission calculations.
- RescueLink SOS and humanitarian operations.
- Secure pickup QR and OTP verification.
- Database persistence.
- Audit and reporting.

### C#

Current backend programming language.

Actual C# target framework and project configuration require inspection.

### Entity Framework Core

Current ORM and data access technology.

Required responsibilities:

- Database queries.
- Entity relationships.
- Record persistence.
- Transactions.
- Concurrency-safe operations.
- Approved database migrations.

Actual mapped entities and migration status require verification.

Do not apply database migrations without required owner approval.

See [[Architecture]] and [[Database]].

## 4. Database Technology

### Supabase PostgreSQL

Current database direction for:

- Accounts and operational roles.
- Guest identities and quota.
- Providers and service categories.
- Bookings and quotations.
- Jobs and financial records.
- Emergency SOS reports.
- Emergency contacts.
- Relief requests and donations.
- Pickup verification.
- Donation centre receipts.
- Disaster information and shelters.
- Audit records.

These are logical data groups, not verified physical table names.

### Database Access Direction

Flutter / Angular
→ ASP.NET Core Web API
→ Entity Framework Core
→ Supabase PostgreSQL

Frontend clients must use authorized server APIs.

Actual database schema, connection configuration, hosting arrangements and migration history require verification.

## 5. Maps and Location Technologies

Source: BRD v1.5, MF-10 and Section 13.2.

| Technology | Purpose | Verification |
|---|---|---|
| Geolocator | Capture actual device GPS coordinates | Installed package unverified |
| OpenStreetMap | Map data | Configuration unverified |
| flutter_map | Flutter map display | Installed version unverified |
| Haversine | Straight-line distance calculation | Implementation unverified |
| Routing service | Road-route navigation | Exact provider unconfirmed |
| Geocoding service | Address and location lookup | Exact provider unconfirmed |
| Google Open Location Code | Local Plus Code generation | Offline workflow on hold |
| url_launcher | External navigation and native SMS composer | Package configuration unverified |

### Location Rules

- Never fabricate GPS coordinates.
- Preserve location accuracy and capture timestamps.
- Support approved manual location.
- Distinguish straight-line distance from road distance.
- Protect sensitive location information.
- Do not guarantee disaster-safe routes.

Offline SOS and new emergency SMS development remain on hold.

Plus Code generation identifies a location but does not transmit it.

See [[APIs]] and [[Shared Features]].

## 6. Authentication and Security Technologies

| Technology / Mechanism | Purpose | Status |
|---|---|---|
| JWT | Authentication token and authorized session management | Team-reported; actual configuration unverified |
| RBAC | Role-based access control | Required; enforcement unverified |
| Email OTP | Registration and account verification | Integration unverified |
| Google Sign-In | Optional authentication | Implementation unverified |
| Apple Sign-In | Optional authentication | Implementation unverified |
| TLS | Secure network communication | Required; configuration unverified |
| Password hashing | Secure password storage | Required; implementation unverified |
| Secure QR token | Donor pickup verification | Current development priority |
| Backup OTP | Alternative pickup verification | Current development priority |

### Mandatory Security Direction

- Enforce authorization on the backend.
- Frontend route guards alone are insufficient.
- Validate account ownership.
- Maintain account and module isolation.
- Protect sensitive personal and financial records.
- Prevent credential reuse and duplicate operations.
- Do not expose passwords, OTPs, API keys or database credentials.
- Do not weaken authentication, TLS or CORS.

Exact authentication packages, hashing algorithms and token configuration must be verified.

See [[Security and Privacy]].

## 7. External Integration Technologies

| Integration | Intended Purpose | Current Boundary |
|---|---|---|
| Push notifications | Booking, donation and applicable disaster updates | Delivery capability unverified |
| Email delivery | Account verification OTP | Provider unconfirmed |
| SMS | Applicable emergency communications | New emergency SMS development on hold |
| Speech-to-text | Applicable voice input | Implementation unverified |
| Text-to-speech | Accessible safety guidance | Implementation unverified |
| AI integration | Service matching and request credibility analysis | Proposed; actual integration unverified |
| Payment gateway | NearFix commercial payment processing | Sandbox or simulation only until live approval |
| Disaster information services | Disaster updates and shelter information | Live government integration unconfirmed |
| NGO and responder systems | Conditional humanitarian coordination | No confirmed live integration |
| QR/OTP verification | Secure donor pickup | Current development priority |
| Device sensors and X-Y positioning | Historical relative-position research | Experimental; not reliable independent GPS replacement |

AI may flag SOS reports for human review but must never automatically reject them.

Humanitarian operations remain free.

See [[APIs]].

## 8. Design Tools

| Tool | Purpose | Evidence Status |
|---|---|---|
| Google Stitch | UI/UX design and screen development | Team-reported; design link supplied |

Google Stitch project:

https://stitch.withgoogle.com/projects/509300809159499365

Actual exported screens and their relationship to implemented frontend screens require verification.

See [[Screens]] and [[Design System]].

## 9. Collaboration and Project Management Tools

The following tools were reported by Team Olympus:

| Tool | Purpose |
|---|---|
| GitHub | Source-code repositories and team development |
| WhatsApp | Team communication and coordination |
| Microsoft Excel | Task tracking and responsibility management |

Obsidian is used for the ARAN Second Brain knowledge base.

These tools are separate from the application runtime technology stack.

## 10. Source-Code Repositories

| Project | Repository |
|---|---|
| Flutter frontend | https://github.com/dakshana2005-droid/Aran-Flutter_Frontend |
| Backend | https://github.com/anojanselvarathinam/Aran-Backend |
| Angular frontend | https://github.com/anojanselvarathinam/Aran-Angular-Frontend.git |

Repositories were supplied by the team.

Actual repository contents, branches, dependencies and implementation status require inspection.

See [[GitHub Repositories]].

## 11. Historical Technologies

Earlier project documents recorded alternative technical directions.

| Technology | Historical Purpose | Current Status |
|---|---|---|
| Dart Shelf REST API | Previous backend direction | Superseded by ASP.NET Core Web API in BRD v1.5 |
| Dart backend | Earlier server-side development direction | Historical; Dart remains current for Flutter |
| Firebase / Firestore | Earlier NearFix database proposal | Historical alternative |
| React | Earlier RescueLink frontend proposal | Historical alternative |
| FastAPI | Earlier RescueLink backend proposal | Historical alternative |
| Angular sender client | Earlier donor-facing interface direction | Historical interface direction; implementation unverified |

Preserve historical technical decisions for traceability.

The actual date of the backend technology migration and its completion status remain unverified.

Do not introduce historical technologies into current development without supporting repository evidence and approval.

See [[Decision History]].

## 12. Technology Version Register

Actual versions must be obtained from authorized project configuration.

| Technology | Installed Version |
|---|---|
| Flutter SDK | Pending verification |
| Dart SDK | Pending verification |
| Angular | Pending verification |
| TypeScript | Pending verification |
| Node.js | Pending verification |
| .NET SDK | Pending verification |
| ASP.NET Core | Pending verification |
| C# target framework | Pending verification |
| Entity Framework Core | Pending verification |
| PostgreSQL | Pending verification |
| Geolocator | Pending verification |
| flutter_map | Pending verification |
| Open Location Code implementation | Pending verification |
| url_launcher | Pending verification |

Node.js is included as a proposed Angular environment verification item, not a confirmed installed version or deployment component.

Do not invent framework versions or install new dependencies without required approval.

## 13. Technology Verification Checklist

- [ ] Verify Flutter and Dart versions.
- [ ] Verify Angular and TypeScript versions.
- [ ] Verify required Node.js environment.
- [ ] Verify ASP.NET Core project configuration.
- [ ] Verify .NET SDK and target framework.
- [ ] Verify Entity Framework Core configuration.
- [ ] Verify authorized Supabase PostgreSQL connectivity.
- [ ] Verify authentication mechanism.
- [ ] Verify server-side role enforcement.
- [ ] Verify installed location packages.
- [ ] Verify routing and geocoding providers.
- [ ] Verify notification and speech integrations.
- [ ] Verify payment sandbox configuration.
- [ ] Verify pickup QR/OTP functionality.
- [ ] Verify actual OpenAPI endpoint.
- [ ] Verify database migration status.
- [ ] Verify actual deployment and startup configuration.

No successful verification is claimed by this checklist.

## 14. Development Restrictions

Source: BRD v1.5, MF-72–73.

- Preserve existing architecture and folder structures.
- Reuse existing approved technologies where possible.
- Do not install unapproved dependencies.
- Do not apply unapproved database migrations.
- Do not weaken security to resolve integration problems.
- Do not create duplicate repositories.
- Do not perform unauthorized Git write operations.
- Preserve existing deferred functionality.
- Do not resume deferred development without separate owner approval.

Current pickup QR/OTP and Angular administration priorities must be implemented within authorized architectural boundaries.

## Source References

- ARAN BRD v1.5, pages 10–11: Common GPS, maps and location technology direction.
- Page 23–24: Secure pickup verification.
- Pages 29–30: Architecture, data and integration register.
- Pages 30–31: Security and non-functional requirements.
- Pages 33–43: Technical verification and handover.
- Pages 44–45: Development restrictions and current priorities.
- BRD v1.3: Historical technical direction.
- Earlier NearFix and RescueLink project documents: Historical alternatives.
- Team-supplied technology, repository and collaboration information.

## Related Knowledge

- [[Architecture]]
- [[Setup Guide]]
- [[APIs]]
- [[Database]]
- [[GitHub Repositories]]
- [[Security and Privacy]]
- [[Admin Panel]]
- [[Design System]]
- [[Screens]]
- [[Decision History]]
- [[Source Register]]
