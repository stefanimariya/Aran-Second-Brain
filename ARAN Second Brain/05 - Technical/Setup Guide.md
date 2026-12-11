---
status: pending
updated: 2026-12-09
tags: [aran]
---

---
title: ARAN Project Setup Guide
brd_version: "1.5"
source_date: 2026-12-09
status: setup-verification-pending
tags:
  - aran
  - setup
  - development
  - environment
  - testing
  - handover
---

# Setup Guide

## Overview

This guide defines the recommended development setup, startup, integration verification and handover process for the ARAN project.

Current technical direction:

- Flutter / Dart mobile and web application.
- Angular / TypeScript administrator application.
- ASP.NET Core Web API.
- C# backend.
- Entity Framework Core.
- Supabase PostgreSQL.

Actual project installation commands, dependency versions, environment variable names, runtime ports and migration procedures require repository inspection.

The commands provided in this guide are standard framework command examples, not verified ARAN-specific startup commands.

No installation, migration, build or test execution is claimed in this note.

## 1. Setup Principles

Before starting development:

- Inspect the existing repositories.
- Read the project-specific README files.
- Inspect dependency manifests.
- Verify required SDK versions.
- Identify existing configuration files.
- Verify the authorized development environment.
- Reuse existing approved components.
- Preserve existing source-code structure.
- Protect all credentials.
- Do not resume deferred development without approval.

Do not create unnecessary duplicate projects or repositories.

## 2. Project Repositories

| Component | Repository |
|---|---|
| Flutter frontend | https://github.com/dakshana2005-droid/Aran-Flutter_Frontend |
| ASP.NET Core backend | https://github.com/anojanselvarathinam/Aran-Backend |
| Angular frontend | https://github.com/anojanselvarathinam/Aran-Angular-Frontend.git |

These repository references were supplied by the team.

Actual repository accessibility, active branches, directory structures and source-code configuration remain unverified.

See [[GitHub Repositories]].

## 3. Development Prerequisites

| Tool | Purpose | Required Version |
|---|---|---|
| Git | Repository access and version control | Pending verification |
| Flutter SDK | Flutter application development | Pending verification |
| Dart SDK | Flutter programming language | Pending verification |
| .NET SDK | ASP.NET Core backend development | Pending verification |
| Node.js | Angular development environment | Pending verification |
| npm or approved package manager | Angular dependency management | Pending verification |
| Angular CLI | Angular development commands | Pending verification |
| Web browser | Browser-based application verification | Pending verification |
| Visual Studio Code | Development and applicable browser inspection | Team environment to be verified |
| Android development tools | Android testing where required | Pending verification |
| Authorized PostgreSQL access | Database inspection and verification | Pending verification |

Android SDK and emulator requirements depend on the actual mobile testing scope.

Do not install additional dependencies or change framework versions without required approval.

See [[Technology Stack]].

## 4. SDK Verification

The following are standard environment inspection commands.

Run only the commands relevant to the installed development tools.

```bash
git --version
flutter --version
dart --version
flutter doctor
dotnet --info
node --version
npm --version
```

Compare the installed versions against the actual repository requirements.

Do not automatically upgrade SDKs or dependencies if versions differ.

Record any compatibility issue before making changes.

## 5. Repository Inspection

### Flutter Repository

Inspect applicable files:

- README.md.
- pubspec.yaml.
- pubspec.lock.
- Existing environment configuration.
- Existing platform directories.
- Existing API configuration.
- Existing test directories.

### ASP.NET Core Repository

Inspect applicable files:

- README.md.
- Solution files.
- C# project files.
- Program.cs.
- Existing application configuration files.
- Existing launch settings.
- Existing Entity Framework Core configuration.
- Existing migration files.
- Existing test projects.

### Angular Repository

Inspect applicable files:

- README.md.
- package.json.
- Existing dependency lockfile.
- angular.json.
- TypeScript configuration.
- Existing environment configuration.
- Existing API service configuration.
- Existing test configuration.

