# Phase 0 Research: Clinic Hours, Doctor Availability & Appointment Scheduling

## 1. How does a Patient see which doctors they can book, without over-exposing doctor data?

**Decision**: A new endpoint, `GET /clinics/{clinicId}/doctors/bookable`, authorized for a Patient
associated with that clinic (or a Clinic Admin of it), returning a new minimal
`DoctorSummaryResponse` (`id`, `firstName`, `lastName`, `specialty` only) — not the existing
Clinic-Admin-only `GET /clinics/{clinicId}/doctors` endpoint (Feature 001), which stays untouched
and keeps returning the full `UserResponse` (including address and date of birth).

**Rationale**: FR-018 only needs "First Last - Specialty" per doctor for the booking dropdown — a
Patient has no legitimate need to see a doctor's home address or date of birth, and this project's
own established convention (the appointment-scheduler-auth-response-scope precedent: keep a
response minimal for its actual consumer, put more detailed data behind a separate, purpose-built
endpoint) argues directly against widening the existing admin-facing endpoint's exposure or its
authorization to a new caller. A second, narrower endpoint keeps both the existing Clinic-Admin
contract (Constitution Principle II — no unreviewed change to it) and the new Patient-facing one
each proportionate to their own caller.

**Alternatives considered**: Widening `GET /clinics/{clinicId}/doctors`'s authorization to accept a
Patient (with the full `UserResponse` shape) was rejected — over-exposes PII to a Patient with no
need for it. Branching the same endpoint's response shape by caller role was also rejected — it
would make one endpoint's contract depend on who's asking, which is harder to document and test than
two small, single-purpose endpoints.

## 2. How are a doctor's available booking start times computed for a given date and duration?

**Decision**: Computed on-the-fly per request (`AppointmentAvailabilityService`), not
pre-materialized or cached: start from the clinic's working-hours window for that date's day of
week (empty if non-working); subtract every `DoctorLeave` window for that doctor on that date (empty
result entirely if any is full-day); subtract every other `SCHEDULED` `Appointment`'s occupied range
for that doctor on that date; then, over what remains, offer every 30-minute-aligned start time
where the requested duration (30 or 60 minutes) fits entirely inside one remaining free interval.

