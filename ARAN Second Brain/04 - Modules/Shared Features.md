---
status: team-reported
updated: 2026-12-09
tags: [aran]
---

---
title: ARAN Shared Features
brd_version: "1.5"
source_date: 2026-12-09
status: requirements-defined
tags:
  - aran
  - shared-features
  - authentication
  - user-management
---

# Shared Features

## Overview

ARAN provides common functionality shared between NearFix and RescueLink LK.

The platform uses a shared account system with authorized operational roles while maintaining separate commercial and humanitarian workflows, permissions, sensitive records and financial data.

Source: ARAN BRD v1.5, MF-03–10, MF-50–51.

Implementation and runtime behavior remain unverified unless supported by separate evidence.

## 1. Application Entry Flow

Reference: MF-03

Open Application
→ Splash Screen
→ Welcome Screen
→ Language Selection
→ Login / Register / Continue as Guest
→ Authentication or Authorized Guest Session
→ Common ARAN Home
→ Select NearFix or RescueLink LK

### Supported Languages

- English
- Tamil
- Sinhala

The actual screen order and implemented language coverage require verification.

Related requirements: FR-01, FR-16, BR-04.

## 2. Normal User Registration

Reference: MF-04

### Registration Workflow

1. Open the Welcome Screen.
2. Select Register.
3. Enter required personal information.
4. Enter email address.
5. Enter phone number.
6. Enter password.
7. Confirm password.
8. Accept Terms and Conditions.
9. Submit registration.
10. Receive email verification OTP.
11. Enter OTP.
12. Backend verifies OTP.
13. Account creation is confirmed.
14. Login.
15. Navigate to Common ARAN Home.

### Required Validation

- Required fields.
- Valid email format.
- Valid phone-number format.
- Password requirements.
- Password confirmation.
- Duplicate email prevention.
- Incorrect OTP handling.
- Expired OTP handling.
- OTP resend.
- Network failure handling.
- Backend failure handling.

Successful account creation must only be displayed after actual backend confirmation.

Email OTP implementation remains unverified.

Related requirement: FR-01.

## 3. Authentication and Session Management

Reference: MF-05

### Authentication Direction

- JWT-based authentication reported by the team.
- Role-Based Access Control (RBAC).
- Backend authentication and authorization.
- Authorized session management.

Actual JWT configuration and server-side role enforcement require source-code inspection and runtime verification.

### Login Workflow

Login Screen
→ Enter Email and Password
→ Backend Authentication
→ Retrieve Authorized Roles
→ Create Authorized Session
→ Common ARAN Home

### Additional Authentication Functionality

The following functionality must be verified against the actual implementation:

- Google Sign-In.
- Apple Sign-In.
- Forgot Password.
- Password Reset.
- Session Restoration.
- Token Refresh.
- Logout.
- Account Switching.

External authentication providers and email delivery must not be described as operational without supporting evidence.

Related requirements: FR-01, NFR-01, NFR-02.

## 4. Guest User System

Reference: MF-06

### Guest Entry Workflow

Welcome Screen
→ Continue as Guest
→ Guest Agreement
→ Accept Agreement
→ Create Authorized Guest Identity
→ Common ARAN Home
→ Access Eligible Features

### Guest Quota

A guest may submit a maximum of three qualifying ordinary requests using one stable authorized guest identity.

The quota is shared across applicable NearFix and RescueLink LK operations.

| Operation | Consumes Guest Quota |
|---|---|
| Browsing application content | No |
| Viewing service providers | No |
| Failed request submission | No |
| Duplicate submission | No additional usage |
| Successfully persisted qualifying ordinary request | Yes |
| Emergency SOS | No |
| Switching between modules | Does not reset quota |

### Quota Enforcement

- Maintain a stable guest identity.
- Enforce quota through the backend.
- Prevent duplicate quota consumption.
- Preserve quota across module switching.
- Require registration or login after three qualifying ordinary requests.
- Never block emergency SOS because ordinary guest quota is exhausted.
- Keep essential humanitarian assistance accessible.

### Pending Decisions

- Exact qualifying ordinary request types.
- Guest-to-account conversion policy.
- Guest history preservation policy.

Related requirements: BR-12, FR-18, RULE-11, AC-13.

## 5. Common ARAN Home

Reference: MF-07

The Common ARAN Home provides access to applicable:

- NearFix.
- RescueLink LK.
- Common Profile.
- Role Switching.
- Emergency Contacts.
- Notifications.
- Existing History.
- Swipe SOS.

