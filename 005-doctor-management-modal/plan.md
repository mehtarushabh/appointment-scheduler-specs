# Implementation Plan: Doctor Management (List, Detail, and Modal Add)

**Branch**: `005-doctor-management-modal` | **Date**: 2026-08-19 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/005-doctor-management-modal/spec.md`

## Summary

Turn the Clinic Admin's existing Doctors page from a plain table with an unreachable full-page add
form into a self-contained page: rows expand in place to show a doctor's full details (reusing the
already-fetched list data, no new HTTP call), and a top-right "Add a new doctor" button opens a
pop-up dialog that collects fields, then shows a review/confirm step before actually creating the
doctor. Technical approach: this is a **frontend-only** change. The existing
`GET/POST /api/v1/clinics/{clinicId}/doctors` endpoints already return and accept everything the
feature needs (`UserResponse` already carries address/dateOfBirth/specialty for the list;
`DoctorOnboardingRequest` already carries everything the dialog collects), so no backend code,
contract, or schema changes are required. `DoctorListComponent` gains the same row-expansion pattern
already used by `SystemAdminHomeComponent`'s Registered Clinics table (Feature 003) plus a button
that opens a new two-step `AddDoctorDialogComponent` (fields → confirm) built with Angular
Material's `MatDialog` — a dependency already in the project, used here for the first time. The
existing full-page `DoctorOnboardingFormComponent` and its `/doctors/new` route, which today has no
discoverable link pointing to it at all, are retired in favor of the dialog, the same way Feature
003 retired the old plain `/clinics` screen in favor of its richer replacement.

## Technical Context

**Language/Version**: TypeScript 5.x in Angular strict mode (frontend, Angular 21) only — no backend
code changes in this feature

**Primary Dependencies**: Angular Material's `MatDialog`/`MatDialogModule` (already a project
dependency via `@angular/material`, not previously used — this is its first use in the app) and
`MatTableModule` (already used by `DoctorListComponent` and `SystemAdminHomeComponent`); reuses the
existing `DoctorOnboardingService`, `NotificationService` (Feature 004), and
`AddressFormComponent`/`createAddressFormGroup` — no new dependency is added

**Storage**: PostgreSQL, unchanged — no new tables/columns/migrations; the feature reads and writes
exclusively through the existing `Doctor`/`User` schema via the existing `DoctorService`/
`DoctorRepository`

**Testing**: The Angular CLI's existing vitest-based test runner (frontend, existing pattern) for
`DoctorListComponent`'s expand/collapse and empty-state behavior, and for the new
`AddDoctorDialogComponent`'s fields-validation, fields→confirm transition (values preserved),
confirm→create, back/cancel, and failure-retry behavior

**Target Platform**: Unchanged from Feature 001 — frontend as static assets on S3/CloudFront; no
backend deploy needed since no backend code changes

**Project Type**: web (frontend-only change within the existing frontend+backend web app) — matches
Option 2 in Project Structure below, backend side untouched

**Performance Goals**: No feature-specific target; row expansion reads already-fetched list data (no
new HTTP call per row, mirroring Feature 003's clinic table); the dialog's confirm step reads
already-entered form data (no new HTTP call until the Clinic Admin clicks "Confirm")

**Constraints**: Constitution Principle II is not triggered — no backend endpoint is added or
changed, so no new/updated contract is needed; the existing `contracts/onboarding-api.yaml` entry
for `/clinics/{clinicId}/doctors` already fully describes both operations this feature uses.
Principle III (dialog component must not call `HttpClient` directly — it calls
`DoctorOnboardingService`, same as the retired full-page form did). Principle VI (reuse the existing
row-expansion pattern and existing services rather than introducing a new abstraction or a second
onboarding-service call path; retire the now-fully-superseded full-page add-doctor screen rather
than leaving two divergent ways to add a doctor).

**Scale/Scope**: 1 modified component (`DoctorListComponent`); 1 new component
(`AddDoctorDialogComponent`, two-step); 1 removed component + route
(`DoctorOnboardingFormComponent` / `/doctors/new`); 0 new backend endpoints; 0 new entities; 0
schema changes.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (the one `[NEEDS CLARIFICATION]` — the confirm-step semantics — resolved with the requester before this plan); plan precedes implementation | PASS |
| II. Contract-First Backend (Spring Boot) | No backend endpoint is added or changed — `GET/POST /api/v1/clinics/{clinicId}/doctors`, already contracted in `appointment-scheduler-specs/001-foundation-user-onboarding/contracts/onboarding-api.yaml`, already returns/accepts everything this feature needs. Nothing to contract. | PASS |
| III. Component-Driven Frontend (Angular) | `AddDoctorDialogComponent` calls `DoctorOnboardingService`/`NotificationService`, never `HttpClient` directly, mirroring the component it replaces; `DoctorListComponent`'s expand/collapse state is a local component signal (`expandedIds`), the same pattern already used by `SystemAdminHomeComponent` — no ad hoc or global state introduced | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | No schema changes — the feature reads/writes exclusively through the existing `Doctor`/`User` tables via the existing repository/service; no Flyway migration | PASS |
| V. Test-First & Automated Quality Gates | Component tests required, before merge, for `DoctorListComponent` (expand/collapse, empty state, dialog trigger) and `AddDoctorDialogComponent` (validation, fields→confirm with preserved values, confirm→create + success toast, back/cancel, failure→retry with preserved values), following the project's existing `.spec.ts` co-location pattern | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Reuses the exact row-expansion pattern already proven in `SystemAdminHomeComponent` rather than inventing a second one or extracting a premature shared abstraction; reuses the existing `DoctorOnboardingService` and `NotificationService` as-is; `MatDialog` is already an available dependency, not a new package; the superseded full-page add-doctor screen and its unreferenced `/doctors/new` route are removed rather than left as a second, divergent way to add a doctor | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: The table above reflects the design as finalized in `research.md` and
`quickstart.md` (no `data-model.md` or `contracts/` — see Project Structure below for why).
Re-reviewed after Phase 1 — no new violations were introduced; the feature stayed entirely within
the existing frontend component/service layering, with zero backend or schema touch.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/005-doctor-management-modal/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

No `data-model.md` is produced: this feature introduces no new entities and no new persisted
fields — it reads and writes the existing `Doctor`/`User` model exactly as Feature 001 defined it.
No `contracts/` directory is produced: no backend endpoint is added or changed, so there is no new
or modified contract to document — the existing `/clinics/{clinicId}/doctors` entry in
`appointment-scheduler-specs/001-foundation-user-onboarding/contracts/onboarding-api.yaml` already
covers both operations this feature uses.

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/
└── (no changes — GET/POST /api/v1/clinics/{clinicId}/doctors already return/accept everything
    this feature needs; DoctorController, DoctorService, DoctorDtos are untouched)

modules/appointment-scheduler-web-ui/
├── src/app/
│   ├── onboarding/doctor-onboarding/
│   │   ├── doctor-list.component.ts       # MODIFIED — gains `expandedIds` signal + toggle(),
│   │   │                                  # matching SystemAdminHomeComponent's pattern; gains an
│   │   │                                  # "Add a new doctor" button that opens AddDoctorDialogComponent
│   │   │                                  # via MatDialog, and appends the returned doctor to the
│   │   │                                  # table on afterClosed() instead of a full reload
│   │   ├── doctor-list.component.html     # MODIFIED — multiTemplateDataRows table with an
│   │   │                                  # expandedDetail row (email, date of birth, specialty,
│   │   │                                  # full address), mirroring system-admin-home.component.html;
│   │   │                                  # "Add a new doctor" button at top right; empty-state message
│   │   │                                  # kept for zero-doctors case
│   │   ├── doctor-list.component.spec.ts  # MODIFIED — new tests for expand/collapse, empty state,
│   │   │                                  # and the dialog-open/append-on-close interaction
│   │   ├── add-doctor-dialog/             # NEW
│   │   │   ├── add-doctor-dialog.component.ts    # Two-step (`step: 'fields' | 'confirm'` signal)
│   │   │   │                                     # MatDialog content component. Fields step reuses
│   │   │   │                                     # the same reactive form shape (incl.
│   │   │   │                                     # createAddressFormGroup) the retired full-page
│   │   │   │                                     # form used. Confirm step is a read-only summary of
│   │   │   │                                     # the entered values. Calls
│   │   │   │                                     # DoctorOnboardingService.onboardDoctor() only from
│   │   │   │                                     # the Confirm action; on success calls
│   │   │   │                                     # NotificationService.success() and closes via
│   │   │   │                                     # MatDialogRef.close(doctor); on failure calls
│   │   │   │                                     # NotificationService.error() and returns to the
│   │   │   │                                     # fields step with values intact (FR-009)
│   │   │   ├── add-doctor-dialog.component.html  # Fields step (same field set as the retired form)
│   │   │   │                                     # and confirm step (summary + Confirm/Back/Cancel)
│   │   │   └── add-doctor-dialog.component.spec.ts
│   │   ├── doctor-onboarding-form.component.ts    # REMOVED — superseded by add-doctor-dialog
│   │   ├── doctor-onboarding-form.component.html  # REMOVED
│   │   ├── doctor-onboarding-form.component.spec.ts # REMOVED
│   │   └── doctor-onboarding.service.ts   # unchanged — onboardDoctor()/listDoctors() now called
│   │                                      # from doctor-list.component.ts and the new dialog instead
│   │                                      # of the removed full-page form
│   └── app.routes.ts                      # MODIFIED — 'doctors/new' route removed (its
│                                           # canMatch: [roleGuard('CLINIC_ADMIN')] entry deleted);
│                                           # 'doctors' route unchanged
```

**Structure Decision**: Only the frontend module is touched, and only within the existing
`onboarding/doctor-onboarding/` feature folder plus one route-table edit. `DoctorListComponent` is
extended in place (not replaced) since its existing table/columns/service call are all still
correct and reused as-is. The full-page add-doctor screen is removed outright rather than kept
alongside the new dialog, avoiding two divergent ways to add a doctor — the same choice Feature 003
made when it retired the old plain `/clinics` screen. No new frontend module, shared library, or
backend module is introduced.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