**Rationale**: FR-019's rule is exactly an interval-subtraction problem, and the data volumes behind
it are small (at most a handful of leave entries and appointments for one doctor on one date) — this
is well within what a single request can compute directly against the database with a few indexed
queries, with no staleness risk (a cached/pre-computed slot table would need active invalidation on
every leave, cancellation, or booking, which is exactly the kind of complexity Constitution
Principle VI says not to add before it's actually needed).

**Alternatives considered**: A pre-computed `available_slots` table, refreshed whenever leave or
appointments change, was considered and rejected — it duplicates data already fully derivable from
`clinic_working_hours` + `doctor_leaves` + `appointments`, and introduces a real staleness/
invalidation-bug surface for no measurable benefit at this scale.

## 3. How is double-booking prevented, and does the same mechanism apply to leave overlaps?

**Decision**: Two different mechanisms for two different risk profiles:
- **Appointments** (booking): a new `appointment_slots` table, one row per 30-minute unit an
  appointment occupies (1 row for a 30-minute appointment, 2 for a 60-minute one), with
  `UNIQUE (doctor_id, appointment_date, slot_start_time)`. Booking inserts the appointment and its
  slot row(s) in one `@Transactional` method; the service also does an upfront availability check
  first (research.md #2) for a clear error message on the common path, exactly mirroring this
  codebase's existing pattern for email/Registered-ID uniqueness (an upfront `existsBy...` check,
  backed by a real database constraint as the actual concurrency guarantee, with
  `GlobalExceptionHandler`'s existing `DataIntegrityViolationException` handler as the race-safety
  net — FR-020/SC-003).
- **Leave** (a doctor adding their own leave): a plain application-level overlap check in
  `DoctorLeaveService` (query the doctor's existing leave rows for that date, check for a
  time-range overlap in Java) — no new `UNIQUE` constraint.

**Rationale**: Booking genuinely has concurrent-actor stakes — two different Patients can submit a
booking for the same doctor/time within milliseconds of each other, so only a database-level
constraint (not an app-level check, which has a race window between its read and the later write)
actually guarantees FR-020/SC-003. A 30-minute-unit occupancy table expresses "no two appointments
of possibly-different durations may overlap" as a plain SQL `UNIQUE` index — no Postgres
range-type/exclusion-constraint extension is needed, keeping the schema in the same idiom as every
other constraint already in this database (`uk_clinics_registered_id`, `uk_users_email`,
`uk_clinic_patient`). Leave, by contrast, is edited by exactly one actor (the leave's own doctor) —
there is no second concurrent actor who could race a leave submission, so the upfront check alone is
already a full guarantee; adding a second `UNIQUE`-constraint mechanism for a case with no actual
concurrency risk would be complexity beyond what the risk requires (Constitution Principle VI).

**Alternatives considered**: A Postgres `EXCLUDE USING gist` constraint over a `tstzrange` column
(the "textbook" way to prevent overlapping ranges in Postgres) was considered for appointments, but
rejected — it requires enabling the `btree_gist` extension, a new operational dependency this
project has never needed before, for a problem the simpler `UNIQUE`-on-quantized-slots approach
already fully solves given that every appointment's duration is one of exactly two fixed values (30
or 60 minutes, both multiples of the 30-minute grid). Applying the same `UNIQUE`-constraint approach
to leave (a "leave_slots" table) was considered for symmetry but rejected as unneeded — see
Rationale above.

## 4. How does appointment cancellation notify the Patient by email?

**Decision**: A new `AppointmentCancellationEmailService`, structured identically to the existing
`WelcomeEmailService` (Feature 001): builds a `SimpleMailMessage` via the already-configured
`JavaMailSender`, and on send failure logs a warning rather than propagating — cancellation still
takes effect even if the email doesn't send, the same best-effort guarantee `WelcomeEmailService`
already gives account creation (FR-020a's precedent, applied here to FR-024).

**Rationale**: This is the second best-effort transactional email this application sends,
structurally identical to the first (recipient, subject, body, best-effort send). Following the
exact existing pattern is both the least-surprising choice and requires no new
infrastructure — `spring.mail` is already configured.

**Alternatives considered**: A single shared, generic `EmailService` with a template parameter was
considered now that there are two use cases, but rejected for the same reason Feature 006 rejected
merging its onboarding dialog with Feature 005's — two occurrences with different content don't yet
justify a shared abstraction's parameterization overhead (Constitution Principle VI); each service
stays small, obvious, and independently readable.

## 5. Where do the new screens live in navigation — new links, or existing placeholders?

**Decision**: Reuse Feature 003's existing "not yet available" placeholders: the Clinic Admin's and
Doctor's existing "Appointments" title-bar link becomes the real cancel/complete screen (User Story
4), and the Patient's existing "Schedule appointment" link becomes the booking flow (User Story 2).
Only two genuinely new links are added: "Clinic settings" (Clinic Admin) and "My schedule" (Doctor).

**Rationale**: Feature 003 explicitly reserved these three links for exactly this eventual content
("Upcoming-appointments content ... is deferred until the Appointments feature exists" — Feature
003's own Assumptions) — this is that feature. Building new functionality into an already-reserved,
already-nav-visible placeholder is strictly less surface than adding new links for the same
underlying purpose. This also lets this feature directly reuse Feature 003/005's proven
multiple-`canMatch`-entries-per-path routing pattern for `appointments` (one path, one `canMatch`
per role — `SYSTEM_ADMIN`'s `home` already does this three ways, `DOCTOR`/`CLINIC_ADMIN` `home` a
fourth), which only became fully reliable after Feature 005 fixed `roleGuard` to return `false`
instead of a `UrlTree` on mismatch (a bug that specifically broke this exact multi-entry pattern).

**Alternatives considered**: Adding brand-new links (e.g., "My appointments" for Doctor, "Book
appointment" for Patient) alongside the existing placeholders was considered but rejected — it would
leave the Feature-003-reserved placeholders permanently orphaned and double the nav surface for the
same functionality, with no benefit.

## 6. How does a Clinic Admin edit their clinic's name/address, given `Clinic` currently has no setters?

**Decision**: Add narrow, purpose-specific `setName(String)` and `setAddress(Address)` methods to
the `Clinic` entity. `registeredId` gets no setter at all — its immutability (FR-003) is enforced
structurally, not just by omitting it from a request DTO.

**Rationale**: This directly mirrors the only existing precedent for mutating an otherwise
constructor-only entity in this codebase: `User.setPasswordHash(String)`, added specifically (and
only) for Feature 001's change-password capability, while every other `User` field stays
construction-only. Following that same narrow-setter-per-actual-need pattern is more consistent than
either making `Clinic` broadly mutable (setters for fields nothing needs to change) or reaching for
a different mutation mechanism (e.g., a builder or a replace-the-whole-row approach) that the
codebase doesn't otherwise use.

**Alternatives considered**: A `withName()`/`withAddress()` immutable-copy style (returning a new
`Clinic` instance) was considered but rejected — it doesn't fit how JPA-managed, `@Transactional`
mutation already works elsewhere in this codebase (`AuthService.changePassword` mutates the managed
`User` in place and relies on the persistence context's dirty-checking flush, not a
replace-and-re-save).

## 7. How does the doctor's leave/appointment-conflict decision (Question 1) work as an API interaction?

**Decision**: One endpoint, `POST /me/leaves`, called up to twice for the same leave attempt. The
first call (`LeaveRequest` without `confirmCancelConflicts`, or with it `false`) either succeeds
immediately (`201`, no conflicts) or fails with `409` and a `LeaveConflictResponse` body listing
every conflicting `SCHEDULED` appointment (patient name, date, time). If the doctor chooses to
proceed, the frontend resubmits the identical `LeaveRequest` with `confirmCancelConflicts: true`,
which this time cancels every conflicting appointment (FR-023/FR-024) and creates the leave in one
transaction, returning `201`.

**Rationale**: This keeps the interaction fully stateless and REST-idiomatic — no server-side
"pending leave" entity or session state needs to be created, tracked, and cleaned up just to bridge
two clicks in a pop-up; the client already has everything needed (the original form values) to
resubmit with one added flag once the doctor decides. This mirrors how the frontend's own
`AddDoctorDialogComponent`/`AddPatientDialogComponent` (Features 005/006) already hold their form
state client-side across a multi-step pop-up without any corresponding server-side staging state.

**Alternatives considered**: A separate `POST /me/leaves/{draftId}/confirm` endpoint backed by a
short-lived "draft leave" row was considered but rejected as unnecessary server-side state for a
same-session, same-form two-click confirmation the client can trivially replay itself.

## 8. When is a clinic's default working-hours row-set actually created?

**Decision**: Inside `ClinicService.onboardClinic()`'s existing `@Transactional` method, immediately
after the `Clinic` row is saved — seven `ClinicWorkingHours` rows (Mon–Fri open 08:00–17:00,
Sat/Sun closed) are inserted in the same transaction as the clinic and its first Clinic Admin.

**Rationale**: FR-002 requires the default to exist "with no additional action required" the moment
a clinic exists — and the requester's own description says so explicitly ("This database entry can
be added at the time of clinic creation itself"). Doing it in the same transaction as clinic
creation gives the same atomicity guarantee Feature 001 already established for
"clinic + first Clinic Admin" (FR-016: both or neither) — extending it to "clinic + first Clinic
Admin + default hours: all or none."

**Alternatives considered**: A Flyway-migration-time seed was rejected — it can only seed rows for
clinics that already exist at migration time, not clinics onboarded afterward, which is every
clinic in this application. Lazily creating the default row-set the first time a Clinic Admin opens
the working-hours screen was also considered but rejected — it would leave a newly onboarded
clinic's hours (needed immediately by the slot-computation logic, research.md #2) undefined until a
human happens to visit a settings screen, which is both a worse user experience and directly
contradicts the requester's explicit instruction.