These are typical framework files to inspect where present.

Their actual existence and locations must be verified.

## 6. Secure Environment Configuration

Identify the actual configuration mechanism used by each repository.

### Configuration Register

| Configuration | Current Status |
|---|---|
| Backend API base URL | Pending |
| Backend startup port | Pending |
| OpenAPI location | Pending |
| Flutter API configuration | Pending |
| Angular API configuration | Pending |
| Supabase connection configuration | Pending |
| Authentication configuration | Pending |
| Email OTP provider | Pending |
| Notification provider | Pending |
| Payment sandbox configuration | Pending |
| AI service configuration | Pending |
| Approved CORS origins | Pending |

Pending means unknown, not absent.

### Secret Protection

Never commit or publish:

- Environment files containing secrets.
- Database passwords.
- Private connection strings.
- Supabase secret or service-role keys.
- JWT signing secrets.
- Authentication tokens.
- Email credentials.
- Payment gateway secrets.
- AI API keys.
- Production personal information.

Use the repository's approved secure configuration mechanism.

Do not invent environment variable names.

Do not copy production credentials into the shared Second Brain.

See [[Security and Privacy]].

## 7. Authorized Test Environment

Before running the system, confirm:

- The authorized database environment.
- The authorized backend environment.
- Applicable test accounts.
- Approved synthetic test data.
- Approved test image files.
- Approved API configuration.
- Payment sandbox or explicit simulation configuration.
- Safe emergency notification configuration.

### Mandatory Testing Restrictions

- Do not trigger real emergency communications.
- Do not execute live financial transactions.
- Do not expose real beneficiary information.
- Do not reset or delete existing databases.
- Do not overwrite unrelated application records.
- Do not export private data without authorization.

Preserve authorized test accounts and their associated records.

## 8. Recommended Startup Order

```mermaid
flowchart TD
    A["Inspect Repositories and Configuration"]
    B["Verify SDKs and Existing Dependencies"]
    C["Verify Authorized Supabase PostgreSQL Access"]
    D["Start ASP.NET Core Web API"]
    E["Verify Backend Health and OpenAPI"]
    F["Start Flutter Web Application"]
    G["Start Angular Admin Application"]
    H["Verify Authenticated Integration"]
    I["Execute Authorized User Journeys"]
    J["Record Results and Blockers"]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I --> J
```

This is the recommended startup and verification sequence based on previously documented project requirements.

Actual project-specific commands and runtime configuration must be established from repository inspection.

## 9. Supabase PostgreSQL Setup

Current database direction:

Supabase PostgreSQL accessed through Entity Framework Core.

### Database Verification Procedure

1. Identify the approved database environment.
2. Verify the existing backend database configuration.
3. Obtain authorized credentials through a secure mechanism.
4. Verify database connectivity.
5. Inspect existing schema metadata where authorized.
6. Inspect existing migration history.
7. Verify required application data availability.
8. Record actual connectivity results.

Supabase PostgreSQL is the documented database direction.

Do not assume a separate local PostgreSQL server is required.

Do not create a new Supabase project unless explicitly approved.

See [[Database]].

## 10. Entity Framework Core Migration Safety

Before applying any database migration:

1. Inspect the existing migration files.
2. Inspect the current database migration history.
3. Identify the intended schema changes.
4. Review affected records and relationships.
5. Verify the authorized target database.
6. Obtain required owner approval.
7. Apply only the approved migration.
8. Verify the resulting database state.

The previously reported pickup verification migration requires separate approval before application.

Do not automatically run database update, database reset or migration creation commands.

Actual migration commands remain pending repository verification.

## 11. ASP.NET Core Backend Setup

Repository:

https://github.com/anojanselvarathinam/Aran-Backend

### Setup Procedure

1. Open the existing backend repository.
2. Read its README and project configuration.
3. Identify the correct startup project.
4. Verify the required .NET SDK.
5. Verify existing dependency configuration.
6. Configure the authorized test environment securely.
7. Verify Supabase PostgreSQL connectivity.
8. Restore approved dependencies where required.
9. Build the backend.
10. Start the correct backend application.
11. Record the actual runtime URL and port.
12. Verify backend availability.

