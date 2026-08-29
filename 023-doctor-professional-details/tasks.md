---

description: "Task list template for feature implementation"
---

# Tasks: Doctor Professional Details

**Input**: Design documents from `appointment-scheduler-specs/023-doctor-professional-details/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/doctor-details-api.yaml](./contracts/doctor-details-api.yaml), [quickstart.md](./quickstart.md)

**Tests**: Included — per Constitution Principle V and this project's established convention
(features 021, 022). Most of the test work is coverage for the three new fields' round-trip,
format validation, and no-clobber behavior against the one existing endpoint/panel this feature
extends.

**Organization**: This feature has exactly one user story (spec.md — a second story covering
patient/clinic-facing visibility was drafted with a `[NEEDS CLARIFICATION]` marker during
`/speckit-specify`, then removed once the clarification resolved to self-service-only; see
spec.md Assumptions "Self-service-only visibility"). Backend paths
are relative to `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/`
(or `src/test/java/com/appointmentscheduler/` for tests) unless given in full; frontend paths are
relative to `modules/appointment-scheduler-web-ui/src/app/` unless given in full.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: Which user story this task belongs to (US1)
- Exact file paths are included in every task description

---

## Phase 1: Setup — not applicable

No new dependency (plan.md Technical Context). Task numbering starts at Phase 3.

## Phase 2: Foundational — not applicable

A single user story with no shared prerequisite work — not a multi-story feature needing a
blocking foundation phase.

---

## Phase 3: User Story 1 - A Doctor documents their own professional credentials (Priority: P1) 🎯 MVP

**Goal**: Professional Bio, NPI Number, and State License Number join Specialty on the same
independently-saved panel and the same `GET/PATCH /me/doctor-details` endpoint, each optional,
none collected at onboarding, visible only to the Doctor themselves.

**Independent Test**: As a Doctor, open Edit Profile, save all three new fields together with
Specialty, reload and confirm all four read back; update just one and confirm the other three are
unaffected (spec.md Acceptance Scenario 3); confirm a malformed NPI Number or an over-length Bio/
License is rejected without altering anything already saved.

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T001 [US1] Extend `src/test/java/com/appointmentscheduler/integration/DoctorDetailsControllerIT.java`: `PATCH /me/doctor-details` saves and `GET` reads back `professionalBio`/`npiNumber`/`stateLicenseNumber` alongside the existing `specialty`; a malformed NPI Number (not exactly 10 digits), an over-length Professional Bio (>2000 chars), and an over-length State License Number (>50 chars) are each rejected (400) with nothing persisted; a no-clobber case — save all four fields, then update only `npiNumber`, confirm `specialty`/`professionalBio`/`stateLicenseNumber` read back unchanged (spec.md Acceptance Scenario 3) — write first, confirm it fails (the three new fields don't exist yet)

### Implementation for User Story 1 — Migration and entity

- [X] T002 [P] [US1] Create `src/main/resources/db/migration/V18__add_professional_details_to_doctor_details.sql`: `ALTER TABLE doctor_details ADD COLUMN professional_bio TEXT`, `ADD COLUMN npi_number VARCHAR(10)`, `ADD COLUMN state_license_number VARCHAR(50)` — all nullable, purely additive (Constitution Principle IV — no destructive step needed)
- [X] T003 [P] [US1] Update `model/DoctorDetails.java`: add `professionalBio`/`npiNumber`/`stateLicenseNumber` fields (`String`, nullable, mapped to the three new columns) + getters/setters — not constructor parameters, matching how every other optional Doctor/User field (e.g. `biologicalSex`, 022-role-details-endpoints research.md #1) stays post-construction-settable only

### Implementation for User Story 1 — DTOs and service

- [X] T004 [P] [US1] Update `dto/DoctorDetailsDtos.java`: `DoctorDetailsResponse` and `UpdateDoctorDetailsRequest` each gain `professionalBio` (`@Size(max = 2000)`), `npiNumber` (`@Pattern(regexp = "\\d{10}")`), `stateLicenseNumber` (`@Size(max = 50)`) — all nullable, no `@NotBlank`/`@NotNull`, matching Jakarta Bean Validation's default null-passes-through behavior (research.md #3); `specialty` keeps its existing `@NotBlank` unchanged
- [X] T005 [US1] Update `service/DoctorDetailsService.java`: `updateDoctorDetails()` sets the three new fields on the found-or-created `DoctorDetails` via their setters before saving; `toResponse()` includes them. Makes T001 pass. Depends on T003, T004

### Implementation for User Story 1 — Contract

- [X] T006 [US1] Update `modules/appointment-scheduler-backend/rest-api.http`: the `PATCH /me/doctor-details` sample request body gains `professionalBio`/`npiNumber`/`stateLicenseNumber`

### Implementation for User Story 1 — Frontend

- [X] T007 [P] [US1] Update `shared/models.ts`: `DoctorDetailsResponse` and `UpdateDoctorDetailsRequest` each gain `professionalBio: string | null`, `npiNumber: string | null`, `stateLicenseNumber: string | null`
- [X] T008 [US1] Rename `doctor-profile/specialty-section/` to `doctor-profile/professional-details-section/`: `SpecialtySectionComponent` → `ProfessionalDetailsSectionComponent`, selector `app-specialty-section` → `app-professional-details-section`, files `specialty-section.component.ts(+.html+.spec.ts)` → `professional-details-section.component.ts(+.html+.spec.ts)` (research.md #6 — the panel now covers four fields, not one). Add three new form controls (`professionalBio`, `npiNumber` with `Validators.pattern(/^\d{10}$/)`, `stateLicenseNumber` with `Validators.maxLength(50)`; `professionalBio` with `Validators.maxLength(2000)`) alongside the existing `specialty` control; `ngOnChanges()` pre-fills all four from the input `DoctorDetailsResponse`; `save()` submits all four as one `UpdateDoctorDetailsRequest` (whole-section replace, research.md #2 — this is how "update NPI only, Bio/License unaffected" is satisfied without a per-field endpoint). Depends on T007
- [X] T009 [US1] Update `professional-details-section.component.spec.ts` (moved by T008): extend with coverage for pre-filling all four fields from the input, saving all four together, the three new client-side validators (malformed NPI, over-length Bio, over-length License each block save), and a no-clobber case at the form level (change only `npiNumber`, confirm the request sent still carries the other three fields' current values). Depends on T008
- [X] T010 [US1] Update `core/edit-profile/edit-profile.component.ts` and `.html`: update the import path, class name, and selector for the renamed component (`ProfessionalDetailsSectionComponent`/`app-professional-details-section`) — no other change, since `EditProfileComponent` already treats the Doctor panel opaquely via the `doctorDetails`/`onDoctorDetailsSaved` signal and callback. Depends on T008

**Checkpoint**: User Story 1 — this feature's only story — is fully functional and independently
testable: a Doctor can view, save, and independently update Professional Bio, NPI Number, and
State License Number alongside Specialty, with format validation enforced and nothing visible
beyond their own Edit Profile page.

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency and quality-gate verification.

- [ ] T011 [P] Run `./gradlew.bat test` in `modules/appointment-scheduler-backend` and confirm the full suite passes
- [X] T012 [P] Run `npm test` and `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the full suite passes, including the renamed/extended panel spec and `edit-profile.component.spec.ts`
- [ ] T013 Execute `quickstart.md` Scenarios 1-7 against the running app
- [X] T014 Stop any local dev servers started for this feature's verification (Constitution Development Workflow & Quality Gates) — unless verification instead reused servers a human developer already had running, in which case leave them running

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup / Foundational (Phases 1-2)**: Not applicable — see notes above.
- **User Story 1 (Phase 3)**: The only story. No dependency on anything but Phase 1/2 (which have
  no tasks).
