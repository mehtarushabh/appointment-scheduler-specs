# Phase 1 Data Model: User Data Restructuring

## Entity change: `patient_details` (extended, not replaced — research.md #1)

| Column | Type | Origin |
|---|---|---|
| `user_id` (PK) | UUID | Existing |
| `insurance_name`, `group_id`, `member_id`, `has_no_group_number`, `policyholder_name`, `policyholder_relationship`, `policyholder_date_of_birth`, `policyholder_biological_sex` | (unchanged types) | Existing (V8/V10) |
| `contact_full_name` *(new)* | VARCHAR | From `emergency_contacts.contact_full_name` |
| `relationship` *(new)* | VARCHAR (enum) | From `emergency_contacts.relationship` (`EmergencyContactRelationship`) — no name collision with the existing `policyholder_relationship` column, which is a different enum (`PolicyholderRelationship`) |
| `primary_phone` *(new)* | VARCHAR | From `emergency_contacts.primary_phone` |
| `secondary_phone` *(new)* | VARCHAR | From `emergency_contacts.secondary_phone` |
| `personal_medical_history`, `family_medical_history`, `preferred_pharmacy_name` *(new)* | TEXT/VARCHAR | From `clinical_history_summaries` |
| `medications_reviewed`, `allergies_reviewed` *(new)* | BOOLEAN NOT NULL DEFAULT FALSE | From `clinical_history_summaries` |
| `biological_sex` *(new)* | VARCHAR (enum) | From `users.biological_sex` |
| `personal_phone` *(new)* | VARCHAR | From `users.personal_phone` |

No column-name collision exists across the three merging tables or `users` (verified against
every current column name directly).

**Removed** (`V15`, after `V14`'s backfill is confirmed applied): the `emergency_contacts` table,
the `clinical_history_summaries` table, and `users.biological_sex`/`users.personal_phone`.

**Unchanged**: `medications`, `allergies`, `consent_records` — 1:N or append-only, not part of
this merge (research.md #2).

## Entity change: `User` (`users` table)

Loses `biologicalSex`/`personalPhone` fields and their accessors entirely (FR-001, FR-003). Every
other field is unchanged. `getSpecialty()`'s existing delegation to `DoctorDetails` is the direct
precedent this feature follows for `PatientDetails`.

## Response shape changes

| Type | Before | After |
|---|---|---|
| `UserResponse` | ...+ `biologicalSex`, `personalPhone` | `biologicalSex`/`personalPhone` removed (research.md #6 — a direct consequence of the `User` entity change, not a User Story 2 decision) |
| `MyProfileResponse` | firstName/lastName/email/dateOfBirth/address/biologicalSex/personalPhone/doctorDetails/insurance/emergencyContact/clinicalHistory/consentStatuses/profileComplete/sectionStatus | Narrows to firstName/lastName/email/dateOfBirth/address/biologicalSex/personalPhone/doctorDetails only (Section 1 + doctorDetails — `biologicalSex`/`personalPhone` **stay** here per the resolved Clarification, FR-012) |
| `PatientDetailsResponse` *(new)* | — | insurance/emergencyContact/clinicalHistory/consentStatuses/profileComplete/sectionStatus — exactly the fields `MyProfileResponse` loses above |
| `DoctorSummaryResponse` | id/firstName/lastName/specialty | **Unchanged** — stays deliberately minimal for its existing two consumers (`GET /me/doctors`, `GET /clinics/{clinicId}/doctors/bookable`), neither of which displays email (research.md #5) |
| `DoctorListResponse` *(new)* | — | id/firstName/lastName/specialty/email — for `GET /clinics/me/doctors`, whose row *does* display email today (confirmed against `doctor-list.component.html`) |
| `PatientListResponse` *(new)* | — | id/firstName/lastName/email — for `GET /clinics/me/patients`, whose row also displays email today (confirmed against `patient-list.component.html`/`doctor-patient-list.component.html`) |

`DoctorListResponse`/`PatientListResponse` are deliberately two small, separate types rather than
one shared type or an optional field bolted onto `DoctorSummaryResponse` — each is purpose-built
for exactly the row that uses it (Constitution Principle II), and `DoctorSummaryResponse`'s
existing "deliberately minimal" design (its own doc comment, research.md #1 of feature 007) is
left undisturbed for the two consumers that chose it for that reason.

## Endpoint changes

| Endpoint | Change |
|---|---|
| `GET /api/v1/clinics/me/doctors` | Returns `List<DoctorListResponse>` instead of `List<UserResponse>` |
| `GET /api/v1/clinics/me/patients` | Returns `List<PatientListResponse>` instead of `List<UserResponse>` |
| `GET /api/v1/clinics/me/doctors/{doctorId}/profile` *(new)* | Returns `UserResponse` for one doctor — mirrors the existing `GET /clinics/me/patients/{patientId}/profile`; needed because the Doctors list's expanded row has no other source for email/date of birth/specialty/address once the list response above no longer carries them (research.md #5) |
| `GET /api/v1/me` | Unchanged (`MeResponse`) — now served by `UserInfoController` |
| `GET /api/v1/me/profile` | Response narrows to `MyProfileResponse`'s new, smaller shape above |
| `PATCH /api/v1/me/profile` | Unchanged behavior; `biologicalSex`/`personalPhone` now persist to `patient_details` instead of `users` (invisible to the caller — same request/response shape) |
| `GET /api/v1/me/patient-details` *(new)* | Returns `PatientDetailsResponse` — the read side the four already-Patient-only write endpoints below never had on their own |
| `PATCH /api/v1/me/profile/insurance` → `PATCH /api/v1/me/patient-details/insurance` | Moves to `PatientDetailsController`; same request/response body shape (response is now `PatientDetailsResponse`, not `MyProfileResponse`) |
| `PATCH /api/v1/me/profile/emergency-contact` → `PATCH /api/v1/me/patient-details/emergency-contact` | Same |
| `PATCH /api/v1/me/profile/clinical-history` → `PATCH /api/v1/me/patient-details/clinical-history` | Same |
| `POST /api/v1/me/profile/consents` → `POST /api/v1/me/patient-details/consents` | Same |

## Derived concept: Profile Completion Status — unchanged logic, new source table

`ProfileCompletionService`'s five per-section checks (data-model.md of feature 017) are unchanged
in what they check — only `isBasicInformationComplete`/`isEmergencyContactComplete`/
`isInsuranceComplete`/`isClinicalHistoryComplete` move from reading `User`/`EmergencyContact`/
`PatientDetails`/`ClinicalHistorySummary` separately to reading the one merged `patient_details`
row (research.md #3). `areAllCurrentConsentsAccepted` is untouched (`consent_records` doesn't
merge).

## Consequence for `PatientProfileView`

Unchanged shape. `PatientService.getPatientProfileView()` now assembles it from two calls (the
narrowed `ProfileService.getMyProfile()` plus the new patient-details read) instead of one
(research.md #7) — a construction-site change only, not a shape change.

## State transitions

None new — this feature only changes where data is stored and how responses are shaped, never
what values are valid or how a Patient's profile-completion state is computed.
