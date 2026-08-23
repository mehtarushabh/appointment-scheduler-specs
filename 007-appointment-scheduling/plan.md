# Implementation Plan: Clinic Hours, Doctor Availability & Appointment Scheduling

**Branch**: `007-appointment-scheduling` | **Date**: 2026-08-20 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/007-appointment-scheduling/spec.md`

## Summary

This is the application's first feature since 001 that needs real backend work: three new entities
(`ClinicWorkingHours`, `DoctorLeave`, `Appointment`, plus an internal `AppointmentSlot` occupancy
ledger — research.md #3), one new migration, and roughly a dozen new endpoints, alongside four new
Angular screens. Technical approach: a Clinic Admin edits their clinic's profile and a per-day
working-hours grid (seeded with Mon–Fri 08:00–17:00 at clinic-creation time, in the same
transaction as the clinic itself). A Doctor adds leave (full-day or a 30-minute-increment partial
window) from a new "My schedule" page; adding a leave that conflicts with existing `SCHEDULED`
appointments is a two-call flow — the first call reports the conflicts, the doctor decides, and an
explicit resubmission either cancels every conflicting appointment (with the existing cancellation
email, research.md #4) or the leave is abandoned. A Patient books through a slot-computation
endpoint that subtracts the doctor's leave and existing appointments from the clinic's working
hours for the chosen date (research.md #2), and confirms via a booking endpoint whose actual
double-booking prevention is a database `UNIQUE` constraint on a slot-occupancy table (research.md
#3) — proportionate to Constitution Principle VI, no Postgres range/exclusion extension needed. This
feature builds out the Clinic-Admin's and Doctor's existing "Appointments" title-bar links and the
Patient's existing "Schedule appointment" link — all three already reserved as "not yet available"
placeholders since Feature 003 (research.md #5) — rather than adding new navigation surface, and
reuses the multi-entry-same-`canMatch`-path routing pattern Feature 003/005 established (now safe
because of Feature 005's `roleGuard` fix).

## Technical Context

**Language/Version**: Java 25 (backend, Spring Boot 3) for 3 new entities/repositories/services/
controllers plus 1 migration; TypeScript 5.x in Angular strict mode (frontend, Angular 21) for 4 new
screens (clinic settings, doctor "My schedule", Clinic-Admin/Doctor "Appointments", Patient booking
flow) plus nav/route wiring

**Primary Dependencies**: Backend — unchanged from Feature 001 (Spring Boot 3, Spring Data JPA,
Flyway); no new library. Frontend — Angular Material's `MatCalendar` (part of the already-used
`@angular/material/datepicker` package, new usage: an inline calendar for leave-date and
booking-day selection, distinct from the `MatDatepicker` popup-input already used for Date of
Birth), `MatDialog` (already in use since Feature 005), `MatCard` (new usage, for the Patient home
page's upcoming-appointment cards) — all already-available Material modules, no new dependency

**Storage**: PostgreSQL. New migration `V3__add_appointment_scheduling.sql` adding
`clinic_working_hours`, `doctor_leaves`, `appointments`, and `appointment_slots` tables
(data-model.md). No changes to existing tables.

**Testing**: JUnit 5 + Spring Boot Test / Testcontainers (backend, existing `*ControllerIT` pattern)
for every new endpoint, including the slot-computation logic and the concurrent-double-booking
safety net; the Angular CLI's existing vitest-based runner (frontend, existing `.spec.ts` pattern)
for all 4 new screens/components and their services

**Target Platform**: Unchanged from Feature 001 — backend as a Docker image on AWS ECS; frontend as
static assets on S3/CloudFront

**Project Type**: web (frontend + backend), matching Option 2 in Project Structure below — the
first feature since 001 to touch both tiers substantively

**Performance Goals**: No feature-specific target; slot computation is done on-the-fly per request
(not pre-materialized/cached) since expected data volumes (leave entries and appointments per
doctor per day) are small — research.md #2 documents why pre-computation was rejected as
unnecessary complexity

**Constraints**: Constitution Principle II — every new endpoint gets a contract entry in
`contracts/appointment-scheduling-api.yaml` before implementation, and a `rest-api.http` sample
request. Principle IV — the double-booking guarantee lives at the database level (a `UNIQUE`
constraint), not application logic alone; all new tables via a forward-only Flyway migration.
Principle III — new frontend logic lives in services (`ClinicSettingsService`,
`DoctorScheduleService`, `AppointmentService`), never `HttpClient` calls from components directly.
Principle VI — reuse existing nav placeholders instead of new links (research.md #5); a
slot-occupancy `UNIQUE` constraint instead of a Postgres exclusion-constraint extension (research.md
#3); on-the-fly slot computation instead of a caching layer (research.md #2); leave-overlap
validation is a plain application-level check (single-actor edit, no concurrency stakes) rather than
a second `UNIQUE`-constraint mechanism (research.md #3).

**Scale/Scope**: 4 new backend entities (3 persisted + 1 internal occupancy ledger), ~4 new
repositories, ~4 new services, ~5 new controllers, ~12 new endpoints, 1 migration; 4 new frontend
screens, ~3 new frontend services, 2 modified route entries (`appointments` split into 3
role-scoped entries like `home`; `schedule-appointment` re-targeted), 2 nav-link additions
(`CLINIC_ADMIN`: "Clinic settings"; `DOCTOR`: "My schedule").

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (all 3 `[NEEDS CLARIFICATION]` markers resolved with the requester); plan precedes implementation | PASS |
| II. Contract-First Backend (Spring Boot) | Every new endpoint fully defined in `contracts/appointment-scheduling-api.yaml` before implementation; layering preserved (`Controller` → `Service` → `Repository`, mirroring every existing controller in this codebase); structured `ErrorResponse` reused via existing `ApiException` subclasses (`ConflictException` for double-booking/overlap, `BadRequestException` for invalid time ranges, `ForbiddenException` for cross-clinic/cross-doctor access) — no new error-response shape; every new endpoint gets a `rest-api.http` sample per the constitution's REST-Client-file requirement | PASS |
| III. Component-Driven Frontend (Angular) | Each new screen is its own small standalone component calling a dedicated service (never `HttpClient` directly); shared state (auth/session) continues to flow through the existing `AuthService` signal — no new/ad hoc state mechanism | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | One forward-only Flyway migration (`V3__add_appointment_scheduling.sql`) for all 4 new tables; foreign keys enforced at the database level (`clinic_id`, `doctor_id`, `patient_id` references); the double-booking guarantee is a database `UNIQUE` constraint on `appointment_slots`, not application logic alone (research.md #3) | PASS |
| V. Test-First & Automated Quality Gates | JUnit integration tests required, before/alongside each new endpoint, following the existing `*ControllerIT` Testcontainers pattern — including a concurrency test proving the `UNIQUE` constraint (not just the upfront application check) rejects a simulated race; Angular component/service tests required for every new frontend piece, following the existing `.spec.ts` co-location pattern | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Slot-occupancy `UNIQUE` constraint instead of a Postgres range/exclusion-constraint extension (research.md #3); on-the-fly slot computation instead of a caching/pre-computation layer (research.md #2); reuses Feature 003's existing "Appointments"/"Schedule appointment" nav placeholders instead of new navigation surface (research.md #5); leave-overlap validation stays a plain application-level check since only the leave's own doctor ever edits it (no concurrent-actor race to guard against) — proportionate to the actual risk, not the doctor-booking case's genuine concurrency stakes | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: The table above reflects the design as finalized in `research.md`,
`data-model.md`, `contracts/appointment-scheduling-api.yaml`, and `quickstart.md`. Re-reviewed after
Phase 1 — no new violations were introduced; every new endpoint stayed within the existing
Controller → Service → Repository layering and existing error-response shape, and the schema stayed
within one focused, forward-only migration.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/007-appointment-scheduling/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── appointment-scheduling-api.yaml   # All new endpoints for this feature
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/src/main/
├── resources/db/migration/
│   └── V3__add_appointment_scheduling.sql   # NEW — clinic_working_hours, doctor_leaves,
│                                             # appointments, appointment_slots (data-model.md)
└── java/com/appointmentscheduler/
    ├── model/
    │   ├── ClinicWorkingHours.java          # NEW — one row per (clinic, day of week)
    │   ├── DoctorLeave.java                 # NEW
    │   ├── Appointment.java                 # NEW — SCHEDULED/CANCELLED/COMPLETED (FR-027)
    │   ├── AppointmentSlot.java             # NEW — internal occupancy ledger, not API-exposed
    │   │                                    # (research.md #3); 1 row per 30-min unit an
    │   │                                    # appointment occupies, UNIQUE(doctor_id, date,
    │   │                                    # slot_start_time) is the actual double-booking guard
    │   └── Clinic.java                      # MODIFIED — gains setName()/setAddress() (narrow,
    │                                        # purpose-specific setters matching the existing
    │                                        # User.setPasswordHash() precedent); registeredId
    │                                        # stays without a setter, enforcing FR-003 in code
    ├── repository/
    │   ├── ClinicWorkingHoursRepository.java   # NEW
    │   ├── DoctorLeaveRepository.java          # NEW
    │   ├── AppointmentRepository.java          # NEW
    │   └── AppointmentSlotRepository.java      # NEW
    ├── dto/
    │   ├── ClinicDtos.java                  # MODIFIED — add ClinicProfileUpdateRequest
    │   ├── WorkingHoursDtos.java             # NEW — WorkingHoursEntry, WorkingHoursUpdateRequest
    │   ├── DoctorLeaveDtos.java              # NEW — LeaveRequest (incl. confirmCancelConflicts
    │   │                                    # flag), LeaveResponse, LeaveConflictResponse
    │   └── AppointmentDtos.java              # NEW — DoctorSummaryResponse, AvailableSlotsResponse,
    │                                        # BookAppointmentRequest, AppointmentResponse
    ├── service/
    │   ├── ClinicSettingsService.java        # NEW — profile edit + working-hours read/replace
    │   ├── DoctorLeaveService.java           # NEW — add leave incl. conflict-detection flow
    │   ├── AppointmentAvailabilityService.java  # NEW — slot computation (research.md #2)
    │   ├── AppointmentService.java           # NEW — book/cancel/complete/list
    │   └── ClinicService.java                # MODIFIED — onboardClinic() also seeds the default
    │                                        # working-hours row-set in the same @Transactional
    │                                        # method (FR-002)
    ├── common/
    │   └── AppointmentAccess.java            # NEW — mirrors ClinicAccess: a Clinic Admin may act
    │                                        # on any appointment in their own clinic; a Doctor
    │                                        # only on their own appointments/leave
    └── controller/
        ├── ClinicSettingsController.java     # NEW — PATCH /clinics/{id}, GET/PUT
        │                                    # /clinics/{id}/working-hours (Clinic-Admin-own-clinic)
        ├── DoctorLeaveController.java        # NEW — /me/leaves (self-scoped, like /me/password)
        ├── DoctorBookingOptionsController.java  # NEW — /clinics/{id}/doctors/bookable,
        │                                    # /clinics/{id}/doctors/{id}/available-slots
        │                                    # (Patient-of-that-clinic-scoped)
        └── AppointmentController.java        # NEW — POST /appointments (Patient books),
                                              # PATCH .../cancel, PATCH .../complete
                                              # (AppointmentAccess-scoped), GET /me/appointments
                                              # (Doctor or Patient, branches on role),
                                              # GET /clinics/{id}/appointments (Clinic-Admin-scoped)

modules/appointment-scheduler-web-ui/src/app/
├── onboarding/clinic-onboarding/
│   └── clinic-settings/                     # NEW — ClinicSettingsComponent (profile fields +
│       │                                    # 7-column working-hours table), ClinicSettingsService
│       ├── clinic-settings.component.ts/.html/.scss/.spec.ts
│       └── clinic-settings.service.ts/.spec.ts
├── scheduling/                              # NEW top-level feature folder for this feature's
│   │                                        # remaining screens (doesn't fit under onboarding/)
│   ├── doctor-schedule/                     # NEW — "My schedule": leave list (future/past
│   │   │                                    # tables) + AddLeaveDialogComponent (MatCalendar +
│   │   │                                    # "Full day" checkbox + 30-min range selector +
│   │   │                                    # conflict-resolution step)
│   │   ├── doctor-schedule.component.ts/.html/.scss/.spec.ts
│   │   ├── add-leave-dialog/add-leave-dialog.component.ts/.html/.spec.ts
│   │   └── doctor-leave.service.ts/.spec.ts
│   ├── appointments/                        # NEW — one component, two views driven by role:
│   │   │                                    # Clinic Admin sees the whole clinic; Doctor sees
│   │   │                                    # their own; both can cancel/complete a row
│   │   ├── appointments-list.component.ts/.html/.scss/.spec.ts
│   │   └── appointment.service.ts/.spec.ts
│   └── book-appointment/                    # NEW — Patient's booking flow: clinic dropdown
│       │                                    # (conditional), doctor dropdown, MatCalendar day
│       │                                    # picker, duration choice, time-slot picker, confirm
│       └── book-appointment.component.ts/.html/.scss/.spec.ts
├── home/patient-home/                       # MODIFIED — upcoming appointments as MatCard list,
│                                            # past appointments table (FR-022), reusing
│                                            # AppointmentService
├── core/shell/app-shell.component.ts        # MODIFIED — ROLE_NAV_LINKS gains "Clinic settings"
│                                            # (CLINIC_ADMIN) and "My schedule" (DOCTOR)
└── app.routes.ts                            # MODIFIED — new `clinic-settings` (CLINIC_ADMIN) and
                                              # `my-schedule` (DOCTOR) entries; `appointments` split
                                              # into 3 role-scoped canMatch entries (CLINIC_ADMIN →
                                              # real component, DOCTOR → real component, PATIENT →
                                              # unchanged ComingSoonComponent, per spec Assumptions)
                                              # exactly like the existing `home` pattern;
                                              # `schedule-appointment` re-targeted to the real
                                              # booking component, guard narrowed to
                                              # roleGuard('PATIENT')
```

**Structure Decision**: Both existing modules are touched substantively for the first time since
Feature 001. Backend: 4 new entities/repositories, 4 new services, 4 new controllers, all following
the exact Controller → Service → Repository layering and DTO-grouping conventions already
established (e.g. `DoctorDtos`, `ClinicAccess`). Frontend: the clinic-settings screen extends the
existing `onboarding/clinic-onboarding/` folder (it's a clinic-scoped Clinic Admin screen, same
owner as clinic onboarding); the three genuinely new screens (doctor schedule, appointments list,
booking flow) get a new `scheduling/` top-level folder since none of the existing folders
(`onboarding/`, `home/`, `core/`) is a good fit for them. No new backend or frontend module is
introduced — everything lives inside the two existing projects.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
