---
status: proposed
updated: 2026-12-09
tags: [aran]
---

---
title: RescueLink LK
module: RescueLink LK
brd_version: "1.5"
source_date: 2026-12-09
status: requirements-defined
tags:
  - aran
  - rescuelink
  - humanitarian
  - disaster-assistance
  - donation
  - sos
---

# RescueLink LK

## Overview

RescueLink LK is the free humanitarian and disaster assistance module of ARAN.

It supports disaster information, shelter discovery, safety guidance, help requests, donor participation, donation coordination and emergency SOS reporting.

Humanitarian operations must remain separate from NearFix commercial services, permissions and financial records.

Current requirements baseline: ARAN BRD v1.5, MF-32–55.

Actual implementation, runtime behavior and institutional approval remain unverified unless supported by separate evidence.

No guaranteed rescue, confirmed government partnership or live emergency agency participation is claimed.

## 1. Core Principles

- Emergency SOS is always free.
- Humanitarian assistance is always free.
- Donated supplies are not commercial sales.
- No subscription or premium access requirement.
- Emergency reporting must remain separate from relief verification.
- AI may flag duplicate or inconsistent requests for human review.
- AI must never automatically reject emergency SOS reports.
- Server acknowledgement does not establish responder dispatch.
- Protect sensitive humanitarian and emergency information.
- Do not fabricate successful submissions or emergency records.

Related requirements: BR-01, BR-02, RULE-01, RULE-02, RULE-08.

## 2. Operational Roles

| Role | Responsibility |
|---|---|
| Normal User | Access disaster information, request help, report SOS and view own request history. |
| Guest | Access eligible functionality and emergency SOS without ordinary guest quota restrictions on SOS. |
| RescueLink Donor | Offer donated supplies, select donation method and track own donations. |
| RescueLink Volunteer | Perform authorized assigned operations. New volunteer development is ON HOLD. |
| Administrator | Manage authorized emergency, relief, donation and information records. |

### Conditional Participants

- NGO coordinators.
- Authorized emergency responders.
- Donation centre receiving personnel.
- Humanitarian organizations.

These participants require approved permissions and applicable institutional authorization.

No confirmed live participation or partnership is assumed.

See [[Stakeholders]] and [[Shared Features]].

## 3. RescueLink Home

Reference: MF-32

Common ARAN Home
→ Select RescueLink LK
→ RescueLink Home

Applicable functionality:

- Request Help.
- Disaster Updates.
- Find Shelters.
- Safety Guide.
- My Requests.
- Become a Donor.
- Become a Volunteer.
- Emergency SOS.
- Existing notifications.

Actual approved screen options and implementation require verification.

All humanitarian operations remain free.

## 4. Disaster Updates

Reference: MF-33

RescueLink Home
→ Disaster Updates
→ Retrieve Published Information
→ Filter by Category or Location
→ Select Disaster Update
→ View Details
→ Read Approved Safety Guidance

### Information Classification

| Classification | Meaning |
|---|---|
| Verified official information | Information supported by an identifiable verified official source. |
| Administrator-published information | Manually published information with appropriate source and verification labels. |
| Academic demonstration information | Synthetic or demonstration content clearly identified as such. |
| Outdated information | Information that is expired or no longer current. |

### Required Information Controls

- Identify information source.
- Display verification status.
- Display publication date.
- Display expiry or outdated status where applicable.
- Do not claim live government integration without evidence.
- Do not display fictional emergency information as actual live data.

Related requirements: BR-03, FR-04, AC-03.

## 5. Find Shelters

Reference: MF-34

RescueLink Home
→ Find Shelters
→ Current or Manual Location
→ Retrieve Eligible Published Shelters
→ View List or Map
→ Select Shelter
→ View Shelter Details
→ Navigate

Applicable shelter information:

- Shelter name.
- Address.
- Latitude and longitude.
- Distance.
- Approved capacity information.
- Existing availability.
- Approved contact information.

### Rules

- Use actual published shelter records.
- Do not fabricate locations or available capacity.
- Distinguish straight-line distance from road distance.
- Do not guarantee shelter admission or availability.
- Do not guarantee disaster-safe navigation routes.

Related requirements: FR-04, FR-05, AC-12.

## 6. Safety Guide

Reference: MF-35

