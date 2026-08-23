# Implementation Plan: Patient Management (List, Detail, and Modal Add)

**Branch**: `006-patient-management-modal` | **Date**: 2026-08-20 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/006-patient-management-modal/spec.md`

## Summary

Turn the Clinic Admin's existing Patients page from a plain table with an unreachable full-page add
form into a self-contained page: rows expand in place to show a patient's full details (reusing the
already-fetched list data, no new HTTP call), and a top-right "Add a new patient" button opens a
pop-up dialog that collects fields, then shows a review/confirm step before actually
creating-or-linking the patient. Technical approach: this is a **frontend-only** change, exactly
mirroring Feature 005 (Doctor Management). The existing
`GET/POST /api/v1/clinics/{clinicId}/patients` endpoints already return and accept everything the
feature needs (`UserResponse` already carries address/dateOfBirth for the list; the shared
`UserOnboardingRequest` shape already carries everything the dialog collects — Patients have no
`specialty` field, unlike Doctors), so no backend code, contract, or schema changes are required,
including the existing create-or-link behavior (`PatientOnboardingResult.created()` driving 201 vs
200), which is entirely transparent to this feature. `PatientListComponent` gains the same
row-expansion pattern already used by `SystemAdminHomeComponent` (Feature 003) and, now for a
second time, `DoctorListComponent` (Feature 005). A new two-step `AddPatientDialogComponent`
(fields → confirm) is built with `MatDialog`, mirroring `AddDoctorDialogComponent` structurally but
kept as its own independent component rather than factored into a shared one — consistent with this
codebase's existing convention of keeping each role's onboarding form as its own component even
where they're structurally very similar (research.md #1). The existing full-page
`PatientOnboardingFormComponent` and its `/patients/new` route, which today has no discoverable link
pointing to it at all, are retired in favor of the dialog, the same way Feature 005 retired the
Doctors equivalent.

## Technical Context

**Language/Version**: TypeScript 5.x in Angular strict mode (frontend, Angular 21) only — no
backend code changes in this feature

**Primary Dependencies**: Angular Material's `MatDialog`/`MatDialogModule` (already used by Feature
005's `AddDoctorDialogComponent` — this is its second use in the app, no longer a first-time
integration) and `MatTableModule` (already used by `PatientListComponent`, `DoctorListComponent`,
and `SystemAdminHomeComponent`); reuses the existing `PatientOnboardingService`,
`NotificationService` (Feature 004), and `AddressFormComponent`/`createAddressFormGroup` — no new
dependency is added

**Storage**: PostgreSQL, unchanged — no new tables/columns/migrations; the feature reads and writes
exclusively through the existing `Patient`/`User`/`ClinicPatientAssociation` schema via the existing
`PatientService`/`PatientRepository`/`ClinicPatientAssociationRepository`

**Testing**: The Angular CLI's existing vitest-based test runner (frontend, existing pattern) for
`PatientListComponent`'s expand/collapse and empty-state behavior, and for the new
`AddPatientDialogComponent`'s fields-validation, fields→confirm transition (values preserved),
confirm→create-or-link, back/cancel, and failure-retry behavior

**Target Platform**: Unchanged from Feature 001 — frontend as static assets on S3/CloudFront; no
backend deploy needed since no backend code changes

**Project Type**: web (frontend-only change within the existing frontend+backend web app) — matches
Option 2 in Project Structure below, backend side untouched

**Performance Goals**: No feature-specific target; row expansion reads already-fetched list data (no
new HTTP call per row); the dialog's confirm step reads already-entered form data (no new HTTP call
until the Clinic Admin clicks "Confirm")

**Constraints**: Constitution Principle II is not triggered — no backend endpoint is added or
changed, so no new/updated contract is needed; the existing `contracts/onboarding-api.yaml` entry
for `/clinics/{clinicId}/patients` already fully describes both operations this feature uses,
including the create-or-link semantics. Principle III (dialog component must not call `HttpClient`
directly — it calls `PatientOnboardingService`, same as the retired full-page form did). Principle
VI (reuse the existing row-expansion pattern, existing services, and the existing convention of one
independent component per role's onboarding pop-up rather than introducing a shared abstraction
after only two occurrences; retire the now-fully-superseded full-page add-patient screen rather than
leaving two divergent ways to add a patient).

**Scale/Scope**: 1 modified component (`PatientListComponent`); 1 new component
(`AddPatientDialogComponent`, two-step); 1 removed component + route
(`PatientOnboardingFormComponent` / `/patients/new`); 0 new backend endpoints; 0 new entities; 0
schema changes.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (no `[NEEDS CLARIFICATION]` markers — the one real ambiguity from Feature 005 was reused as a documented Assumption rather than re-raised); plan precedes implementation | PASS |
| II. Contract-First Backend (Spring Boot) | No backend endpoint is added or changed — `GET/POST /api/v1/clinics/{clinicId}/patients`, already contracted in `appointment-scheduler-specs/001-foundation-user-onboarding/contracts/onboarding-api.yaml`, already returns/accepts everything this feature needs, including create-or-link. Nothing to contract. | PASS |
| III. Component-Driven Frontend (Angular) | `AddPatientDialogComponent` calls `PatientOnboardingService`/`NotificationService`, never `HttpClient` directly, mirroring the component it replaces and `AddDoctorDialogComponent`; `PatientListComponent`'s expand/collapse state is a local component signal (`expandedIds`), the same pattern already used twice (`SystemAdminHomeComponent`, `DoctorListComponent`) — no ad hoc or global state introduced | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | No schema changes — the feature reads/writes exclusively through the existing `Patient`/`User`/`ClinicPatientAssociation` tables via the existing repository/service; no Flyway migration | PASS |
| V. Test-First & Automated Quality Gates | Component tests required, before merge, for `PatientListComponent` (expand/collapse, empty state, dialog trigger) and `AddPatientDialogComponent` (validation, fields→confirm with preserved values, confirm→create-or-link + success toast, back/cancel, failure→retry with preserved values), following the project's existing `.spec.ts` co-location pattern | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Reuses the exact row-expansion pattern already proven twice; reuses the existing `PatientOnboardingService` and `NotificationService` as-is; keeps `AddPatientDialogComponent` independent from `AddDoctorDialogComponent` rather than extracting a shared abstraction after only two occurrences, consistent with this codebase's existing choice to keep each role's onboarding form separate even when structurally similar (research.md #1); the superseded full-page add-patient screen and its unreferenced `/patients/new` route are removed rather than left as a second, divergent way to add a patient | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: The table above reflects the design as finalized in `research.md` and
`quickstart.md` (no `data-model.md` or `contracts/` — see Project Structure below for why).
Re-reviewed after Phase 1 — no new violations were introduced; the feature stayed entirely within
the existing frontend component/service layering, with zero backend or schema touch.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/006-patient-management-modal/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

No `data-model.md` is produced: this feature introduces no new entities and no new persisted
fields — it reads and writes the existing `Patient`/`User`/`ClinicPatientAssociation` model exactly
as Feature 001 defined it. No `contracts/` directory is produced: no backend endpoint is added or
changed, so there is no new or modified contract to document — the existing
`/clinics/{clinicId}/patients` entry in
`appointment-scheduler-specs/001-foundation-user-onboarding/contracts/onboarding-api.yaml` already
covers both operations this feature uses.

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/
└── (no changes — GET/POST /api/v1/clinics/{clinicId}/patients already return/accept everything
    this feature needs, including create-or-link; PatientController, PatientService are untouched)

modules/appointment-scheduler-web-ui/
├── src/app/
│   ├── onboarding/patient-onboarding/
│   │   ├── patient-list.component.ts       # MODIFIED — gains `expandedIds` signal + toggle(),
│   │   │                                   # matching DoctorListComponent's pattern; gains an
│   │   │                                   # "Add a new patient" button that opens
│   │   │                                   # AddPatientDialogComponent via MatDialog, and appends
│   │   │                                   # the returned patient to the table on afterClosed()
│   │   │                                   # instead of a full reload
│   │   ├── patient-list.component.html     # MODIFIED — multiTemplateDataRows table with an
│   │   │                                   # expandedDetail row (email, date of birth, full
│   │   │                                   # address — no specialty, unlike Doctors), mirroring
│   │   │                                   # doctor-list.component.html; "Add a new patient"
│   │   │                                   # button at top right; empty-state message for the
│   │   │                                   # zero-patients case
│   │   ├── patient-list.component.scss     # NEW — `.header` flex row, mirroring
│   │   │                                   # doctor-list.component.scss
│   │   ├── patient-list.component.spec.ts  # MODIFIED — new tests for expand/collapse, empty
│   │   │                                   # state, and the dialog-open/append-on-close
│   │   │                                   # interaction
│   │   ├── add-patient-dialog/             # NEW
│   │   │   ├── add-patient-dialog.component.ts    # Two-step (`step: 'fields' | 'confirm'`
│   │   │   │                                      # signal) MatDialog content component,
│   │   │   │                                      # structurally mirroring
│   │   │   │                                      # add-doctor-dialog.component.ts (Feature 005)
│   │   │   │                                      # minus the specialty field. Fields step
│   │   │   │                                      # reuses the same reactive form shape (incl.
│   │   │   │                                      # createAddressFormGroup) the retired
│   │   │   │                                      # full-page form used. Confirm step is a
│   │   │   │                                      # read-only summary of the entered values.
│   │   │   │                                      # Calls
│   │   │   │                                      # PatientOnboardingService.onboardOrLinkPatient()
│   │   │   │                                      # only from the Confirm action; on success
│   │   │   │                                      # calls NotificationService.success() and
│   │   │   │                                      # closes via MatDialogRef.close(patient); on
│   │   │   │                                      # failure calls NotificationService.error()
│   │   │   │                                      # and returns to the fields step with values
│   │   │   │                                      # intact (FR-009). Provides
│   │   │   │                                      # `provideNativeDateAdapter()` directly
│   │   │   │                                      # (Feature 005 research.md's NG0201 fix),
│   │   │   │                                      # not a `MatNativeDateModule` import
│   │   │   ├── add-patient-dialog.component.html  # Fields step (same field set as the retired
│   │   │   │                                      # form) and confirm step (summary +
│   │   │   │                                      # Confirm/Back/Cancel)
│   │   │   └── add-patient-dialog.component.spec.ts
│   │   ├── patient-onboarding-form.component.ts    # REMOVED — superseded by add-patient-dialog
│   │   ├── patient-onboarding-form.component.html  # REMOVED
│   │   ├── patient-onboarding-form.component.spec.ts # REMOVED
│   │   └── patient-onboarding.service.ts   # unchanged — onboardOrLinkPatient()/listPatients()
│   │                                       # now called from patient-list.component.ts and the
│   │                                       # new dialog instead of the removed full-page form
│   └── app.routes.ts                       # MODIFIED — 'patients/new' route removed (its
│                                            # canMatch: [roleGuard('CLINIC_ADMIN')] entry
│                                            # deleted); 'patients' route unchanged
```

**Structure Decision**: Only the frontend module is touched, and only within the existing
`onboarding/patient-onboarding/` feature folder plus one route-table edit. `PatientListComponent` is
extended in place (not replaced) since its existing table/columns/service call are all still
correct and reused as-is. The full-page add-patient screen is removed outright rather than kept
alongside the new dialog, avoiding two divergent ways to add a patient — the same choice Feature 005
made for Doctors and Feature 003 made when it retired the old plain `/clinics` screen. No new
frontend module, shared library, or backend module is introduced.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