- **Polish (Phase 4)**: Depends on User Story 1 being complete.

### Within User Story 1

- T001 (test) before T002-T010 (implementation).
- T002 (migration), T003 (entity), T004 (DTOs) are independent of each other — parallel.
- T005 depends on T003, T004.
- T007 (frontend types) can proceed any time, independent of the backend chain.
- T008 depends on T007 (needs the updated `DoctorDetailsResponse`/`UpdateDoctorDetailsRequest`
  shape to build the form/request against). T009 and T010 both depend on T008.

### Parallel Opportunities

- T002, T003, T004 within US1 (backend: migration, entity, DTOs — three independent files).
- T007 alongside the whole backend chain (T002-T006) — frontend types have no backend dependency.
- T011 and T012 (Polish gate checks) in parallel.

---

## Implementation Strategy

### MVP First — User Story 1 (the whole feature)

1. Complete Phase 3 (User Story 1) — Phases 1-2 have no tasks.
2. **STOP and VALIDATE**: `quickstart.md` Scenarios 1-6, in particular Scenario 2 (no-clobber) and
   Scenario 3 (NPI format rejection).
3. Complete Phase 4: Polish (automated gates + full quickstart pass, stop dev servers).

---

## Notes

- [P] tasks touch different files with no dependency on an incomplete task.
- [Story] labels map every implementation task to spec.md's one user story for traceability.
- T008's rename is mechanical, not structural — confirmed by direct search (research.md #6) that
  exactly 5 files reference the old name, all enumerated in T008-T010.
- Commit after each task or logical group.
- This feature adds one purely additive migration (`V18`) — no backfill/drop pair is needed,
  unlike feature 022's V16/V17, since nothing existing is being moved or destroyed.