RescueLink Home
→ Safety Guide
→ Select Disaster Category
→ Select Language
→ Read Approved Safety Instructions
→ Use Text-to-Speech Where Supported

### Required Languages

- English.
- Tamil.
- Sinhala.

### Accessibility

- Readable safety instructions.
- Accessible controls.
- Appropriate touch targets.
- Text-to-speech where supported.
- Clear emergency information.

Speech and offline voice capabilities depend on actual device and implementation support.

Use verified safety guidance. Never fabricate emergency instructions.

Related requirements: BR-04, FR-04, FR-16, AC-04.

## 7. Request Help

Reference: MF-36

RescueLink Home
→ Request Help
→ Select Assistance Category
→ Select Emergency or Relief Classification
→ GPS or Manual Location
→ Enter Description
→ Optional Speech-to-Text
→ Optional Photo
→ Required Contact Information
→ Review Request
→ Submit
→ Backend Validation
→ PostgreSQL Persistence
→ Authoritative Request Reference
→ My Requests

### Required Controls

- Validate applicable request fields.
- Permit approved manual location.
- Preserve accurate location information.
- Support emergency reporting when optional permissions are denied.
- Do not display successful submission without actual backend confirmation.

Previously discussed description limit: 300 characters.

The exact approved description limit and classification policy require confirmation.

Related requirements: FR-02, FR-05, FR-06.

## 8. Emergency and Relief Separation

Reference: MF-37

Emergency requests and ordinary relief requests must remain separate.

### Emergency Requests

Emergency requests concern immediate danger or urgent assistance.

Requirements:

- Free emergency reporting.
- No payment requirement.
- No donor approval requirement.
- No volunteer approval requirement.
- No pickup or delivery QR/OTP requirement.
- Authorized human review.
- Accurate emergency status.
- No automatic AI rejection.
- No ordinary guest quota consumption for SOS.

### Relief Requests

Relief requests concern humanitarian supplies and assistance, including applicable food, water and essential items.

Target workflow:

User Request
→ Authorized Review
→ Eligible Donor-Visible Need
→ Donation Offer
→ Approved Allocation
→ Authorized Collection
→ Authorized Delivery
→ Quantity-Based Fulfilment

Recipient delivery and advanced allocation development remain ON HOLD.

Emergency reporting must not depend on relief verification.

Private SOS reports must never be exposed through public donor listings.

Related requirements: BR-01, BR-02, BR-08, FR-06.

## 9. My Requests

Reference: MF-38

RescueLink Home
→ My Requests
→ Retrieve Own Requests
→ Select Request
→ View Request Details
→ View Current Status
→ View Approved Assistance Progress
→ View Verified Fulfilment Where Available

### Rules

- Retrieve actual persisted requests.
- Display authoritative request status.
- Restrict private requests to authorized users.
- Protect sensitive recipient information.
- Do not fabricate fulfilment or progress.
- Delivery verification remains deferred.

## 10. Donor Activation

Reference: MF-39

Normal User Login
→ Common Profile
→ Become a Donor
→ Enter Approved Donor Details
→ Accept Donor Agreement
→ Submit
→ Backend Role Activation
→ Switch to Donor Role
→ Donor Home

### Activation Rules

- Donor activation does not require administrator approval.
- Use the existing authorized ARAN account.
- Do not create unnecessary duplicate accounts.
- Persist actual donor role activation.
- Backend authorization remains mandatory.

Related requirements: BR-12, FR-01, RULE-14.

## 11. Donor Home

Reference: MF-40

Applicable functionality:

- Eligible relief needs.
- Donation items.
- Donation method selection.
- Active donations.
- Pickup status.
- Donation history.
- Notifications.
- Donor profile.

### Donor Privacy Boundary

Donor-visible needs must contain only approved necessary information.

Do not unnecessarily expose:

- Private SOS details.
- Medical information.
- Recipient contact numbers.
- Precise recipient addresses.
- Unrelated emergency records.

Actual implemented donor dashboard functionality requires verification.

## 12. Donation Submission

Reference: MF-41

Donor Home
→ Donation Needs
→ Select Eligible Relief Requirement
→ View Required Supplies
→ View Required Quantities
→ Select Items
→ Enter Offered Quantities
→ Select Donation Method
→ Review Donation
→ Submit Donation
→ Backend Validation
→ PostgreSQL Persistence
→ Authoritative Donation Reference
→ Donation Status

