# Phase 1 Data Model: Role Details Endpoints

## Entity change: `User` (`users` table)

Regains `biologicalSex` (`BiologicalSex`, nullable) — moved back from `patient_details`
(research.md #1). Not a constructor parameter, matching its original pre-021 shape; set via
`setBiologicalSex()` after construction, same as `firstName`/`lastName`/etc. are mutated post-load.

## Entity change: `PatientDetails` (`patient_details` table)

Loses `biologicalSex` (moves to `User`, research.md #1). `personalPhone` — added by feature 021,
unchanged in storage by this feature — is now also exposed through its own read/write on
`PatientDetailsResponse`/`PATCH /me/patient-details/personal-phone` instead of
`MyProfileResponse`/`PATCH /me/profile`.

## Entity change: `DoctorDetails` (`doctor_details` table, feature 011)

Unchanged in storage. Only its read/write path changes: `GET`/`PATCH /me/doctor-details` instead of
nested inside `MyProfileResponse`/`UpdateMyProfileRequest`.

## New entities (no new storage): Clinic Admin Detail, System Admin Detail

Not backed by any table — each is a fixed, zero-field response computed in code (research.md #6).
Introduced now so the endpoint shape exists uniformly across all four roles; real storage arrives
only when either role gains its first real field.

## Response shape changes

| Type | Before (post-021) | After |
|---|---|---|
| `MyProfileResponse` | firstName, lastName, email, dateOfBirth, address, biologicalSex, personalPhone, doctorDetails | firstName, lastName, email, dateOfBirth, address, biologicalSex, **profileComplete** *(new)* — `personalPhone`/`doctorDetails` removed |
| `UpdateMyProfileRequest` | firstName, lastName, dateOfBirth, address, biologicalSex, personalPhone, doctorDetails | firstName, lastName, dateOfBirth, address, biologicalSex — `personalPhone`/`doctorDetails` removed; `biologicalSex` now unconditionally accepted for every role (previously accepted, but only meaningfully persisted for a Patient) |
| `PatientDetailsResponse` | insurance, emergencyContact, clinicalHistory, consentStatuses, profileComplete, sectionStatus | ...+ **personalPhone** *(new)* |
| `DoctorDetailsResponse` *(new)* | — | `specialty` |
| `UpdateDoctorDetailsRequest` *(new)* | — | `specialty` |
| `ClinicAdminDetailsResponse` *(new)* | — | (no fields) |
| `SystemAdminDetailsResponse` *(new)* | — | (no fields) |
| `UpdatePersonalPhoneRequest` *(new)* | — | `personalPhone` |
| `UserOnboardingRequest` | firstName, lastName, email, dateOfBirth, address | ...+ **biologicalSex** *(new, required)* |
| `DoctorOnboardingRequest` | firstName, lastName, email, dateOfBirth, address, specialty | ...+ **biologicalSex** *(new, required)* |
| `PatientOnboardingRequest` | unchanged | unchanged — no biological sex (FR-012) |

## Endpoint changes

| Endpoint | Change |
|---|---|
| `GET/PATCH /api/v1/me/profile` | Moves from `ProfileController` to `UserInfoController` (same paths, same behavior for the fields it keeps); response/request narrow per the table above |
| `GET /api/v1/me/doctor-details` *(new)* | Returns `DoctorDetailsResponse`. Doctor only |
| `PATCH /api/v1/me/doctor-details` *(new)* | Whole-section replace, `UpdateDoctorDetailsRequest`. Doctor only. Find-or-create-and-mutate discipline (research.md #5) |
| `GET /api/v1/me/clinic-admin-details` *(new)* | Returns `ClinicAdminDetailsResponse` (empty). Clinic Admin only. No PATCH yet (spec Assumptions) |
| `GET /api/v1/me/system-admin-details` *(new)* | Returns `SystemAdminDetailsResponse` (empty). System Admin only. No PATCH yet |
| `PATCH /api/v1/me/patient-details/personal-phone` *(new)* | Whole-field replace, `UpdatePersonalPhoneRequest`. Patient only. Same find-or-create discipline as the other `patient_details` writes |
| `POST /api/v1/clinics` (`ClinicOnboardingRequest.firstClinicAdmin`) | Now requires `biologicalSex` on the nested `firstClinicAdmin` |
| `POST /api/v1/clinics/me/clinic-admins` | Now requires `biologicalSex` |
| `POST /api/v1/clinics/me/doctors` | Now requires `biologicalSex` |
| `POST /api/v1/clinics/me/patients` (lookup/onboard) | Unchanged — no biological sex collected here |

`ProfileController` is deleted — both its endpoints move to `UserInfoController`, and nothing else
was left in it.

## Derived concept: Profile Completion Status — one check moves table, formula unchanged

`ProfileCompletionService.isBasicInformationComplete` now reads `biologicalSex` from `User` and
`personalPhone` from `patient_details` (research.md #3) — two sources instead of one, same
short-circuit-false-on-either-missing behavior. Every other check (`isEmergencyContactComplete`,
`isInsuranceComplete`, `isClinicalHistoryComplete`, `areAllCurrentConsentsAccepted`) is untouched.

`ProfileService.toResponse()` regains the pre-021 `profileComplete` short-circuit for non-Patients
(research.md #4): `true` unconditionally for Doctor/Clinic Admin/System Admin, a real
`ProfileCompletionService.isComplete()` call for a Patient.

## Frontend state changes

- `ProfileService` (frontend) gains an in-memory cache for `GET /me/profile`'s result, populated
  once per shell mount and reused by Edit Profile (research.md #7) — no `sessionStorage`
  persistence, unlike `AuthSession`.
- `AppShellComponent`'s completion-sync effect reads `profileComplete` from that cached fetch for
  every authenticated role (previously: a Patient-only call to the heavy Patient-details endpoint).
- `EditProfileComponent`: Patient's `profile` signal merge (established in feature 021) is
  unchanged in kind, now additionally carrying `personalPhone` from `PatientDetailsResponse`. A new,
  separate `doctorDetails` signal is fetched for a Doctor only, rendered as a second, independently
  saved panel below Basic Information (research.md #8) — not a section-list.

## State transitions

None new — this feature only changes where data is stored, which endpoint serves it, and when it's
fetched; it never changes what values are valid or how completeness is computed (beyond the
two-source read described above, which preserves the exact same pass/fail outcome per field).
