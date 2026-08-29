# Phase 0 Research: User Data Restructuring

Every decision below is grounded in the actual current code, read in full during this research
pass (not assumed from the conversation that produced spec.md) — this feature's central risk is
"we thought this was contained, but a call site was missed," so this phase specifically inventories
every reader/writer of the tables and types being changed.

## 1. Migration: extend the existing `patient_details` table in place, don't create/rename

**Decision**: The consolidated Patient-detail record keeps the name `patient_details` — it's the
existing table (`V8__create_patient_details_table.sql`, extended by `V10`), not a new one. A
forward-only migration sequence (Constitution Principle IV): `V14` adds the new columns to
`patient_details` (emergency-contact fields, clinical-history-summary fields,
`biological_sex`, `personal_phone`) and backfills them from `emergency_contacts`,
`clinical_history_summaries`, and `users`, one `UPDATE ... FROM` per source table, matched on
`user_id`; `V15` drops `emergency_contacts`, `clinical_history_summaries`, and the two columns off
`users`, only after `V14` is confirmed applied. Two migrations, not one, so the backfill is a
separate, reviewable step from the destructive drop — exactly the "explicit, documented
multi-step migration plan" Principle IV requires for a destructive change.

**Rationale**: `patient_details` is already the right table — created for Insurance in feature
011/016 and already following the exact per-role, `user_id`-keyed pattern (`@Id @Column(name =
"user_id")`, no separate surrogate key) this feature extends to the other two Patient-only
tables. Renaming it would be pure churn; a patient who already has a `patient_details` row (from
saving Insurance) keeps that same row, just with more columns filled in over time.

**Alternatives considered**:
- A brand-new `patient_profile` (or similar) table, migrating all three old tables' data into it
  and dropping all three old ones (including today's `patient_details`) — rejected: strictly more
  migration surface (four tables touched instead of three) for an identical end state, and an
  unforced rename of a table that already has the right name and shape.

## 2. What actually merges, and what doesn't — confirmed against the real schema

**Decision**: Only `patient_details`, `emergency_contacts`, and `clinical_history_summaries`
merge (all three are `user_id`-primary-keyed, at most one row per Patient). Confirmed by reading
`V12__create_clinical_history_tables.sql` directly: `medications` and `allergies` were created
*alongside* `clinical_history_summaries` in the same migration but are structurally different —
their own surrogate `id` primary key, a non-unique `user_id` foreign key, and an index for
lookup — because a Patient has zero-or-more of each, replaced in bulk on every save
(`ClinicalHistoryService.replaceMedications`/`replaceAllergies`: delete-then-reinsert in one
transaction). `consent_records` (feature 016) is the same shape again — surrogate key,
non-unique `user_id` FK — plus explicitly append-only (its repository exposes only
`save`/`findBy...`, never update or delete). None of these three change in this feature
(spec.md FR-005) — merging a 1:N or an append-only history into a 1:1 row is a different, unsound
operation, not a smaller version of the same one.

**Rationale**: This is exactly the distinction raised and confirmed correct in the conversation
that produced this spec — worth re-confirming against the schema itself rather than only against
memory, since getting this wrong would mean either losing a Patient's medication/allergy list's
own identity or breaking the consent history's immutability guarantee.

## 3. Every current reader/writer of the three merging tables, and of `User.biologicalSex`/`personalPhone`

**Decision**: Six backend files change as a direct result of the merge (beyond the entity/
repository/migration files themselves):

| File | What it does today | What changes |
|---|---|---|
| `User.java` | Owns `biologicalSex`/`personalPhone` columns directly | Both fields (and their accessors) are removed |
| `ProfileService.java` | `updateMyProfile()` writes `biologicalSex`/`personalPhone` onto `User`; `updateInsurance()` writes `PatientDetails`; `updateEmergencyContact()` writes `EmergencyContact`; `toResponse()` reads all three plus `User`'s two fields via three separate repository calls | `updateMyProfile()` writes the two fields onto `patient_details` instead (find-or-create, same as `updateInsurance` already does); `updateInsurance()`/`updateEmergencyContact()` both find-or-create and partially update the *same* `patient_details` row instead of their own table; `toResponse()`'s three separate lookups collapse toward one |
| `ClinicalHistoryService.java` | Writes `ClinicalHistorySummary` (the narrative/reviewed-flag fields only — `medications`/`allergies` themselves are untouched by this feature) | Writes the same fields onto `patient_details` instead |
| `ProfileCompletionService.java` | Reads `EmergencyContactRepository`, `PatientDetailsRepository`, `ClinicalHistorySummaryRepository`, and `user.getBiologicalSex()`/`getPersonalPhone()` directly — **found only by reading this file directly; a name-based search for the old entity class names alone does not reliably surface it, since `ClinicalHistorySummaryRepository` doesn't word-break the same way `ClinicalHistorySummary` does** | All four checks read the one merged `patient_details` row instead |
| `PatientService.java` (`getPatientProfileView`) | Builds `PatientProfileView` by calling `profileService.getMyProfile(patientId)` once and reshaping the result | Unaffected in shape — `MyProfileResponse` (or its post-User-Story-3 successor) already carries everything `PatientProfileView` needs, however the underlying tables are organized; see decision #5 for what *does* change here as a consequence of User Story 3 |

**Rationale**: Listed explicitly, with the one deliberately-easy-to-miss file called out, precisely
because this feature's own risk (per spec.md's framing) is a silently-missed call site, not an
unclear requirement.