### Rules

- Validate donation quantities and authorization.
- Persist actual donation offers.
- Return actual donation references.
- Donation offered does not mean donation collected.
- Donation collected does not mean donation delivered.
- No humanitarian fee or commission.
- Prevent duplicate submissions and incorrect status changes.

Related requirements: FR-06, FR-20, RULE-08.

## 13. Donation Methods

Reference: MF-42

RescueLink LK supports two required donation methods.

### Method A — Volunteer Pickup

Donor Offers Supplies
→ Approved Assignment
→ Authorized Volunteer
→ Volunteer Acceptance
→ Donor Pickup Location
→ Pickup QR or OTP
→ Verified Collection
→ Transport
→ Recipient Delivery

Current boundaries:

- Secure pickup verification is a current development priority.
- Existing authorized volunteer assignment infrastructure may be reused.
- New volunteer registration, assignment and transport development remain ON HOLD.
- Recipient delivery verification remains ON HOLD.

### Method B — Donation Centre Drop-Off

Donor Offers Supplies
→ Select Eligible Donation Centre
→ Submit Donation
→ Navigate to Centre
→ Physical Handover
→ Authorized Centre Receipt
→ Updated Donation History

Do not create volunteer pickup assignments for donation centre drop-off operations.

Related requirements: FR-06, FR-07, FR-19, FR-20.

## 14. Donation Centre Drop-Off

Reference: MF-43

Donor Selects Centre
→ View Actual Centre Address
→ View Centre Location
→ View Accepted Supply Categories
→ Confirm Donation
→ Navigate
→ Physical Handover
→ Authorized Receiving Role Confirms Receipt
→ Database Updated
→ Donor Status Updated

### Receipt Rules

- Only an authorized receiving role may confirm receipt.
- Donors cannot independently mark donations officially received.
- Prevent duplicate receipts.
- Prevent duplicate inventory updates.
- Centre receipt is not final recipient delivery.
- Centre drop-off must not create a volunteer pickup assignment.
- Receiving-role permissions require confirmation.
- Advanced inventory, allocation and distribution require approved policies.

Related requirements: FR-20, AC-18.

## 15. Volunteer Registration — ON HOLD

Reference: MF-44

Intended workflow:

Normal User
→ Become a Volunteer
→ Enter Personal Information
→ Enter Skills
→ Enter Availability
→ Upload Approved Identity Documents
→ Applicable Verification
→ Accept Agreement
→ Submit Application
→ Pending Administrator Approval

### Rules

- Administrator reviews and approves or rejects applications.
- Only approved volunteers may access restricted operations.
- Protect identity documents and contact information.
- Pending or rejected applications must not grant volunteer privileges.

New volunteer registration development is ON HOLD.

Existing functionality may be inspected or tested where authorized.

Do not resume deferred development without separate owner approval.

## 16. Volunteer Dashboard — ON HOLD

Reference: MF-45

Intended workflow:

Approved Volunteer Login
→ Switch to Volunteer Role
→ Volunteer Dashboard
→ Retrieve Authorized Assigned Tasks
→ Open Task Details
→ Accept Task
→ Retrieve Authorized Pickup Information

### Assignment Rules

- Follow approved administrator or allocation policies.
- Volunteers may access only authorized assignments.
- Do not introduce automatic nearest-volunteer assignment without approval.
- Preserve existing assignment records.

New dashboard and assignment development remain ON HOLD.

## 17. Volunteer Pickup Journey

Reference: MF-46

Authorized Assignment
→ Volunteer Acceptance
→ View Authorized Donor Pickup Information
→ Navigate to Pickup Location
→ Confirm Arrival
→ Scan Pickup QR or Enter Backup OTP
→ Backend Verification
→ Actual Collection Confirmation
→ Transport Supplies

### Rules

- Volunteer arrival does not establish collection.
- Existing authorized volunteer infrastructure may support pickup verification.
- Do not bypass authorization if assignment infrastructure is unavailable.
- New volunteer transport development remains ON HOLD.

Pickup verification itself remains a current development priority.

## 18. Secure Donor Pickup QR and OTP

Reference: MF-47

Status: CURRENT DEVELOPMENT PRIORITY.

Actual implementation remains unverified.

### Complete Pickup Verification Workflow