### Standard Command Examples

The following are general .NET commands.

Use them only from the appropriate verified project or solution directory.

```bash
dotnet restore
dotnet build
dotnet run
```

The exact ARAN startup project and command arguments remain unverified.

Do not change dependency versions to resolve errors without approval.

### Backend Verification

- Application starts successfully.
- No unresolved startup exception.
- Authorized database connectivity succeeds.
- Actual API base URL is identified.
- Actual OpenAPI location is identified where enabled.
- Authentication operates as expected.
- Protected API operations enforce authorization.

No backend startup result is currently recorded.

## 12. OpenAPI Verification

After starting the authorized backend:

1. Identify the configured OpenAPI documentation location.
2. Open the actual documentation where enabled.
3. Inspect available operations.
4. Compare documented routes with source-code routes.
5. Identify required authentication.
6. Verify applicable operations using authorized test data.
7. Record actual responses and errors.

Do not assume a particular Swagger or OpenAPI URL.

### Inventory Distinctions

Maintain separate counts for:

- Backend applications.
- Controllers.
- Route paths.
- HTTP method operations.
- OpenAPI operations.
- Runtime-verified operations.

An operation appearing in OpenAPI does not prove successful runtime execution.

See [[APIs]].

## 13. Flutter Application Setup

Repository:

https://github.com/dakshana2005-droid/Aran-Flutter_Frontend

### Setup Procedure

1. Open the existing Flutter repository.
2. Read the project README.
3. Inspect pubspec.yaml and the existing lockfile.
4. Verify Flutter and Dart versions.
5. Verify supported application platforms.
6. Verify approved dependencies.
7. Configure the actual backend URL securely.
8. Restore existing approved dependencies where required.
9. Identify the supported browser or mobile device.
10. Run the application.
11. Verify backend connectivity.

### Standard Command Examples

```bash
flutter doctor
flutter pub get
flutter devices
flutter run -d chrome
```

These are standard Flutter command examples.

Use the actual repository-specific configuration, entry point and run arguments.

Chrome availability and Flutter Web support require verification.

### Mobile Testing

Where the mobile platform is configured and approved:

```bash
flutter devices
flutter run
```

Select the authorized target device.

Actual Android or other platform-specific requirements remain unverified.

Do not claim mobile functionality based only on successful Flutter Web testing.

## 14. Angular Administrator Setup

Repository:

https://github.com/anojanselvarathinam/Aran-Angular-Frontend.git

### Setup Procedure

1. Open the existing Angular repository.
2. Read the project README.
3. Inspect package.json.
4. Inspect the existing dependency lockfile.
5. Verify required Node.js and package manager versions.
6. Verify Angular configuration.
7. Identify the actual API base URL configuration.
8. Restore approved dependencies using the repository's documented method.
9. Start the administrator application.
10. Record the actual runtime URL.
11. Verify authorized administrator authentication.
12. Verify NearFix and RescueLink administration connectivity.

### Standard Command Examples

Inspect available package scripts:

```bash
npm run
```

If the repository uses npm and contains an appropriate package-lock.json:

```bash
npm ci
```

If a start script is defined:

```bash
npm start
```

The actual package manager, scripts and startup options require inspection.

Do not automatically replace lockfiles or upgrade dependencies.

### Administrator Verification

- Authorized administrator login.
- Backend role enforcement.
- NearFix administration access.
- RescueLink administration access.
- Actual database-backed records.
- Accurate API failure handling.
- Matching Flutter and Angular records.

See [[Admin Panel]].

## 15. Runtime Configuration Register

Complete this register using actual startup evidence.

