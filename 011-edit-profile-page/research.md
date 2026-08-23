# Phase 0 Research: Edit Profile Page

All items below were decided from the spec (including both Clarifications sessions), the project
constitution, and inspection of the existing backend/frontend codebases — none require external
NEEDS CLARIFICATION follow-up.

## 1. A new, separate `/me/profile` endpoint pair, not an extension of `GET /api/v1/me`

- **Decision**: Add `GET`/`PATCH /api/v1/me/profile` as new endpoints, leaving the existing
  `GET /api/v1/me` (`MeResponse`: `firstName`, `lastName`, `clinicName`) completely untouched.
- **Rationale**: `GET /api/v1/me` already exists specifically to feed the shell's title bar and is
  explicitly documented as "deliberately minimal and separate from login's response... so the auth
  response doesn't grow with profile data." Growing that endpoint instead would both reintroduce the
  exact bloat it was designed to avoid and risk every other screen that depends on its current shape.
- **Alternatives considered**: Adding fields to `MeResponse` — rejected per the above; a single
  combined endpoint for both display and edit needs — rejected as mixing two callers' different
  needs into one shape for no benefit.

## 2. The extensibility mechanism, now acted on with two real examples

- **Decision**: `MyProfileResponse` carries the common fields flat at the top level (`firstName`,
  `lastName`, `email` [read-only], `dateOfBirth`, `address`), plus **two** nullable nested objects:
  `doctorDetails: { specialty }` (present only for a Doctor) and `patientDetails: { insuranceName,
  groupId, memberId }` (present only for a Patient; all three of its fields individually optional).
  `UpdateMyProfileRequest` mirrors the same shape for writes.
- **Rationale**: The second clarification session explicitly asked for this to be built now, not
  deferred — shipping two independent role-specific sections (not just one hypothetical one) is a
  stronger, more concrete proof of the mechanism than the original plan's single `doctorDetails`
  demonstration, and directly satisfies spec SC-005's "demonstrated concretely by this feature
  itself shipping two independent role-specific extensions."
- **Alternatives considered**: A single flat DTO with more nullable fields bolted on — rejected per
  the first clarification session's Option A choice and reconfirmed by the second; a generic
  dynamic/EAV field system — still rejected as more complexity than two known, concrete fields sets
  need (Constitution Principle VI).

## 3. Moving Doctor's `specialty` off `users`: a zero-ripple design

