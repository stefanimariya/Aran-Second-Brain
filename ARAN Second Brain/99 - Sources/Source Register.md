---
status: reference
updated: 2026-12-09
tags: [aran]
---

---
title: ARAN Source Register
knowledge_base_version: "1.1"
status: reference
updated: 2026-12-11
source_verification: pending
tags:
  - aran
  - sources
  - references
  - knowledge-base
---

# Source Register

## 1. Purpose

This register identifies the original sources, historical documents, team decisions and derived knowledge-base documentation used by Team Olympus.

Sources must be interpreted according to their date, authority, applicable subject and verification status.

Do not silently combine conflicting source versions.

## 2. Current Source Authority

| Source | Authority / Use | Status |
|---|---|---|
| Latest explicit authorized team decisions | Identity, scope, responsibilities, progress and approved changes | Topic-specific authority |
| ARAN BRD v1.5, 9 December 2026 | Current documented requirements and technical direction | Review draft; original unavailable |
| Commission-Only Revenue Model, 6 November 2026 | Commercial monetization | Current financial authority |
| Actual source code and runtime evidence | Establish implemented functionality | Verification pending |
| Actual test evidence | Establish verified functionality | Evidence pending |
| BRD v1.3 | Historical requirements baseline | Historical reference |
| Earlier project documents | Historical concepts and planning | Historical reference |

Team questionnaire answers from 8–9 December 2026 are recorded in [[Team Decisions and Responses]].

Use the latest applicable authorized decision when resolving source conflicts.

See [[Decision History]].

## 3. Current BRD Reference

### ARAN BRD v1.5

| Attribute | Recorded Information |
|---|---|
| Document | ARAN Business Requirements Document |
| Document identifier | OLY-RLK-BRD-001 |
| Version | 1.5 |
| Document date | 9 December 2026 |
| Document status | Review draft |
| Source availability | Original PDF currently unavailable |
| Verification status | Pending original-source verification |
| Knowledge-base usage | Previously documented requirements and technical direction |

### Previously Documented Coverage

- Shared ARAN functionality.
- NearFix commercial workflows.
- RescueLink LK humanitarian workflows.
- Six operational roles.
- Guest request quota.
- Angular administrator functionality.
- ASP.NET Core backend direction.
- Entity Framework Core.
- Supabase PostgreSQL.
- Secure pickup QR/OTP.
- Acceptance criteria.
- Development priorities.
- Development holds.
- Testing and verification.
- Final owner acceptance.

The above coverage is recorded from previously documented requirements.

It is not a fresh extraction from the original BRD.

### Missing Original Source

The original BRD v1.5 PDF was reported accidentally deleted.

A current source search did not retrieve the document.

Therefore:

- Do not create a broken or invented PDF link.
- Do not claim that the original PDF is preserved in the vault.
- Do not claim that exact requirement wording has been verified.
- Retain previously documented requirements as working references.
- Recover the original source when available.
- Recheck requirement IDs, acceptance criteria and affected notes against the recovered source.

No reconstructed summary should be presented as the original BRD.

## 4. Existing Original Source Register

The following file references are preserved from the previous Source Register.

Their local file availability and byte-level integrity have not been independently reverified during this update.

| Source | Authority / Use | Classification |
|---|---|---|
| [Olympus_RescueLink_LK_BRD_Updated_5_Stakeholders_10_USPs (2).pdf](Originals/Olympus_RescueLink_LK_BRD_Updated_5_Stakeholders_10_USPs%20%282%29.pdf) | BRD v1.3; earlier scope and requirements baseline | Historical BRD draft |
| [HelpLink_LK_Commission_Only_Revenue_Model.md](Originals/HelpLink_LK_Commission_Only_Revenue_Model.md) | Commission-only policy dated 6 November 2026 | Current financial authority |
| [Project_Summary_Nearby_Service_App.txt](Originals/Project_Summary_Nearby_Service_App.txt) | Earlier NearFix concept; proposed Firebase/Firestore | Historical planning |
| [RescueLink_LK_Complete_Project_Master_Details.pdf](Originals/RescueLink_LK_Complete_Project_Master_Details.pdf) | Earlier RescueLink concept; React/FastAPI and five-member planning | Historical planning |
| [HelpLink_LK_Revenue_Model_and_Stakeholders_Revised.pdf](Originals/HelpLink_LK_Revenue_Model_and_Stakeholders_Revised.pdf) | Historical 28 October revenue proposal | Monetary terms superseded |
| [Offline_XY_Tracking_Formal_English_Guide.pdf](Originals/Offline_XY_Tracking_Formal_English_Guide.pdf) | Experimental relative-position tracking guide | Historical technical research |
| [pasted.txt](Originals/pasted.txt) | Google Stitch design reference | Design resource |