| Component | Actual URL / Configuration | Status |
|---|---|---|
| Backend API | Pending | NOT TESTED |
| OpenAPI documentation | Pending | NOT TESTED |
| Flutter Web | Pending | NOT TESTED |
| Angular Admin | Pending | NOT TESTED |
| Supabase PostgreSQL environment | Pending | NOT TESTED |
| Authentication configuration | Pending | NOT TESTED |
| Payment sandbox | Pending | NOT TESTED |

Do not record private connection strings, passwords or secrets.

Actual ports must be taken from repository configuration and runtime output.

## 16. Browser-Based Verification

Use actual running applications for integration verification.

Where available, use the approved visible browser environment, including the VS Code browser workflow previously documented by the team.

If the required browser environment is unavailable:

- Record the limitation.
- Identify an appropriate alternative.
- Obtain approval where required.
- Do not claim browser verification without actually executing it.

### Browser Evidence

Record applicable:

- Application URL.
- Screen or page name.
- Test account reference.
- User action.
- Expected result.
- Actual result.
- Relevant network response.
- Relevant console error.
- Redacted screenshot.
- Related backend record reference.

Do not expose passwords, tokens or sensitive personal information.

## 17. Authorized Test Accounts

The customer/provider verification journey requires two authorized normal-user accounts.

### Account A — Provider

Intended verification:

- Register normal-user account.
- Complete actual email OTP verification.
- Submit provider application.
- Review application in Angular administration.
- Approve through authorized administrator workflow.
- Retrieve updated role status in Flutter.
- Access approved provider functionality.

### Account B — Customer

Intended verification:

- Register separate normal-user account.
- Complete actual email OTP verification.
- Access NearFix.
- Discover an eligible nearby provider.
- Submit an actual test booking.

Use approved test email accounts and secure credential handling.

The owner must provide or authorize any required email verification interaction.

Do not bypass OTP verification merely to make the browser journey pass.

Preserve both authorized test accounts and their associated records.

Do not record passwords or OTPs in this guide.

## 18. NearFix End-to-End Verification

Expected customer/provider journey:

Customer Registration
→ Provider Registration and Approval
→ Customer Service Discovery
→ Booking Submission
→ Provider Acceptance
→ Navigation and Arrival Confirmation
→ Itemized Quotation
→ Customer Quotation Approval
→ Separate Work-Start Request
→ Customer Work Authorization
→ Job In Progress
→ Provider Completion Request
→ Customer Completion Confirmation
→ Provider Availability Release
→ Sandbox or Clearly Simulated Payment
→ Eligible Commission Assessment
→ Feedback
→ Customer and Provider History
→ Angular Administrator Verification

### Mandatory Verification

- Actual booking references must match across applications.
- Actual quotation values must match.
- Work authorization must remain separate from quotation approval.
- Job completion must remain separate from payment.
- Provider availability must be released according to the approved rules.
- Commission must apply only to final eligible labor.
- Materials and replacement parts must remain excluded.
- Commission due must remain separate from commission collected.

Do not use direct database updates or API shortcuts as substitutes for required browser journey steps.

API and database inspection may be used as supporting verification evidence.

See [[NearFix]] and [[User Journeys]].

## 19. RescueLink Verification

Applicable authorized verification areas:

- RescueLink Home.
- Disaster information.
- Shelter information.
- Safety guidance.
- Relief request submission.
- My Requests.
- Donor activation.
- Donation submission.
- Donation centre receipt.
- Online SOS.
- Secure pickup QR/OTP.
- RescueLink administration.

### Emergency Testing Restrictions

Use isolated synthetic emergency records.

Do not trigger real emergency services or real emergency contact messages.

Server acknowledgement must not be treated as emergency dispatch.

Do not represent demonstration records as actual disasters.

### Pickup Verification

Use existing authorized volunteer assignment infrastructure where available.

Verify:

- Authorized donor credential retrieval.
- Assigned volunteer authorization.
- Correct QR or OTP verification.
- Wrong credential rejection.
- Expired credential rejection.
- Wrong assignment rejection.
- Alternative credential invalidation.
- Reissue invalidation.
- Duplicate and concurrent verification protection.
- Atomic collection persistence.
- Matching donor and administrator records.

