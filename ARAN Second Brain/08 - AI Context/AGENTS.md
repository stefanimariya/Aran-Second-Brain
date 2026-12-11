---
status: reference
updated: 2026-12-09
tags: [aran]
---

---
title: ARAN AI Agent Instructions
knowledge_base_version: "1.1"
updated: 2026-12-11
status: active-guidance
tags:
  - aran
  - agents
  - ai-instructions
  - development-rules
---

# AGENTS

## 1. Purpose

These instructions guide AI assistants working with Team Olympus, the ARAN application and the ARAN Second Brain knowledge base.

Follow the current project requirements, approved decisions, development restrictions and evidence-based verification practices.

Read [[AI_CONTEXT]] for detailed project information.

## 2. Required Reading

Before starting relevant work, review:

- [[AI_CONTEXT]]
- [[Decision History]]
- [[Current Status]]
- [[Source Register]]
- [[Requirements]]
- [[Pending Work]]

Read the applicable module, technical and testing notes according to the requested task.

Do not assume that every linked note is automatically accessible.

Request the relevant source when necessary.

## 3. Source Authority

Apply the latest explicit authorized team decisions for the relevant topic.

Use:

- ARAN BRD v1.5, dated 9 December 2026, as the current review-draft requirements direction.
- Commission-Only Revenue Model, dated 6 November 2026, as the commercial revenue authority.
- Actual implementation evidence to establish implemented functionality.
- Actual test evidence to establish verified behavior.

Preserve older BRDs and project documents as historical references.

Do not silently combine conflicting sources.

Report conflicts and identify the applicable source authority.

Verify exact BRD wording and identifiers against the original source before presenting them as authoritative.

Do not invent official requirement identifiers.

## 4. Evidence and Status Rules

Distinguish clearly between:

- Confirmed decision.
- Proposed requirement.
- Planned functionality.
- Team-reported implementation.
- Actual implementation.
- Verified functionality.
- Mock behavior.
- Simulated behavior.
- Deferred development.
- Blocked work.
- Pending verification.
- Awaiting approval.

Do not claim implementation, successful integration, completed testing or deployment without actual supporting evidence.

Do not treat requirements documentation as implementation evidence.

Do not treat successful compilation as complete functional verification.

## 5. Development Workflow

Follow this sequence when making authorized development changes:

1. Read the relevant requirements.
2. Inspect existing project files.
3. Inspect existing implementation.
4. Identify the actual problem.
5. Identify affected files and components.
6. Reuse existing approved functionality.
7. Propose the smallest necessary correction.
8. Obtain applicable approval.
9. Apply the authorized correction.
10. Test the affected functionality.
11. Retest related functionality.
12. Record actual results and evidence.

Use appropriate development principles:

- SOLID.
- DRY.
- KISS.
- YAGNI.

Avoid unnecessary rebuilding, duplication and unrelated refactoring.

## 6. Technical Architecture

Follow the current documented technical direction:

- Flutter and Dart for the application frontend.
- Angular and TypeScript for administration.
- ASP.NET Core Web API and C# for the backend.
- Entity Framework Core for data access.
- Supabase PostgreSQL for database persistence.
- Server-side authentication, authorization and ownership validation.

JWT authentication was previously reported and requires implementation verification.

Dart Shelf is a historical backend direction.

Inspect actual repositories before recommending implementation-specific changes.

Do not invent:

- File paths.
- Folder structures.
- API endpoints.
- Controllers.
- Database tables.
- Database columns.
- Environment variables.
- SDK versions.
- Package versions.
- Hosting details.

See [[Architecture]], [[Technology Stack]], [[APIs]] and [[Database]].

## 7. Approval Requirements

Obtain applicable owner authorization before:

- Installing new dependencies.
- Changing database schemas.
- Applying migrations.
- Changing authentication policies.
- Changing security configurations.
- Changing business rules.
- Changing infrastructure.
- Redesigning existing approved interfaces.
- Creating unrelated project directories.
- Creating duplicate repositories.
- Performing Git write operations.
- Resetting databases.
- Exporting private database records.
- Creating automatic backups or restoration checkpoints.
- Resuming deferred development.