Eligible Donation
→ Authorized Approved Volunteer Assignment
→ Existing Acceptance and Pickup Prerequisites
→ Server Generates Pickup Credentials
→ Donor Receives Pickup QR and Backup OTP
→ Assigned Volunteer Scans QR or Enters OTP
→ Backend Validates Credential
→ Validate Assignment and Ownership
→ Validate Expiration
→ Validate Actual Collected Quantities
→ Atomic Credential Consumption and Collection Persistence
→ Donor Status Updated
→ Existing Volunteer Status Updated
→ Angular Administrator Retrieves Actual Collection Record

### Previously Reported Credential Policy

| Property | Previously Reported Policy |
|---|---|
| Primary verification | Secure server-generated QR token |
| Alternative verification | Six-digit backup OTP |
| Validity | Five minutes |
| Failed attempts | Five |
| Reissue cooldown | Sixty seconds |
| Credential purpose | Pickup verification only |
| Credential binding | Specific assignment and donation |
| Usage | Single-use |

Exact credential policy and implementation require confirmation.

### Credential Invalidation

- QR and OTP are alternative methods for the same logical pickup.
- Successful QR verification invalidates the corresponding OTP.
- Successful OTP verification invalidates the corresponding QR.
- Reissue invalidates previous credentials.
- Pickup credentials cannot verify recipient delivery.

### Backend Security Requirements

Prevent:

- Unauthorized credential retrieval.
- Unauthorized verification.
- Incorrect assignment verification.
- Expired credential use.
- Credential reuse.
- Concurrent duplicate collection.
- Fabricated successful collection.
- Plaintext credential storage or logging.
- Unprotected quantity-only pickup verification.

### Atomic Persistence

Credential consumption and collection quantity persistence must be completed as one atomic operation.

Concurrent QR and OTP submissions must not create duplicate collection records.

### Development Restrictions

The previously generated pickup database migration requires separate approval before application.

If existing authorized assignment infrastructure cannot support secure pickup verification:

- Record the exact blocker.
- Do not bypass authorization.
- Do not restart deferred volunteer development without approval.

Related requirements: BR-13, FR-19, RULE-13, AC-16, AC-17.

## 19. Recipient Delivery QR and OTP — ON HOLD

Reference: MF-48

Intended workflow:

Verified Collection
→ Transport
→ Reach Authorized Recipient
→ Separate Recipient Delivery QR or Backup OTP
→ Authorized Volunteer Verification
→ Validate Actual Delivered Quantities
→ Atomic Delivery Confirmation
→ Update Recipient Request
→ Update Donor History
→ Update Volunteer History
→ Update Administrator Records

### Mandatory Separation

- Pickup credentials and delivery credentials must remain separate.
- Pickup QR or OTP cannot verify recipient delivery.
- Delivery QR or OTP cannot verify donor pickup.
- Verified pickup does not establish final delivery.

Recipient delivery QR and OTP development remains ON HOLD.

Do not resume development without owner approval.

Related requirements: FR-07, RULE-13.

## 20. Humanitarian Quantity Tracking

Reference: MF-49

Maintain separate quantity records.

| Quantity | Meaning |
|---|---|
| Requested | Supplies required by the relief request. |
| Offered | Supplies proposed by donors. |
| Allocated | Supplies assigned under approved allocation. |
| Collected | Supplies verified as collected. |
| Centre-received | Supplies officially received at a donation centre. |
| Delivered | Supplies actually verified as delivered to recipients. |
| Remaining | Outstanding relief requirement. |

These are separate logical quantities, not confirmed database table names.

### Fulfilment Example

| Record | Quantity |
|---|---:|
| Requested water bottles | 100 |
| First verified delivery | 30 |
| Second verified delivery | 20 |
| Total delivered | 50 |
| Remaining requirement | 50 |
| Fulfilment percentage | 50% |

This is an illustrative BRD example, not an actual donation record.

### Calculation

Remaining requirement = Requested quantity - Verified delivered quantity

Fulfilment percentage = Verified delivered quantity / Requested quantity x 100

The example assumes a positive requested quantity and delivery within the requested amount.

### Rules

- One completed delivery does not automatically complete the entire relief request.
- Offered and allocated quantities must not be treated as delivered.
- Centre receipt must not be treated as recipient delivery.
- Prevent duplicate quantity updates.
- Partial delivery, surplus donations, allocation and final closure require approved policies.
- Advanced inventory and allocation development remain ON HOLD.