Preserve original source documents without unnecessary modification.

Historical documents must not override newer authorized requirements.

## 5. Source Conflict Register

| Topic | Historical Information | Current Documented Direction |
|---|---|---|
| Umbrella identity | HelpLink LK and earlier combined project names | ARAN, team-confirmed identity |
| Requirements | BRD v1.3 | BRD v1.5 review-draft direction; original verification pending |
| Backend | Dart Shelf REST | ASP.NET Core Web API and C# |
| Data access | Earlier database approaches | Entity Framework Core |
| Database | Earlier proposed Firebase/Firestore or PostgreSQL | Supabase PostgreSQL |
| Administration | Earlier administrator concepts | Angular administration for both modules |
| Revenue | Earlier monetization proposals | Commission-only policy dated 6 November 2026 |
| Team size | Earlier five-member planning | Seven-member team roster |
| Offline SOS | Earlier proposed development scope | New development on hold |
| Volunteer workflows | Earlier proposed development scope | New development on hold |
| Recipient delivery | Earlier proposed delivery verification | Development on hold |
| Secure pickup | Earlier donation workflow | Current development priority |

The technical and scope changes above reflect previously documented current requirements.

Their exact original BRD wording requires verification.

Actual implementation status remains separate from documented requirements.

## 6. Financial Source Authority

The 6 November 2026 Commission-Only Revenue Model remains the controlling financial policy.

Commission applies only to final eligible labor for completed and paid NearFix jobs:

- 10% on the first LKR 10,000.
- 15% on the next LKR 40,000.
- 20% on the portion above LKR 50,000.

Exclude separately itemized materials and replacement parts.

Keep job completion, customer payment, commission due and commission collected distinct.

Do not restore historical subscriptions, paid listings or sponsorship revenue.

SOS, donated aid and humanitarian coordination remain free.

See [[Revenue Model]].

## 7. Team Decision Sources

| Source | Purpose |
|---|---|
| [[Team Decisions and Responses]] | Recorded questionnaire answers and explicit team decisions |
| [[Decision History]] | Decision chronology and superseded information |
| [[Current Status]] | Previously reported implementation progress |
| [[Responsibilities]] | Team roles and contribution information |
| [[Project Timeline]] | Recorded project milestones |
| [[Research Summary]] | Recorded research findings |

These notes represent documented team information.

Where original messages or supporting evidence are available, preserve the applicable references and dates.

Do not treat every team-reported implementation as independently verified.

## 8. Technical and Design References

The following URLs were previously supplied by the team.

### Flutter Frontend

https://github.com/dakshana2005-droid/Aran-Flutter_Frontend

### Backend

https://github.com/anojanselvarathinam/Aran-Backend

### Angular Administrator Frontend

https://github.com/anojanselvarathinam/Aran-Angular-Frontend.git

### Google Stitch

https://stitch.withgoogle.com/projects/509300809159499365

Repository contents, branches, commits, accessibility and current design exports require actual inspection.

See [[GitHub Repositories]] and [[Screens]].

## 9. Derived Knowledge-Base Documentation

The following notes were updated or added during the V1.1 documentation update.

| Knowledge Note | Subject |
|---|---|
| [[Requirements]] | Current documented business and functional requirements |
| [[Shared Features]] | Common ARAN functionality |
| [[NearFix]] | Commercial service workflows |
| [[RescueLink LK]] | Humanitarian assistance workflows |
| [[Admin Panel]] | Both administrator modules |
| [[Architecture]] | Logical technical architecture |
| [[Technology Stack]] | Current documented technologies |
| [[APIs]] | Logical API and integration inventory |
| [[Database]] | Logical data model and persistence requirements |
| [[Security and Privacy]] | Security requirements and safeguards |
| [[Setup Guide]] | Development setup guidance |
| [[Architecture Canvas]] | Visual technical architecture |
| [[User Journeys]] | Intended user workflows |
| [[Workflows Canvas]] | Visual workflow overview |
| [[Pending Work]] | Priorities, development holds and remaining verification |
| [[Testing]] | Planned tests and evidence requirements |
| [[AI_CONTEXT]] | AI project context |
| [[AGENTS]] | AI working instructions |