If the necessary assignment infrastructure is missing, record the blocker.

Do not bypass authorization or restart deferred volunteer development.

See [[RescueLink LK]].

## 20. Flutter Build and Test Verification

Standard command examples:

```bash
flutter analyze
flutter test
flutter build web
```

These commands are examples of normal Flutter verification activities.

Execute applicable commands using the actual repository configuration.

Verify:

- Static analysis results.
- Existing unit tests.
- Existing widget tests.
- Web build result.
- Browser runtime behavior.
- Applicable mobile behavior.

Do not invent test counts or successful build results.

## 21. Angular Build and Test Verification

Inspect the actual package scripts before running builds or tests.

Standard examples where corresponding scripts exist:

```bash
npm run build
npm test
```

Verify:

- TypeScript compilation.
- Angular build result.
- Existing component tests.
- Existing authentication tests.
- Administrator route protection.
- Browser runtime behavior.
- Actual backend connectivity.

Do not assume a test framework or browser configuration without inspecting the repository.

## 22. ASP.NET Core Build and Test Verification

Standard command examples:

```bash
dotnet build
dotnet test
```

Execute only against the appropriate authorized project or solution.

Verify:

- Compilation.
- Existing unit tests.
- Existing integration tests.
- Authentication behavior.
- Server-side authorization.
- Ownership checks.
- Business validation.
- Transaction behavior.
- Duplicate prevention.
- Actual database persistence.

A successful compilation does not prove that the application works end-to-end.

## 23. Database Persistence Verification

Verify authoritative PostgreSQL records for applicable operations:

- Account registration.
- Role activation.
- Provider approval.
- Guest quota.
- Booking.
- Quotation.
- Work-start authorization.
- Job completion.
- Customer payment.
- Commission assessment.
- SOS acknowledgement.
- Relief request.
- Donation submission.
- Pickup verification.
- Collection quantities.
- Donation centre receipt.
- Administrator decisions.

Use authorized read-only inspection where appropriate.

Do not manually alter records to manufacture successful application results.

See [[Database]].

## 24. Troubleshooting Procedure

When an operation fails:

1. Record the exact reproduction steps.
2. Record the expected result.
3. Record the actual result.
4. Inspect browser console output where applicable.
5. Inspect the relevant network request and response.
6. Inspect frontend configuration and source code.
7. Inspect backend logs and source code.
8. Inspect authentication and authorization behavior.
9. Inspect relevant database records where authorized.
10. Identify the root cause.
11. Prepare the applicable correction plan.
12. Obtain required approval.
13. Apply the authorized correction.
14. Rebuild affected components.
15. Repeat the failed test.
16. Record the actual retest result.
17. Continue the authorized user journey.

Do not make unrelated code changes while investigating a specific failure.

## 25. Common Troubleshooting Areas

| Problem | Initial Inspection |
|---|---|
| Flutter dependency failure | SDK compatibility, manifest and lockfile. |
| Angular dependency failure | Node.js version, package manager and lockfile. |
| Backend build failure | Project configuration, SDK and dependency errors. |
| Database connection failure | Authorized configuration and database availability. |
| API connection failure | Actual backend URL, port and runtime availability. |
| Authentication failure | Account status, token configuration and backend authentication. |
| Authorization failure | Actual role, ownership and permission policies. |
| CORS failure | Approved origins and existing backend configuration. |
| Email OTP failure | Approved email configuration and delivery evidence. |
| Data mismatch | API response, frontend state and PostgreSQL record. |
| Duplicate operation | Existing idempotency and transaction behavior. |
| Pickup verification failure | Assignment, credential validity, ownership and collection validation. |

Do not disable authentication, weaken TLS or introduce unrestricted CORS as troubleshooting shortcuts.

## 26. Development Change Restrictions

Preserve the existing application structure and approved implementation.

Follow applicable development principles:

- SOLID.
- DRY.
- KISS.
- YAGNI.

Inspect existing code before creating new components.