The actual home options must follow the approved existing UI.

## 6. Shared Account and Operational Roles

Reference: MF-08

One authorized ARAN account may contain multiple approved operational roles.

### Operational Roles

| Role | Activation Requirement |
|---|---|
| Normal User | Successful registration and verification |
| NearFix Provider | Provider application and administrator approval |
| RescueLink Donor | Self-activation after accepting donor agreement |
| RescueLink Volunteer | Administrator approval; new development on hold |
| Administrator | Separately authorized administrator credentials |
| Guest | Approved guest agreement and authorized guest session |

These six operational roles are distinct from the five primary stakeholder categories.

NGO coordinators, authorized responders and donation centre receiving roles require separately defined permissions and approval. They are not assumed to be active login roles.

### Role Switching Rules

- Role switching must not create duplicate accounts.
- Only authorized roles may access restricted functionality.
- Pending or rejected applications must not grant operational privileges.
- Backend authorization is mandatory.
- Shared identity must not provide unrestricted cross-module access.
- Commercial and humanitarian records must remain separate.
- Donor activation does not require administrator approval.

Related requirements: BR-01, BR-06, BR-12, FR-01, RULE-14.

## 7. Common Profile

Reference: MF-09

Applicable profile functionality:

- Personal information.
- Profile photograph.
- Contact information.
- Language settings.
- Become a Provider.
- Become a Donor.
- Become a Volunteer.
- Switch Role.
- Emergency Contacts.
- Account settings.
- Security settings.
- Logout.

New volunteer development remains on hold.

### Account Consistency

- Preserve authorized account information when switching roles.
- Preserve applicable account history.
- Restrict profile information to authorized users.
- Prevent another account from accessing previous-account cached information.
- Maintain account isolation.

Related requirements: FR-01, FR-21, NFR-02.

## 8. Common GPS, Maps and Location Services

Reference: MF-10

### Technology Direction

| Technology | Purpose |
|---|---|
| Geolocator | Device GPS and location capture |
| OpenStreetMap | Map data |
| flutter_map | Flutter map display |
| Haversine | Straight-line distance calculation |
| Approved routing service | Road-route navigation |
| Approved geocoding service | Address and location lookup |
| Google Open Location Code | Local Plus Code generation |
| url_launcher | External navigation and native SMS composer |

Actual installed packages, versions and external service providers require verification.

Offline SOS and new emergency SMS functionality remain on hold.

### Location Requirements

- Current device location.
- Latitude and longitude.
- Location permissions.
- Location accuracy.
- Location capture timestamp.
- Approved manual location.
- Last-known location where approved.
- Nearby distance calculation.
- Road navigation.

### Location Rules

- Never fabricate GPS coordinates.
- Distinguish straight-line distance from road-route distance.
- Protect sensitive customer and emergency locations.
- Request appropriate location permissions.
- Emergency reporting must remain accessible when GPS or map services are unavailable.

Related requirements: FR-05, FR-09, BR-02, BR-06.

## 9. Emergency Contacts

Reference: MF-50

### Workflow

Common Profile
→ Emergency Contacts
→ Add Contact
→ Enter Approved Name and Phone Number
→ Save
→ Backend Persistence
→ Retrieve Own Contacts
→ Edit or Remove Contact

### Rules

- Emergency contacts belong to the correct account.
- Contact configuration is optional.
- Adding, editing or removing contacts must not automatically send emergency messages.
- Emergency access must remain available without configured contacts.
- Contact information must remain protected.
- Notification creation is not proof of delivery.

Related requirements: FR-21, NFR-02, AC-11.

## 10. Common Swipe SOS

Reference: MF-51

### Online SOS Workflow

Common ARAN Home
→ Swipe SOS
→ Select Emergency Category
→ Retrieve GPS or Approved Manual Location
→ Enter Applicable Emergency Information
→ Review
→ Submit SOS
→ Backend Validation
→ PostgreSQL Persistence
→ Authoritative Server Acknowledgement
→ Authorized Administrator Retrieval
→ Approved Emergency Contact Notification Where Supported

### Previously Discussed Emergency Categories

- Flood.
- Landslide.
- Fire.
- Medical.
- Trapped.
- Other.

Exact approved form fields and notification behavior require verification.

### Mandatory SOS Rules