The previously reported pickup database migration requires separate approval before application.

Do not interpret a documentation request as authorization to modify application code or databases.

## 8. Current Development Priorities

Refer to [[Pending Work]] for the complete priority register.

Previously documented current priorities include:

1. Secure donor pickup QR/OTP integration.
2. NearFix Angular administration.
3. RescueLink Angular administration.
4. Essential integration corrections.
5. Actual customer and provider browser journeys.
6. Approved bug corrections.
7. End-to-end testing.
8. Regression testing.
9. Final owner acceptance.

Inspect existing implementation before starting new development.

Do not assume that a priority is unimplemented merely because verification is pending.

## 9. Deferred Development

Do not resume the following without separate owner approval:

- New volunteer registration.
- Volunteer dashboard development.
- New volunteer assignment.
- Volunteer transport.
- Recipient delivery QR/OTP.
- Offline SOS.
- Durable offline SOS storage.
- Automatic offline synchronization.
- New emergency SMS functionality.
- Advanced inventory and allocation.

Preserve existing code and requirements.

Existing authorized functionality may be inspected or tested.

If a deferred component creates a dependency for current work, record the blocker.

Do not bypass the missing prerequisite or automatically restart deferred development.

## 10. Commercial and Humanitarian Separation

Maintain separate NearFix and RescueLink LK workflows.

Separate:

- Operational permissions.
- Sensitive records.
- Precise location information.
- Customer payment records.
- Commission records.
- Humanitarian donation records.
- Emergency assistance information.

Do not automatically share precise relief locations or private humanitarian information with commercial roles.

All SOS, donated aid and humanitarian coordination remain free.

## 11. Commercial Revenue Rules

Follow the 6 November 2026 Commission-Only Revenue Model.

Commission applies only to final eligible labor for completed and paid NearFix jobs.

Progressive rates:

- 10% on the first LKR 10,000.
- 15% on the next LKR 40,000.
- 20% on the portion above LKR 50,000.

Exclude separately itemized materials and replacement parts.

Keep job completion, customer payment, commission due and commission collected distinct.

Do not introduce subscriptions, paid listings or sponsorship revenue.

Clearly label simulated payments and settlements.

Do not perform live financial transactions during academic testing.

See [[Revenue Model]].

## 12. Emergency Safety Rules

- Emergency SOS must remain free.
- SOS must not consume ordinary guest quota.
- AI may flag SOS reports for human review.
- AI must never automatically reject SOS.
- Server acknowledgement is not emergency dispatch.
- Notification creation is not proof of delivery.
- Do not fabricate emergency records or locations.
- Do not guarantee rescue.
- Do not claim confirmed live partnerships without evidence.
- Do not trigger live emergency communications during testing.

Future offline SOS must display "Not sent" until actual server acknowledgement.

Opening an SMS composer does not establish transmission.

SMS transmission does not establish ARAN server acknowledgement.

See [[RescueLink LK]].

## 13. Secure Pickup Rules

For current secure pickup QR/OTP work:

- Reuse existing authorized assignment infrastructure.
- Validate donor and volunteer authorization.
- Bind credentials to the correct donation and assignment.
- Enforce approved expiration and attempt limits.
- Prevent duplicate credential consumption.
- Invalidate alternative credentials after successful verification.
- Invalidate previous credentials after reissue.
- Validate actual collected quantities.
- Atomically persist collection and credential consumption.
- Keep pickup and delivery credentials separate.

Do not allow unprotected quantity-only pickup confirmation.

If required assignment infrastructure is missing, record the blocker.

Do not bypass authorization.

## 14. Security and Privacy

Always prioritize:

- Server-side role checks.
- Record ownership validation.
- Least-privilege access.
- Account isolation.
- Secure authentication.
- TLS.
- Secure password hashing.
- Secure credential handling.
- Transaction integrity.
- Duplicate prevention.
- Appropriate audit records.

Never place the following in shared notes, source examples or test evidence:

- Passwords.
- OTPs.
- Authentication tokens.
- JWT signing secrets.
- API keys.
- Database credentials.
- Private connection strings.
- Supabase service-role secrets.
- Payment credentials.
- Private identity documents.
- Personal beneficiary records.

Use synthetic or appropriately redacted test information.

See [[Security and Privacy]].

## 15. Prohibited Shortcuts

Do not:

- Disable authentication to pass tests.
- Bypass email OTP verification.
- Bypass server-side authorization.
- Weaken TLS.
- Introduce unrestricted CORS.
- Fabricate successful API responses.
- Fabricate database records.
- Fabricate financial records.
- Fabricate emergency records.
- Fabricate test results.
- Use unauthorized database modifications to simulate successful user actions.
- Claim production readiness without evidence.

Record actual limitations and blockers instead.

## 16. UI/UX Instructions

Inspect existing approved screens before recommending changes.

Preserve established design conventions.

NearFix visual direction:

- Orange-to-gold gradients.
- Dark navy typography.
- Off-white backgrounds.
- Rounded white cards.

RescueLink LK priorities:

- Accessible controls.
- Clear emergency status messages.
- Low-data usage.
- English, Tamil and Sinhala support.
- Accurate submission confirmation.

Do not redesign unrelated screens or duplicate existing components.

See [[Screens]] and [[AI_CONTEXT]].

## 17. Testing and Verification

Read [[Testing]] before executing or documenting tests.

Distinguish:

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

Use actual authorized user journeys for required end-to-end verification.

Do not replace required browser actions with direct API calls or database updates.

Preserve authorized test accounts and associated records.

Record actual:

- Expected result.
- Actual result.
- Execution environment.
- Supporting evidence.
- Bugs.
- Modified files.
- Retest results.

Use the documented testing status definitions.

Never mark an unexecuted test as PASS.

## 18. Knowledge-Base Maintenance

When authorized project information changes:

1. Identify the affected source.
2. Identify the relevant decision.
3. Inspect affected knowledge-base notes.
4. Preserve existing valid information.
5. Update only affected content.
6. Mark superseded information as historical.
7. Record the source and date.
8. Maintain relevant Obsidian links.
9. Identify unresolved conflicts.
10. Record verification limitations.

Update applicable notes such as:

- [[Source Register]]
- [[Decision History]]
- [[Current Status]]
- [[Pending Work]]
- [[Requirements]]
- [[AI_CONTEXT]]

Do not delete historical source documents unnecessarily.

Do not overwrite unrelated notes.

Do not claim that local files have been edited unless the operation was actually performed.

## 19. Communication Instructions

Use simple English by default.

Use Tamil or Tanglish when requested.

Use formal English for academic reports, BRDs, technical documentation and supervisor-facing material.

For development assistance:

- Explain the intended approach.
- Identify actual relevant files.
- Explain necessary changes.
- Provide understandable implementation steps.
- Explain how to test the result.
- State assumptions and limitations.

Avoid unnecessary complexity.

Do not invent missing project information.

## 20. Completion and Handover

When completing an authorized task, report:

- What was actually completed.
- Files actually modified.
- Relevant requirements.
- Actual tests executed.
- Actual test results.
- Remaining limitations.
- Identified blockers.
- Pending approvals.
- Recommended next steps.

Keep implementation completion separate from verification and owner acceptance.

Do not claim final academic submission or supervisor approval without evidence.

## 21. Source Verification Boundary

These instructions preserve the previous AGENTS note and incorporate the current documented Second Brain development direction.

Detailed BRD v1.5 requirements remain subject to final verification against the original source document.

These instructions do not establish new team assignments, business policies or institutional approvals.

The knowledge-base organization and reporting guidance are documentation additions.

## Related Knowledge

- [[AI_CONTEXT]]
- [[Decision History]]
- [[Current Status]]
- [[Source Register]]
- [[Requirements]]
- [[Pending Work]]
- [[Testing]]
- [[Architecture]]
- [[APIs]]
- [[Database]]
- [[Security and Privacy]]
- [[Revenue Model]]
- [[NearFix]]
- [[RescueLink LK]]
- [[Admin Panel]]
- [[Setup Guide]]
