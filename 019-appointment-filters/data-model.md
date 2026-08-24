# Phase 1 Data Model: Appointment Filters

No entity, column, or migration is added or changed by this feature — `Appointment` (feature 007)
and `User`/`ClinicPatientAssociation` (feature 001) already carry every field this feature filters
or looks up on. What's new are two additions to the existing `AppointmentCriteria` request shape
(feature 013) and one new response shape for the one genuinely new endpoint (research.md #4).

## Request shape: `AppointmentCriteria` (extended)

| Field | Type | Notes |
|---|---|---|
| `states` | `List<AppointmentState>`, nullable/empty | Unchanged from feature 013. Absent/empty = any state — how the Status filter's "All" is expressed; a specific selection sends the one matching state. |
| `dateOnOrAfter` | `LocalDate`, nullable | Unchanged shape; this feature changes only the frontend's *default* value (today) and adds a UI cross-bound `max` (research.md #8). |
| `dateOnOrBefore` | `LocalDate`, nullable | Unchanged shape; frontend default becomes today + 2 months, with a UI cross-bound `min`. |
| `doctorIds` *(new)* | `List<UUID>`, nullable/empty | Absent/empty = no restriction. Matches with an `IN` predicate when present (research.md #1). Only ever sent by a Clinic Admin or Patient caller (FR-007); a Doctor caller never sends this field, since they have no Doctor filter to populate it from (FR-008). |
| `patientIds` *(new)* | `List<UUID>`, nullable/empty | Absent/empty = no restriction. Matches with an `IN` predicate when present (research.md #1). Only ever sent by a Doctor or Clinic Admin caller (FR-009); a Patient caller never sends this field (FR-010). |

- **Combined with, never replacing, the caller's own scope** (unchanged principle from feature
  013): `POST /me/appointments/search` still only ever searches the caller's own appointments;
  `POST /clinics/me/appointments/search` still only ever searches the caller's own clinic's. An
  out-of-scope `doctorIds`/`patientIds` value (e.g., a doctor id from a different clinic) can never
  widen what's returned — ANDed with the existing scope specification, it can only narrow to zero
  additional results, never leak another clinic's data (FR-017).
- **Every filter dimension combines with every other** (FR-013): `doctorIds` and `patientIds` join
  the same `Stream.of(...).filter(Objects::nonNull).reduce(Specification::and)` chain in
  `AppointmentService.search()` that already combines `states`/`dateOnOrAfter`/`dateOnOrBefore`
  with the authorization scope.

## New response shape: doctor/patient filter options

The three reused endpoints (research.md #2/#3) are unchanged — they already return
`List<UserResponse>`. The one new endpoint returns the existing `DoctorSummaryResponse`:

| Field | Type | Notes |
|---|---|---|
| `id` | `UUID` | Doctor's user id — what a selection actually sends back as a `doctorIds` entry. |
| `firstName` | `String` | |
| `lastName` | `String` | |
| `specialty` | `String` | Unused by the filter's checkbox label today, but kept since this is the same existing `DoctorSummaryResponse` used by the booking flow (research.md #4) — not a new, narrower DTO. |

`GET /api/v1/me/doctors` (Patient-only) returns the distinct doctors across every clinic
(`ClinicPatientAssociationRepository.findByPatientId`) the calling Patient is associated with, via
a new `UserRepository.findByClinicIdInAndRole(List<UUID> clinicIds, Role role)` — the same
`findByClinicIdAndRole` pattern `DoctorService.listDoctorsForClinic` already uses, generalized
from one clinic id to a list.

## Frontend filter state (per Appointments-page session, not persisted)

| Field | Default | Resets to default when |
|---|---|---|
| `status` | `'ALL'` | The page is left and reopened (spec.md Assumptions — no view state persists across visits, consistent with every other screen today). |
| `dateOnOrAfter` | Today | Same as above. |
| `dateOnOrBefore` | Today + 2 months | Same as above. |
| `selectedDoctorIds` | `[]` (empty) | Same as above. |
| `selectedPatientIds` | `[]` (empty) | Same as above. |

- `status: 'ALL'` maps to an absent/empty `states` in the request (not a fourth
  `AppointmentState` enum value) — "All" is a frontend-only concept; the backend's existing
  "absent means any state" convention (feature 013) already expresses it exactly.

## Sort order

Unchanged from feature 013: `date, startTime` ascending. This feature adds filtering dimensions
only; it does not change how the (now single) result set is ordered.

## State transitions

None new. Cancel/Complete continue to transition a single `Appointment` exactly as they do today
(FR-014) — this feature only changes how appointments are *found*, never how their state changes.