These are derived knowledge-base documents.

They are not independent original BRD sources.

They must not be treated as evidence that application development or testing has been completed.

## 10. Source Classification Rules

| Classification | Meaning |
|---|---|
| Original source | Original document or recorded primary evidence |
| Current authority | Applicable controlling document or authorized decision |
| Review draft | Current working requirements awaiting applicable approval |
| Historical | Earlier source retained for reference |
| Superseded | Information replaced by a newer applicable decision |
| Derived | Documentation based on other sources |
| Team-reported | Information supplied by the team |
| Verified | Information checked against actual supporting evidence |
| Unavailable | Original source cannot currently be accessed |
| Pending verification | Source comparison or evidence review remains incomplete |

A source may have more than one applicable classification.

For example, a review-draft BRD may represent current working requirements without establishing final institutional approval.

## 11. Original BRD Recovery Checklist

- [ ] Recover the original ARAN BRD v1.5 PDF.
- [ ] Confirm the document identifier.
- [ ] Confirm the document version.
- [ ] Confirm the document date.
- [ ] Confirm the review or approval status.
- [ ] Preserve the original PDF in the Originals folder.
- [ ] Add its actual relative file link to this register.
- [ ] Verify the actual document contents.
- [ ] Record source integrity information if required.
- [ ] Recheck affected Second Brain notes.
- [ ] Record any discrepancies.
- [ ] Update the applicable decision and requirement references.

Do not mark these tasks complete until the source has actually been recovered and checked.

## 12. Final Source Verification Checklist

- [ ] Verify BRD requirement identifiers.
- [ ] Verify acceptance criteria AC-01–20.
- [ ] Verify shared account and guest requirements.
- [ ] Verify NearFix business requirements.
- [ ] Verify provider availability rules.
- [ ] Verify RescueLink requirements.
- [ ] Verify secure pickup QR/OTP requirements.
- [ ] Verify donation centre receipt requirements.
- [ ] Verify current technical architecture.
- [ ] Verify administrator functionality.
- [ ] Verify current development priorities.
- [ ] Verify the ten development holds.
- [ ] Verify development restrictions.
- [ ] Verify testing and acceptance requirements.
- [ ] Confirm affected Decision History entries.
- [ ] Confirm remaining source conflicts.
- [ ] Record final source verification outcome.

## 13. Knowledge-Base Update Status

Knowledge-base version: V1.1.

The planned documentation updates may be marked complete after the team confirms the local note changes.

Original BRD v1.5 source verification remains pending.

### Separate Status Boundaries

| Area | Status |
|---|---|
| V1.1 documentation update | Awaiting final local confirmation |
| Original BRD v1.5 recovery | Pending |
| Exact BRD source verification | Pending |
| Actual repository verification | Pending |
| Actual implementation verification | Pending |
| End-to-end testing | Actual evidence pending |
| Production readiness | Not established |
| Academic submission | Actual completion unverified |
| Final owner acceptance | Awaiting approval |

Documentation completion must not be confused with software development completion.

## 14. Source Maintenance Instructions

When a new source becomes available:

1. Preserve the original file.
2. Record its actual filename.
3. Record its version and date.
4. Identify its authority and applicable subject.
5. Identify any superseded information.
6. Compare against existing documentation.
7. Update affected notes only.
8. Record unresolved conflicts.
9. Preserve historical sources.
10. Record verification status.

Do not invent source files, filenames, document contents or source links.

Do not store credentials or sensitive personal information in shared source notes.

## Related Knowledge

- [[Decision History]]
- [[Team Decisions and Responses]]
- [[Requirements]]
- [[Project Overview]]
- [[Project Timeline]]
- [[Current Status]]
- [[Responsibilities]]
- [[Research Summary]]
- [[Revenue Model]]
- [[Architecture]]
- [[GitHub Repositories]]
- [[Pending Work]]
- [[Testing]]
- [[AI_CONTEXT]]
- [[AGENTS]]