Related requirements: BR-08, FR-20, AC-19.

## 21. Emergency Contacts

Reference: MF-50

Emergency contact management is shared ARAN functionality.

Common Profile
→ Emergency Contacts
→ Add Contact
→ Enter Approved Name and Phone Number
→ Save
→ Backend Persistence
→ Retrieve Own Contacts
→ Edit or Remove

### Rules

- Emergency contacts are optional.
- Contacts must belong to the correct account.
- Contact configuration must not automatically send emergency communications.
- Emergency reporting remains available without configured contacts.
- Protect emergency contact information.

See [[Shared Features]] for the common emergency contact specification.

Related requirements: FR-21, AC-11.

## 22. Online SOS

Reference: MF-51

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

### Previously Discussed Categories

- Flood.
- Landslide.
- Fire.
- Medical.
- Trapped.
- Other.

### Required SOS Information

Under FR-02:

- Emergency category.
- Urgency.
- Affected-person count.
- Actual GPS or approved manual location.
- Landmark.
- Timestamp.
- Applicable additional emergency information.

Exact approved form fields require verification.

### Mandatory SOS Rules

- Free access for eligible registered users and guests.
- No ordinary guest quota consumption.
- No payment.
- No donor registration.
- No volunteer registration.
- No pickup or delivery QR/OTP requirement.
- No automatic AI rejection.
- Actual backend acknowledgement required.
- Accurate emergency notification status.
- Allow approved manual location when GPS is unavailable.
- Never fabricate coordinates.
- Protect sensitive emergency records.

### Emergency Status Integrity

Server acknowledgement means that the server received and accepted the report.

It does not mean:

- A responder has been dispatched.
- Emergency contacts received a message.
- A government agency accepted the case.
- Rescue is guaranteed.

No confirmed live agency involvement is claimed.

Related requirements: BR-02, FR-02, FR-05, RULE-01, AC-01, AC-12.

## 23. Offline GPS and Plus Code — ON HOLD

Reference: MF-52

Intended workflow:

Device GPS
→ Actual Latitude and Longitude
→ Coordinate Validation
→ Local Open Location Code Encoder
→ Full Global Plus Code
→ Emergency Message Preparation

### Rules

- Local Plus Code generation does not require an online Google Maps service or billing account.
- GPS availability depends on device permissions, location services and satellite reception.
- Do not fabricate coordinates if GPS is unavailable.
- Use approved manual location where available.
- A Plus Code represents a location; it does not transmit the location.

Offline SOS development remains ON HOLD.

## 24. Emergency SMS Fallback — ON HOLD

Reference: MF-53

Intended workflow:

Internet or Backend Unavailable
→ SOS Status: Not sent
→ Prepare Emergency Message
→ Include Actual Coordinates and Full Plus Code Where Available
→ Select Authorized Recipient
→ Open Native SMS Composer
→ User Reviews Message
→ User Manually Sends SMS

### SMS Requirements

- No automatic SMS transmission.
- No unverified emergency recipient.
- No unnecessary sensitive information.
- Suitable carrier SMS service is required for ordinary immediate transmission.
- Possible carrier charges remain separate from ARAN fees.
- Opening the native SMS composer does not prove transmission.
- SMS transmission does not establish ARAN server acknowledgement.

New emergency SMS development remains ON HOLD.

## 25. Durable Offline SOS Synchronization — ON HOLD

Reference: MF-54

Intended workflow:

Explicit SOS Submission
→ Secure Local Persistence
→ Display Not sent
→ Preserve Original Incident Information
→ Preserve Stable Submission Identifier
→ Application Restart Recovery
→ Connectivity Restoration
→ Approved Automatic Retry
→ Backend Idempotency
→ PostgreSQL Persistence
→ Authoritative Server Acknowledgement
→ Update Local Status
→ Authorized Administrator Retrieval

### Future Implementation Requirements

- Secure local storage.
- Account isolation.
- Stable logical submission identifier.
- Duplicate prevention.
- Preserve original report timestamp.
- Preserve original location information.
- Approved retry handling.
- Lost-response reconciliation.
- Accurate server acknowledgement.

### Safety Rules

- An offline SOS must display "Not sent" until the actual server acknowledges it.
- Do not guarantee continuous background synchronization after application termination.
- Do not silently discard unresolved emergencies.
- Server acknowledgement is not emergency dispatch.

