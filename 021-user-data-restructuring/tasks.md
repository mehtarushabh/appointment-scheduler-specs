---

description: "Task list template for feature implementation"
---

# Tasks: User Data Restructuring

**Input**: Design documents from `appointment-scheduler-specs/021-user-data-restructuring/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/user-data-restructuring-api.yaml](./contracts/user-data-restructuring-api.yaml), [quickstart.md](./quickstart.md)

**Tests**: Included — per Constitution Principle V and this project's established convention.
This feature's own core promise (SC-002) is that every *existing* test keeps passing with its
assertions unchanged — so alongside the small number of genuinely new tests, most of the test work
here is precisely inventoried updates to already-passing tests, not new coverage.

**Organization**: Tasks are grouped by spec.md's three user stories. User Story 1 (the data-model
consolidation) is not a "Foundational" phase in the template's sense — it's independently valuable
and testable on its own, per spec.md's own Independent Test — but User Story 3 does structurally
depend on it (same files, sequential edits), so it's sequenced after. User Story 2 is independent
of both and could run in parallel with User Story 1 if staffed. Backend paths are relative to
`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/` (or
`src/test/java/com/appointmentscheduler/` for tests) unless given in full; frontend paths are
relative to `modules/appointment-scheduler-web-ui/src/app/` unless given in full.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)
- Exact file paths are included in every task description

---

## Phase 1: Setup — not applicable

No new dependency (plan.md Technical Context). Task numbering starts at Phase 3.

## Phase 2: Foundational — not applicable

See "Organization" above — User Story 1 is a first-class, independently-testable story in its own
right, not a shared prerequisite phase, matching feature 017's precedent for the same situation.

---

## Phase 3: User Story 1 - Every role's own data lives in its own table (Priority: P1) 🎯 MVP

**Goal**: `patient_details` absorbs `emergency_contacts` and `clinical_history_summaries` plus
`users.biologicalSex`/`personalPhone`, with zero data loss and zero change to what any screen
shows.

**Independent Test**: For an existing Patient with insurance, emergency contact, and clinical
history already saved, confirm every value still reads back identically after this story ships,
that saving one section never alters another's already-saved values, and that every other role's
own data is completely unaffected — per quickstart.md Scenarios 1, 2, 3, 6.

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T001 [US1] Add a case to `src/test/java/com/appointmentscheduler/integration/ProfileControllerIT.java` covering research.md #4's highest-risk behavior: save Insurance on a Patient who already has Emergency Contact saved, confirm Emergency Contact reads back unchanged; then the reverse (save Emergency Contact on a Patient with Insurance already saved) — write first, confirm it fails against the not-yet-merged tables
- [X] T002 [US1] Rewrite `src/test/java/com/appointmentscheduler/service/ProfileCompletionServiceTest.java`'s mocked dependencies from four repositories (`UserRepository`, `EmergencyContactRepository`, `PatientDetailsRepository`, `ClinicalHistorySummaryRepository`) down to two (`UserRepository`, `PatientDetailsRepository`) — every existing case's assertion is unchanged, only which mock supplies the data — write first, confirm it fails to compile/pass against the not-yet-changed `ProfileCompletionService`

### Implementation for User Story 1 — Migration

- [X] T003 [US1] Create `src/main/resources/db/migration/V14__consolidate_patient_details.sql`: `ALTER TABLE patient_details ADD COLUMN` for all 11 new columns (data-model.md's table), then one `UPDATE patient_details SET ... FROM emergency_contacts WHERE ...`, one `UPDATE ... FROM clinical_history_summaries WHERE ...`, and one `UPDATE ... FROM users WHERE ...` to backfill every existing row — inserting a fresh `patient_details` row via `INSERT ... SELECT` first for any Patient who has emergency-contact/clinical-history/biological-sex/personal-phone data but no `patient_details` row yet (today, a Patient can have Emergency Contact saved with no Insurance, meaning no `patient_details` row exists for them at all)
- [X] T004 [US1] Create `src/main/resources/db/migration/V15__drop_merged_patient_tables.sql`: `DROP TABLE emergency_contacts`, `DROP TABLE clinical_history_summaries`, `ALTER TABLE users DROP COLUMN biological_sex`, `ALTER TABLE users DROP COLUMN personal_phone` — depends on T003 (only ever applied after the backfill)

### Implementation for User Story 1 — Entities

- [X] T005 [P] [US1] Update `model/PatientDetails.java`: add `contactFullName`, `relationship` (`EmergencyContactRelationship`), `primaryPhone`, `secondaryPhone`, `personalMedicalHistory`, `familyMedicalHistory`, `preferredPharmacyName`, `medicationsReviewed`, `allergiesReviewed`, `biologicalSex` (`BiologicalSex`), `personalPhone` — fields plus getters/setters, matching data-model.md's column list exactly
- [X] T006 [P] [US1] Update `model/User.java`: remove `biologicalSex`/`personalPhone` fields and their accessors entirely

### Implementation for User Story 1 — Services

- [X] T007 [US1] Update `service/ProfileService.java`: `updateMyProfile()` finds-or-creates the caller's `patient_details` row and sets `biologicalSex`/`personalPhone` on it (mirroring `updateInsurance()`'s existing find-or-create pattern) instead of on `User`; `updateInsurance()`/`updateEmergencyContact()` both find-or-create and mutate *only their own section's fields* on that same row (research.md #4 — never replace the whole row); `toResponse()`'s `insuranceFor`/`emergencyContactFor`/`clinicalHistoryFor`/`user.getBiologicalSex()`/`getPersonalPhone()` all read from one `patientDetailsRepository.findById(userId)` call instead of three separate repositories plus `User`. Makes T001 pass. Depends on T005, T006
- [X] T008 [US1] Update `service/ClinicalHistoryService.java`: `update()` finds-or-creates the Patient's `patient_details` row and sets only the clinical-history fields on it (`personalMedicalHistory`, `familyMedicalHistory`, `preferredPharmacyName`, `medicationsReviewed`, `allergiesReviewed`), leaving Insurance/Emergency-Contact/biologicalSex/personalPhone fields on that same row untouched — `medications`/`allergies` bulk-replace logic is completely unchanged (research.md #2). Depends on T005
- [X] T009 [US1] Update `service/ProfileCompletionService.java`: `isBasicInformationComplete`, `isEmergencyContactComplete`, `isInsuranceComplete`, `isClinicalHistoryComplete` all read the one `patientDetailsRepository.findById(patientId)` row instead of `User`/`EmergencyContactRepository`/`PatientDetailsRepository`/`ClinicalHistorySummaryRepository` separately; constructor drops the two repositories no longer needed. Makes T002 pass. Depends on T005, T006

### Implementation for User Story 1 — Cleanup

- [X] T010 [US1] Delete `model/EmergencyContact.java`, `model/ClinicalHistorySummary.java`, `repository/EmergencyContactRepository.java`, `repository/ClinicalHistorySummaryRepository.java` — depends on T007, T008, T009 (nothing references them anymore)

### Implementation for User Story 1 — Existing test fixes (SC-002: assertions unchanged, only how they reach them)

- [X] T011 [US1] Update `src/test/java/com/appointmentscheduler/integration/AppointmentControllerIT.java`'s `completeRemainingSections()` helper: mutate one `PatientDetails` row (find-or-create, set every field this helper currently sets across three separate entities) instead of constructing `EmergencyContact`/`ClinicalHistorySummary`/separate `PatientDetails` objects — the helper's outward purpose (make this Patient's profile fully complete) is unchanged, only its implementation
- [X] T012 [US1] Update `src/test/java/com/appointmentscheduler/integration/ProfileReevaluationIT.java` for the merged entity — same assertion (`reFlagsIncompleteWithoutTouchingExistingAppointmentsOrOtherSectionData`), updated to build/query against `patient_details` instead of the old separate tables
- [X] T013 [US1] Update `src/test/java/com/appointmentscheduler/integration/ProfileControllerIT.java`'s remaining GET/PATCH-`/me/profile` tests (`getReturnsDoctorDetailsAndNullInsuranceForADoctor` through `patchIgnoresBiologicalSexAndPersonalPhoneForNonPatientRole`) for the merged entity where they set up fixture data directly; confirm `src/test/java/com/appointmentscheduler/integration/PatientProfileViewControllerIT.java` needs **no** changes at all (research.md #7 — `PatientProfileView`'s shape is unaffected by this story) and still passes unmodified

### Implementation for User Story 1 — Contract

- [X] T014 [US1] Update `modules/appointment-scheduler-backend/rest-api.http`'s `PATCH /me/profile` sample body/comment to note `biologicalSex`/`personalPhone` now persist to `patient_details` (no request/response shape change)

**Checkpoint**: User Story 1 is fully functional and independently testable — every Patient
section reads/writes correctly through the merged table, with the no-section-clobbers-another
guarantee proven, and every other role unaffected.

---

## Phase 4: User Story 2 - A list of users shows only what a row needs (Priority: P2)

**Goal**: The Doctors and Patients list endpoints return small, purpose-built types instead of the
full `UserResponse`, with the Doctors table's expanded-row detail moved to a new per-doctor
endpoint so nothing it shows today goes missing.

**Independent Test**: Compare the Doctors and Patients list responses before/after — confirm only
row-displayed fields remain — and confirm both tables' expanded-row detail still shows everything
it does today, per quickstart.md Scenarios 4 and 5.

**Note**: Independent of User Story 1 — touches an entirely different set of files
(`DoctorController`/`PatientController`/their services, not `ProfileController`/`ProfileService`).

### Tests for User Story 2

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T015 [P] [US2] Extend `src/test/java/com/appointmentscheduler/integration/DoctorControllerIT.java`: `GET /clinics/me/doctors` returns objects with exactly `id`/`firstName`/`lastName`/`specialty`/`email` (no `dateOfBirth`/`address`); a new case for `GET /clinics/me/doctors/{doctorId}/profile` returning the full `UserResponse` shape (email, dateOfBirth, address, specialty), rejecting a caller from a different clinic — write first, confirm both fail
- [X] T016 [P] [US2] Extend `src/test/java/com/appointmentscheduler/integration/PatientControllerIT.java`: `GET /clinics/me/patients` returns objects with exactly `id`/`firstName`/`lastName`/`email` (no `dateOfBirth`/`address`) — write first, confirm it fails

### Implementation for User Story 2

- [X] T017 [P] [US2] Add `DoctorListResponse` (`id`, `firstName`, `lastName`, `specialty`, `email`) and `PatientListResponse` (`id`, `firstName`, `lastName`, `email`) records, each with a `from(User)` static factory, in `dto/AppointmentDtos.java` alongside the existing `DoctorSummaryResponse` (or their own new file, matching wherever `DoctorSummaryResponse` already lives) — `DoctorSummaryResponse` itself is untouched (research.md #5)
- [X] T018 [US2] Update `controller/DoctorController.java`: `listDoctors()` returns `List<DoctorListResponse>`; add `GET /{doctorId}/profile` returning `UserResponse` (Clinic Admin only, own clinic — mirror `PatientController.getPatientProfile`'s `PatientProfileAccess`-style scoping, or the simpler direct clinic-id check already used elsewhere in this controller). Update `service/DoctorService.java`: `listDoctorsForClinic()` maps to `DoctorListResponse::from`; add a `getDoctorForClinic(clinicId, doctorId)` method backing the new endpoint. Makes T015 pass. Depends on T017
- [X] T019 [US2] Update `controller/PatientController.java`: `listPatients()` returns `List<PatientListResponse>`. Update `service/PatientService.java`: `listPatientsForClinic()` maps to `PatientListResponse::from`. Makes T016 pass. Depends on T017
- [X] T020 [P] [US2] Update `shared/models.ts`: add `DoctorListResponse`/`PatientListResponse` interfaces (id/firstName/lastName/specialty/email and id/firstName/lastName/email); `UserResponse` loses `biologicalSex`/`personalPhone` (research.md #6 — a User Story 1 consequence, done here since this is where `models.ts` is next touched)
- [X] T021 [US2] Update `onboarding/doctor-onboarding/doctor-onboarding.service.ts`: `listDoctors()` returns `Observable<DoctorListResponse[]>`; add `getDoctorProfile(doctorId): Observable<UserResponse>` calling the new endpoint. Update `doctor-list.component.ts`: add a `profiles`/lazy-fetch-on-expand exactly mirroring `PatientListComponent`'s existing `toggle()` (research.md #5) — `doctors` signal becomes `DoctorListResponse[]`, `isExpanded`/`toggle` unchanged in structure, `toggle` now calls `getDoctorProfile` on first expand and caches the result. Update `doctor-list.component.html`: the row columns (`name`/`email`/`specialty`) read from the list item unchanged; the `expandedDetail` block reads from the newly-fetched profile instead of the list item directly (mirroring `patient-list.component.html`'s `app-patient-profile-view`/`profileFor()` pattern — reuse a similar inline template or a small shared one, whichever keeps the diff smallest). Update `doctor-list.component.spec.ts` to match. Depends on T018, T020
- [X] T022 [US2] Update `onboarding/patient-onboarding/patient-onboarding.service.ts`: `listPatients()` return type becomes `Observable<PatientListResponse[]>` — no lazy-fetch change needed, this list already fetches detail on expand today. Update `patient-list.component.ts`/`doctor-patient-list.component.ts`'s `patients` signal type and their `.spec.ts` files accordingly. Depends on T019, T020
- [X] T023 [US2] Update `rest-api.http`: `GET /clinics/me/doctors`/`GET /clinics/me/patients` sample responses reflect the new shapes; add a new entry for `GET /clinics/me/doctors/{doctorId}/profile`

**Checkpoint**: User Story 2 is fully functional and independently testable — both list responses
are minimal, and both tables' expanded-row detail is unaffected from a user's point of view.

---

## Phase 5: Controllers/response types are named for what they return (Priority: P3)

**Goal**: `MeController` renames to `UserInfoController`; `ProfileController` splits along its own
already-Patient-only/not-Patient-only boundary.

**Independent Test**: Confirm every screen that reads/writes basic information or Patient-only
detail information still works exactly as before, per quickstart.md Scenario 3 and 6 (re-run) —
per spec.md's Independent Test for this story.

**Note**: Depends on User Story 1 — `PatientDetailsController`'s new combined-read endpoint and
the four moved endpoints all read/write the merged `patient_details` table US1 already built.

### Tests for User Story 3

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T024 [US3] Create `src/test/java/com/appointmentscheduler/integration/PatientDetailsControllerIT.java`: move the four already-Patient-only test groups out of `ProfileControllerIT.java` (`patchInsuranceWholeSectionReplace` through `postConsentsRejectsUnknownDocumentType`, per T013's file), re-pointed at the new `/me/patient-details/*` paths and asserting a `PatientDetailsResponse` shape (no `firstName`/`lastName`/`email`/`doctorDetails` — those stay on `MyProfileResponse`); add one new case for the new `GET /me/patient-details` combined read (Patient only, 403 for any other role) — write first, confirm it fails
- [X] T025 [US3] Rename `src/test/java/com/appointmentscheduler/integration/MeControllerIT.java` to `UserInfoControllerIT.java`, updating its class name to match — assertions unchanged (pure rename, confirm it still passes against the not-yet-renamed controller before touching production code, then again after T026)

### Implementation for User Story 3

- [X] T026 [US3] Rename `controller/MeController.java` to `UserInfoController.java` (class name + file name), no behavior change. Makes (the rename half of) T025 pass
- [X] T027 [US3] Add `PatientDetailsResponse` record (`insurance`, `emergencyContact`, `clinicalHistory`, `consentStatuses`, `profileComplete`, `sectionStatus` — exactly what `MyProfileResponse` loses below) to `dto/ProfileDtos.java`; narrow `MyProfileResponse` to `firstName`/`lastName`/`email`/`dateOfBirth`/`address`/`biologicalSex`/`personalPhone`/`doctorDetails` only
- [X] T028 [US3] Create `service/PatientDetailsService.java`: move `updateInsurance`/`updateEmergencyContact` (from `ProfileService`) and the update logic (from `ClinicalHistoryService`) here, each now returning `PatientDetailsResponse`; add `getPatientDetails(userId)` (the new combined read) and `getConsentService`-backed consent acceptance, matching `ProfileController`'s existing four-endpoint grouping. Update `service/ProfileService.java`: `toResponse()` narrows to the `MyProfileResponse` shape only (no more `insurance`/`emergencyContact`/`clinicalHistory`/`consentStatuses`/`sectionStatus` — those move to the new service); `updateInsurance`/`updateEmergencyContact` methods removed (moved to `PatientDetailsService`). Depends on T027; supersedes T007/T008's method locations from User Story 1 without changing what they do
- [X] T029 [US3] Create `controller/PatientDetailsController.java`: `GET /me/patient-details`, `PATCH /me/patient-details/insurance`, `PATCH /me/patient-details/emergency-contact`, `PATCH /me/patient-details/clinical-history`, `POST /me/patient-details/consents` — moved from `ProfileController`, delegating to `PatientDetailsService`. Update `controller/ProfileController.java`: remove the four moved endpoints, keeping only `GET`/`PATCH /me/profile`. Makes T024 pass. Depends on T028
- [X] T030 [US3] Update `service/PatientService.java`: `getPatientProfileView()` calls both `profileService.getMyProfile(patientId)` (now narrower) and the new `patientDetailsService.getPatientDetails(patientId)`, merging both into the unchanged `PatientProfileView` shape (research.md #7) — confirm `PatientProfileViewControllerIT` still passes with zero changes to itself. Depends on T028
- [X] T031 [US3] Update `rest-api.http`: rename the `GET /me` section header to reference `UserInfoController`; move the four `/me/profile/*` section-endpoint entries to new `/me/patient-details/*` entries; add a new `GET /me/patient-details` entry

### Implementation for User Story 3 — Frontend

- [X] T032 [US3] Update `shared/models.ts`: add a `PatientDetailsResponse` interface (mirroring T027); narrow the existing `MyProfileResponse`/equivalent interface to match. Update `core/edit-profile/edit-profile.component.ts`: for a Patient session, fetch both `GET /me/profile` and `GET /me/patient-details` on init (two calls) and merge into the same `profile`-shaped signal the template already reads from, so the section list/checkmarks/detail forms need no template changes; for every other role, only `GET /me/profile` is called, unchanged. Update the service layer (`profile.service.ts` or wherever these calls live) for the split endpoints, including the four Patient-only section PATCH calls' new paths. Update `edit-profile.component.spec.ts` for the two-call Patient-session flow — depends on T029, T032

**Checkpoint**: All three user stories work together — the data model is consolidated, list
responses are minimal, and every controller/response type is named for what it actually returns,
with zero change to what any screen shows.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency and quality-gate verification across all three stories.

- [ ] T033 [P] Run `./gradlew.bat test` in `modules/appointment-scheduler-backend` and confirm the full suite passes — this is this feature's single most important gate (SC-002), given the volume of existing tests touched
- [X] T034 [P] Run `npm test` and `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the full suite passes, including every updated spec from T021/T022/T032, with no hardcoded-color violations
- [ ] T035 Execute `quickstart.md` Scenarios 1-7 against the running app, in particular Scenario 1 (migration data-preservation) and Scenario 2 (no-section-clobbers-another) against real seeded data, not just the automated test cases covering the same guarantees
- [X] T036 Stop any local dev servers started for this feature's verification (Constitution Development Workflow & Quality Gates) — unless verification instead reused servers a human developer already had running, in which case leave them running

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup / Foundational (Phases 1-2)**: Not applicable — see notes above.
- **User Story 1 (Phase 3)**: No dependency on User Story 2 or 3. This is the MVP.
- **User Story 2 (Phase 4)**: No dependency on User Story 1 — entirely different files. Can run in
  parallel with Phase 3 if staffed.
- **User Story 3 (Phase 5)**: Depends on User Story 1 (Phase 3) — `PatientDetailsService`/
  `PatientDetailsController` are built directly on top of `patient_details`'s consolidated shape,
  and `ProfileService`'s methods are touched by both stories in sequence.
- **Polish (Phase 6)**: Depends on all three user stories being complete.

### Within User Story 1

- T001/T002 (tests) before T005-T013 (implementation) — write first, confirm they fail.
- T003 before T004 (backfill before drop — Constitution Principle IV's multi-step requirement).
- T005 and T006 are independent entity edits — parallel.
- T007, T008, T009 each depend on T005/T006 (need the new/changed entity shape); they touch
  different files from each other and could proceed in parallel, though all three are prerequisite
  to T010.
- T010 depends on T007, T008, T009 (nothing may still reference the entities being deleted).
- T011, T012, T013 (existing test fixes) depend on T005-T010 (the new shape must exist to update
  fixtures against).

### Within User Story 2

- T015 and T016 (tests, different files) — parallel.
- T017 (new response types) is independent of T015/T016 — could proceed in parallel; T018/T019
  depend on it.
- T018 and T019 touch different controllers/services — parallel once T017 exists.
- T020 (frontend types) can proceed any time, independent of the backend chain.
- T021 depends on T018, T020; T022 depends on T019, T020 — independent of each other, parallel.

### Within User Story 3

- T024 and T025 (tests) before T026-T032 (implementation).
- T026 (MeController rename) is fully independent of T027-T032 — parallel.
- T027 before T028 before T029; T030 depends on T028; T031 depends on T029.
- T032 (frontend) depends on T029.

### Parallel Opportunities

- User Story 1 and User Story 2 entirely, if staffed (different files).
- T005/T006 within US1; T015/T016, T018/T019, T021/T022 within US2; T026 alongside T027-T032
  within US3.
- T033 and T034 (Polish gate checks) in parallel.

---

## Implementation Strategy

### MVP First — User Story 1

1. Complete Phase 3 (User Story 1) — Phases 1-2 have no tasks.
2. **STOP and VALIDATE**: `quickstart.md` Scenarios 1, 2, 3, 6 — in particular Scenario 2, this
   feature's single highest-risk behavior.
3. Complete Phase 4 (User Story 2) — independently, potentially in parallel with Phase 3.
4. **STOP and VALIDATE**: `quickstart.md` Scenarios 4, 5.
5. Complete Phase 5 (User Story 3) — after Phase 3.
6. **STOP and VALIDATE**: `quickstart.md` Scenario 3 (re-run), 6 (re-run).
7. Complete Phase 6: Polish (automated gates + full quickstart pass, stop dev servers).

---

## Notes

- [P] tasks touch different files with no dependency on an incomplete task.
- [Story] labels map every implementation task to spec.md's user stories for traceability.
- T001 (the no-section-clobbers-another test) is this feature's single most important test —
  research.md #4 identifies it as the highest-risk behavior in the entire feature.
- T013's confirmation that `PatientProfileViewControllerIT` needs zero changes is itself a real
  check, not a formality — it's the concrete proof that `PatientProfileView`'s shape truly didn't
  change, per research.md #7.
- Commit after each task or logical group.
- This feature adds two migrations and removes two entities/repositories/tables — the multi-step
  V14/V15 split (backfill, then drop) exists specifically so the destructive half can be reviewed
  separately from the additive half, per Constitution Principle IV.