- Emergency SOS is always free.
- Available to eligible registered users and guests.
- Does not consume ordinary guest quota.
- Does not require payment.
- Does not require donor registration.
- Does not require volunteer registration.
- Does not require pickup or delivery QR/OTP.
- AI must not automatically reject SOS reports.
- Actual server acknowledgement is required.
- Notification status must be accurate.
- Server acknowledgement does not mean emergency dispatch.
- No guaranteed rescue or unverified agency partnership claims.

Offline SOS, durable local storage, automatic synchronization and new emergency SMS functionality remain on hold.

Related requirements: BR-02, FR-02, FR-05, RULE-01, RULE-02, AC-01.

## 11. Common Notifications

Notifications support applicable:

- Booking requests.
- Provider responses.
- Quotation updates.
- Work-start authorization.
- Job progress and completion.
- Payment status.
- Provider approval.
- Relief request updates.
- Donation status.
- Approved emergency notifications.

Notification creation, transmission and delivery must be distinguished.

Actual push notification and SMS integration status remain unverified.

## 12. Chatbot Functionality

### NearFix Chatbot

Reported by the team as assigned development work completed by Reshapthanan (Rishi).

### RescueLink LK Chatbot

Reported by the team as assigned development work completed by Reshapthanan (Rishi).

Actual chatbot implementation, integrations, accuracy and runtime behavior remain unverified.

AI-assisted service matching and humanitarian request credibility analysis are proposed capabilities.

AI may identify suspicious or duplicate humanitarian requests for human review but must never automatically reject an emergency SOS.

## 13. Common Administration

Shared administrative responsibilities include authorized:

- Account management.
- Role approval and access control.
- Moderation.
- Operational oversight.
- Audit records.
- Reporting.

NearFix and RescueLink LK administrative workflows must retain separate permissions and records.

Actual implemented dashboard functionality remains pending verification.

## 14. Accessibility and Low-Data Access

Required direction:

- English, Tamil and Sinhala language support.
- Accessible emergency controls.
- Readable text and contrast.
- Appropriate touch targets.
- Clear status and error messages.
- Data-efficient access.

Actual language coverage, accessibility and low-data behavior require testing.

Offline functionality remains on hold where specified by the current BRD.

Related requirements: BR-04, FR-16, NFR-03, NFR-04, NFR-05.

## 15. Shared Security and Privacy Rules

- Enforce authentication and authorization on the backend.
- Do not rely solely on frontend route guards.
- Protect personal information and identity documents.
- Protect precise locations and emergency contacts.
- Prevent unauthorized cross-account access.
- Maintain account-specific cached data.
- Prevent duplicate account and role creation.
- Keep humanitarian and commercial records separate.
- Require specific consent before permitted cross-module disclosure.
- Maintain auditable privileged decisions.
- Never expose passwords, OTPs, API keys or database credentials.
- Do not display fabricated success states.
- Clearly distinguish simulated, demonstration and real records.

## 16. Implementation Status

| Feature | Current Evidence Status |
|---|---|
| JWT and RBAC | Team-reported; enforcement unverified |
| Registration and email OTP | Requirements defined; runtime unverified |
| Login and session management | Requirements defined; runtime unverified |
| Guest quota | Requirements defined; runtime unverified |
| Shared account and role switching | Requirements defined; runtime unverified |
| Common profile | Requirements defined; runtime unverified |
| GPS and maps | Technical direction documented; implementation unverified |
| Emergency contacts | Requirements defined; runtime unverified |
| Online SOS | Requirements defined; runtime unverified |
| Notifications | Integration unverified |
| Chatbots | Assigned work reported completed; behavior unverified |
| Admin functionality | Requirements defined; implementation unverified |
| Trilingual UI | Required direction; coverage unverified |
| New volunteer development | ON HOLD |
| Offline SOS and SMS development | ON HOLD |

## Source References

- ARAN BRD v1.5, pages 4–5: Scope and operational roles.
- Pages 8–11: MF-03–10, common ARAN functionality.
- Page 25: MF-50–51, emergency contacts and online SOS.
- Pages 26–27: Offline functionality and development holds.
- Pages 30–31: Integrations, security and privacy.
- Page 44: Current development priorities and holds.
- Team Olympus information collected on 8–9 December 2026.

## Related Knowledge

- [[Architecture]]
- [[Security and Privacy]]
- [[Stakeholders]]
- [[Screens]]
- [[Requirements]]
- [[User Journeys]]
- [[USPs]]
- [[Testing]]
- [[Decision History]]
- [[Admin Panel]]