Durable storage, offline SOS and automatic synchronization development remain ON HOLD.

Related requirements: BR-10, FR-03, RULE-02, AC-02.

## 26. Historical X-Y Positioning Research

Earlier project research investigated relative X-Y positioning using:

- Known reference points.
- QR-based reference identification.
- Device sensors.
- Manual grid-based location techniques.

This remains historical experimental research.

It requires a known reference and must not be represented as reliable independent citywide or outdoor GPS replacement.

The QR-based positioning experiment is different from secure donor pickup QR verification.

Do not confuse these two concepts.

## 27. RescueLink Administration

Reference: MF-55

Administrator Login
→ Authorized Dashboard
→ Select RescueLink Administration
→ Access Approved Management Pages

### Applicable Administrator Functionality

- SOS management.
- Emergency report review.
- Authorized SOS location correction.
- Relief request management.
- Approved relief publication.
- Donor records.
- Donation management.
- Volunteer application records.
- Existing volunteer assignment records.
- Pickup verification status.
- Existing delivery records.
- Donation centre management.
- Authorized centre receipt.
- Existing inventory.
- Shelter management.
- Disaster information management.
- Humanitarian reports.
- Existing audit records.

### Administration Rules

- Enforce backend administrator authorization.
- Retrieve actual persisted PostgreSQL records.
- Persist actual approved changes.
- Reflect status changes in corresponding Flutter interfaces.
- Do not display fictional emergency records when live API requests fail.
- Confine synthetic data to authorized tests or clearly labeled demonstration mode.
- Record privileged decisions with actor, time and reason.
- Preserve commercial and humanitarian data separation.

Existing deferred pages may be inspected or tested where authorized.

Volunteer, delivery and offline SOS development must not resume without approval.

RescueLink Angular administration is a current development priority.

Related requirements: FR-15, BR-09, AC-20.

## 28. AI and Chatbot Functionality

### Smart Credibility Analysis

Proposed USP-02 capability:

- Flag duplicate requests.
- Flag inconsistent information.
- Support authorized human review.

AI-generated flags are not final emergency decisions.

AI must never automatically reject SOS reports.

### RescueLink Chatbot

Chatbot development and donation backend work were reported by the team as assigned work completed by Reshapthanan (Rishi).

Actual chatbot behavior, integrations, accuracy, donation backend functionality and end-to-end operation remain unverified.

The chatbot must not guarantee rescue, fabricate emergency information or claim confirmed agency participation.

## 29. Proposed RescueLink Innovations

| USP | Innovation | Current Boundary |
|---|---|---|
| USP-01 | Hybrid Offline Disaster Help Request System | Offline development ON HOLD. |
| USP-02 | Smart Request Credibility Analysis | Proposed; human review only. |
| USP-03 | GPS-Based SOS and Verified Responder Matching | Location reporting required; responder matching conditional. |
| USP-04 | End-to-End Relief Tracking | Recipient delivery ON HOLD. |
| USP-05 | Smart Donation and Inventory Matching | Advanced inventory and allocation ON HOLD. |
| USP-09 | Trilingual and Low-Data Access | Required direction; actual coverage unverified. |
| USP-10 | Skill-to-Relief Volunteer Bridge | Proposed consent-based participation; volunteer development ON HOLD. |

These are proposed innovations, not verified functionality or proven market novelty.

See [[USPs]].

## 30. Security and Privacy

- Enforce authentication and authorization on the backend.
- Protect emergency reports and precise locations.
- Protect emergency contacts and medical information.
- Restrict donors to approved necessary relief information.
- Restrict volunteers to authorized assignments.
- Protect identity documents.
- Maintain account isolation.
- Prevent unauthorized credential retrieval and verification.
- Prevent pickup QR/OTP reuse.
- Prevent duplicate collection and receipt records.
- Preserve accurate quantity and fulfilment records.
- Maintain auditable administrator decisions.
- Keep humanitarian and commercial data separate.
- Never expose passwords, OTPs, API keys or database credentials.
- Do not fabricate API responses or successful operations.

See [[Security and Privacy]].

## 31. Current Development Priorities

Applicable priorities from MF-71:

1. Secure pickup QR and OTP integration.
2. RescueLink Angular administration.
3. Essential integration corrections.
4. Approved bug identification and correction.
5. Actual end-to-end testing.
6. Regression testing.
7. Final owner acceptance.

