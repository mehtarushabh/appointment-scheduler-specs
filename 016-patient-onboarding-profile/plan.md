# Implementation Plan: Patient Onboarding & Profile Completion

**Branch**: `016-patient-onboarding-profile` | **Date**: 2026-08-23 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/016-patient-onboarding-profile/spec.md`

## Summary

Reworks Clinic Admin patient onboarding into an email-first flow (look up by email; an existing
Patient is confirmed and linked with no re-entry, a new Patient needs only the existing baseline
fields — First Name, Last Name, Date of Birth, Address) and adds a five-section Patient Profile
(Demographics extras, Emergency Contact, Insurance, Clinical History, Legal Consents) that the
Patient completes themselves after logging in, at their own pace, one section at a time. A Patient
cannot schedule an appointment until every section — recomputed fresh on every check, never cached
— is satisfied; a later change to what's required (a new field, a new consent document, or a
version bump) automatically re-opens that gate for previously-complete patients without touching
any appointment they already have. Technical approach: extends Feature 011's per-role extension-
table pattern (`patient_details` grows to carry the new Insurance fields; four brand-new
Patient-scoped tables cover Emergency Contact, Clinical History, and the two Section 4 lists) and
Feature 001's `users` table (two new nullable columns for Biological Sex/Personal Phone, which
structurally belong to Section 1 alongside the fields already there — see research.md #1 for why
that's not a new table). A new `ProfileCompletionService` computes completeness fresh on every
read, which is also what makes re-flagging previously-complete patients automatic — no batch job,
just the existing "derive fresh, don't cache" standard already in this project's Backend/API
Standards. `AppointmentService.book()` gains one more precondition check, reusing the existing
`ForbiddenException`. Clinic Admin and Doctor both get a new, purpose-built, read-only,
clinic-scoped view of a patient's whole profile (a new endpoint/DTO, not a reuse of the Patient's
own read/write shape) — for Doctor, this replaces a "coming soon" placeholder that has existed
since routing was first laid out. On the frontend, `EditProfileComponent` gains the two new
Section 1 fields and, below them on the same page, an accordion of independent,
any-order-completable panels for Sections 2-5 (research.md #14's revision) — there is no separate
"Patient Profile" route or nav item; "Edit Profile" is the one place a Patient completes their
entire profile, matching how the original request itself described it ("go to the edit profile and
complete the other fields"). A new `ProfileCompletionStatusService` shares the Patient's
completion status between the shell and the home page, so the shell can proactively disable the
"Schedule appointment" nav link (rather than only rejecting the booking attempt) and the home page
can show an "incomplete profile" banner with a direct link to Edit Profile — both driven by the
same cached signal, updated live the moment the Patient finishes their last outstanding section.

## Technical Context

**Language/Version**: Java 25 + Spring Boot 3 (backend); TypeScript 5.9 in Angular 21 strict mode
(frontend) — unchanged from every prior feature.

**Primary Dependencies**: No new dependency on either side. Backend — existing Spring Data JPA
(five new repositories, following the exact shape of Feature 011's `PatientDetailsRepository`),
existing `AddressDto`/`Address` embeddable, existing `AuthenticatedPrincipal`/`ClinicPatientAccess`
patterns, existing `ClinicPatientAssociationRepository`. Frontend — Angular Material's
`MatExpansionPanel` (already part of `@angular/material`, unused anywhere in this app until now —
not a new package), existing `AddressFormComponent`, `NotificationService` (Feature 004),
`FontAwesome` icons. A drawn/canvas signature library was explicitly considered and rejected
(research.md #8) in favor of a typed-name field — no new dependency needed for Section 5.

**Storage**: PostgreSQL. Two existing tables altered, no destructive changes: `users` (+
`biological_sex`, `+personal_phone`, both nullable — research.md #1) and `patient_details` (+5
columns extending Feature 011's insurance fields with policyholder details — research.md #2). Five
new tables, all `user_id`-scoped like `patient_details`/`doctor_details`: `emergency_contacts`,
`clinical_history_summaries`, `medications`, `allergies`, `consent_records` (research.md #3).
`consent_records` is the one append-only/immutable table in this feature — no update or delete path
exists for it anywhere in the code (research.md, data-model.md). Five migrations total (`V9`-`V13`
— research.md #4), each scoped to one coherent purpose per Constitution Principle IV; none require
a backfill.

**Testing**: Backend — extended `PatientOnboardingControllerIT` (Testcontainers Postgres, this
project's existing `*ControllerIT` convention) covering the new lookup endpoint and the narrower
onboarding request, a new `PatientProfileViewControllerIT` covering FR-024's clinic-scoped
visibility (including the 403 case for an unrelated clinic), a new `ConsentDocumentControllerIT`
covering the versioned-file lookup (current-version default, an explicit older version, 404 for an
unknown type/version), extended `ProfileControllerIT`
covering all five new/changed `/me/profile*` endpoints, a new `ProfileCompletionServiceTest` (unit
— this service has the most branching logic in the feature and is the direct correctness guarantee
behind FR-019/SC-003), and one new case in `AppointmentServiceIT` proving the incomplete-profile
guard blocks booking and the existing guards/ordering are unaffected. Frontend — new specs for
Sections 2-5's section sub-components, a new `patient-profile.service.spec.ts`, and — per this
project's Testing Standards — a real-router test covering the Doctor `doctor/patients` route's
replacement (not just an isolated `roleGuard` unit test). `edit-profile.component.spec.ts` is
extended twice: once for the two new Section 1 fields, and again (research.md #14's revision) for
hosting Sections 2-5's accordion and publishing completion status; `app-shell.component.spec.ts`
and `patient-home.component.spec.ts` are extended for the proactive disable/banner behavior
(FR-025); no dedicated spec file exists for `ProfileCompletionStatusService` itself — a plain
signal wrapper with no branching logic, exercised indirectly through the three components above.

**Target Platform**: Unchanged — Spring Boot backend as a Docker image on AWS ECS; Angular frontend
via `ng build`, served from S3/CloudFront.

**Project Type**: web (both `modules/appointment-scheduler-backend` and
`modules/appointment-scheduler-web-ui` are touched).

**Performance Goals**: No feature-specific target. `ProfileCompletionService.isComplete` performs a
handful of lookups, every one keyed on a primary key or an already-indexed foreign key
(`user_id`/`patient_id`), on every profile read and on every appointment-booking attempt —
negligible at this project's established scale (Feature 001 SC-006: 100 clinics).

**Constraints**: Principle II — `contracts/patient-profile-api.yaml` is written before any
controller code, covers every new/changed endpoint, and every one gets a `rest-api.http` sample
entry; response payloads are purpose-built per consumer (`MyProfileResponse` vs. the new
`PatientProfileView` for clinic staff — research.md #10), never branched by caller role; the new
`PatientProfileAccess` helper centralizes the one new authorization rule this feature adds, next to
the existing `ClinicAccess`/`ClinicPatientAccess`/`AppointmentAccess` helpers. Principle III —
Sections 2-5's section sub-components stay small and independently testable in their own right,
hosted by (not folded into) `EditProfileComponent`, which stays a thin accordion host plus its own
Section 1 form rather than absorbing each section's field-level logic; no component calls
`HttpClient` directly; the shared shell/routing-based role dispatch pattern is reused as-is, extended
only with a computed signal for the one nav link that now conditionally disables; any new color
reuses an existing token, `FontAwesome` is the only icon source, and the Doctor `doctor/patients`
placeholder finally becomes a real, server-backed list — not another static affordance. Principle IV — every schema change is additive and nullable; the one immutable table
(`consent_records`) has no update/delete code path at all, which is this feature's actual
enforcement of "never edited or deleted" (FR-017), not a database trigger or permission trick.
Principle V — Testcontainers ITs for all new backend behavior; a real-router test for the new/changed
routes, per this project's Testing Standard. Principle VI — a code-level constant list for required
consent documents rather than an admin-manageable table (research.md #7), a typed-name signature
rather than a new canvas dependency (research.md #8), and the existing `ForbiddenException` reused
for the new scheduling guard rather than a single-use exception type (research.md #13) are all
direct applications of this project's proportionate-complexity principle, not shortcuts taken
despite it.

**Scale/Scope**: Backend — 5 new Flyway migrations, 5 new JPA entities + repositories, 2 changed
entities (`User`, `PatientDetails`), 1 new service (`ProfileCompletionService`) plus a new
`ClinicalHistoryService`/`ConsentService` for Section 4/5 writes, targeted changes to
`PatientService` (email lookup + narrower onboarding request) and `AppointmentService` (one new
guard), 1 new `common/` access helper, 4 new DTO files plus substantial extension of
`ProfileDtos.java`, 10 new/changed REST endpoints across `PatientController`/`ProfileController`/
`ConsentDocumentController` (2 new + 1 modified on `PatientController`; 4 new + 2 modified on
`ProfileController`; 1 new standalone `ConsentDocumentController`).
Frontend — ~4 section sub-components (Sections 2-5) plus 1 new service (`PatientProfileService`),
both hosted inside the existing `edit-profile/` route rather than a new routed page
(research.md #14's revision); 1 new shared service (`ProfileCompletionStatusService`); the
`add-patient-dialog` reworked into an email-first two-phase flow; `EditProfileComponent` gains 2
Section 1 fields plus the Sections 2-5 accordion and completion-status publishing; `AppShellComponent`
gains a proactive disable for the "Schedule appointment" nav link; `PatientHomeComponent` gains an
incomplete-profile banner; the Doctor `doctor/patients` placeholder route is replaced with a real
list + read-only profile view; `shared/models.ts` gains the new request/response interfaces
mirroring the contract.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved — three Clarification sessions resolved and integrated, zero open `[NEEDS CLARIFICATION]` markers; `research.md` cites the two earlier decisions this plan builds directly on (Feature 001's `users`/associations, Feature 011's `patient_details` and its role-conditional-requiredness/standalone-table precedents) rather than re-deriving them | PASS |
| II. Contract-First Backend (Spring Boot) | `contracts/patient-profile-api.yaml` written before controller code; layered architecture preserved throughout (`PatientController`/`ProfileController` → `PatientService`/`ProfileService`/`ProfileCompletionService`/`ClinicalHistoryService`/`ConsentService` → repositories); every new/changed endpoint purpose-built per consumer, never branched by caller role (research.md #10, #16); the one new authorization rule is centralized in a new `PatientProfileAccess` helper, not inlined; `rest-api.http` gains an entry for every new/changed endpoint | PASS |
| III. Component-Driven Frontend (Angular) | New Sections 2-5 section sub-components are small and independently testable, no direct `HttpClient` use, hosted by `EditProfileComponent` rather than folded into it (research.md #14's revision); shared shell and routing-based per-role dispatch reused unchanged, extended only with one computed signal for the conditionally-disabled nav link; no new color (existing tokens reused); `FontAwesome` remains the only icon source; the Doctor `doctor/patients` route goes from a static "coming soon" placeholder to a real, functioning, server-backed screen — the opposite of shipping a non-functional affordance | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | 5 forward-only, additive Flyway migrations, each scoped to one coherent purpose (research.md #4); no destructive changes, so no backfill/multi-step split is needed anywhere; referential integrity enforced via FK constraints on every new table's `user_id`/`id` columns; `consent_records`' immutability is enforced by never writing an update/delete code path, consistent with this feature's low-threat-profile assessment (Principle VI) rather than added database machinery | PASS |
| V. Test-First & Automated Quality Gates | New/changed backend behavior gets `*ControllerIT`s (Testcontainers) and a dedicated `ProfileCompletionServiceTest` unit suite for its branching logic; the new/changed frontend routes get a real-router test per this project's Testing Standard, in addition to component-level specs | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Every "could over-build this" fork was resolved toward the simpler option with a stated reason: code-level consent-document list over an admin-editable table (research.md #7), typed-name signature over a new canvas dependency (research.md #8), reused `ForbiddenException` over a new exception type (research.md #13), no field-level encryption beyond this project's already-assessed low-threat-profile baseline for the new clinical/insurance data | PASS |

No violations identified. Complexity Tracking table below is intentionally empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (`data-model.md`, `contracts/`,
`quickstart.md`) — no new violations. The one deliberately breaking change this feature makes to an
already-shipped contract — moving `patientDetails`/Insurance off the general `PATCH /me/profile`
onto its own endpoint (research.md #16) — was re-examined specifically against Principle I's "MUST
NOT diverge... without updating the spec/plan first" and found compliant: it's a plan-level API
design choice for consistency across Sections 2-5, not an undocumented divergence from the spec,
which itself never specified transport-level endpoint shapes.

**Post-implementation revision**: After the first end-to-end delivery of this plan (separate
`PatientProfileComponent` page for Sections 2-5, reachable via its own nav link), direct user
feedback rejected that structure — "Edit Profile" was expected to be the single place a Patient
completes their whole profile, matching the original request's own phrasing (spec.md's Input
quote: "go to the edit profile and complete the other fields"). research.md #14 is revised
accordingly: Sections 2-5 now live in an accordion on `EditProfileComponent` itself, the separate
route/page/nav-link are removed, and FR-025 (proactive incomplete-profile UX on the home page and
the scheduling nav link) was added at the same time, from the same feedback. This plan, `tasks.md`,
and `research.md` are updated to reflect that as the current, correct architecture rather than
leaving the original page-based design as a stale record of intent.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/016-patient-onboarding-profile/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md         # Phase 1 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── patient-profile-api.yaml   # Phase 1 output — OpenAPI delta for every new/changed endpoint
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/          # Java 25 + Spring Boot 3
├── src/main/resources/db/migration/
│   ├── V9__add_biological_sex_and_personal_phone_to_users.sql    # NEW
│   ├── V10__extend_patient_details_for_insurance_policyholder.sql # NEW
│   ├── V11__create_emergency_contacts_table.sql                   # NEW
│   ├── V12__create_clinical_history_tables.sql                    # NEW — 3 tables together
│   └── V13__create_consent_records_table.sql                      # NEW
├── src/main/resources/consent-documents/
│   ├── consent-to-treat-v1.md              # NEW — placeholder body text (FR-018), never deleted/overwritten
│   └── npp-v1.md                           # NEW — same
├── src/main/java/com/appointmentscheduler/
│   ├── model/
│   │   ├── User.java                       # CHANGED — +biologicalSex, +personalPhone (+ enum)
│   │   ├── PatientDetails.java             # CHANGED — +5 insurance/policyholder fields
│   │   ├── EmergencyContact.java           # NEW
│   │   ├── ClinicalHistorySummary.java     # NEW
│   │   ├── Medication.java                 # NEW
│   │   ├── Allergy.java                    # NEW
│   │   ├── ConsentRecord.java              # NEW — no update/delete methods anywhere (immutable)
│   │   ├── BiologicalSex.java              # NEW enum
│   │   ├── PolicyholderRelationship.java   # NEW enum
│   │   ├── EmergencyContactRelationship.java # NEW enum
│   │   ├── AllergyCategory.java            # NEW enum
│   │   ├── AllergySeverity.java            # NEW enum
│   │   └── ConsentDocumentType.java        # NEW enum — carries title + current-version constant (research.md #7)
│   ├── repository/
│   │   ├── EmergencyContactRepository.java       # NEW
│   │   ├── ClinicalHistorySummaryRepository.java # NEW
│   │   ├── MedicationRepository.java             # NEW
│   │   ├── AllergyRepository.java                # NEW
│   │   └── ConsentRecordRepository.java          # NEW — save/findBy... only, no update/delete
│   ├── dto/
│   │   ├── ProfileDtos.java                # CHANGED — +InsuranceDetails fields, +EmergencyContactDetails,
│   │   │                                   # +MedicationEntry, +AllergyEntry, +ClinicalHistoryDetails,
│   │   │                                   # +ConsentDocumentStatus; MyProfileResponse/UpdateMyProfileRequest
│   │   │                                   # reshaped per research.md #16
│   │   ├── PatientOnboardingRequest.java   # NEW — replaces UserOnboardingRequest for this one flow
│   │   ├── PatientProfileView.java         # NEW — clinic-staff-facing read-only shape (research.md #10)
│   │   ├── ConsentAcceptanceRequest.java   # NEW
│   │   └── ConsentDocumentContent.java     # NEW — documentType/version/title/bodyText (research.md #7)
│   ├── controller/
│   │   ├── PatientController.java          # CHANGED — +GET .../lookup, +GET .../{id}/profile,
│   │   │                                   # POST .../patients now takes PatientOnboardingRequest
│   │   ├── ProfileController.java          # CHANGED — GET/PATCH /me/profile reshaped; +PATCH
│   │   │                                   # /me/profile/insurance, +PATCH .../emergency-contact,
│   │   │                                   # +PATCH .../clinical-history, +POST .../consents
│   │   └── ConsentDocumentController.java  # NEW — GET /consent-documents/{type}?version=
│   │                                       # (research.md #7); standalone, not "me"-scoped
│   ├── service/
│   │   ├── PatientService.java             # CHANGED — email-lookup helper extracted and reused (research.md #12)
│   │   ├── ProfileService.java             # CHANGED — Section 1/insurance/emergency-contact read+write
│   │   ├── ClinicalHistoryService.java     # NEW — Section 4 read+write, bulk-replaces both lists
│   │   ├── ConsentService.java             # NEW — Section 5 accept + status; captures IP/UA server-side;
│   │   │                                   # also reads consent-documents/*.md via ResourceLoader for
│   │   │                                   # ConsentDocumentController (research.md #7)
│   │   ├── ProfileCompletionService.java   # NEW — the one place FR-019's completeness rule lives
│   │   └── AppointmentService.java         # CHANGED — one new guard in book(), reusing ForbiddenException
│   └── common/
│       └── PatientProfileAccess.java       # NEW — centralized Clinic-Admin-or-Doctor-of-this-clinic check
├── src/test/java/com/appointmentscheduler/
│   ├── integration/
│   │   ├── PatientOnboardingControllerIT.java   # CHANGED — email-first flow, narrower request
│   │   ├── PatientProfileViewControllerIT.java  # NEW — FR-024 visibility + clinic-scoping
│   │   ├── ProfileControllerIT.java             # CHANGED — every new/changed /me/profile* endpoint
│   │   ├── ConsentDocumentControllerIT.java     # NEW — current-version default, explicit older-version
│   │   │                                        # lookup, 404 for an unknown type/version (research.md #7)
│   │   ├── AppointmentServiceIT.java            # CHANGED — +1 case: incomplete-profile guard
│   │   └── ProfileReevaluationIT.java           # NEW — User Story 4: a version bump re-flags a
│   │                                            # previously-complete Patient, existing appointments
│   │                                            # untouched, prior section data intact (research.md #5)
│   └── service/
│       └── ProfileCompletionServiceTest.java    # NEW — unit tests for every branch in data-model.md's rule
└── rest-api.http                           # Gains one entry per new/changed endpoint

modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material
├── src/app/
│   ├── shared/
│   │   ├── models.ts                       # Gains every new request/response interface (mirrors contract)
│   │   └── profile/
│   │       ├── profile.service.ts                    # CHANGED — reshaped per research.md #16, +consents call
│   │       ├── profile.service.spec.ts               # CHANGED
│   │       └── profile-completion-status.service.ts  # NEW (research.md #14's revision) — shared signal read
│   │                                                  # by AppShellComponent (nav-link disable) and
│   │                                                  # PatientHomeComponent (banner), written by
│   │                                                  # EditProfileComponent on every profile load/save
│   ├── core/
│   │   ├── edit-profile/
│   │   │   ├── edit-profile.component.ts        # CHANGED (twice) — +biologicalSex/+personalPhone, then
│   │   │   │                                    # (research.md #14's revision) hosts the Sections 2-5
│   │   │   │                                    # accordion below Section 1 and publishes completion status;
│   │   │   │                                    # there is no separate Patient Profile page
│   │   │   ├── edit-profile.component.html      # CHANGED (twice), same as above
│   │   │   └── edit-profile.component.spec.ts   # CHANGED (twice), same as above
│   │   └── shell/
│   │       ├── app-shell.component.ts       # CHANGED (research.md #14's revision) — no more separate
│   │       │                                # "Complete your profile" nav link; +computed signal disabling
│   │       │                                # "Schedule appointment" while the Patient's profile is incomplete
│   │       ├── app-shell.component.html     # CHANGED, same as above
│   │       └── app-shell.component.spec.ts  # CHANGED, same as above
│   ├── onboarding/patient-onboarding/
│   │   ├── add-patient-dialog/
│   │   │   ├── add-patient-dialog.component.ts       # CHANGED — email-first two-phase flow
│   │   │   ├── add-patient-dialog.component.html     # CHANGED
│   │   │   └── add-patient-dialog.component.spec.ts  # CHANGED
│   │   ├── patient-list.component.ts             # CHANGED — row click opens full profile view (FR-024)
│   │   ├── patient-list.component.html           # CHANGED
│   │   └── patient-onboarding.service.ts         # CHANGED — +lookupPatient(), +getPatientProfile()
│   ├── doctor/patients/                          # NEW folder, replaces the ComingSoonComponent placeholder
│   │   ├── doctor-patient-list.component.ts       # NEW — reuses PatientListComponent's row-expansion pattern
│   │   ├── doctor-patient-list.component.html     # NEW
│   │   └── doctor-patient-list.component.spec.ts  # NEW
│   ├── home/patient-home/
│   │   ├── patient-home.component.ts        # CHANGED (research.md #14's revision) — +incomplete-profile
│   │   │                                    # banner reading ProfileCompletionStatusService, +link to Edit Profile
│   │   ├── patient-home.component.html      # CHANGED, same as above
│   │   └── patient-home.component.spec.ts   # CHANGED, same as above
│   ├── patient-profile/                          # Sections 2-5's building blocks — hosted by
│   │   │                                         # EditProfileComponent (research.md #14's revision), not a
│   │   │                                         # routed page in its own right; folder name kept as-is
│   │   │                                         # (still an accurate label for what it contains)
│   │   ├── patient-profile.service.ts              # NEW — insurance/emergency-contact/clinical-history/consents
│   │   │                                           # calls, + getConsentDocument(type, version?) (research.md #7)
│   │   ├── patient-profile.service.spec.ts         # NEW
│   │   ├── emergency-contact-section/              # NEW
│   │   ├── insurance-section/                      # NEW
│   │   ├── clinical-history-section/               # NEW — includes medication/allergy list sub-editors
│   │   └── consents-section/                       # NEW — fetches body text on demand when a document is
│   │                                                # expanded (not pre-loaded with the rest of the profile),
│   │                                                # displays it as plain paragraphs (split on blank lines —
│   │                                                # no markdown-rendering dependency), then typed-name accept
│   ├── scheduling/book-appointment/
│   │   ├── book-appointment.component.ts   # CHANGED — surfaces the incomplete-profile block clearly (FR-020);
│   │   │                                   # its direct link goes to `/edit-profile` (research.md #14's revision)
│   │   └── book-appointment.component.spec.ts  # CHANGED, same as above
│   ├── app.routes.ts                       # CHANGED — `doctor/patients` now loads DoctorPatientListComponent;
│   │                                        # no separate `patient-profile` route (research.md #14's revision)
│   └── app.routes.spec.ts                  # NEW — real-router test for the doctor/patients route change
│                                            # (Constitution Testing Standard, not just a roleGuard unit test)
└── package.json                            # No change — no new dependency
```

**Structure Decision**: Full-stack feature touching both existing modules, extending established
per-role-extension-table (backend) and shared-shell/routing-based-role-dispatch (frontend) patterns
rather than introducing new architectural mechanisms. The backend's new tables/services follow
Feature 011's exact shape; the frontend's `patient-profile/` folder is a sibling to the existing
`onboarding/`/`scheduling/` feature folders holding Sections 2-5's section components and their
service, hosted by the existing `edit-profile/` route rather than routed on its own
(research.md #14's revision) — not a new top-level architecture. No new frontend module, shared
library, or backend module is introduced.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
