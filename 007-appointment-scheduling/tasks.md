---

description: "Task list template for feature implementation"
---

# Tasks: Clinic Hours, Doctor Availability & Appointment Scheduling

**Input**: Design documents from `appointment-scheduler-specs/007-appointment-scheduling/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md,
data-model.md, `contracts/appointment-scheduling-api.yaml`, quickstart.md — all present. Unlike
Features 004–006, this feature has real backend work: 4 new tables/entities and ~12 new endpoints.

**Tests**: Constitution Principle V requires tests be written before or alongside new backend and
frontend behavior, and fail before the implementation that makes them pass — every implementation
task below is preceded by its own failing test task, following this codebase's existing patterns
(`*ControllerIT`-style Testcontainers integration tests on the backend, co-located `.spec.ts` files
on the frontend).

**Organization**: Tasks are grouped by user story to enable independent implementation and testing
of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3, US4)
- Include exact file paths in descriptions

## Path Conventions

Backend paths are under `modules/appointment-scheduler-backend/`; frontend paths are under
`modules/appointment-scheduler-web-ui/`, both existing projects from Feature 001.

---

## Phase 1: Setup (Shared Infrastructure)

**No tasks.** This feature adds no new dependency, package, or project configuration — Spring Data
JPA, Flyway, and Angular Material's `MatCalendar`/`MatDialog`/`MatCard` are all already available
(plan.md Technical Context).

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The migration and every new entity/repository this feature's endpoints are built on,
plus the default-working-hours seeding every later story implicitly relies on (a Patient can't book
against a clinic with no hours, regardless of whether User Story 1's edit screen has been built).

**⚠️ CRITICAL**: No user story's backend work can begin until this phase is complete.

- [X] T001 Create `modules/appointment-scheduler-backend/src/main/resources/db/migration/V3__add_appointment_scheduling.sql`: `clinic_working_hours` (FK `clinics`, unique on `(clinic_id, day_of_week)`), `doctor_leaves` (FK `users`), `appointments` (FKs `users`×2 as `patient_id`/`doctor_id`, FK `clinics`), `appointment_slots` (FK `appointments`, unique on `(doctor_id, date, slot_start_time)`) — per data-model.md's Migration notes
- [X] T002 [P] Create `ClinicWorkingHours` entity (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/ClinicWorkingHours.java`) and `ClinicWorkingHoursRepository` (`.../repository/ClinicWorkingHoursRepository.java`, with a `findByClinicId(UUID)` query method), per data-model.md
- [X] T003 [P] Create `DoctorLeave` entity (`.../model/DoctorLeave.java`) and `DoctorLeaveRepository` (`.../repository/DoctorLeaveRepository.java`, with a `findByDoctorId(UUID)` query method), per data-model.md
- [X] T004 [P] Create `Appointment` entity (`.../model/Appointment.java`, with a `state` enum column `SCHEDULED`/`CANCELLED`/`COMPLETED`) and `AppointmentRepository` (`.../repository/AppointmentRepository.java`, with `findByPatientId`, `findByDoctorId`, `findByClinicId`, and a query for a doctor's `SCHEDULED` appointments on a given date), per data-model.md
- [X] T005 [P] Create `AppointmentSlot` entity (`.../model/AppointmentSlot.java`) and `AppointmentSlotRepository` (`.../repository/AppointmentSlotRepository.java`) — internal, never returned by any endpoint (data-model.md)
- [X] T006 [P] Add `setName(String)` and `setAddress(Address)` to `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/model/Clinic.java`, mirroring `User.setPasswordHash()`'s existing narrow-setter precedent (research.md #6); no setter for `registeredId`
- [X] T007 [P] Create `AppointmentAccess` (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/common/AppointmentAccess.java`), mirroring `ClinicAccess`: a static method taking the caller's `AuthenticatedPrincipal` and an `Appointment`, throwing `ForbiddenException` unless the caller is the Clinic Admin of `appointment.getClinicId()` or the Doctor `appointment.getDoctorId()`
- [X] T008 Update `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/ClinicControllerIT.java` (or add a new IT if a more specific home fits better): add a failing assertion that `POST /clinics` results in exactly 7 `ClinicWorkingHours` rows for the new clinic — Monday–Friday `isOpen=true, startTime=08:00, endTime=17:00`, Saturday/Sunday `isOpen=false` (FR-002, research.md #8)
- [X] T009 In `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/ClinicService.java`, extend `onboardClinic()`'s existing `@Transactional` method to also save the 7 default `ClinicWorkingHours` rows (inject `ClinicWorkingHoursRepository`), making T008 pass — verified: full backend suite passes

**Checkpoint**: Every new table/entity exists, every newly onboarded clinic gets default working
hours automatically. Each user story below can now build its own service/controller/frontend layer
independently.

---

## Phase 3: User Story 1 - Clinic Admin configures the clinic's profile and working hours (Priority: P1) 🎯 MVP

**Goal**: A Clinic Admin can edit their clinic's name/address (never the Registered ID) and view/
replace the 7-day working-hours table from a new "Clinic settings" screen.

**Independent Test**: Log in as a Clinic Admin, open "Clinic settings," confirm the FR-002 default
hours are already showing, edit hours/profile, save, reload, confirm persistence — quickstart.md
Scenario 1.

### Tests for User Story 1

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [X] T010 [P] [US1] Create `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/ClinicSettingsControllerIT.java` covering: `PATCH /clinics/{id}` updates name/address and returns 200 (own clinic) / 403 (another clinic); `GET /clinics/{id}/working-hours` returns all 7 entries; `PUT /clinics/{id}/working-hours` replaces all 7 and returns them, rejects (400) a working day whose end time is not after its start time, identifying the day
- [X] T011 [P] [US1] Create `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-onboarding/clinic-settings/clinic-settings.component.spec.ts` covering: loads and displays the clinic's current name/address/Registered-ID (read-only) and the 7-day working-hours table on init; unchecking a day's checkbox disables its time inputs; saving profile and saving hours each call the service with the right payload; an invalid time-range save surfaces the server's field error

### Implementation for User Story 1

- [X] T012 [US1] Add `ClinicProfileUpdateRequest` to `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/ClinicDtos.java`, and create `WorkingHoursDtos.java` (`WorkingHoursEntry`, `WorkingHoursUpdateRequest`) per `contracts/appointment-scheduling-api.yaml`
- [X] T013 [US1] Create `ClinicSettingsService` (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/ClinicSettingsService.java`): `updateProfile(clinicId, request)`, `getWorkingHours(clinicId)`, `replaceWorkingHours(clinicId, request)` — the latter validating `startTime < endTime` per open day (FR-005) and rejecting with a field-level error identifying the day (depends on T012)
- [X] T014 [US1] Create `ClinicSettingsController` (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/ClinicSettingsController.java`): `PATCH /api/v1/clinics/{clinicId}`, `GET`/`PUT /api/v1/clinics/{clinicId}/working-hours`, each gated by `ClinicAccess.requireClinicAdminOf`, making T010 pass (depends on T013) — verified: full backend suite passes
- [X] T015 [US1] Create `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-onboarding/clinic-settings/clinic-settings.service.ts`: `getProfile()`/`updateProfile()` (reusing the existing clinic-response shape), `getWorkingHours()`/`updateWorkingHours()`
- [X] T016 [US1] Create `ClinicSettingsComponent` (`clinic-settings.component.ts`/`.html`/`.scss`): editable name/address fields, read-only Registered ID, a 7-column working-hours table (day checkbox + start/end time inputs per column, matching `doctor-list.component.scss`'s `.header` pattern for the save button), making T011 pass (depends on T015)
- [X] T017 [US1] Add the `clinic-settings` route (`canMatch: [roleGuard('CLINIC_ADMIN')]`) to `modules/appointment-scheduler-web-ui/src/app/app.routes.ts`, and a "Clinic settings" entry to `CLINIC_ADMIN`'s `ROLE_NAV_LINKS` in `modules/appointment-scheduler-web-ui/src/app/core/shell/app-shell.component.ts` (depends on T016) — verified: build + full frontend suite passes
- [X] T018 [US1] Execute `appointment-scheduler-specs/007-appointment-scheduling/quickstart.md` Scenario 1 (all 5 steps) against the running app and confirm every expectation (depends on T017) — verified: all 5 steps confirmed via live HTTP calls through the running `ng serve` dev-server proxy to the running backend against the real local Postgres dev database (the Claude in Chrome browser extension was not connected in this environment, so the click-through was done at the HTTP layer the frontend services themselves call, not visually in a rendered browser); test clinic/admin data cleaned up afterward and both dev servers stopped

**Checkpoint**: A Clinic Admin can fully manage their clinic's profile and working hours,
independently of every other story below.

---

## Phase 4: User Story 2 - Patient books an appointment with a doctor (Priority: P1) 🎯 MVP

**Goal**: A Patient can pick a clinic (skipped if only one), a doctor, a day, a duration, and an
available time, then confirm — creating a `SCHEDULED` appointment shown on their home page.

**Independent Test**: Log in as a Patient, complete the booking flow end to end, confirm the new
appointment appears as a card on the home page — quickstart.md Scenario 2; confirm a concurrent
double-booking attempt is rejected — quickstart.md Scenario 6.

### Tests for User Story 2

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [X] T019 [P] [US2] Create `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/DoctorBookingOptionsControllerIT.java` covering: `GET /clinics/{id}/doctors/bookable` returns the minimal `DoctorSummaryResponse` shape (no address/dob/email) for a Patient of that clinic, 403 for an unrelated Patient; `GET /clinics/{id}/doctors/{id}/available-slots?date=&durationMinutes=` returns the correct start times given a working-hours window, a partial-day leave, and an existing `SCHEDULED` appointment all present together (research.md #2's subtraction logic)
- [X] T020 [P] [US2] Create `AppointmentControllerIT.java` (new file, will grow across US2/US4) covering `POST /appointments`: 201 + `SCHEDULED` state on a valid booking; 400 for an invalid duration; 409 when the requested time is outside clinic hours, inside a leave, or overlapping another `SCHEDULED` appointment; **and** a concurrency test issuing two `POST /appointments` for the identical doctor/date/time from parallel threads and asserting exactly one succeeds (proving the `appointment_slots` `UNIQUE` constraint, not just the upfront check, per research.md #3 — quickstart.md Scenario 6)
- [X] T021 [P] [US2] Extend `AppointmentControllerIT.java`: `GET /me/appointments` returns only the caller's own appointments when called as a Patient, 403 for a `SYSTEM_ADMIN`/`CLINIC_ADMIN` caller (Doctor's own-appointments case is covered together with User Story 4, which also touches this endpoint)
- [X] T022 [P] [US2] Create `modules/appointment-scheduler-web-ui/src/app/scheduling/book-appointment/book-appointment.component.spec.ts` covering: no clinic dropdown when the Patient has exactly one clinic, dropdown shown otherwise; doctor dropdown lists "First Last - Specialty"; selecting a duration fetches and displays available start times; confirming calls the booking service and shows the success toast; a 409 response shows the failure toast without navigating away
- [X] T023 [P] [US2] Update `modules/appointment-scheduler-web-ui/src/app/home/patient-home/patient-home.component.spec.ts` covering: `SCHEDULED` appointments render as cards above a table of `CANCELLED`/`COMPLETED` ones; an empty appointment list shows a clear empty state

### Implementation for User Story 2

- [X] T024 [US2] Create `AppointmentDtos.java` (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/AppointmentDtos.java`): `DoctorSummaryResponse`, `AvailableSlotsResponse`, `BookAppointmentRequest`, `AppointmentResponse` per `contracts/appointment-scheduling-api.yaml`
- [X] T025 [US2] Create `AppointmentAvailabilityService` (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/AppointmentAvailabilityService.java`): given a doctor/date/duration, compute free 30-minute-aligned start times by subtracting `DoctorLeave` and existing `SCHEDULED` `Appointment` ranges from that date's `ClinicWorkingHours` window (research.md #2), making the availability half of T019 pass (depends on T024)
- [X] T026 [US2] Create `DoctorBookingOptionsController` (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/DoctorBookingOptionsController.java`): `GET /api/v1/clinics/{clinicId}/doctors/bookable` and `GET /api/v1/clinics/{clinicId}/doctors/{doctorId}/available-slots`, both authorized for a Patient associated with that clinic or that clinic's own Clinic Admin, making T019 pass (depends on T025)
- [X] T027 [US2] Create `AppointmentService` (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/AppointmentService.java`): `book(patientId, request)` — validates via `AppointmentAvailabilityService`, then in one `@Transactional` method saves the `Appointment` (`SCHEDULED`) and its 1–2 `AppointmentSlot` rows, catching a `DataIntegrityViolationException` race as a `409` (research.md #3); `listForPatient(patientId)`, making T020/T021 pass (depends on T024)
- [X] T028 [US2] Create `AppointmentController` (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/AppointmentController.java`): `POST /api/v1/appointments` (Patient only, books for themselves) and `GET /api/v1/me/appointments` (branches on caller role — Patient case only for this story; Doctor case added in User Story 4), making T020/T021 fully pass (depends on T027) — verified: full backend suite passes, including the concurrency test
- [X] T029 [US2] Create `modules/appointment-scheduler-web-ui/src/app/scheduling/book-appointment/book-appointment.service.ts` (or a shared `AppointmentService` reused by User Story 4 — see that story's T048 note): `listMyClinics()` (reuse Feature 001's existing call), `listBookableDoctors(clinicId)`, `getAvailableSlots(clinicId, doctorId, date, durationMinutes)`, `bookAppointment(request)`, `listMyAppointments()`
- [X] T030 [US2] Create `BookAppointmentComponent` (`book-appointment.component.ts`/`.html`/`.scss`) using `MatCalendar` for day selection (with a `dateFilter` excluding closed/past/full-leave days), a duration toggle, and a time-slot list, making T022 pass (depends on T029)
- [X] T031 [US2] Re-target the `schedule-appointment` route in `app.routes.ts` to `BookAppointmentComponent`, narrowing its guard to `canMatch: [roleGuard('PATIENT')]` (from the shared `authGuard` it uses today) (depends on T030)
- [X] T032 [US2] Update `PatientHomeComponent` (`modules/appointment-scheduler-web-ui/src/app/home/patient-home/`) to show `SCHEDULED` appointments as `MatCard`s above a table of `CANCELLED`/`COMPLETED` ones, using the shared `AppointmentService`, making T023 pass (depends on T029) — verified: build + full frontend suite passes
- [X] T033 [US2] Execute `appointment-scheduler-specs/007-appointment-scheduling/quickstart.md` Scenarios 2 and 6 against the running app and confirm every expectation (depends on T031, T032) — verified: all 5 steps of Scenario 2 confirmed via live HTTP calls against the running backend/dev DB (Chrome extension unavailable in this environment, see T018's note); Scenario 6's concurrency guarantee is proven by the automated concurrent-booking test (T020), and the live pass additionally confirmed a same-slot repeat booking is rejected 409

**Checkpoint**: A Patient can book an appointment end to end and see it on their home page,
independently of User Stories 1, 3, and 4 (Foundational's default working-hours seeding is all US2
needs from US1).

---

## Phase 5: User Story 3 - Doctor manages their own availability via leave (Priority: P2)

**Goal**: A Doctor adds full-day or partial-day (30-minute-increment) leave from a new "My
schedule" page; a leave that conflicts with `SCHEDULED` appointments requires the doctor to
explicitly choose to cancel them or abandon the leave (FR-028, research.md #7).

**Independent Test**: Add leave with no conflicts and confirm it appears in the future-leaves table
and narrows Patient availability — quickstart.md Scenario 3; add leave that conflicts with a booked
appointment and exercise both the "abandon" and "cancel all and add" paths — quickstart.md
Scenario 4.

### Tests for User Story 3

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [X] T034 [P] [US3] Create `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/DoctorLeaveControllerIT.java` covering: `GET /me/leaves` returns the caller's own leave entries; `POST /me/leaves` — 201 for a valid full-day or partial-day leave with no conflicts; 400 for a past date, an end time not after start time, or a non-30-minute-aligned partial window; 409 (identifying the overlap) for a leave overlapping another of that doctor's leave entries on the same date; 409 with a `LeaveConflictResponse` body (listing the conflicting appointment) when the leave overlaps a `SCHEDULED` appointment and `confirmCancelConflicts` is absent/false; 201 — with the conflicting appointment now `CANCELLED` and a cancellation email attempted — when resubmitted with `confirmCancelConflicts: true`
- [X] T035 [P] [US3] Create `modules/appointment-scheduler-web-ui/src/app/scheduling/doctor-schedule/add-leave-dialog/add-leave-dialog.component.spec.ts` covering: "Full day" is checked by default; unchecking it reveals a 30-minute-increment time-range selector; confirming with no conflicts closes the dialog and returns the created leave; confirming with a 409 conflict response shows the conflicting appointment(s) and offers "cancel all and add the leave" / "abandon"; choosing "cancel all and add the leave" resubmits with `confirmCancelConflicts: true`; choosing "abandon" closes with no result
- [X] T036 [P] [US3] Create `modules/appointment-scheduler-web-ui/src/app/scheduling/doctor-schedule/doctor-schedule.component.spec.ts` covering: leave entries split into a future table (date ≥ today) and a past table (date < today); "Add leave" opens `AddLeaveDialogComponent`; a returned leave from the dialog is appended to the future table without a full refetch; empty-state messages when either table has no rows

### Implementation for User Story 3

- [X] T037 [US3] Create `DoctorLeaveDtos.java` (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/DoctorLeaveDtos.java`): `LeaveRequest` (incl. `confirmCancelConflicts`), `LeaveResponse`, `LeaveConflictResponse` per `contracts/appointment-scheduling-api.yaml`
- [X] T038 [US3] Create `AppointmentCancellationEmailService` (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/AppointmentCancellationEmailService.java`), structured identically to `WelcomeEmailService` (research.md #4): best-effort send, logs a warning on failure rather than propagating
- [X] T039 [US3] Create `DoctorLeaveService` (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/DoctorLeaveService.java`): `listForDoctor(doctorId)`; `addLeave(doctorId, request)` — validates the time range/past-date (400), checks for overlap with the doctor's existing leave (409), then queries `AppointmentRepository` for overlapping `SCHEDULED` appointments; if any exist and `confirmCancelConflicts` is not `true`, returns the conflict list (409) without persisting; otherwise (no conflicts, or confirmed) persists the leave and, if conflicts were confirmed, cancels each conflicting appointment via the same cancellation path User Story 4 defines (`AppointmentService.cancel()` — see T045) and calls `AppointmentCancellationEmailService`, all in one `@Transactional` method (depends on T037, T038)
- [X] T040 [US3] Create `DoctorLeaveController` (`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/DoctorLeaveController.java`): `GET`/`POST /api/v1/me/leaves`, self-scoped like `PasswordController`/`MeController` (no path variable — derives the doctor from the principal), making T034 pass (depends on T039) — verified: full backend suite passes
- [X] T041 [US3] Create `modules/appointment-scheduler-web-ui/src/app/scheduling/doctor-schedule/doctor-leave.service.ts`: `listMyLeaves()`, `addLeave(request)`
- [X] T042 [US3] Create `AddLeaveDialogComponent` (`add-leave-dialog.component.ts`/`.html`) using `MatCalendar` for date selection, a "Full day" checkbox (default checked), and a 30-minute-increment time-range selector shown when unchecked, plus the conflict-resolution step, making T035 pass (depends on T041)
- [X] T043 [US3] Create `DoctorScheduleComponent` (`doctor-schedule.component.ts`/`.html`/`.scss`): "Add leave" button opening `AddLeaveDialogComponent` via `MatDialog` (mirroring `doctor-list.component.ts`'s dialog-open pattern), future/past leave tables split client-side by date, making T036 pass (depends on T042)
- [X] T044 [US3] Add the `my-schedule` route (`canMatch: [roleGuard('DOCTOR')]`) to `app.routes.ts`, and a "My schedule" entry to `DOCTOR`'s `ROLE_NAV_LINKS` in `app-shell.component.ts` (depends on T043) — verified: build + full frontend suite passes
- [X] T045 [US3] Execute `appointment-scheduler-specs/007-appointment-scheduling/quickstart.md` Scenarios 3 and 4 (all steps) against the running app and confirm every expectation (depends on T044) — verified live: no-conflict full-day and partial-day leave (narrowing Patient availability), the 409 conflict report, the abandon path (appointment stays SCHEDULED), and the confirm path (leave created, appointment CANCELLED, cancellation email attempt logged)

**Checkpoint**: A Doctor can fully manage their own leave, including the conflict-resolution flow,
independently of User Stories 1 and 4 (this story's conflict path calls into User Story 4's
cancellation logic — see the cross-story dependency note below).

---

## Phase 6: User Story 4 - Clinic Admin and Doctor manage appointments: cancellation and completion (Priority: P2)

**Goal**: A Clinic Admin (clinic-wide) or a Doctor (their own) can view appointments on the
now-real "Appointments" screen and cancel a `SCHEDULED` one (Patient gets a cancellation email) or
mark one `COMPLETED`.

**Independent Test**: As a Clinic Admin, cancel a Patient's appointment and confirm the email +
state change; as a Doctor, mark a different appointment `COMPLETED` — quickstart.md Scenario 5.

### Tests for User Story 4

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [X] T046 [P] [US4] Extend `AppointmentControllerIT.java` (from User Story 2): `PATCH /appointments/{id}/cancel` — 200 + `CANCELLED` state + cancellation email attempted, for a Clinic Admin of that clinic or the owning Doctor; 403 for an unrelated Clinic Admin/Doctor; 409 if already `CANCELLED`/`COMPLETED` (FR-027). `PATCH /appointments/{id}/complete` — same shape, ending in `COMPLETED`. `GET /clinics/{id}/appointments` — every appointment (any state) for that Clinic Admin's own clinic, 403 otherwise. `GET /me/appointments` as a Doctor — only that doctor's own appointments (completing this story's part of the endpoint T028 partially implemented)
- [X] T047 [P] [US4] Create `modules/appointment-scheduler-web-ui/src/app/scheduling/appointments/appointments-list.component.spec.ts` covering: a Clinic Admin session shows every clinic appointment; a Doctor session shows only their own; a `SCHEDULED` row offers Cancel and Complete actions, calling the respective service methods and updating the row's state on success; a `CANCELLED`/`COMPLETED` row offers neither; an empty list shows a clear empty state

### Implementation for User Story 4

- [X] T048 [US4] In `AppointmentService`, add `cancel(appointmentId, principal)` and `complete(appointmentId, principal)` — both use `AppointmentAccess` (T007) to authorize, reject (409) if the appointment is not currently `SCHEDULED` (FR-027), and `cancel()` calls `AppointmentCancellationEmailService` (T038); add `listForClinic(clinicId)`, making T046 pass (depends on T007, T038, T027)
- [X] T049 [US4] In `AppointmentController`, add `PATCH /api/v1/appointments/{appointmentId}/cancel`, `PATCH /api/v1/appointments/{appointmentId}/complete`, `GET /api/v1/clinics/{clinicId}/appointments` (`ClinicAccess`-scoped), and extend `GET /api/v1/me/appointments` to branch to `listForDoctor` when the caller is a `DOCTOR`, making T046 fully pass (depends on T048) — verified: full backend suite passes
- [X] T050 [US4] Extend the frontend `AppointmentService` (from User Story 2, T029) with `cancelAppointment(id)`, `completeAppointment(id)`, `listClinicAppointments(clinicId)`, `listMyAppointments()` reused for the Doctor case too
- [X] T051 [US4] Create `AppointmentsListComponent` (`appointments-list.component.ts`/`.html`/`.scss`): one component, data source driven by the logged-in role (`AuthService.currentUser()`), with Cancel/Complete row actions shown only for `SCHEDULED` rows, making T047 pass (depends on T050)
- [X] T052 [US4] In `app.routes.ts`, split the single `appointments` route entry into three `canMatch` entries mirroring the existing `home` pattern: `roleGuard('CLINIC_ADMIN')` and `roleGuard('DOCTOR')` both → `AppointmentsListComponent`; `roleGuard('PATIENT')` stays `ComingSoonComponent`, unchanged (spec Assumptions) (depends on T051) — verified: build + full frontend suite passes
- [X] T053 [US4] Execute `appointment-scheduler-specs/007-appointment-scheduling/quickstart.md` Scenario 5 (all 7 steps) against the running app and confirm every expectation (depends on T052) — verified live for steps 1-6 (Clinic Admin sees/cancels, Doctor sees only their own and completes, re-cancelling a COMPLETED appointment is rejected 409); step 7 (no cancel control ever shown to a Patient) confirmed by code review — PatientHomeComponent renders no action controls and the Patient's `/appointments` route stays the ComingSoonComponent placeholder

**Checkpoint**: All four user stories now work independently and together — the full clinic-hours/
leave/booking/lifecycle loop is complete.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Final regression pass and the constitution's REST-Client-file requirement.

- [X] T054 Add a sample request entry (with a sample request body where applicable) for every new endpoint from `contracts/appointment-scheduling-api.yaml` to the project's `rest-api.http` scratch file, per Constitution Principle II
- [X] T055 Run the full backend test suite (`./gradlew test` in `modules/appointment-scheduler-backend`) and the full frontend test suite (`ng test` in `modules/appointment-scheduler-web-ui`) together and confirm everything passes
- [X] T056 [P] Run `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the 4 new screens introduce zero hardcoded colors (Feature 002's drift guard still holds)
- [X] T057 Execute `appointment-scheduler-specs/007-appointment-scheduling/quickstart.md`'s "Cross-cutting checks" section as a final combined regression pass across all four stories — verified: nav reuse confirmed by the final `app.routes.ts`/`app-shell.component.ts` diffs (only "Clinic settings" and "My schedule" added as genuinely new links); empty states confirmed by both live check (empty `available-slots` on a full-leave day) and frontend unit tests; theme conformance confirmed by a clean `stylelint` run (T056); toast consistency confirmed by code review (every new component uses the shared `NotificationService`); backend suite confirmed green (T055)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No tasks.
- **Foundational (Phase 2)**: No dependency on Setup (empty). BLOCKS every user story's backend
  work — every story's service/controller layer depends on at least one entity/repository from this
  phase, and User Story 2 additionally depends on T009's default-hours seeding to have anything to
  compute slots against.
- **User Story 1 (Phase 3)**: Depends on Foundational only. No dependency on Stories 2–4.
- **User Story 2 (Phase 4)**: Depends on Foundational only (specifically T009's seeding) — not on
  User Story 1's edit screen being built.
- **User Story 3 (Phase 5)**: Depends on Foundational. Its conflict-resolution path (T039) calls the
  same cancellation logic User Story 4 defines in `AppointmentService.cancel()` (T048) — see the
  cross-story note below for how to sequence this if working the stories out of priority order.
- **User Story 4 (Phase 6)**: Depends on Foundational and on `AppointmentService`/
  `AppointmentController` already existing from User Story 2 (T027/T028), which it extends rather
  than creates from scratch.
- **Polish (Phase 7)**: Depends on all four user stories being complete.

### Cross-story dependency: User Story 3's leave-conflict cancellation

`DoctorLeaveService.addLeave()` (T039, User Story 3) needs to cancel conflicting appointments the
same way User Story 4's `AppointmentService.cancel()` (T048) does — same state-transition check,
same cancellation email. If implementing in strict priority order (US1 → US2 → US3 → US4), T048's
`cancel()` method does not exist yet when T039 is written. Two ways to resolve this, either is
correct:
- Implement `AppointmentService.cancel()` itself (just that one method, not the rest of T048) as
  part of T039's work, then have User Story 4's T048 use the same method rather than duplicating it.
- Reorder User Story 4's `AppointmentService.cancel()`/email-service work (T038, and the `cancel()`
  half of T048) ahead of User Story 3, since both are small and self-contained.

Either way, there must be exactly one `cancel()` implementation, called from both places — not two
separate cancellation code paths.

### Parallel Opportunities

- T002–T007 (Foundational entities/repositories/setters/access-helper) touch entirely different
  files and can all run in parallel once T001 (the migration) exists.
- Within each user story, the `[P]`-marked test-writing tasks (e.g., T010/T011; T019/T020/T021/
  T022/T023; T034/T035/T036; T046/T047) touch different files and can be written in parallel; the
  implementation tasks that follow are mostly sequential within a story (service before controller,
  frontend service before component) but independent *across* stories once Foundational is done.
- A team of four could take one user story each in parallel after Foundational completes, resolving
  the User Story 3/4 cross-dependency above by agreeing up front which of them implements
  `AppointmentService.cancel()`.

---

## Parallel Example: Foundational entities

```bash
# Once T001 (migration) exists, these have no dependencies on each other:
Task: "Create ClinicWorkingHours entity + repository"
Task: "Create DoctorLeave entity + repository"
Task: "Create Appointment entity + repository"
Task: "Create AppointmentSlot entity + repository"
Task: "Add setName()/setAddress() to Clinic"
Task: "Create AppointmentAccess helper"
```

---

## Implementation Strategy

### MVP First (Foundational + User Stories 1 and 2 — both P1)

1. Complete Phase 2: Foundational (T001–T009) — the migration, every entity, and default-hours
   seeding
2. Complete Phase 3: User Story 1 (T010–T018) — Clinic Admin can set real working hours
3. Complete Phase 4: User Story 2 (T019–T033) — a Patient can book end to end
4. **STOP and VALIDATE**: quickstart.md Scenarios 1, 2, and 6 all pass — the core "main feature"
   loop (configure hours → book an appointment, safely under concurrency) works
   5. User Stories 3 and 4 (leave management, cancel/complete) can follow as fast-follows; neither
      blocks the MVP, though User Story 3's conflict path needs User Story 4's `cancel()` — see the
      cross-story dependency note

### Incremental Delivery

1. Foundational → every table/entity exists, new clinics get default hours automatically
2. Add User Story 1 → test independently → Clinic Admins can configure real hours
3. Add User Story 2 → test independently → Patients can book — MVP complete (both P1 stories done)
4. Add User Story 4 → test independently → appointments can be cancelled/completed (needed before
   User Story 3's conflict path can be fully exercised)
5. Add User Story 3 → test independently → doctors can manage leave, including conflicts
6. Polish → `rest-api.http` entries, full regression pass across all four

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Every implementation task is preceded by its own test task per Constitution Principle V — write
  the test, confirm it fails, then implement until it passes
- `app.routes.ts` and `app-shell.component.ts` are touched by User Stories 1, 3, and 4; sequence
  those edits within whichever order the stories are actually implemented
- This is the first feature since 001 with real backend work — every new endpoint needs a
  `rest-api.http` sample (T054) before this feature is considered done, per Constitution Principle II
- Commit after each task or logical group
- Stop at each phase's checkpoint to validate that story independently before starting the next