## 4. Partial-section updates on one shared row need find-or-create-and-mutate, not replace

**Decision**: `updateInsurance()`, `updateEmergencyContact()`, and `ClinicalHistoryService.update()`
each continue to find-or-create the Patient's `patient_details` row and set *only their own
section's* fields on it (exactly the pattern `updateInsurance` already uses today against its own
table) — never construct-and-save a whole new row, which would blank out whatever the *other* two
sections had already saved.

**Rationale**: Today, a Patient can have Insurance saved with no Emergency Contact yet (two
independent rows, one present, one absent). After the merge, both live as columns on the *same*
row — so "Emergency Contact not yet saved" is no longer "no row exists," it's "certain columns on
the row are null." Each section's update method already only touches its own fields (confirmed by
reading all three methods) — the discipline that matters going forward is that this stays true
once they're all mutating the same entity instance, since accidentally overwriting the whole row
(e.g., via a naive `save(new PatientDetails(...))` instead of mutating the found-or-created one)
would silently destroy a different section's already-saved data. This is the single highest-risk
behavior in this entire feature and is called out here for tasks.md to turn into an explicit test.

## 5. The Doctors list has no per-row detail fetch today — Patients already does

**Decision**: Add one new endpoint, `GET /clinics/me/doctors/{doctorId}/profile` (mirroring the
already-existing `GET /clinics/me/patients/{patientId}/profile`), and change
`DoctorListComponent` to fetch a doctor's full detail lazily on first expand — the exact pattern
`PatientListComponent` already uses (`toggle()` calls `getPatientProfile(id)` once, caches the
result in a `Map`, reuses it on subsequent toggles) — rather than continuing to rely on the list
response itself carrying every field the expanded row shows.

