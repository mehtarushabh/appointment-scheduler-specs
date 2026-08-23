---

description: "Task list template for feature implementation"
---

# Tasks: Edit Profile Page

**Input**: Design documents from `appointment-scheduler-specs/011-edit-profile-page/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/edit-profile-api.yaml](./contracts/edit-profile-api.yaml), [quickstart.md](./quickstart.md)

**Tests**: Included — per Constitution Principle V and this project's established convention
(`*ControllerIT` on the backend, `*.spec.ts` on the frontend for every new component/service).

**Organization**: spec.md defines exactly **one** user story (P1) — the whole Edit Profile feature,
covering every role plus Doctor's specialty and Patient's insurance fields as sub-scenarios of that
same story. Foundational holds the schema migration and entity refactor everything else builds on.
Backend paths are relative to `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/`
(or `src/test/java/com/appointmentscheduler/` for tests) unless given in full; frontend paths are
relative to `modules/appointment-scheduler-web-ui/src/app/` unless given in full.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1)
- Exact file paths are included in every task description

---

## Phase 1: Setup

**Purpose**: Confirm nothing new needs installing before implementation starts

- [X] T001 Confirm no new npm/Gradle dependency is needed for this feature — verify both
      `modules/appointment-scheduler-web-ui/package.json` and
      `modules/appointment-scheduler-backend/build.gradle` are unchanged from before this feature
      (reusing existing Spring Data JPA, Angular Material, and the existing `AddressDto`/
      `AddressFormComponent` only)

**Checkpoint**: Confirmed no new dependency is required.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The schema migration and entity refactor moving Doctor's specialty into its own table
and introducing Patient's insurance table — everything in User Story 1 is built on top of this

**⚠️ CRITICAL**: No user story work can begin until this phase is complete, and this phase's own
zero-ripple verification (T010) must pass before proceeding

- [X] T002 Write migration `modules/appointment-scheduler-backend/src/main/resources/db/migration/V6__create_doctor_details_table.sql`: `CREATE TABLE doctor_details (user_id UUID PRIMARY KEY REFERENCES users(id), specialty VARCHAR(255) NOT NULL);` followed by `INSERT INTO doctor_details (user_id, specialty) SELECT id, specialty FROM users WHERE specialty IS NOT NULL;` (data-model.md)
- [X] T003 Write migration `modules/appointment-scheduler-backend/src/main/resources/db/migration/V7__drop_specialty_from_users.sql`: `ALTER TABLE users DROP COLUMN specialty;` — its own separate, destructive migration, strictly after T002's backfill (Constitution Principle IV, research.md #5) — depends on T002
- [X] T004 [P] Write migration `modules/appointment-scheduler-backend/src/main/resources/db/migration/V8__create_patient_details_table.sql`: `CREATE TABLE patient_details (user_id UUID PRIMARY KEY REFERENCES users(id), insurance_name VARCHAR(255), group_id VARCHAR(255), member_id VARCHAR(255));` — no backfill needed (data-model.md)
- [X] T005 Create `model/DoctorDetails.java`: `@Entity @Table(name = "doctor_details")`, `@Id @Column(name = "user_id") UUID userId` (or `@MapsId` paired with a `@OneToOne` back to `User`), `@Column(nullable = false) String specialty` — depends on T002
- [X] T006 [P] Create `model/PatientDetails.java`: `@Entity @Table(name = "patient_details")`, `@Id @Column(name = "user_id") UUID userId`, nullable `insuranceName`/`groupId`/`memberId` columns — depends on T004
- [X] T007 Create `repository/DoctorDetailsRepository.java`: `extends JpaRepository<DoctorDetails, UUID>` — depends on T005
- [X] T008 [P] Create `repository/PatientDetailsRepository.java`: `extends JpaRepository<PatientDetails, UUID>` — depends on T006
- [X] T009 Update `model/User.java` (research.md #3): remove the plain `specialty` `@Column`/field; add a `@OneToOne(mappedBy = "user"` or equivalent owning-side `@OneToOne @MapsId` relationship to `DoctorDetails`; keep the constructor's `specialty` parameter but have it construct-and-cascade a linked `DoctorDetails` when non-null instead of setting a column; change `getSpecialty()` to `return doctorDetails == null ? null : doctorDetails.getSpecialty();` — the constructor signature and every other public method stay identical — depends on T005, T007
- [X] T010 Run the full existing backend suite (`./gradlew.bat test` in `modules/appointment-scheduler-backend`) and confirm every existing test passes with **zero modification**, especially any test touching `DoctorService`, `UserResponse`, or `DoctorSummaryResponse` — this is the concrete proof the zero-ripple design (research.md #3, plan.md Testing) actually holds before any new feature code is built on top — depends on T009

**Checkpoint**: `doctor_details`/`patient_details` exist, `User.getSpecialty()` transparently
delegates to the new table, and the entire pre-existing test suite still passes unmodified.

---

## Phase 3: User Story 1 - Any logged-in user updates their own personal information (Priority: P1) 🎯 MVP

**Goal**: Every role can reach an Edit Profile page from their account menu and update their own
common fields (name, date of birth, address); a Doctor also edits specialty; a Patient also edits
three optional insurance fields — all backed by the new per-role-extensible `/me/profile` endpoint.

**Independent Test**: Log in as each of the four roles, open the account menu, choose "Edit
profile," change/save a field, and confirm the change persists and is reflected elsewhere in the
app; for a Doctor, also verify specialty; for a Patient, also verify the three insurance fields
save correctly (including all three left blank) — per `quickstart.md` Scenarios 1-6.

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T011 [P] [US1] Write `src/test/java/com/appointmentscheduler/integration/ProfileControllerIT.java` covering: `GET /me/profile` returns `doctorDetails` (not `patientDetails`) for a Doctor session, `patientDetails` (not `doctorDetails`) for a Patient session, and neither for System Admin/Clinic Admin; `PATCH /me/profile` updates the common fields; `PATCH` returns 400 when a Doctor omits/blanks `doctorDetails.specialty`; `PATCH` succeeds for a Patient with `patientDetails` fully omitted or all three fields blank (SC-006); `PATCH` ignores a `doctorDetails`/`patientDetails` object sent by the wrong role
- [X] T012 [P] [US1] Write `modules/appointment-scheduler-web-ui/src/app/shared/profile/profile.service.spec.ts` covering `getMyProfile()`/`updateMyProfile()` hitting `GET`/`PATCH /api/v1/me/profile` (matching the existing `HttpTestingController` pattern used by other services in this project)
- [X] T013 [P] [US1] Write `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.spec.ts` covering: the form pre-fills from `getMyProfile()`; saving valid changes calls `updateMyProfile()` and shows success; a blank required field blocks save with an inline error; a Doctor session shows the specialty field and blocks save when it's blank; a Patient session shows the three insurance fields and save succeeds when all three are blank; a non-Doctor/non-Patient session shows neither role-specific section; a failed save keeps the user's entered values and shows an error

### Implementation for User Story 1 — Backend

- [X] T014 [P] [US1] Create `dto/ProfileDtos.java`: `MyProfileResponse`, `UpdateMyProfileRequest`, `DoctorProfileDetails`/`DoctorProfileDetailsRequest`, `PatientProfileDetails`/`PatientProfileDetailsRequest` records, matching `contracts/edit-profile-api.yaml` exactly (reusing the existing `AddressDto` for the address field) — depends on T005, T006
- [X] T015 [US1] Create `service/ProfileService.java`: `getMyProfile(User)` builds `MyProfileResponse` (reading `user.getDoctorDetails()`/`doctorDetailsRepository`, and `patientDetailsRepository.findById(user.getId())` for `patientDetails`, both `null` unless the caller's role matches); `updateMyProfile(User, UpdateMyProfileRequest)` updates the common fields on `User`, requires-and-updates `specialty` only when `role == DOCTOR` (400/`BadRequestException` otherwise if missing), and upserts `PatientDetails` only when `role == PATIENT` (creating the row on first save) — depends on T007, T008, T014
- [X] T016 [US1] Create `controller/ProfileController.java`: `GET`/`PATCH /api/v1/me/profile`, `@AuthenticationPrincipal`-resolved caller, delegating to `ProfileService` (matching `PasswordController`'s existing pattern) — depends on T015
- [X] T017 [US1] Add `GET`/`PATCH /me/profile` sample entries (with a sample request body for the PATCH) to `modules/appointment-scheduler-backend/rest-api.http`, per Constitution Principle II — depends on T016

### Implementation for User Story 1 — Frontend

- [X] T018 [P] [US1] Add `MyProfileResponse`/`UpdateMyProfileRequest` (with nested `DoctorProfileDetails`/`PatientProfileDetails` interfaces) to `modules/appointment-scheduler-web-ui/src/app/shared/models.ts`, matching `contracts/edit-profile-api.yaml`
- [X] T019 [US1] Create `modules/appointment-scheduler-web-ui/src/app/shared/profile/profile.service.ts`: `getMyProfile()`/`updateMyProfile()` hitting `GET`/`PATCH /api/v1/me/profile` (mirrors `shared/notification/notification.service.ts`'s shape) — depends on T018
- [X] T020 [US1] Create `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.ts`: loads the current profile on init via `ProfileService`; a reactive form for the common fields (first/last name, date of birth, address via the existing `<app-address-form>`); a specialty field shown/required only when `auth.currentUser()?.role === 'DOCTOR'`; three optional insurance fields shown only when `role === 'PATIENT'`; success/error handling per FR-008/FR-009 (keep entered values on failure) — depends on T019
- [X] T021 [US1] Create `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.html`: `mat-card`/`app-form-wide` styling matching FR-010 and the existing onboarding-form pattern (research.md #7) — depends on T020
- [X] T022 [US1] Update `modules/appointment-scheduler-web-ui/src/app/app.routes.ts`: add a `path: 'edit-profile'` route, `canMatch: [authGuard]` (any logged-in role), `loadComponent` pointing at `EditProfileComponent` — depends on T020
- [X] T023 [US1] Update `modules/appointment-scheduler-web-ui/src/app/core/shell/app-shell.component.html`: replace the disabled `<button mat-menu-item disabled>Edit profile</button>` with an active `routerLink="/edit-profile"` menu item (FR-001) — depends on T022
- [X] T024 [US1] Update `modules/appointment-scheduler-web-ui/src/app/core/shell/app-shell.component.spec.ts` if any existing assertion checked the menu item's disabled state — depends on T023

**Checkpoint**: User Story 1 is fully functional and independently testable — every role can reach
and use Edit Profile end-to-end, including Doctor's specialty and Patient's insurance fields.

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Verify the whole feature end-to-end per `quickstart.md`, including the migration's
zero-ripple guarantee

- [X] T025 [P] Run `./gradlew.bat test` in `modules/appointment-scheduler-backend` and confirm the full suite passes, including the new `ProfileControllerIT` (T011) and every pre-existing test unmodified (re-confirming T010 still holds after the rest of Phase 3's changes)
- [X] T026 [P] Run `npm test` and `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the full suite passes, including the new specs from T012/T013, with no hardcoded-color violations
- [X] T027 Execute `quickstart.md` Scenarios 1-6: start both dev servers and confirm, for each role, correct field visibility, successful saves, validation behavior (including the Patient insurance fields' optionality, SC-006), and the contract's `doctorDetails`/`patientDetails` shape via the network tab or `rest-api.http`
- [X] T028 Execute `quickstart.md` Scenario 7: confirm an existing Doctor's specialty still displays correctly on the Doctors list and the Schedule Appointment doctor dropdown after this feature's migrations are applied — the end-to-end proof the zero-ripple design holds outside of automated tests too
- [X] T029 Stop both dev servers started for verification (per the project's Development Workflow & Quality Gates)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately (verification only)
- **Foundational (Phase 2)**: Depends on Setup — BLOCKS User Story 1 entirely; its own final task
  (T010) is itself a hard gate — do not proceed into Phase 3 if any pre-existing test broke
- **User Story 1 (Phase 3)**: Depends on Foundational (T002-T010) completion
- **Polish (Phase 4)**: Depends on User Story 1 being complete

### Within Foundational

- Migrations are sequential where data depends on order: T002 (create+backfill) → T003 (drop) must
  run in that order; T004 (patient_details) is independent of both and can run in parallel with T002/T003
- Entities (T005/T006) depend on their respective migration; repositories (T007/T008) depend on
  their entity; `User.java` (T009) depends on `DoctorDetails` (T005) and its repository (T007)
- T010 (full suite verification) depends on everything above and must pass before Phase 3 starts

### Within User Story 1

- Tests (T011-T013) MUST be written and FAIL before their corresponding implementation
- Backend: DTOs (T014) → Service (T015) → Controller (T016) → `rest-api.http` (T017), sequential
- Frontend: models.ts (T018) → ProfileService (T019) → EditProfileComponent .ts (T020) → .html
  (T021) → route (T022) → shell menu wiring (T023) → shell spec check (T024), mostly sequential
  since each depends on the file/symbol the previous one introduces
- The backend track (T014-T017) and frontend track (T018-T024) are independent of each other and
  can proceed in parallel once Foundational is done

### Parallel Opportunities

- T004 (patient_details migration) can run in parallel with T002/T003 (doctor_details migration
  sequence) — unrelated tables
- T006/T008 (PatientDetails entity/repository) can run in parallel with T005/T007
  (DoctorDetails entity/repository)
- T011, T012, T013 (all three test files) can run in parallel — different files, no shared dependency
- T014 and T018 (backend DTOs vs. frontend models.ts) can run in parallel
- The backend implementation track (T014-T017) and frontend implementation track (T018-T024) can
  run in parallel once Foundational is done
- T025 and T026 (Polish gate checks) can run in parallel

---

## Parallel Example: Foundational

```bash
# T002+T003 (doctor_details sequence) and T004 (patient_details) can proceed in parallel:
Task: "Write V6__create_doctor_details_table.sql, then V7__drop_specialty_from_users.sql"
Task: "Write V8__create_patient_details_table.sql"

# Then, once their respective migrations exist:
Task: "Create DoctorDetails.java + DoctorDetailsRepository.java"
Task: "Create PatientDetails.java + PatientDetailsRepository.java"
```

## Parallel Example: User Story 1

```bash
# Once Foundational is done, backend and frontend tracks proceed independently:
Task: "Write ProfileControllerIT, then ProfileDtos -> ProfileService -> ProfileController -> rest-api.http"
Task: "Write profile.service.spec.ts and edit-profile.component.spec.ts, then models.ts -> ProfileService -> EditProfileComponent -> route -> shell menu wiring"
```

---

## Implementation Strategy

### MVP First (and only) — User Story 1

1. Complete Phase 1: Setup (verification only)
2. Complete Phase 2: Foundational (migrations + entity refactor) — CRITICAL, blocks everything, and
   its own T010 checkpoint must pass before continuing
3. Complete Phase 3: User Story 1 (backend + frontend, in parallel if staffed)
4. **STOP and VALIDATE**: Run `quickstart.md` Scenarios 1-7 against the running app
5. Complete Phase 4: Polish (automated gates + final validation, stop dev servers)

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- T009/T010 are the highest-risk tasks in this feature — a schema change touching three
  previously-shipped features' data. Do not skip T010's full-suite verification before proceeding.
- Commit after each task or logical group
- Stop at any checkpoint to validate independently
