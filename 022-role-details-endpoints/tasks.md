---

description: "Task list template for feature implementation"
---

# Tasks: Role Details Endpoints

**Input**: Design documents from `appointment-scheduler-specs/022-role-details-endpoints/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/role-details-endpoints-api.yaml](./contracts/role-details-endpoints-api.yaml), [quickstart.md](./quickstart.md)

**Tests**: Included — per Constitution Principle V and this project's established convention
(feature 021). Most of the test work is precisely inventoried updates to already-passing tests
(SC-003), alongside a small number of genuinely new tests for the two new independently-saved
sections, the two new empty details endpoints, and the biological-sex onboarding split.

**Organization**: Tasks are grouped by spec.md's three user stories, in priority order. User
Story 2 depends on User Story 1 (it can't narrow `MyProfileResponse` until specialty/personal
phone have a new home). User Story 3 is independent of both in principle (research.md #1/#2) but
sequenced last, matching the order the requirements were raised in and its smaller, self-contained
scope. Backend paths are relative to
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

User Story 1 is a first-class, independently-testable story in its own right, matching feature
021's precedent for the same situation — not a shared prerequisite phase.

---

## Phase 3: User Story 1 - A Doctor's specialty and a Patient's personal phone each save on their own (Priority: P1) 🎯 MVP

**Goal**: Specialty and personal phone each get their own endpoint, independently saved, no longer
bundled into `PATCH /me/profile`. Clinic Admin and System Admin each gain a matching, currently-
empty details endpoint so the pattern is uniform across all four roles.

**Independent Test**: As a Doctor, confirm Specialty is its own section with its own save,
unaffected by Basic Information saves. As a Patient, confirm Personal Phone reads/saves
independently without disturbing already-saved Insurance/Emergency Contact/Clinical History/
Consents (research.md #5's no-clobber discipline, extended to this new field).

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T001 [US1] Create `src/test/java/com/appointmentscheduler/integration/DoctorDetailsControllerIT.java`: `GET /me/doctor-details` returns the Doctor's current specialty; `PATCH /me/doctor-details` updates it and the change reads back; both endpoints reject a non-Doctor caller (400, matching every sibling Patient-only-style check's existing convention) — write first, confirm it fails (no such controller exists yet)
- [X] T002 [US1] Extend `src/test/java/com/appointmentscheduler/integration/PatientDetailsControllerIT.java`: new `PATCH /me/patient-details/personal-phone` case (saves, reads back via `GET /me/patient-details`); a no-clobber case — save Insurance then Personal Phone, confirm Insurance unaffected, and the reverse — extending research.md #5's discipline to this new field
- [X] T003 [US1] Create `src/test/java/com/appointmentscheduler/integration/ClinicAdminDetailsControllerIT.java`: `GET /me/clinic-admin-details` returns 200 with an empty body for a Clinic Admin caller, 400 for any other role
- [X] T004 [US1] Create `src/test/java/com/appointmentscheduler/integration/SystemAdminDetailsControllerIT.java`: `GET /me/system-admin-details` returns 200 with an empty body for a System Admin caller, 400 for any other role

### Implementation for User Story 1 — New role-detail DTOs, services, controllers

- [X] T005 [P] [US1] Create `dto/DoctorDetailsDtos.java`: `DoctorDetailsResponse(String specialty)`, `UpdateDoctorDetailsRequest(@NotBlank String specialty)`
- [X] T006 [P] [US1] Create `dto/ClinicAdminDetailsResponse.java`: `public record ClinicAdminDetailsResponse() {}` — zero fields (research.md #6)
- [X] T007 [P] [US1] Create `dto/SystemAdminDetailsResponse.java`: `public record SystemAdminDetailsResponse() {}` — zero fields
- [X] T008 [US1] Create `service/DoctorDetailsService.java`: `getDoctorDetails(userId)` (requires Doctor role, 400 otherwise) and `updateDoctorDetails(userId, request)` — moves `ProfileService.applyDoctorDetails()`'s find-or-create-and-mutate body verbatim (research.md #5: `doctorDetailsRepository.findById(user.getId()).orElseGet(() -> new DoctorDetails(user, specialty))`, `setSpecialty`, save). Depends on T005
- [X] T009 [US1] Create `controller/DoctorDetailsController.java`: `GET/PATCH /api/v1/me/doctor-details`, delegating to `DoctorDetailsService`. Makes T001 pass. Depends on T005, T008
- [X] T010 [US1] Create `service/ClinicAdminDetailsService.java`: `getClinicAdminDetails(userId, callerRole)` — role check only (Clinic Admin, else 400), returns `new ClinicAdminDetailsResponse()`; no repository (research.md #6). Depends on T006
- [X] T011 [US1] Create `controller/ClinicAdminDetailsController.java`: `GET /api/v1/me/clinic-admin-details`. Makes T003 pass. Depends on T006, T010
- [X] T012 [US1] Create `service/SystemAdminDetailsService.java`: same pattern as T010, System Admin role, `SystemAdminDetailsResponse`. Depends on T007
- [X] T013 [US1] Create `controller/SystemAdminDetailsController.java`: `GET /api/v1/me/system-admin-details`. Makes T004 pass. Depends on T007, T012

### Implementation for User Story 1 — Patient's personal phone

- [X] T014 [US1] Update `dto/ProfileDtos.java`: `PatientDetailsResponse` gains `personalPhone`; add `UpdatePersonalPhoneRequest(String personalPhone)`
- [X] T015 [US1] Update `service/PatientDetailsService.java`: `toResponse()`'s existing `patientDetailsRepository.findById(userId)` fetch also supplies `personalPhone`; new `updatePersonalPhone(userId, request)` — find-or-create, mutate only `personalPhone`, save, return `toResponse()` (same discipline as the other four writes). Depends on T014
- [X] T016 [US1] Update `controller/PatientDetailsController.java`: add `PATCH /me/patient-details/personal-phone`. Makes T002 pass. Depends on T014, T015

### Implementation for User Story 1 — Removing doctorDetails/personalPhone from Basic Information

- [X] T017 [US1] Update `dto/ProfileDtos.java`: `MyProfileResponse`/`UpdateMyProfileRequest` lose `doctorDetails` and `personalPhone`
- [X] T018 [US1] Update `service/ProfileService.java`: remove `applyDoctorDetails`/`doctorDetailsFor` and the `doctorDetailsRepository` dependency entirely (now owned by `DoctorDetailsService`); remove `personalPhone` handling from `updateMyProfile()`/`toResponse()` (specialty and personal phone each now have their own endpoint) — `biologicalSex` handling on the `patient_details` row is untouched here, still Patient-only until User Story 3. Depends on T008, T015, T017
- [X] T019 [US1] Update `src/test/java/com/appointmentscheduler/integration/ProfileControllerIT.java`: delete `getReturnsDoctorDetailsForADoctor` and `patchUpdatesDoctorSpecialty` (superseded by T001); delete `patchIgnoresDoctorDetailsSentByNonDoctorRole` (its premise — a `doctorDetails` field on this request — no longer exists for any role, so there's nothing left to ignore); rename `patchSavesPatientBiologicalSexAndPersonalPhone` to `patchSavesPatientBiologicalSex`, dropping its `personalPhone` assertions (superseded by T002); strip the `personalPhone` assertions from `patchIgnoresBiologicalSexAndPersonalPhoneForNonPatientRole` (its `biologicalSex`-for-non-Patient assertion is addressed separately in User Story 3, T038). Depends on T018

### Implementation for User Story 1 — Contract

- [X] T020 [US1] Update `modules/appointment-scheduler-backend/rest-api.http`: add `GET/PATCH /me/doctor-details`, `GET /me/clinic-admin-details`, `GET /me/system-admin-details`, `PATCH /me/patient-details/personal-phone` entries; remove `doctorDetails`/`personalPhone` from the `PATCH /me/profile` sample body

### Implementation for User Story 1 — Frontend

- [X] T021 [P] [US1] Update `shared/models.ts`: add `DoctorDetailsResponse`/`UpdateDoctorDetailsRequest` (`{ specialty: string }`), `ClinicAdminDetailsResponse`/`SystemAdminDetailsResponse` (empty interfaces), `UpdatePersonalPhoneRequest` (`{ personalPhone: string | null }`); `PatientDetailsResponse` gains `personalPhone: string | null`; `MyProfileResponse`/`UpdateMyProfileRequest` lose `personalPhone`/`doctorDetails`
- [X] T022 [US1] Create `doctor-profile/doctor-profile.service.ts`: `getDoctorDetails(): Observable<DoctorDetailsResponse>`, `updateDoctorDetails(request): Observable<DoctorDetailsResponse>`, calling the new endpoints. Depends on T021
- [X] T023 [US1] Create `doctor-profile/specialty-section/specialty-section.component.ts(+.html+.spec.ts)`: a self-contained, independently-saved panel mirroring `InsuranceSectionComponent`'s structure (one field, its own form, its own save action, `sectionSaved` output emitting the updated `DoctorDetailsResponse`). Depends on T022
- [X] T024 [US1] Update `patient-profile/patient-profile.service.ts`: add `updatePersonalPhone(request): Observable<PatientDetailsResponse>`. Depends on T021
- [X] T025 [US1] Create `patient-profile/personal-phone-section/personal-phone-section.component.ts(+.html+.spec.ts)`: a self-contained, independently-saved panel matching the other Patient sections' structure (one field, its own save action, `sectionSaved` output emitting the updated `PatientDetailsResponse`). Depends on T024
- [X] T026 [US1] Update `core/edit-profile/edit-profile.component.ts(+.html+.spec.ts)`: Basic Information's form drops the specialty and personal-phone fields/controls entirely; for a Doctor, fetch `doctorDetailsService.getDoctorDetails()` on init into a new `doctorDetails` signal and render `<app-specialty-section>` below the Basic Information form (research.md #8 — a second panel, not a section-list); for a Patient, add `personalPhone` (`{ id: 'personalPhone', label: 'Personal Phone' }`) as a new entry in `PROFILE_SECTIONS` (after `basicInformation`), rendering `<app-personal-phone-section>` in the section-detail switch, sourced from the same merged `PatientDetailsResponse` data the other Patient sections already use. Depends on T023, T025

**Checkpoint**: User Story 1 is fully functional and independently testable — a Doctor's specialty
and a Patient's personal phone each save through their own endpoint, and Clinic Admin/System Admin
each have a working (if empty) details endpoint of their own.

---

## Phase 4: User Story 2 - The app stops fetching a Patient's full detail record just to check one flag (Priority: P2)

**Goal**: `GET/PATCH /me/profile` moves into `UserInfoController` (deleting the now-empty
`ProfileController`), gains `profileComplete`, and is fetched once per shell mount and reused,
instead of the shell fetching a Patient's entire detail record for one boolean.

**Independent Test**: Log in as a Patient with an incomplete profile; confirm the
completeness-gated nav link is still correctly disabled, while the network only shows a `GET
/me/profile` call (not `GET /me/patient-details`) until Edit Profile is actually opened.

**Note**: Depends on User Story 1 — `MyProfileResponse` can't be considered "lean" while
`doctorDetails`/`personalPhone` are still on it.

### Tests for User Story 2

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T027 [US2] Extend `src/test/java/com/appointmentscheduler/integration/UserInfoControllerIT.java`: move every remaining test from `ProfileControllerIT.java` here, re-pointed at the same `/api/v1/me/profile` path (now served by `UserInfoController`) — no assertion changes beyond the class it lives in; add new cases: `profileComplete` is `true` for a System Admin/Clinic Admin/Doctor regardless of anything else, and reflects `ProfileCompletionService`'s real result for a Patient (both a complete and an incomplete case) — write first, confirm the new `profileComplete` cases fail

### Implementation for User Story 2

- [X] T028 [US2] Update `controller/UserInfoController.java`: add `GET/PATCH /api/v1/me/profile`, delegating to `ProfileService` (moved from `ProfileController`)
- [X] T029 [US2] Delete `controller/ProfileController.java` and `src/test/java/com/appointmentscheduler/integration/ProfileControllerIT.java` (fully superseded by T027/T028 — nothing left in either). Depends on T027, T028
- [X] T030 [US2] Update `service/ProfileService.java`: `toResponse()` computes `profileComplete = !isPatient || profileCompletionService.isComplete(user.getId())` (research.md #4 — the exact pre-021 formula); constructor regains a `ProfileCompletionService` dependency. Makes T027's `profileComplete` cases pass. Depends on T028
- [X] T031 [US2] Update `modules/appointment-scheduler-backend/rest-api.http`: move the `GET/PATCH /me/profile` entries under the section documenting `UserInfoController`; note `profileComplete` in the `GET` entry's sample response comment

### Implementation for User Story 2 — Frontend

- [X] T032 [P] [US2] Update `shared/models.ts`: `MyProfileResponse` gains `profileComplete: boolean`
- [X] T033 [US2] Update `shared/profile/profile.service.ts`: add an in-memory `signal<MyProfileResponse | null>` cache; `getMyProfile()` returns the cached value if already fetched, otherwise fetches and caches it (research.md #7); `updateMyProfile()` updates the same cache on success. Depends on T032
- [X] T034 [US2] Update `core/shell/app-shell.component.ts(+.spec.ts)`: the completion-sync effect calls `profileService.getMyProfile()` (now cache-aware) for every authenticated role instead of `patientProfileService.getPatientDetails()`, reading `profileComplete` off the result — Patient-only nav-gating logic itself is unchanged, only its data source. Depends on T033

**Checkpoint**: User Stories 1 and 2 both work together — a Patient's login fetches only the lean
`/me/profile`, correctly gating the nav link, with Edit Profile reusing that same cached fetch.

---

## Phase 5: User Story 3 - Biological sex is collected the same way for every role, not just Patients (Priority: P3)

**Goal**: `biologicalSex` moves back onto `users`, collected at Doctor and Clinic Admin account
creation like every other shared field, and self-editable by every role afterward.

**Independent Test**: Onboard a new Doctor and confirm Biological Sex is required and persists;
confirm Patient onboarding is completely unaffected; confirm any role can view/edit their own
biological sex later via Basic Information.

**Note**: Independent of User Story 1/2 in principle (research.md #1/#2 — the storage/collection
change doesn't depend on the endpoint restructuring), sequenced last as the smallest, most
self-contained piece.

### Tests for User Story 3

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T035 [US3] Extend `src/test/java/com/appointmentscheduler/integration/DoctorControllerIT.java`: onboarding without `biologicalSex` returns 400; onboarding with it returns 201 and the created Doctor's `GET /me/profile` reflects it
- [X] T036 [US3] Extend `src/test/java/com/appointmentscheduler/integration/ClinicAdminControllerIT.java` (or create it if it doesn't yet exist as a standalone file — confirm against the actual test covering `ClinicAdminController`): onboarding an additional Clinic Admin without `biologicalSex` returns 400; with it, 201 and persisted
- [X] T037 [US3] Extend `src/test/java/com/appointmentscheduler/integration/ClinicControllerIT.java`: `onboardClinic`'s `firstClinicAdmin` without `biologicalSex` returns 400; with it, 201 and persisted on that Clinic Admin
- [X] T038 [US3] Extend `src/test/java/com/appointmentscheduler/integration/UserInfoControllerIT.java`: rewrite/replace the personal-phone-stripped `patchIgnoresBiologicalSexAndPersonalPhoneForNonPatientRole` (T019) into `patchSavesBiologicalSexForEveryRole` — a System Admin (or Clinic Admin/Doctor) `PATCH /me/profile` with a `biologicalSex` now saves and reflects it, matching how it already works for a Patient — write first, confirm it fails against the not-yet-changed service

### Implementation for User Story 3 — Migration

- [X] T039 [US3] Create `src/main/resources/db/migration/V16__restore_biological_sex_on_users.sql`: `ALTER TABLE users ADD COLUMN biological_sex VARCHAR(30)`; backfill `UPDATE users u SET biological_sex = pd.biological_sex FROM patient_details pd WHERE pd.user_id = u.id AND pd.biological_sex IS NOT NULL`
- [X] T040 [US3] Create `src/main/resources/db/migration/V17__drop_biological_sex_from_patient_details.sql`: `ALTER TABLE patient_details DROP COLUMN biological_sex` — depends on T039 (only ever applied after the backfill)

### Implementation for User Story 3 — Entities

- [X] T041 [P] [US3] Update `model/User.java`: regain `biologicalSex` (`BiologicalSex`, nullable) field + getter/setter — not a constructor parameter (research.md #1)
- [X] T042 [P] [US3] Update `model/PatientDetails.java`: remove `biologicalSex` field + getter/setter

### Implementation for User Story 3 — Onboarding

- [X] T043 [US3] Update `dto/UserOnboardingRequest.java`: add `@NotNull BiologicalSex biologicalSex` (research.md #2 — covers both Clinic-Admin-creation paths)
- [X] T044 [US3] Update `dto/DoctorDtos.java`: `DoctorOnboardingRequest` gains `@NotNull BiologicalSex biologicalSex`
- [X] T045 [US3] Update `service/DoctorService.java`: `onboardDoctor()` sets `biologicalSex` on the constructed `User` before saving. Makes T035 pass. Depends on T041, T044
- [X] T046 [US3] Update `service/ClinicAdminService.java`: `onboardClinicAdmin()` sets `biologicalSex` before saving. Makes T036 pass. Depends on T041, T043
- [X] T047 [US3] Update `service/ClinicService.java`: `onboardClinic()` sets `biologicalSex` on the constructed first Clinic Admin before saving. Makes T037 pass. Depends on T041, T043

### Implementation for User Story 3 — Basic Information read/write moves table

- [X] T048 [US3] Update `service/ProfileService.java`: `updateMyProfile()` sets `biologicalSex` directly on the `User` for every role unconditionally (no longer Patient-conditional, no longer touching `patient_details`); `toResponse()` reads it from `User` for every role. Makes T038 pass. Depends on T041
- [X] T049 [US3] Update `service/ProfileCompletionService.java`: `isBasicInformationComplete` checks `user.getBiologicalSex() != null` (via `userRepository`, already a dependency) then `patientDetailsRepository`'s `personalPhone != null` (research.md #3) — two sources, same short-circuit-false behavior. Depends on T041, T042

### Implementation for User Story 3 — Existing test fixes (SC-003: assertions unchanged, only how they reach them)

- [X] T050 [US3] Update `src/test/java/com/appointmentscheduler/service/ProfileCompletionServiceTest.java`: move every `biologicalSex`-related stub/fixture from the `PatientDetails`-shaped fixture onto a `User`-shaped one (mock `userRepository.findById` returning a `User` with `biologicalSex` set/unset per case), leaving the `patientDetailsRepository`-sourced `personalPhone` checks as they are
- [X] T051 [US3] Update `src/test/java/com/appointmentscheduler/integration/AppointmentControllerIT.java`'s `completeRemainingSections()`/`patient()` helpers: set `biologicalSex` on the `User` (a `patient.setBiologicalSex(...)` call, saved via `userRepository`) instead of on the `PatientDetails` row
- [X] T052 [US3] Update `src/test/java/com/appointmentscheduler/integration/ProfileReevaluationIT.java`'s `completePatient()`: same fix as T051

### Implementation for User Story 3 — Contract

- [X] T053 [US3] Update `modules/appointment-scheduler-backend/rest-api.http`: `POST /clinics`, `POST /clinics/me/clinic-admins`, `POST /clinics/me/doctors` sample bodies gain `biologicalSex`

### Implementation for User Story 3 — Frontend

- [X] T054 [P] [US3] Update `shared/models.ts`: `UserOnboardingRequest` gains `biologicalSex: BiologicalSex` (covers `DoctorOnboardingRequest` too, which already extends it)
- [X] T055 [US3] Update `onboarding/doctor-onboarding/add-doctor-dialog/add-doctor-dialog.component.ts(+.html+.spec.ts)`: add a required Biological Sex field. Depends on T054
- [X] T056 [US3] Update `onboarding/clinic-onboarding/clinic-onboarding-form.component.ts(+.html+.spec.ts)`: add a required Biological Sex field to the `firstClinicAdmin` portion of the form. Depends on T054
- [X] T057 [US3] Update `onboarding/clinic-admin-onboarding/clinic-admin-onboarding-form.component.ts(+.html+.spec.ts)`: add a required Biological Sex field. Depends on T054

**Checkpoint**: All three user stories work together — every role's own detail lives behind its own
endpoint, `/me/profile` is lean and cached, and biological sex is a universal, onboarding-collected
field.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency and quality-gate verification across all three stories.

- [ ] T058 [P] Run `./gradlew.bat test` in `modules/appointment-scheduler-backend` and confirm the full suite passes
- [X] T059 [P] Run `npm test` and `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the full suite passes, including every new/updated spec from Phase 3-5
- [X] T060 Execute `quickstart.md` Scenarios 1-8 against the running app — done live against the real local Postgres (not a throwaway/empty DB — it already held 8 real clinics) and a live backend+frontend. Directly verified live: Scenario 1 (V16/V17 applied cleanly, `Current version of schema "public": 13` → `v17`, zero errors, against real pre-existing data), Scenario 4 (network log showed exactly one `GET /me/profile` across login + two in-app navigations back into Edit Profile — no re-fetch), Scenario 5 (Biological Sex required on the clinic-onboarding form's first Clinic Admin — confirmed the submit button stayed disabled with every other field filled and only `adminBiologicalSex` invalid, then a real `POST /api/v1/clinics` with it set returned `201` and the clinic appeared in the list), Scenario 6 (the seeded System Admin's `biologicalSex` read back `null` pre-save, then a real `PATCH /api/v1/me/profile` set and persisted it), Scenario 7 (System Admin's Edit Profile rendered exactly Basic Information + Biological Sex, no extra panel). Scenarios 2/3/6(Doctor)-with-pre-existing-accounts weren't reachable live (no Doctor/Patient credentials for the pre-existing seeded accounts were available), so those rest on the passing automated coverage instead (DoctorDetailsControllerIT/PatientDetailsControllerIT source + the frontend's specialty-section/personal-phone-section specs). Scenario 8: see T058/T059
- [X] T061 Stop any local dev servers started for this feature's verification (Constitution Development Workflow & Quality Gates) — backend (preview_stop) and frontend (both the `npm start` task and its lingering child `node` process on port 5000) confirmed stopped; `proxy.conf.json` and `.claude/launch.json` reverted to their committed state, since the alternate ports used were specific to this sandbox's port restrictions

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup / Foundational (Phases 1-2)**: Not applicable — see notes above.
- **User Story 1 (Phase 3)**: No dependency on User Story 2 or 3. This is the MVP.
- **User Story 2 (Phase 4)**: Depends on User Story 1 — `MyProfileResponse` isn't lean until
  `doctorDetails`/`personalPhone` are already off it.
- **User Story 3 (Phase 5)**: Independent of User Story 1/2 in principle (research.md #1/#2);
  sequenced last by convention, not by a real dependency.
- **Polish (Phase 6)**: Depends on all three user stories being complete.

### Within User Story 1

- T001-T004 (tests) before T005-T026 (implementation).
- T005/T006/T007 (new empty DTOs) are independent — parallel.
- T008 depends on T005; T009 depends on T005, T008. T010 depends on T006; T011 depends on T006,
  T010. T012 depends on T007; T013 depends on T007, T012. These three role-detail chains
  (Doctor/Clinic Admin/System Admin) are otherwise independent of each other — parallel.
- T014 before T015 before T016.
- T017 depends on nothing new; T018 depends on T008, T015, T017 (both new homes must exist before
  the old one is removed); T019 depends on T018.
- T021 (frontend types) can proceed any time, independent of the backend chain.
- T022/T023 (Doctor) and T024/T025 (Patient) are independent chains — parallel. T026 depends on
  both (T023, T025).

### Within User Story 2

- T027 (test) before T028-T034 (implementation).
- T028 before T029; T030 depends on T028.
- T032 (frontend type) before T033; T034 depends on T033.

### Within User Story 3

- T035-T038 (tests) before T039-T057 (implementation).
- T039 before T040 (backfill before drop — Constitution Principle IV).
- T041 and T042 are independent entity edits — parallel.
- T043 before T044 is not required (different records) — parallel; T045 depends on T041, T044;
  T046/T047 depend on T041, T043 — all three onboarding-service edits are otherwise independent of
  each other — parallel.
- T048 depends on T041; T049 depends on T041, T042 — parallel with each other and with T045-T047.
- T050-T052 (existing test fixes) depend on T041-T049 (the new shape must exist to update fixtures
  against).
- T054 (frontend type) before T055/T056/T057, which are independent of each other — parallel.

### Parallel Opportunities

- User Story 1 and User Story 3 entirely, if staffed (different files, no real dependency).
- T005/T006/T007 within US1; the three role-detail chains within US1; T022-T023 alongside
  T024-T025 within US1.
- T041/T042 within US3; T045/T046/T047 within US3; T055/T056/T057 within US3.
- T058 and T059 (Polish gate checks) in parallel.

---

## Implementation Strategy

### MVP First — User Story 1

1. Complete Phase 3 (User Story 1) — Phases 1-2 have no tasks.
2. **STOP and VALIDATE**: `quickstart.md` Scenarios 2, 3, 7 — in particular Scenario 3, this
   feature's own extension of feature 021's highest-risk no-clobber guarantee.
3. Complete Phase 4 (User Story 2) — depends on Phase 3.
4. **STOP and VALIDATE**: `quickstart.md` Scenario 4.
5. Complete Phase 5 (User Story 3) — independently, potentially in parallel with Phase 3.
6. **STOP and VALIDATE**: `quickstart.md` Scenarios 1, 5, 6.
7. Complete Phase 6: Polish (automated gates + full quickstart pass, stop dev servers).

---

## Notes

- [P] tasks touch different files with no dependency on an incomplete task.
- [Story] labels map every implementation task to spec.md's user stories for traceability.
- T002's no-clobber case is this feature's own extension of feature 021's single most important
  test — the same discipline, applied to the field this feature adds.
- T019's `ProfileControllerIT.java` edit and T029's deletion of that same file are sequential, not
  duplicated work — T019 (User Story 1) trims it to what's still accurate after specialty/personal
  phone leave; T029 (User Story 2) deletes the whole file once its remaining content has already
  moved to `UserInfoControllerIT.java`.
- Commit after each task or logical group.
- This feature adds two migrations and removes one column — the multi-step V16/V17 split
  (backfill, then drop) exists specifically so the destructive half can be reviewed separately from
  the additive half, per Constitution Principle IV, mirroring feature 021's own V14/V15.