**Rationale**: Reading `doctor-list.component.html`/`.ts` directly (not assumed) shows the
Doctors table's expanded-row detail today reads `doctor.email`/`doctor.dateOfBirth`/
`doctor.specialty`/`doctor.address.*` straight off the *same* object the list fetched —  there is
no separate detail fetch at all, unlike `PatientListComponent`, which already lazily fetches a
`PatientProfileView` per row on first expand and reuses the existing
`GET /clinics/me/patients/{patientId}/profile` endpoint. Trimming the Doctors list response
(User Story 2, FR-007) without this would silently blank the expanded row's email, date of birth,
specialty, and address the moment the list response no longer carries them — that's exactly the
kind of regression FR-008 ("an individual doctor's or patient's own detail view MUST continue to
show everything it shows today") exists to prevent. Reusing `UserResponse` as the new endpoint's
response shape (rather than inventing a `DoctorProfileView`) is the smaller change: it's already
exactly what the expanded row's fields need, and it's already what the list response returns
today — nothing about that shape needs to change, only which endpoint supplies it and when.

**Alternatives considered**:
- Trim the Doctors list response but leave its expanded-row template referencing the now-missing
  fields — rejected outright: this is the literal regression FR-008 prohibits, not a real
  alternative.
- Build a bespoke `DoctorProfileView` type instead of reusing `UserResponse` for the new detail
  endpoint — rejected: `UserResponse` already has every field the expanded row needs and nothing
  more that this endpoint would expose; a new type would just duplicate it without changing what's
  returned (Constitution Principle VI).

## 6. `UserResponse` loses `biologicalSex`/`personalPhone` as a direct consequence of User Story 1, independent of User Story 2

**Decision**: Once `User` no longer has these two fields (decision #3), `UserResponse.from(user)`
cannot populate them either — they're removed from `UserResponse` itself. This is *not* the same
change as User Story 2's new minimal summary types; it happens even if User Story 2 didn't exist,
purely because the underlying `User` entity no longer carries the data.

**Rationale**: Worth stating as its own decision so tasks.md doesn't conflate "why did
`UserResponse` change" — one reason (these two fields never belonged on every role's shared
response to begin with, per spec.md FR-001) is a User Story 1 consequence; the *other* reason
(list rows shouldn't carry email/DOB/address either) is User Story 2's actual, separate concern,
addressed by new purpose-built summary types rather than by trimming `UserResponse` itself
further. `UserResponse` continues to serve onboarding responses and the two per-entity detail
endpoints (existing `GET /clinics/me/patients/{id}/profile` indirectly via `MyProfileResponse`,
and the new `GET /clinics/me/doctors/{id}/profile` from decision #5) — those are unaffected by
User Story 2's list-response narrowing, consistent with spec.md's own FR-008.

## 7. Controller split (User Story 3): confirmed exact endpoint inventory

**Decision**: `ProfileController`'s five endpoints split as: `GET`/`PATCH /me/profile` (Section 1
+ doctorDetails, every role) stay on `ProfileController`, backed by a narrowed `MyProfileResponse`;
`PATCH /me/profile/insurance`, `PATCH /me/profile/emergency-contact`,
`PATCH /me/profile/clinical-history`, and `POST /me/profile/consents` — confirmed, by reading
`ProfileController.java` directly, to already be Patient-only in practice today — move to a new
`PatientDetailsController`, alongside a new `GET /me/patient-details` (there is no equivalent read
endpoint today; the four sections are currently only ever read via the *combined*
`GET /me/profile`, so splitting the write side without adding this read side would leave the new
controller with no way to fetch what it just saved). `PatientService.getPatientProfileView()`
changes from one call (`profileService.getMyProfile(patientId)`) to two (the narrowed
`profileService.getMyProfile()` plus the new `patientDetailsService.getPatientDetails()`),
merged into the same, unchanged `PatientProfileView` shape.

**Rationale**: `MeController`'s rename (`UserInfoController`) is a pure rename with no split — it
has exactly one endpoint and one caller pattern already. `ProfileController` is different: reading
it directly confirms four of its five endpoints are already, structurally, Patient-only (each
requires `Role.PATIENT` and touches only Patient-only tables), so the split follows the existing
code exactly rather than inventing a new boundary. `EditProfileComponent`'s current single
`GET /me/profile` call becomes two calls (one to each controller) for a Patient session, and stays
one call for every other role (which never needed the Patient-only data anyway).