Reuse and correct existing functionality where appropriate.

Obtain required approval before:

- Adding new dependencies.
- Changing database schema.
- Applying migrations.
- Changing authentication policies.
- Changing security configuration.
- Changing business policies.
- Changing infrastructure.
- Redesigning existing interfaces.
- Creating unrelated directories or repositories.
- Performing Git write operations.
- Exporting database records.
- Resuming deferred development.

Do not automatically create backups, duplicate repositories or restoration checkpoints without authorization.

## 27. Current Development Priorities

The previously documented current priorities include:

1. Secure donor pickup QR/OTP integration.
2. NearFix Angular administration.
3. RescueLink Angular administration.
4. Essential frontend, backend and database integration corrections.
5. Actual user journey verification.
6. Approved bug correction.
7. End-to-end testing.
8. Regression testing.
9. Final owner acceptance.

Do not restart completed development unnecessarily.

## 28. Development Currently On Hold

- New volunteer registration.
- Volunteer dashboard.
- Volunteer assignment.
- Volunteer transport.
- Recipient delivery QR/OTP.
- Offline SOS.
- Durable offline SOS storage.
- Automatic offline synchronization.
- New emergency SMS functionality.
- Advanced inventory and allocation.

Existing authorized code may be inspected or tested.

Do not resume deferred development without separate owner approval.

See [[Pending Work]].

## 29. Verification Status Definitions

| Status | Meaning |
|---|---|
| PASS | Actual verification succeeded with evidence. |
| FAIL | Actual verification failed with evidence. |
| PARTIAL | Only part of the operation was verified. |
| BLOCKED | An identified blocker prevents verification. |
| NOT TESTED | No actual test was completed. |
| NOT IMPLEMENTED | Functionality confirmed absent after inspection. |
| MOCK ONLY | Operation uses mock or fixture behavior only. |
| SIMULATED | Explicitly simulated operation. |
| ON HOLD | New development is deferred. |
| AWAITING APPROVAL | Required approval has not been obtained. |

Keep unit, widget, component, API, integration, database, browser and device test results distinguishable.

Do not report a mocked or simulated result as a verified live integration.

## 30. Development Log Template

Use the existing [[Development Log Template]] to record reproducible setup and development activities.

### Required Setup Record

- Date:
- Team member:
- Repository:
- Branch:
- Commit reference:
- Operating system:
- SDK versions:
- Authorized environment:
- Working directory:
- Exact command:
- Expected result:
- Actual result:
- Error or blocker:
- Approved change:
- Modified files:
- Test evidence:
- Retest result:
- Remaining work:

Do not include production credentials or private user information.

## 31. Technical Inventory

Maintain evidence-based counts for:

| Inventory Item | Current Verified Count |
|---|---|
| Flutter screens | Pending |
| Angular pages | Pending |
| Backend applications | Pending |
| Backend controllers | Pending |
| Route paths | Pending |
| HTTP method operations | Pending |
| OpenAPI operations | Pending |
| Runtime-verified operations | Pending |
| EF Core mapped entities | Pending |
| Physical PostgreSQL tables | Pending |
| Database migrations | Pending |
| Unit tests | Pending |
| Integration tests | Pending |
| Browser journey tests | Pending |
| Passed tests | Pending |
| Failed tests | Pending |
| Blocked tests | Pending |

Pending means unknown, not zero.

Counts must be obtained through actual inspection and testing.

## 32. Final Developer Handover

The final technical handover must include:

- Actual repository references.
- Verified branch and commit references.
- Required SDK versions.
- Actual setup commands.
- Actual startup commands.
- Actual runtime URLs and ports.
- Non-sensitive configuration instructions.
- Authorized database environment requirements.
- Actual migration status.
- Verified screen and API inventory.
- Actual test results.
- Identified bugs.
- Approved corrections.
- Modified source files.
- Remaining blockers.
- Deferred functionality.
- Applicable owner approvals.

Keep credentials outside the handover document.

## 33. Setup Verification Checklist

