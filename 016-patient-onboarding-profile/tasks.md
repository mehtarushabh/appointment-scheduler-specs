---

description: "Task list for Patient Onboarding & Profile Completion"
---

# Tasks: Patient Onboarding & Profile Completion

**Input**: Design documents from `appointment-scheduler-specs/016-patient-onboarding-profile/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/patient-profile-api.yaml, quickstart.md

**Tests**: Included and sequenced before their implementation tasks. This project's constitution
(Principle V) mandates tests for all new backend/frontend behavior and a real-router test for
routing changes — this is not the optional default, it is a governing project requirement that
overrides the template's "tests are optional" default (constitution Governance section).

**Organization**: Tasks are grouped by user story (spec.md) to enable independent implementation
and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: Which user story this task belongs to (US1, US2, US3, US4)
- Every task names its exact file path(s)

## Path Conventions

- Backend: `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/...`, tests under `.../src/test/java/com/appointmentscheduler/...`
- Frontend: `modules/appointment-scheduler-web-ui/src/app/...`
- Matches `plan.md`'s Project Structure exactly — see that file for the full tree.

---

## Phase 1: Setup (new type definitions and static content, no dependencies)

**Purpose**: The six small enums, plus the two placeholder consent-document files, that later
model/DTO/service tasks need. No new project scaffolding, dependency, or tooling is required
(research.md: no new dependency on either side).

- [x] T001 [P] Create `BiologicalSex` enum (`MALE`, `FEMALE`, `INTERSEX`, `PREFER_NOT_TO_SAY`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/BiologicalSex.java`
- [x] T002 [P] Create `PolicyholderRelationship` enum (`SELF`, `SPOUSE`, `CHILD`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/PolicyholderRelationship.java`
- [x] T003 [P] Create `EmergencyContactRelationship` enum (`SPOUSAL`, `PARENT`, `SIBLING`, `FRIEND`, `GUARDIAN`, `OTHER`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/EmergencyContactRelationship.java`
- [x] T004 [P] Create `AllergyCategory` enum (`MEDICATION`, `FOOD`, `ENVIRONMENTAL`, `LATEX`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/AllergyCategory.java`
- [x] T005 [P] Create `AllergySeverity` enum (`MILD`, `MODERATE`, `SEVERE_ANAPHYLAXIS`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/AllergySeverity.java`
- [x] T006 [P] Create `ConsentDocumentType` enum — metadata only: `CONSENT_TO_TREAT` (title "Consent to Treat", currentVersion "v1"), `NPP` (title "Notice of Privacy Practices (NPP)", currentVersion "v1"). **No body text here** — that lives in the files created by T007 (research.md #7) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/ConsentDocumentType.java`
- [x] T007 [P] Create placeholder Markdown files for both required documents — clearly marked as placeholder text, not real legal content (FR-018) — at `modules/appointment-scheduler-backend/src/main/resources/consent-documents/consent-to-treat-v1.md` and `modules/appointment-scheduler-backend/src/main/resources/consent-documents/npp-v1.md`

**Checkpoint**: All enum types and placeholder document content exist — entity/DTO work in Phase 2 can begin.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Schema, entities, repositories, shared DTOs, the one new authorization helper, and
`ProfileCompletionService` — every user story depends on some subset of this. Migrations are
grouped here (not per-story) because Flyway applies them in one strict sequence regardless of which
story conceptually owns a table (research.md #4); building the full data layer up front lets every
story's tests run against a complete, consistent schema.

**🚨 CRITICAL**: No user story work can begin until this phase is complete.

### Migrations

- [x] T008 Create `V9__add_biological_sex_and_personal_phone_to_users.sql` (additive, nullable) in `modules/appointment-scheduler-backend/src/main/resources/db/migration/`
- [x] T009 Create `V10__extend_patient_details_for_insurance_policyholder.sql` (adds `has_no_group_number BOOLEAN NOT NULL DEFAULT FALSE`, `policyholder_name`, `policyholder_relationship`, `policyholder_date_of_birth`, `policyholder_biological_sex`, all nullable except the boolean) in `modules/appointment-scheduler-backend/src/main/resources/db/migration/`
- [x] T010 Create `V11__create_emergency_contacts_table.sql` (`user_id` PK/FK, all other columns nullable) in `modules/appointment-scheduler-backend/src/main/resources/db/migration/`
- [x] T011 Create `V12__create_clinical_history_tables.sql` — `clinical_history_summaries` (`user_id` PK/FK, narrative columns nullable, two `BOOLEAN NOT NULL DEFAULT FALSE` review flags), `medications` (`id` PK, `user_id` FK indexed, all 3 columns `NOT NULL`), `allergies` (`id` PK, `user_id` FK indexed, all 3 columns `NOT NULL`) in `modules/appointment-scheduler-backend/src/main/resources/db/migration/`
- [x] T012 Create `V13__create_consent_records_table.sql` (`id` PK, `user_id` FK indexed, all 7 remaining columns `NOT NULL`) in `modules/appointment-scheduler-backend/src/main/resources/db/migration/`

### Entities & Repositories

- [x] T013 [P] Add `biologicalSex`/`personalPhone` fields + getters/setters to `User.java` (mutable, unlike the immutable-after-creation fields — patient sets these post-login) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/User.java`
- [x] T014 [P] Add `hasNoGroupNumber`/`policyholderName`/`policyholderRelationship`/`policyholderDateOfBirth`/`policyholderBiologicalSex` fields + getters/setters to `PatientDetails.java` in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/PatientDetails.java`
- [x] T015 [P] Create `EmergencyContact` entity (`user_id` PK/FK) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/EmergencyContact.java`
- [x] T016 [P] Create `ClinicalHistorySummary` entity (`user_id` PK/FK, two review-flag fields) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/ClinicalHistorySummary.java`
- [x] T017 [P] Create `Medication` entity (`id` PK, `user_id` FK) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/Medication.java`
- [x] T018 [P] Create `Allergy` entity (`id` PK, `user_id` FK) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/Allergy.java`
- [x] T019 [P] Create `ConsentRecord` entity (`id` PK, `user_id` FK) — expose only constructor + getters, **no setters, no update method** (immutability enforced by omission, FR-017) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/ConsentRecord.java`
- [x] T020 [P] Create `EmergencyContactRepository` (Spring Data JPA, `findById(UUID userId)`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/repository/EmergencyContactRepository.java`
- [x] T021 [P] Create `ClinicalHistorySummaryRepository` in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/repository/ClinicalHistorySummaryRepository.java`
- [x] T022 [P] Create `MedicationRepository` (`findByUserId`, `deleteByUserId`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/repository/MedicationRepository.java`
- [x] T023 [P] Create `AllergyRepository` (`findByUserId`, `deleteByUserId`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/repository/AllergyRepository.java`
- [x] T024 [P] Create `ConsentRecordRepository` (`findByUserId`, `findByUserIdAndDocumentType` — **`save`/`findBy...` only, no delete/update method**) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/repository/ConsentRecordRepository.java`

### Shared DTOs

- [x] T025 Extend `ProfileDtos.java`: add `EmergencyContactDetails`, `MedicationEntry`, `AllergyEntry`, `ClinicalHistoryDetails`, `ConsentDocumentStatus` records; extend `PatientProfileDetails` → `InsuranceDetails` shape with the 5 new fields (data-model.md); reshape `MyProfileResponse`/`UpdateMyProfileRequest` per contracts/patient-profile-api.yaml (research.md #16 — `patientDetails`/insurance removed from `UpdateMyProfileRequest`; `biologicalSex`/`personalPhone`/`profileComplete` added) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/ProfileDtos.java`
- [x] T026 [P] Create `PatientOnboardingRequest` record (`email` `@NotBlank @Email`; `firstName`/`lastName`/`dateOfBirth`/`address` unannotated) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/PatientOnboardingRequest.java`
- [x] T027 [P] Create `PatientProfileView` record per contracts/patient-profile-api.yaml (reuses `InsuranceDetails`/`EmergencyContactDetails`/`ClinicalHistoryDetails`/`ConsentDocumentStatus` from `ProfileDtos`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/PatientProfileView.java`
- [x] T028 [P] Create `ConsentAcceptanceRequest` record (`documentType` `@NotNull`, `signatureText` `@NotBlank`) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/ConsentAcceptanceRequest.java`
- [x] T029 [P] Create `ConsentDocumentContent` record (`documentType`, `version`, `title`, `bodyText`) per contracts/patient-profile-api.yaml in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/ConsentDocumentContent.java`

### Authorization & Completion

- [x] T030 Create `PatientProfileAccess.requireClinicStaffAssociatedWith(principal, patientId, associationRepository)` static helper — allows `CLINIC_ADMIN`/`DOCTOR` whose own `clinicId` has a `ClinicPatientAssociation` with the target patient, else throws `ForbiddenException` (mirrors `ClinicPatientAccess`'s shape) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/common/PatientProfileAccess.java`
- [x] T031 [P] Write `ProfileCompletionServiceTest` covering every branch of the completeness rule in data-model.md (each required field individually missing/present; `hasNoGroupNumber` substituting for `groupId`; `medicationsReviewed`/`allergiesReviewed` false vs. true with an empty list; a document accepted at an old version vs. the current version) — write first, confirm it fails against a stub in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/service/ProfileCompletionServiceTest.java`
- [x] T032 Implement `ProfileCompletionService.isComplete(UUID patientId)` per the rule in data-model.md's "Derived concept: Profile Completion Status" — computed fresh on every call, nothing cached (research.md #5); makes T031 pass in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/ProfileCompletionService.java`

### Frontend shared types

- [x] T033 Add every new/changed interface to `shared/models.ts` mirroring `contracts/patient-profile-api.yaml` exactly: `BiologicalSex`, `PolicyholderRelationship`, `EmergencyContactRelationship`, `AllergyCategory`, `AllergySeverity`, `ConsentDocumentType` unions; `PatientOnboardingRequest`, `InsuranceDetails`, `EmergencyContactDetails`, `MedicationEntry`, `AllergyEntry`, `ClinicalHistoryDetails`, `ConsentDocumentStatus`, `ConsentDocumentContent`, `PatientProfileView`; reshape `MyProfileResponse`/`UpdateMyProfileRequest`/`UserResponse` (research.md #16) in `modules/appointment-scheduler-web-ui/src/app/shared/models.ts`

**Checkpoint**: Schema, entities, repositories, shared DTOs/types, authorization helper, and profile
completeness are all in place and unit-tested. User story implementation can now begin.

---

## Phase 3: User Story 1 - Clinic Admin Onboards a Patient by Email Lookup (Priority: P1) 🎯 MVP

**Goal**: Replace the single "fill every field, then confirm" patient-onboarding form with an
email-first lookup: an existing Patient is shown and linked with no re-entry; a new Patient needs
only the existing baseline fields.

**Independent Test**: Log in as a Clinic Admin, start "Add a new patient," enter only an email
address, and confirm the system branches correctly (existing-patient match screen vs. new-patient
form) per quickstart.md Scenarios 1-3.

### Tests for User Story 1

- [x] T034 [P] [US1] Write/extend `PatientOnboardingControllerIT` (Testcontainers) covering: `GET .../lookup` returns 200 for an existing Patient, 404 for no match, 409 for a non-Patient match; `POST .../patients` with only `email` succeeds when linking an existing Patient; `POST .../patients` with `email` but no other fields returns 400 when no existing Patient matches; `POST .../patients` with all fields creates a new Patient starting incomplete — write first, confirm these fail in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/PatientOnboardingControllerIT.java`

### Implementation for User Story 1

- [x] T035 [US1] In `PatientService.java`, extract `findExistingPatientOrValidate(String email)` from the existing inline logic (research.md #12); add `lookupPatient(String email)` (returns `Optional<User>` or throws `ConflictException` for a non-Patient match); change `onboardOrLinkPatient` to accept `PatientOnboardingRequest` and validate `firstName`/`lastName`/`dateOfBirth`/`address` together only when no existing Patient matches (`BadRequestException` listing missing fields otherwise) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/PatientService.java`
- [x] T036 [US1] Add `GET /api/v1/clinics/me/patients/lookup?email=` (200/404/409 per contracts/patient-profile-api.yaml) and change `POST /api/v1/clinics/me/patients` to accept `PatientOnboardingRequest`, both Clinic-Admin-only, in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/PatientController.java`; add both to `rest-api.http`
- [x] T037 [US1] Add `lookupPatient(email)` returning the raw HTTP response (so the component can branch on 200/404/409) to `PatientOnboardingService`; change `onboardOrLinkPatient` to accept `PatientOnboardingRequest` in `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-onboarding.service.ts`
- [x] T038 [US1] Rework `AddPatientDialogComponent` into a three-phase flow (`step: 'email' | 'match' | 'fields' | 'confirm'`): email entry first; on 200 show the match screen with the "already exists... click Confirm" message and the found patient's info; on 404 show the fields step (First Name/Last Name/DOB/Address only — no Biological Sex/Personal Phone field); on 409 show the rejection inline; confirm step unchanged for the new-patient path, direct link for the match path in `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/add-patient-dialog/add-patient-dialog.component.ts` and `.html`
- [x] T039 [P] [US1] Update `add-patient-dialog.component.spec.ts` for the new email-first phases (match/fields/reject branches) in `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/add-patient-dialog/add-patient-dialog.component.spec.ts`

**Checkpoint**: User Story 1 is fully functional and independently testable — a Clinic Admin can
onboard both existing and brand-new patients through the new email-first flow.

---

## Phase 4: User Story 2 - Patient Completes Their Profile After First Login (Priority: P2)

**Goal**: A Patient can view, and independently save partial progress in, Biological Sex/Personal
Phone plus Sections 2 (Emergency Contact), 3 (Insurance), and 4 (Clinical History) — in any order —
and is blocked from scheduling until every required section (including Section 5, User Story 3) is
satisfied. Clinic Admin and Doctor can view a patient's whole profile read-only.

**Independent Test**: Log in as a newly onboarded Patient, fill in and save only some fields in one
section, log out, log back in, confirm values persisted and remaining sections are still open;
attempt to schedule and confirm it's blocked; per quickstart.md Scenarios 4-7, 9.

### Tests for User Story 2

- [x] T040 [P] [US2] Extend `ProfileControllerIT`: `GET /me/profile` returns the full reshaped response including `biologicalSex`/`personalPhone`/`profileComplete`; `PATCH /me/profile` accepts the two new Section 1 fields for a Patient and rejects/ignores them for other roles, and no longer accepts `patientDetails`; `PATCH /me/profile/insurance` whole-section-replaces and correctly applies `hasNoGroupNumber`; `PATCH /me/profile/emergency-contact` whole-section-replaces; `PATCH /me/profile/clinical-history` bulk-replaces both lists and sets the two review flags — write first, confirm these fail in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/ProfileControllerIT.java`
- [x] T041 [P] [US2] Write `PatientProfileViewControllerIT`: `GET /clinics/me/patients/{id}/profile` returns 200 with the full read-only view for a Clinic Admin or Doctor of the same clinic, and 403 for staff at an unrelated clinic (quickstart Scenario 9) in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/PatientProfileViewControllerIT.java`
- [x] T042 [P] [US2] Add one case to `AppointmentServiceIT`: `book()` throws `ForbiddenException` for a Patient with an incomplete profile, and the existing guards/ordering are otherwise unaffected — write first, confirm it fails in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/AppointmentServiceIT.java`

### Implementation for User Story 2 — Backend

- [x] T043 [US2] Reshape `GET`/`PATCH /api/v1/me/profile` in `ProfileService.java`/`ProfileController.java`: `GET` returns every section via `ProfileCompletionService` + the new repositories; `PATCH` handles only Section 1 (+ `doctorDetails`) per research.md #16, accepting `biologicalSex`/`personalPhone` only for a Patient caller in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/ProfileService.java` and `.../controller/ProfileController.java`
- [x] T044 [P] [US2] Add `PATCH /api/v1/me/profile/insurance` (Patient only, whole-section replace via `PatientDetailsRepository`) to `ProfileService.java`/`ProfileController.java`; add to `rest-api.http`
- [x] T045 [P] [US2] Add `PATCH /api/v1/me/profile/emergency-contact` (Patient only, whole-section replace via `EmergencyContactRepository`) to `ProfileService.java`/`ProfileController.java`; add to `rest-api.http`
- [x] T046 [US2] Create `ClinicalHistoryService` (bulk-replace `medications`/`allergies` in one transaction — delete-then-reinsert; upsert `clinical_history_summaries` narrative fields; set `medicationsReviewed`/`allergiesReviewed = true` on every call, per research.md #6/#15) and wire `PATCH /api/v1/me/profile/clinical-history` (Patient only) into `ProfileController.java` in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/ClinicalHistoryService.java`; add to `rest-api.http`
- [x] T047 [US2] Add `GET /api/v1/clinics/me/patients/{patientId}/profile` to `PatientController.java` using `PatientProfileAccess` (T030) and a new `PatientService.getProfileView(patientId)`/reuse of `ProfileService`'s section-lookup helpers, returning `PatientProfileView` (`consentStatuses` computed from whatever `ConsentRecordRepository` currently has — correct even before User Story 3's write endpoint exists) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/PatientController.java`; add to `rest-api.http`
- [x] T048 [US2] Add the incomplete-profile guard to `AppointmentService.book()` — `if (!profileCompletionService.isComplete(patientId)) throw new ForbiddenException(...)`, placed after the existing clinic-association check — in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/AppointmentService.java`

### Implementation for User Story 2 — Frontend

- [x] T049 [P] [US2] Update `shared/profile/profile.service.ts`'s `getMyProfile()`/`updateMyProfile()` to the reshaped `MyProfileResponse`/`UpdateMyProfileRequest` (adds `biologicalSex`/`personalPhone`; drops `patientDetails`/insurance, per research.md #16) and update `profile.service.spec.ts` to match — in `modules/appointment-scheduler-web-ui/src/app/shared/profile/profile.service.ts` and `profile.service.spec.ts`
- [x] T050 [US2] Extend `EditProfileComponent`: add Biological Sex (select) and Personal Phone fields, rendered and validated only when `isPatient()`, matching the existing `specialty`-for-Doctor conditional pattern; remove the three insurance fields (moved to the new page, T054) in `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.ts` and `.html`
- [x] T051 [P] [US2] Update `edit-profile.component.spec.ts` for the field move/add in `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.spec.ts`
- [x] T052 [US2] Create `PatientProfileService` — Sections 2-4 writes only (`updateInsurance()`, `updateEmergencyContact()`, `updateClinicalHistory()`); reads go through the existing `ProfileService.getMyProfile()` (T049), not a duplicate here — in `modules/appointment-scheduler-web-ui/src/app/patient-profile/patient-profile.service.ts`
- [x] T053 [US2] ~~Create `PatientProfileComponent`~~ — injects `ProfileService` (T049) for its initial full-profile read and `PatientProfileService` (T052) for section writes; hosts one `MatExpansionPanel` per section (Insurance, Emergency Contact, Clinical History, and a Section 5 panel stub that User Story 3 fills in), each panel showing a complete/incomplete indicator and its own Save action, completable in any order (FR-012) in `modules/appointment-scheduler-web-ui/src/app/patient-profile/patient-profile.component.ts` and `.html`. **Superseded by T080** (Phase 8): this separate page/component was removed after user feedback; Sections 2-5 now live inside `EditProfileComponent` instead (research.md #14's revision).
- [x] T054 [P] [US2] Create `InsuranceSectionComponent` (Payer Name, Policy/Member ID, Group Number + "no group number" checkbox, Policyholder Name/Relationship, Policyholder DOB/Biological Sex pre-filled and read-only-ish when Relationship = Self) under `modules/appointment-scheduler-web-ui/src/app/patient-profile/insurance-section/`
- [x] T055 [P] [US2] Create `EmergencyContactSectionComponent` (Contact Full Name, Relationship select, Primary Phone required, Secondary Phone optional) under `modules/appointment-scheduler-web-ui/src/app/patient-profile/emergency-contact-section/`
- [x] T056 [P] [US2] Create `ClinicalHistorySectionComponent` — repeatable medication rows (Name/Dosage/Frequency) and allergy rows (Category/Description/Severity) with add/remove and an explicit "none" affordance for each list, plus Personal/Family Medical History and Preferred Pharmacy Name text fields under `modules/appointment-scheduler-web-ui/src/app/patient-profile/clinical-history-section/`
- [x] T057 [P] [US2] Write specs for `patient-profile.service.spec.ts`, `patient-profile.component.spec.ts`, `insurance-section.component.spec.ts`, `emergency-contact-section.component.spec.ts`, `clinical-history-section.component.spec.ts` (partial-save, validation, list add/remove/none) under `modules/appointment-scheduler-web-ui/src/app/patient-profile/`
- [x] T058 [US2] Create `DoctorPatientListComponent`, replacing the `ComingSoonComponent` placeholder — reuses `PatientListComponent`'s row-expansion pattern, opens the same read-only full-profile view (T047) — in `modules/appointment-scheduler-web-ui/src/app/doctor/patients/doctor-patient-list.component.ts` and `.html`
- [x] T059 [P] [US2] Write `doctor-patient-list.component.spec.ts` under `modules/appointment-scheduler-web-ui/src/app/doctor/patients/`
- [x] T060 [US2] Update `PatientListComponent` so clicking a row (or an explicit "view full profile" action) opens the new full-profile read-only view (T047) instead of/alongside the existing basic-details expansion, and update `patient-onboarding.service.ts` with `getPatientProfile(patientId)` in `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-list.component.ts`/`.html` and `patient-onboarding.service.ts`
- [x] T061 [US2] Update `app.routes.ts`: ~~add `patient-profile` (`canMatch: [roleGuard('PATIENT')]`)~~; change `doctor/patients` to load `DoctorPatientListComponent` instead of `ComingSoonComponent` in `modules/appointment-scheduler-web-ui/src/app/app.routes.ts`. **The `patient-profile` route addition is reverted by T082** (Phase 8) — the `doctor/patients` change stands unchanged.
- [x] T062 [P] [US2] Write/extend a real-router test exercising ~~the new `patient-profile` route's guard and~~ the `doctor/patients` route's replacement against the actual route table (Constitution Testing Standard — not just an isolated `roleGuard` unit test) in `modules/appointment-scheduler-web-ui/src/app/app.routes.spec.ts`. **The `patient-profile` route coverage is replaced by T088** (Phase 8), which instead asserts that route no longer exists.
- [x] T063 [US2] Update `BookAppointmentComponent` to surface the incomplete-profile block clearly (FR-020) — catch the 403 from `book()` and show a specific message/link to the profile page, rather than a generic error, in `modules/appointment-scheduler-web-ui/src/app/scheduling/book-appointment/book-appointment.component.ts`. **Link target updated by T087** (Phase 8) from `/patient-profile` to `/edit-profile`.

**Checkpoint**: User Stories 1 AND 2 both work independently — a Patient can complete Sections 1-4
at their own pace, is blocked from scheduling until fully complete, and clinic staff can view a
patient's whole profile read-only.

---

## Phase 5: User Story 3 - Patient Views and Signs Required Legal Consents (Priority: P3)

**Goal**: A Patient can view each currently-required document in full — its actual body text, read
from its versioned Markdown file — and accept it, producing an immutable audit record; scheduling
stays blocked until every current document is accepted.

**Independent Test**: Log in as a Patient with an incomplete profile, open Section 5, view a
required document's full text, accept it, confirm the system records the acceptance and the record
cannot be altered; per quickstart.md Scenario 8.

### Tests for User Story 3

- [x] T064 [P] [US3] Extend `ProfileControllerIT`: `POST /me/profile/consents` creates a `ConsentRecord` with server-captured `ipAddress`/`userAgent` and the server's current `documentVersion` regardless of what the request body claims (quickstart Scenario 8 step 4-5 — the adversarial case); `GET /me/profile`'s `consentStatuses` reflects the acceptance; unknown `documentType` returns 400 — write first, confirm these fail in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/ProfileControllerIT.java`
- [x] T065 [P] [US3] Write `ConsentDocumentControllerIT`: `GET /consent-documents/{type}` with no `version` returns that type's current-version file content; an explicit `version` query param returns that specific version's file if it still exists (research.md #7); an unknown `type` or a `version` with no matching file returns 404 — write first, confirm these fail in `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/ConsentDocumentControllerIT.java`

### Implementation for User Story 3

- [x] T066 [US3] Create `ConsentService` with two responsibilities: (1) `accept(UUID patientId, ConsentDocumentType type, String signatureText, HttpServletRequest request)` — reads `request.getRemoteAddr()`/`request.getHeader("User-Agent")` server-side (never trusts the request body for these or for `documentVersion`, research.md #9), looks up the current version from `ConsentDocumentType`, saves a new immutable `ConsentRecord`; (2) `getDocumentContent(ConsentDocumentType type, String version)` — resolves `version` (defaulting to that type's current version) to a classpath resource under `consent-documents/` via `ResourceLoader`, reads it as UTF-8 text, returns 404 (`NotFoundException`) if no matching file exists (research.md #7) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/ConsentService.java`
- [x] T067 [US3] Add `POST /api/v1/me/profile/consents` (Patient only) to `ProfileController.java`, returning the caller's full `MyProfileResponse` after recording the acceptance; add to `rest-api.http`
- [x] T068 [P] [US3] Create `ConsentDocumentController` with `GET /api/v1/consent-documents/{documentType}?version=` (any authenticated caller), delegating to `ConsentService.getDocumentContent` and returning `ConsentDocumentContent`, in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/ConsentDocumentController.java`; add to `rest-api.http`
- [x] T069 [P] [US3] Create `ConsentsSectionComponent` — lists both currently-required documents with status; expanding a document fetches its body text on demand (`getConsentDocument`, not pre-loaded with the rest of the profile) and displays it as plain paragraphs (split on blank lines — no markdown-rendering dependency) before enabling a typed-full-name signature field and an Accept action under `modules/appointment-scheduler-web-ui/src/app/patient-profile/consents-section/`
- [x] T070 [US3] Wire `ConsentsSectionComponent` into ~~`PatientProfileComponent`'s~~ (Phase 8's `EditProfileComponent`, per T080) Section 5 panel stub (from T053) in `modules/appointment-scheduler-web-ui/src/app/patient-profile/patient-profile.component.html`; add `acceptConsent()` and `getConsentDocument(type, version?)` to `PatientProfileService` in `modules/appointment-scheduler-web-ui/src/app/patient-profile/patient-profile.service.ts`
- [x] T071 [P] [US3] Write `consents-section.component.spec.ts` (fetch-on-expand, view-before-accept gating, signature required, status display) under `modules/appointment-scheduler-web-ui/src/app/patient-profile/consents-section/`

**Checkpoint**: All three of User Stories 1-3 are independently functional; a Patient can reach full
profile completion and scheduling eligibility end-to-end.

---

## Phase 6: User Story 4 - Previously Complete Patients Are Re-Flagged When Requirements Change (Priority: P4)

**Goal**: Prove that a previously-complete Patient is automatically re-flagged incomplete when a
requirement changes (a new field, a new document, or a version bump), without cancelling any
existing appointment, and without requiring the Patient to redo anything still current.

**Independent Test**: Mark a test Patient's profile fully complete, bump a required document's
current version in code, confirm the Patient is re-flagged incomplete and blocked from *new*
scheduling while their existing appointment is untouched, then confirm accepting the new version
restores eligibility with every other section's data intact; per quickstart.md Scenario 10.

**Note**: `ProfileCompletionService` (Phase 2) was deliberately built to compute completeness fresh
on every call, with no cached/stored status anywhere (research.md #5). As a direct consequence,
FR-021/FR-022/FR-023 require **no additional production code** — re-flagging, data retention, and
appointment preservation all fall out of that one architectural choice. This phase is verification
that the architecture actually delivers what it was designed for, not new feature work.

- [x] T072 [US4] Write an integration test that: completes a test Patient's profile and has them
  book an appointment; changes `ConsentDocumentType.NPP`'s current-version constant (a temporary,
  test-local override, or a second enum-like fixture) to simulate a version bump — together with a
  corresponding `npp-v2.md` placeholder file, since `ConsentService.getDocumentContent` (T066) would
  otherwise 404 for the new "current" version; asserts `ProfileCompletionService.isComplete()` now
  returns `false` and `AppointmentService.book()` now rejects a new booking for that Patient;
  asserts the Patient's earlier appointment is still present and unaffected via
  `AppointmentRepository`; accepts the new version and asserts completeness and scheduling
  eligibility are restored, with the Patient's Emergency Contact/Insurance/Clinical History data
  from before the bump unchanged in
  `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/ProfileReevaluationIT.java`
- [ ] T073 [US4] Manually execute quickstart.md Scenario 10 end-to-end against the running app
  (real version-constant edit + restart, not just the automated test) and confirm every expected
  outcome in that scenario holds

**Checkpoint**: All four user stories are independently functional and verified.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency and quality-gate verification across every story.

- [x] T074 [P] Verify `rest-api.http` has a sample request (and sample body where applicable) for every endpoint touched by this feature — `GET .../patients/lookup`, `POST .../patients`, `GET .../patients/{id}/profile`, `GET`/`PATCH /me/profile`, `PATCH /me/profile/insurance`, `PATCH /me/profile/emergency-contact`, `PATCH /me/profile/clinical-history`, `POST /me/profile/consents`, `GET /consent-documents/{type}` — in `modules/appointment-scheduler-backend/rest-api.http`
- [ ] T075 Execute quickstart.md Scenarios 1-9 and 11 end-to-end against the running app (Scenario 10 already covered by T073) and confirm every expected outcome
- [ ] T076 [P] Run the full backend suite (`./gradlew.bat test`) and confirm every existing test — in particular anything exercising `patient_details`/`doctorDetails` before this feature — still passes unmodified alongside all new tests
- [x] T077 [P] Run the full frontend suite and stylelint (`npm test`, `npm run stylelint`) and confirm the existing suite passes unchanged alongside all new specs, with zero hardcoded-color violations in any new styling
- [x] T078 Stop any local dev servers started for manual verification (Constitution Development Workflow & Quality Gates)

---

## Phase 8: Post-Implementation UX Revision (FR-025, research.md #14's revision)

**Purpose**: After Phase 7's polish pass, direct user feedback on the running app rejected the
separate "Patient Profile" page built in Phase 4/5 ("The complete your profile should not be a
separate tab. It should be a part of edit profile") and asked for two additional proactive UX
behaviors that spec.md did not originally call for: an incomplete-profile indicator on the Patient
home page, and a scheduling entry point that is disabled up front rather than only rejected on
submit. spec.md gained FR-025 and a new User Story 2 acceptance scenario (8) for this; this phase
is the implementation. See research.md #14 for the full revised decision and rationale.

- [x] T079 [P] [US2] Create `ProfileCompletionStatusService` — a shared `signal<boolean | null>` (`null` = not yet known) read by `AppShellComponent` (T083) and `PatientHomeComponent` (T085), written by `EditProfileComponent` (T080) on every profile load and save, so completing the last outstanding section unlocks scheduling everywhere immediately, with no page reload — in `modules/appointment-scheduler-web-ui/src/app/shared/profile/profile-completion-status.service.ts`
- [x] T080 [US2] Merge Sections 2-5 into `EditProfileComponent`: host the existing `InsuranceSectionComponent`/`EmergencyContactSectionComponent`/`ClinicalHistorySectionComponent`/`ConsentsSectionComponent` (built in T054-T056/T069, unchanged) as a `MatExpansionPanel` accordion below Section 1's form, shown only for `isPatient()`; add a `profile` signal fetched alongside Section 1's pre-fill; adopt each section's `sectionSaved` emission and Section 1's own `save()` into that signal; publish `profile.profileComplete` to `ProfileCompletionStatusService` (T079) on every load and save in `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.ts` and `.html`
- [x] T081 [P] [US2] Update `edit-profile.component.spec.ts` for the merged accordion: profile fetch/exposure for a Patient (and not for other roles), adoption of a section's saved profile, and shared completion-status publishing on both section-save and Section-1-save paths in `modules/appointment-scheduler-web-ui/src/app/core/edit-profile/edit-profile.component.spec.ts`
- [x] T082 [US2] Remove the separate Patient Profile page and its route: delete `patient-profile.component.ts`/`.html`/`.spec.ts`; remove the `patient-profile` route from `app.routes.ts`; remove the "Complete your profile" nav link from `ROLE_NAV_LINKS.PATIENT` in `app-shell.component.ts` (the section components, `PatientProfileService`, and the rest of the `patient-profile/` folder from T052/T054-T056/T069 are unchanged and still used, now by T080's accordion) in `modules/appointment-scheduler-web-ui/src/app/patient-profile/`, `modules/appointment-scheduler-web-ui/src/app/app.routes.ts`, and `modules/appointment-scheduler-web-ui/src/app/core/shell/app-shell.component.ts`
- [x] T083 [US2] Add a proactive disable for the "Schedule appointment" nav link in `AppShellComponent`: an `effect()` that fetches `GET /me/profile` and writes to `ProfileCompletionStatusService` (T079) whenever the logged-in user is a Patient (and resets it otherwise, e.g. on logout); a `scheduleAppointmentDisabled` computed signal, `true` only when the role is `PATIENT` and completion is positively known to be `false` (not the not-yet-loaded `null` state); render that one nav link as a disabled `<button>` instead of a `routerLink` `<a>` when disabled in `modules/appointment-scheduler-web-ui/src/app/core/shell/app-shell.component.ts` and `.html`
- [x] T084 [P] [US2] Update `app-shell.component.spec.ts`: drop the removed nav link's test expectations; provide `ProfileService` as a required test double; add cases for a Patient with a complete vs. incomplete profile, a non-Patient role never being disabled, and the profile fetch not firing for non-Patient roles in `modules/appointment-scheduler-web-ui/src/app/core/shell/app-shell.component.spec.ts`
- [x] T085 [US2] Add an incomplete-profile banner to `PatientHomeComponent`: "Your profile is incomplete." with a "Complete now" button routing to `/edit-profile`, shown only when `ProfileCompletionStatusService` (T079, populated by T083's shell-level fetch — not re-fetched here) positively reports `false` in `modules/appointment-scheduler-web-ui/src/app/home/patient-home/patient-home.component.ts` and `.html`
- [x] T086 [P] [US2] Update `patient-home.component.spec.ts` for the banner: shown when incomplete, hidden when complete, hidden while not yet known, and "Complete now" navigates to `/edit-profile` in `modules/appointment-scheduler-web-ui/src/app/home/patient-home/patient-home.component.spec.ts`
- [x] T087 [P] [US2] Update `BookAppointmentComponent`'s incomplete-profile link: rename `goToPatientProfile()` to `goToEditProfile()` and its target from `/patient-profile` to `/edit-profile`; update the corresponding assertions in `modules/appointment-scheduler-web-ui/src/app/scheduling/book-appointment/book-appointment.component.ts`, `.html`, and `.spec.ts`
- [x] T088 [P] [US2] Update `app.routes.spec.ts`: remove the `/patient-profile` route-access tests (T062); add a test confirming that path no longer resolves to a route (falls through to the wildcard redirect) in `modules/appointment-scheduler-web-ui/src/app/app.routes.spec.ts`
- [x] T089 [P] Run the full frontend suite (`npm test`) and confirm all specs pass, including every spec touched by T081/T084/T086/T087/T088
- [ ] T090 Manually verify the full loop end-to-end against the running app: complete every Section
  2-5 field for a Patient with an incomplete profile on the Edit Profile page, confirm the home page
  banner disappears and the "Schedule appointment" nav link re-enables without a page reload, then
  confirm scheduling succeeds. Partially done: the merge (all sections on one page), the home-page
  banner, and the disabled nav-link state were confirmed live against the running app; the
  "becomes complete" transition itself was not driven end-to-end live in that session (a
  browser-automation limitation interacting with Angular Material's dropdown panels, unrelated to
  application code) and instead relies on the passing unit tests from T081/T084/T086 plus the
  already-passing backend `ProfileReevaluationIT` (T072), which proves the underlying
  `profileComplete` signal's re-evaluation end-to-end at the API layer.

**Checkpoint**: The Patient-facing profile-completion experience matches the corrected,
user-approved design — one page for the whole profile, plus proactive incomplete-profile UX in two
places — with the same 100%-server-enforced scheduling gate (FR-020) underneath, unchanged.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — all 7 tasks can start immediately, in parallel.
- **Foundational (Phase 2)**: Depends on Phase 1 (enums for the entity/DTO fields that use them).
  BLOCKS all user stories. Migrations (T008-T012) are strictly sequential (Flyway version order).
  Entities/repositories (T013-T024) can run in parallel with each other once their migration
  exists, but each entity depends on its own migration (e.g., T015 depends on T010). DTOs
  (T025-T029) depend on the enums and, for T025/T027, on the entities they mirror. T030 (access
  helper) has no entity dependency. T031/T032 (completion service) depend on every repository
  (T020-T024) and on T013/T014. T033 (frontend models) depends on nothing in this phase but is
  easiest done after T025-T029 so the mirrored shapes are final.
- **User Stories (Phase 3-6)**: All depend on Foundational completion. US1 has no dependency on
  US2/US3/US4. US2 depends on US1 only for one integration point (T060 extends
  `PatientListComponent`, which US1's T038 also touches — sequence T038 before T060) but is
  otherwise independent. US3 depends on US2's `PatientProfileComponent` shell (T053) to have
  somewhere to plug its panel into (T070), and on Foundational's `ConsentRecordRepository`/
  `ConsentDocumentType`/T007's placeholder files — not on US2's other sections being complete (that
  shell is `EditProfileComponent` as of Phase 8's T080; the dependency shape is unchanged, only
  which component plays the role). US4
  depends on US2 (`ProfileCompletionService` wiring, T043/T048) and US3 (a real document-type and
  content file to bump, T066/T007) being done, since it verifies their combined behavior.
- **Polish (Phase 7)**: Depends on every story being complete.
- **Post-Implementation UX Revision (Phase 8)**: Depends on Phase 7 — it revises and extends work
  Phase 4 (T053, T061-T063, T070) and Phase 5 (T070) already delivered, in response to feedback
  received only after that work was live. T079 (the new shared service) has no dependency within
  this phase; T080 depends on T079 and reuses T052/T054-T056/T069 unchanged; T082-T088 can mostly
  proceed in parallel once T080/T083/T085 land, since each touches a different file.

### Parallel Opportunities

- All of Phase 1 (T001-T007) in parallel.
- Within Phase 2: T013-T019 (entities) in parallel once their migrations land; T020-T024
  (repositories) in parallel once their entities land; T026-T029 (standalone DTOs) in parallel with
  each other and with T025.
- Within US1: T039 (dialog spec) can start as soon as T038's shape is settled, in parallel with T036.
- Within US2: T044/T045 (insurance/emergency-contact endpoints) in parallel with each other; T054-T056
  (section components) in parallel with each other once T053 (shell) and T052 (service) exist; T057
  (specs) in parallel once their components exist.
- Within US3: T064/T065 (the two test files) in parallel; T068 (`ConsentDocumentController`) in
  parallel with T067 (`POST .../consents`) once T066 (`ConsentService`) is done — different files,
  both only depend on T066.
- US1 and the Foundational-only parts of US2 backend work (T043-T048) could be staffed in parallel
  by different developers once Phase 2 is done, since neither touches the other's files.

---

## Parallel Example: Phase 2 entities

```bash
# Once their respective migrations (T008-T012) are applied, launch together:
Task: "Add biologicalSex/personalPhone to User.java"
Task: "Add insurance/policyholder fields to PatientDetails.java"
Task: "Create EmergencyContact entity"
Task: "Create ClinicalHistorySummary entity"
Task: "Create Medication entity"
Task: "Create Allergy entity"
Task: "Create ConsentRecord entity"
```

## Parallel Example: User Story 2 section components

```bash
# Once patient-profile.component.ts (T053) and patient-profile.service.ts (T052) exist:
Task: "Create InsuranceSectionComponent"
Task: "Create EmergencyContactSectionComponent"
Task: "Create ClinicalHistorySectionComponent"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 (Setup) + Phase 2 (Foundational) — required even for US1, since `PatientController`
   now returns the reshaped `UserResponse` and depends on the `users` table migration.
2. Complete Phase 3 (User Story 1).
3. **STOP and VALIDATE**: quickstart.md Scenarios 1-3, independently.
4. Deploy/demo if ready — this alone replaces today's onboarding flow with the email-first UX.

### Incremental Delivery

1. Setup + Foundational → schema and shared types ready.
2. Add User Story 1 → validate → deploy/demo (MVP: new onboarding flow).
3. Add User Story 2 → validate → deploy/demo (patients can now self-complete their profile; staff
   can view it; scheduling gate is live).
4. Add User Story 3 → validate → deploy/demo (legal consents close the loop on full completion).
5. Add User Story 4 → validate (proves the re-flagging behavior the whole design was built around).
6. Polish → full regression + quickstart pass.

### Parallel Team Strategy

1. Team completes Setup + Foundational together (schema/entities are the one genuinely
   cross-cutting, sequential piece).
2. Once Foundational is done: Developer A takes User Story 1 (onboarding); Developer B starts User
   Story 2's backend section endpoints (T043-T048) while Developer C starts its frontend shell/
   sections (T050-T063) — these two only need to agree on the contract already fixed in
   `contracts/patient-profile-api.yaml`.
3. User Story 3 (Developer A, after finishing US1) plugs into US2's already-built page shell.
4. User Story 4 is a short verification pass once US2/US3 land — good last task for whoever finishes
   first.

---

## Notes

- [P] tasks touch different files with no dependency on an incomplete task.
- [Story] labels map every implementation task to spec.md's user stories for traceability.
- Tests are written before their corresponding implementation task within each phase and MUST fail
  first, per Constitution Principle V.
- Commit after each task or logical group.
- Stop at any checkpoint to validate a story independently before continuing.
- User Story 4 intentionally adds almost no production code — see the note in Phase 6 for why that
  is the correct outcome, not a gap.
- Section 5 document body text lives in versioned Markdown files (T007), never in Java code — see
  research.md #7 for why, including why old versions' files are kept rather than overwritten.
- Phase 8 is a real post-delivery revision, not a rewrite of history: tasks it supersedes (T053,
  T061, T062, T070) are left in place with an inline `~~strikethrough~~` note pointing to the task
  that superseded them, so the original design and why it changed both stay legible. See
  research.md #14 for the full account.
