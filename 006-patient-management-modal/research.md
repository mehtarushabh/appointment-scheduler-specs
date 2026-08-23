# Phase 0 Research: Patient Management (List, Detail, and Modal Add)

## 1. Should `AddPatientDialogComponent` be a new shared component with `AddDoctorDialogComponent`, or its own independent one?

**Decision**: Its own independent component, `add-patient-dialog/add-patient-dialog.component.ts`,
structurally mirroring `add-doctor-dialog.component.ts` (Feature 005) but not sharing code with it.

**Rationale**: This codebase already has an established, deliberate convention of one component per
role's onboarding flow even where the shapes are nearly identical: `DoctorOnboardingFormComponent`,
`PatientOnboardingFormComponent`, and `ClinicAdminOnboardingFormComponent` were always three
separate files (Feature 001), never a single parameterized form, despite sharing the same
`firstName`/`lastName`/`email`/`dateOfBirth`/`address` shape and near-identical submit logic. This
feature's dialog is the direct pop-up replacement for that same onboarding flow, so continuing the
existing convention is the consistent choice, not a new one. It also means each dialog can evolve
independently — Patients have no `specialty` field and use `onboardOrLinkPatient` (create-or-link)
instead of a straight create, differences that would otherwise need to be parameterized into a
shared component for no real duplication savings (the two dialogs would differ in field list,
service method, and result-close types).

**Alternatives considered**: A shared `AddPersonDialogComponent` parameterized by role (fields to
show, which service to call, message templates) was considered now that this is the second such
dialog, but rejected — Constitution Principle VI favors the straightforward solution the current
feature needs; two occurrences with real per-role differences (specialty, create-vs-link semantics)
don't yet justify the parameterization overhead, and doing so would be a deviation from this
codebase's own long-standing separate-component convention for onboarding forms, not a continuation
of it.

## 2. Does this feature need any backend change?

**Decision**: No. Zero backend code, contract, or schema changes — confirmed by inspecting
`PatientController` directly, mirroring Feature 005's research.md #1 finding for Doctors.

**Rationale**: `PatientController` already exposes `GET /api/v1/clinics/{clinicId}/patients`
returning `List<UserResponse>` (already including `firstName`, `lastName`, `email`, `dateOfBirth`,
and `address` — everything User Story 1's row-expansion detail needs) and
`POST /api/v1/clinics/{clinicId}/patients` accepting `UserOnboardingRequest` (everything the new
dialog's fields step needs), both already clinic-scoped via `ClinicAccess.requireClinicAdminOf`. The
POST endpoint already implements the create-or-link behavior end to end
(`PatientOnboardingResult.created()` driving a 201 vs. 200 response), which this feature's dialog
and confirm step need only pass through — the Clinic Admin doesn't choose create-vs-link, the server
decides based on the submitted email, exactly as the retired full-page form already worked.

**Alternatives considered**: None — this mirrors Feature 005's already-validated reasoning for the
structurally identical Doctors case; re-deriving it from scratch wasn't necessary.

## 3. How should the row's expanded detail and the two-step pop-up be implemented?

**Decision**: Reuse Feature 005's already-implemented and now-proven patterns directly:
- Row expansion: a local `expandedIds` signal + `toggle()`, `multiTemplateDataRows`, a second
  `matRowDef` bound to an `expandedDetail` column — identical mechanism to
  `DoctorListComponent`/`SystemAdminHomeComponent`, just without a specialty line.
- The pop-up: one component, one form instance, a `step: 'fields' | 'confirm'` signal — identical
  structure to `AddDoctorDialogComponent`.
- The date-of-birth picker: `providers: [provideNativeDateAdapter()]` on the dialog component
  itself, not a `MatNativeDateModule` import — reusing the fix Feature 005 discovered live (a plain
  `MatNativeDateModule` import in a `MatDialog`-opened standalone component's `imports` array
  doesn't reliably resolve `DateAdapter` for the datepicker's portal-attached calendar overlay,
  producing `NG0201`). Applying it from the start here avoids re-discovering the same bug.

**Rationale**: All three patterns are now proven in this exact codebase (row expansion twice, the
two-step dialog once, the `DateAdapter` fix found and fixed live during Feature 005). Re-deriving
alternatives for a third/second use of an already-settled pattern would contradict Constitution
Principle VI's preference for the straightforward, already-proven solution.

**Alternatives considered**: None beyond what Feature 005's own research.md already considered and
rejected (a shared expandable-table abstraction, two chained dialogs, a stepper library) — those
conclusions apply unchanged here and aren't re-litigated.

## 4. Does the create-or-link behavior change anything about the confirm step or success messaging?

**Decision**: No special handling. The confirm step shows exactly what the Clinic Admin typed
(name, email, date of birth, address); on success, the toast reads
`Patient ${firstName} ${lastName} onboarded successfully.` regardless of whether the server created
a new Patient or linked an existing one to this clinic — identical wording to what the retired
`PatientOnboardingFormComponent` already showed (Feature 004), and identical in spirit to how the
System Admin's clinic-onboarding success toast never distinguished sub-cases either.

**Rationale**: The Clinic Admin's action and intent are the same either way — "register this person
as a patient of my clinic" — and the server-side distinction (new account vs. linking an existing
one) has no different action for the Clinic Admin to take in response. Introducing message variants
("created" vs. "linked to existing account") would be new UX surface beyond what the spec or the
existing full-page form ever provided, and the response body (`UserResponse`) doesn't even expose
which case occurred to the frontend — only the HTTP status code (201 vs 200) does, which the
Angular `HttpClient` call in `PatientOnboardingService.onboardOrLinkPatient()` doesn't currently
surface to callers.

**Alternatives considered**: Reading the response status code to show a distinct "linked from
another clinic" toast variant was considered but rejected as out of scope — spec.md's Edge Cases
section explicitly describes the existing behavior as sufficient ("the same as it does today for
the existing full-page form"), and doing so would require threading the HTTP status through
`PatientOnboardingService`, a change with no corresponding functional requirement in spec.md.