Pickup verification and administrator functionality must operate using authoritative backend and database records.

Do not restart previously completed development unnecessarily.

## 32. Development Currently On Hold

Source: MF-72.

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

Existing deferred functionality may be inspected or tested where authorized.

Do not resume deferred development without separate owner approval.

## 33. Conditional and Out-of-Scope Operations

The following are not confirmed active production capabilities:

- Live government disaster-system integration.
- Live NGO coordination.
- Automatic emergency responder dispatch.
- Financial donations.
- Autonomous AI rejection of SOS.
- Satellite communications.
- Guaranteed GPS-free positioning.
- Production emergency operations.
- Guaranteed rescue.

Do not claim approved partnerships or real-world emergency service readiness.

## 34. Open Decisions

| Topic | Confirmation Required |
|---|---|
| Help request | Exact form fields and description limit. |
| Emergency classification | Approved emergency versus relief classification policy. |
| Donor visibility | Exact authorized donor-visible information. |
| Donation centres | Receiving-role permissions and actual centre records. |
| Pickup verification | Final credential policy and assignment infrastructure. |
| Database migration | Separate approval before applying pickup migration. |
| Relief quantities | Surplus, partial fulfilment and closure policies. |
| External organizations | Actual participation and institutional approval. |
| Emergency notification | Authorized recipients and actual delivery evidence. |
| Safety and shelter data | Approved sources and verification process. |
| Deferred functionality | Owner approval before restarting development. |

## 35. Implementation Status

| Feature | Current Evidence Status |
|---|---|
| RescueLink Home | Requirements defined; runtime unverified. |
| Disaster updates | Actual source and implementation unverified. |
| Shelter discovery | Requirements defined; actual data unverified. |
| Safety guide | Requirements defined; content and language coverage unverified. |
| Request Help | Requirements defined; runtime unverified. |
| My Requests | Requirements defined; runtime unverified. |
| Donor activation | Requirements defined; runtime unverified. |
| Donor dashboard | Actual implementation pending verification. |
| Donation backend | Assigned work reported completed; end-to-end operation unverified. |
| Donation centre receipt | Requirements defined; runtime unverified. |
| Volunteer registration and dashboard | ON HOLD. |
| New volunteer assignment and transport | ON HOLD. |
| Pickup QR/OTP | Current development priority; implementation unverified. |
| Recipient delivery QR/OTP | ON HOLD. |
| Advanced inventory and allocation | ON HOLD. |
| Emergency contacts | Requirements defined; runtime unverified. |
| Online SOS | Requirements defined; runtime unverified. |
| Offline SOS | ON HOLD. |
| Offline synchronization | ON HOLD. |
| New emergency SMS | ON HOLD. |
| RescueLink Angular administration | Current development priority; runtime unverified. |
| Chatbot | Assigned work reported completed; behavior unverified. |
| AI credibility analysis | Proposed; implementation unverified. |
| X-Y positioning | Historical experimental research. |
| Live NGO or emergency agency integration | Not confirmed. |

No screen, API operation or database record is marked verified without supporting evidence.

## Source References

- ARAN BRD v1.5, pages 4–5: Scope, roles and proposed USPs.
- Pages 19–21: MF-32–41, normal-user and donor journeys.
- Pages 22–24: MF-42–49, donation methods, volunteer workflows and secure verification.
- Page 25: MF-50–51, emergency contacts and online SOS.
- Pages 26–27: MF-52–55, deferred offline workflows and administration.
- Pages 28–32: Business rules, security and acceptance criteria.
- Pages 43–45: Current priorities, development holds and open decisions.
- BRD v1.3: Historical requirements baseline.
- Offline X-Y Tracking Formal English Guide: Historical positioning research.
- Commission-Only Revenue Model, 6 November 2026: Humanitarian fee exclusion.
- Team Olympus information collected on 8–9 December 2026.

## Related Knowledge

- [[Shared Features]]
- [[Requirements]]
- [[User Journeys]]
- [[Screens]]
- [[Security and Privacy]]
- [[Stakeholders]]
- [[USPs]]
- [[Architecture]]
- [[Database]]
- [[Testing]]
- [[Decision History]]
- [[Revenue Model]]
- [[Source Register]]
- [[Admin Panel]]