### Environment

- [ ] Verify repository accessibility.
- [ ] Verify active branches.
- [ ] Verify README instructions.
- [ ] Verify dependency manifests.
- [ ] Verify SDK versions.
- [ ] Verify authorized test environment.
- [ ] Verify secure configuration.

### Database and Backend

- [ ] Verify Supabase PostgreSQL connectivity.
- [ ] Verify Entity Framework Core configuration.
- [ ] Verify migration status.
- [ ] Verify backend compilation.
- [ ] Verify backend startup.
- [ ] Record actual backend URL.
- [ ] Verify OpenAPI documentation.
- [ ] Verify authentication.
- [ ] Verify server-side authorization.

### Flutter

- [ ] Verify existing dependencies.
- [ ] Verify API configuration.
- [ ] Verify static analysis.
- [ ] Verify applicable tests.
- [ ] Verify web build.
- [ ] Verify Flutter Web startup.
- [ ] Verify browser behavior.
- [ ] Verify applicable mobile behavior.

### Angular

- [ ] Verify existing dependencies.
- [ ] Verify API configuration.
- [ ] Verify build.
- [ ] Verify applicable tests.
- [ ] Verify administrator startup.
- [ ] Verify authorized administrator login.
- [ ] Verify NearFix administration.
- [ ] Verify RescueLink administration.

### Integration

- [ ] Verify authorized provider test account.
- [ ] Verify authorized customer test account.
- [ ] Verify NearFix end-to-end journey.
- [ ] Verify actual payment and commission separation.
- [ ] Verify authorized RescueLink test operations.
- [ ] Verify secure pickup workflow.
- [ ] Verify PostgreSQL persistence.
- [ ] Verify Flutter and Angular record consistency.
- [ ] Verify security and privacy requirements.
- [ ] Record actual failures and blockers.
- [ ] Complete applicable regression testing.
- [ ] Complete owner acceptance.

No checkbox is marked complete without actual supporting evidence.

## 34. Current Setup Status

| Component | Current Status |
|---|---|
| Repository inspection | Pending |
| SDK verification | NOT TESTED |
| Supabase connectivity | NOT TESTED |
| Backend setup | NOT TESTED |
| Backend startup | NOT TESTED |
| OpenAPI verification | NOT TESTED |
| Flutter setup | NOT TESTED |
| Flutter Web startup | NOT TESTED |
| Mobile runtime verification | NOT TESTED |
| Angular setup | NOT TESTED |
| Administrator runtime verification | NOT TESTED |
| Integration testing | NOT TESTED |
| Database persistence | NOT TESTED |
| Final developer handover | Pending |
| Final owner acceptance | AWAITING APPROVAL |

These statuses describe the evidence available to this knowledge base.

They do not imply that the development team has never executed the applications.

## Source References

- ARAN BRD v1.5: Previously documented architecture direction.
- MF-56–69: Previously documented startup, testing, verification and handover requirements.
- MF-70: Previously documented verification status definitions.
- MF-71–73: Previously documented priorities, development holds and change restrictions.
- Previous Setup Guide note.
- Team-supplied repository references.
- Standard Flutter, .NET and npm command examples.

Source verification note:

The original BRD v1.5 could not be retrieved through the current source search. This guide uses previously documented requirements and existing Second Brain content.

Exact BRD wording and requirement references require rechecking against the original document.

Framework command examples are general technical guidance, not commands verified against the ARAN repositories.

No command execution, installation, migration, build or runtime test has been performed as part of this documentation update.

## Related Knowledge

- [[Architecture]]
- [[Technology Stack]]
- [[APIs]]
- [[Database]]
- [[GitHub Repositories]]
- [[Security and Privacy]]
- [[Shared Features]]
- [[NearFix]]
- [[RescueLink LK]]
- [[Admin Panel]]
- [[User Journeys]]
- [[Testing]]
- [[Development Log Template]]
- [[Pending Work]]
- [[Requirements]]
- [[Decision History]]
- [[Source Register]]