- **Decision**: `specialty` moves from a plain `@Column` on `User` to its own `doctor_details` table
  (`user_id` PK/FK → `users.id`, `specialty NOT NULL`), via a `@OneToOne` JPA relationship — but
  `User` keeps a public `getSpecialty()` method (now delegating: `return doctorDetails == null ? null
  : doctorDetails.getSpecialty();`) and its existing constructor signature is **unchanged** (it still
  accepts `specialty` as a parameter; internally, when non-null, it now constructs and cascades a
  linked `DoctorDetails` row instead of setting a plain column). A repo-wide audit found every
  existing consumer of specialty:
  - `UserResponse.from(user)` / `DoctorSummaryResponse.from(doctor)` (backend DTOs) — call
    `user.getSpecialty()` / `doctor.getSpecialty()`; **unchanged**, since that method still exists
    and still returns the same value.
  - `DoctorService.onboardDoctor` — calls `new User(..., request.specialty())`; **unchanged**, since
    the constructor signature is identical.
  - `ClinicAdminService`, `ClinicService`, `PatientService` — all call `new User(..., null)` for the
    specialty parameter (they onboard non-Doctor roles); **unchanged**.
  - Every frontend consumer (`doctor-list.component.html`, `add-doctor-dialog`,
    `book-appointment.component.ts`'s `doctorLabel()`, `shared/models.ts`'s `UserResponse`/
    `DoctorSummaryResponse` interfaces) reads `.specialty` off the same JSON response shape, which is
    unchanged by this migration — **unchanged**.
  - Only `ProfileService`/`ProfileController` (this feature's own new code) and `User.java` itself
    need to know about the new table at all.
- **Rationale**: The user explicitly directed moving specialty into its own table. This design
  satisfies that literally (the data physically lives in `doctor_details` now) while containing the
  change to one class (`User.java`) plus the two new migration files — avoiding a much larger,
  riskier refactor across three already-shipped features (001, 005, 007) that would gain nothing
  functionally. This is the more conservative of the two designs considered, chosen specifically per
  Constitution Principle VI ("avoid... configuration/changes the current feature does not need") and
  Principle V (existing tests for the untouched consumers are the regression proof, and they require
  zero modification, which would not be true under the alternative).
- **Alternatives considered**: Refactoring every consumer above to explicitly join/query
  `DoctorDetailsRepository` themselves instead of calling `user.getSpecialty()` — rejected as
  materially more invasive for identical runtime behavior; it would touch three previously-shipped
  features' tested code paths for no functional gain, purely to avoid a `@OneToOne` JPA relationship
  that this codebase already has ample precedent for using (e.g. embedded `Address`, direct FK
  columns like `clinicId`).

## 4. `PatientDetails`: standalone, no `User` entity change needed

- **Decision**: `patient_details` (`user_id` PK/FK → `users.id`, `insurance_name`/`group_id`/
  `member_id`, all nullable) is a new, standalone entity with its own `PatientDetailsRepository`,
  queried directly by `ProfileService` via `findById(userId)` (an `Optional`, since a Patient may
  have never saved any insurance info yet). **No relationship is added to `User.java`** for this one.
- **Rationale**: Unlike specialty, insurance information never existed anywhere before — there is no
  existing consumer to keep compatible, no backfill needed, and nothing else in the codebase reads
  or writes it today. A direct, independent repository lookup inside `ProfileService` (the only
  place that needs this data) is simpler than adding an unused relationship to `User` that nothing
  else would ever traverse — consistent with Principle VI's "don't add what the feature doesn't
  need." This intentional asymmetry with Doctor's design (research.md #3) is justified precisely by
  Doctor's field having pre-existing consumers to stay compatible with, and Patient's fields having
  none.
- **Alternatives considered**: Mirroring the exact same `@OneToOne`-on-`User` pattern used for
  Doctor, for consistency's sake alone — rejected because there is no compatibility need driving
  that choice here, and adding an unused relationship purely for symmetry is exactly the kind of
  unneeded structure Principle VI warns against.

## 5. The destructive migration MUST be its own, separate step (Constitution Principle IV)

- **Decision**: Three migrations, in this order: (1) create `doctor_details` and backfill every
  existing Doctor's `specialty` into it from `users.specialty`; (2) drop the now-redundant
  `users.specialty` column, as its own migration; (3) create `patient_details` (no backfill, order
  relative to migration 1/2 doesn't matter functionally, but it's sequenced last here since it's the
  newest, unrelated addition).
- **Rationale**: Constitution Principle IV requires destructive changes to "ship behind an explicit,
  documented multi-step migration plan" — combining "copy the data" and "delete the source column"
  into a single migration would remove the natural checkpoint between them (if the backfill migration
  had a problem, the old column would still be there to recover from; once the drop migration also
  runs, that's no longer true). Splitting them into two separate, forward-only Flyway migrations
  gives that checkpoint, even though both ship in the same feature/release.
- **Alternatives considered**: One combined migration (create + backfill + drop) — rejected as not
  meeting Principle IV's explicit multi-step requirement for destructive changes; leaving
  `users.specialty` in place indefinitely (never dropping it) alongside the new table — rejected as
  leaving two sources of truth for the same fact, which is exactly the kind of divergence risk a
  schema-governance principle exists to prevent.

## 6. Conditional requiredness stays in the service layer

- **Decision**: `specialty` is required only when the caller's role is `DOCTOR`;
  `insuranceName`/`groupId`/`memberId` are always optional for a Patient, never required. Both
  checks live in `ProfileService`, not as request-DTO-level annotations, since specialty's
  requiredness depends on the caller's role (not the request shape alone), and the insurance fields
  simply have no requiredness to enforce at all.
- **Rationale**: Matches Constitution Principle II ("business logic MUST NOT live in controllers")
  and is the only way to express "required for this role, absent for every other role" with one
  shared request DTO.
- **Alternatives considered**: Separate per-role endpoints — rejected as needless duplication of the
  shared-field handling for a couple of conditional checks.

## 7. Frontend: one shared `ProfileService` + one `EditProfileComponent`, two role-conditional sections

- **Decision**: `shared/profile/profile.service.ts` owns `getMyProfile()`/`updateMyProfile()`.
  `core/edit-profile/edit-profile.component.ts` renders the common fields for every role, a
  specialty field only for `role === 'DOCTOR'`, and the three insurance fields only for
  `role === 'PATIENT'` — both conditions checked the same way `add-doctor-dialog` already checks
  role-specific rendering elsewhere in this app.
- **Rationale**: Direct application of Constitution Principle III; no new pattern introduced.
- **Alternatives considered**: A generic, config-driven form renderer — rejected for the same
  reasons as research.md #2's backend equivalent.

## 8. Reusing `AddressFormComponent`/`AddressDto` as-is

- **Decision**: Unchanged from the first planning pass — the Edit Profile page embeds
  `<app-address-form>`; the backend reuses `AddressDto` exactly as `ClinicSettingsComponent`'s
  profile form and its backend counterpart already do.
- **Rationale**: Already a shared, proven value object on both sides of the stack.
- **Alternatives considered**: None.
