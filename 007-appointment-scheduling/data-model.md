# Phase 1 Data Model: Clinic Hours, Doctor Availability & Appointment Scheduling

Derived from spec.md's Key Entities and Functional Requirements, refined per research.md decisions
#2 (on-the-fly slot computation — no derived/cached slot table), #3 (a slot-occupancy ledger is the
actual double-booking guarantee), and #8 (default working hours seeded transactionally at clinic
creation, not by migration).

## Entity: ClinicWorkingHours

One row per (Clinic, day of week) — always exactly 7 rows per Clinic, seeded at clinic creation
(research.md #8) and replaced (not appended to) whenever a Clinic Admin saves the working-hours
table (FR-007).

| Field | Type | Rules |
|---|---|---|
| `id` | UUID (PK) | Generated on creation |
| `clinicId` | UUID (FK → Clinic) | Required |
| `dayOfWeek` | enum (`MONDAY`…`SUNDAY`, `java.time.DayOfWeek` name) | Required |
| `isOpen` | boolean | Required (FR-004) |
| `startTime` | time | Required when `isOpen = true`; must be `null` when `isOpen = false` (FR-006) |
| `endTime` | time | Required when `isOpen = true`, and strictly later than `startTime` (FR-005); must be `null` when `isOpen = false` (FR-006) |

**Validation rules**: `(clinicId, dayOfWeek)` is unique — a clinic has exactly one row per day.
`startTime < endTime` whenever `isOpen = true`, enforced at the service layer (a role-conditional
rule, same category as `User.clinicId`'s conditional requirement in Feature 001's data-model.md) —
rejected with a field-level error identifying the offending day (FR-005).

**Lifecycle**: The full 7-row set is created once, atomically with the Clinic and its first Clinic
Admin (research.md #8), and is thereafter only ever bulk-replaced (all 7 rows) by
`PUT /clinics/{clinicId}/working-hours` — never partially patched, matching the table-shaped UI that
always submits the whole grid at once (FR-007).

## Entity: DoctorLeave

| Field | Type | Rules |
|---|---|---|
| `id` | UUID (PK) | Generated on creation |
| `doctorId` | UUID (FK → User, where `role = DOCTOR`) | Required |
| `date` | date | Required; must not be in the past at creation time (FR-014) |
| `fullDay` | boolean | Required (FR-012/FR-013) |
| `startTime` | time | Required when `fullDay = false`; must be `null` when `fullDay = true` |
| `endTime` | time | Required when `fullDay = false`, strictly later than `startTime`, and both 30-minute-aligned (FR-013); must be `null` when `fullDay = true` |
| `createdAt` | timestamp | Set on creation |

**Validation rules**: rejected (identifying the problem, FR-014) if `date` is in the past, if
`fullDay = false` and `endTime` is not after `startTime`, or if the new leave's window overlaps any
existing leave already recorded for the same `doctorId` and `date` — checked in
`DoctorLeaveService` by querying that doctor's existing leave rows for the date and comparing
ranges in application code (research.md #3 — no database constraint needed here, since only the
leave's own doctor ever writes to it).

**Lifecycle**: Create-only in this feature (spec Assumptions — no edit/delete). Creating a leave
that overlaps one or more `SCHEDULED` `Appointment`s follows the two-call flow in research.md #7:
the first `POST` reports the conflicts (`409` + `LeaveConflictResponse`) without persisting
anything; a second `POST` with `confirmCancelConflicts: true` persists the leave and, in the same
transaction, moves every conflicting `Appointment` to `CANCELLED` (FR-028).

## Entity: Appointment

| Field | Type | Rules |
|---|---|---|
| `id` | UUID (PK) | Generated on creation |
| `patientId` | UUID (FK → User, where `role = PATIENT`) | Required |
| `doctorId` | UUID (FK → User, where `role = DOCTOR`) | Required |
| `clinicId` | UUID (FK → Clinic) | Required; the `doctorId`'s clinic at booking time (denormalized onto the appointment so clinic-scoped listing/access checks — FR-029 — don't need a join through `User`) |
| `date` | date | Required; must not be in the past at booking time |
| `startTime` | time | Required |
| `durationMinutes` | smallint | Required; one of `30` or `60` (FR-021) |
| `state` | enum (`SCHEDULED`, `CANCELLED`, `COMPLETED`) | Required; starts `SCHEDULED` on creation (FR-021) |
| `createdAt` | timestamp | Set on creation |

**Validation rules**: at booking time, `[startTime, startTime + durationMinutes)` must fit entirely
within the clinic's `ClinicWorkingHours` window for `date`'s day of week, must not fall inside any
of that doctor's `DoctorLeave` windows for `date`, and must not overlap any other `SCHEDULED`
`Appointment` for that `doctorId` on `date` (FR-019) — the last of these is additionally guaranteed
against a concurrent race by the `AppointmentSlot` unique constraint below (FR-020, research.md #3),
not by the upfront check alone.

**Lifecycle / state transitions**: `SCHEDULED` is the only creation state. From `SCHEDULED`, the
only two transitions are to `CANCELLED` (via a Clinic Admin or Doctor, FR-023, sending the Patient a
cancellation email, FR-024) or to `COMPLETED` (via a Clinic Admin or Doctor, FR-026). Both are
terminal — no transition is defined out of `CANCELLED` or `COMPLETED`, and no other transition
(including back to `SCHEDULED`) is ever valid (FR-027), enforced in `AppointmentService` before any
state change is persisted.

```text
        book                cancel (FR-023)
SCHEDULED ──► SCHEDULED ────────────────────► CANCELLED   (terminal)
                  │
                  └────────────────────────► COMPLETED    (terminal)
                          complete (FR-026)
```

## Entity: AppointmentSlot (internal — not exposed by any endpoint)

The mechanism, not a user-facing concept from spec.md — this is how "a doctor can only have one
appointment at a time" (FR-020) is actually guaranteed under concurrent booking attempts
(research.md #3), rather than a Key Entity a client ever sees.

| Field | Type | Rules |
|---|---|---|
| `id` | UUID (PK) | Generated on creation |
| `appointmentId` | UUID (FK → Appointment) | Required |
| `doctorId` | UUID | Required; denormalized from the appointment, so the unique constraint below doesn't need a join |
| `date` | date | Required; denormalized from the appointment |
| `slotStartTime` | time | Required; one row per 30-minute unit `[slotStartTime, slotStartTime + 30min)` the appointment occupies — 1 row for a 30-minute appointment, 2 rows for a 60-minute one |

**Validation rules**: `(doctorId, date, slotStartTime)` is unique — this is the actual database-level
guarantee behind FR-020/SC-003. Inserted in the same transaction as its `Appointment` row; if the
insert violates the unique constraint (a concurrent booking already claimed one of the same 30-minute
units), the whole booking transaction rolls back and the caller sees a `409` (via
`GlobalExceptionHandler`'s existing `DataIntegrityViolationException` handler, research.md #3).

**Lifecycle**: Created alongside its `Appointment` at booking time. Rows are not deleted when an
appointment is cancelled or completed — a `CANCELLED` appointment's slots are excluded from the
uniqueness concern in practice because slot rows are only ever queried/joined for the "does this new
booking overlap something `SCHEDULED`" check, which the service scopes to `SCHEDULED` appointments;
the `UNIQUE` constraint itself is intentionally unconditional (simpler, and a doctor's slot history
is harmless to retain) — see `Appointment` above for why the upfront check (not this constraint
alone) is what filters by state, and research.md #3 for why this is still race-safe: the constraint
prevents two `SCHEDULED`-at-insert-time appointments from ever sharing a slot, which is exactly the
race being guarded against; a cancelled appointment's freed slot legitimately becomes available for
the same slot value in a genuinely new `AppointmentSlot` row.

## Entity relationship summary

```text
Clinic (1) ──── (7) ClinicWorkingHours                          via ClinicWorkingHours.clinicId
Clinic (1) ──── (0..*) Appointment                               via Appointment.clinicId (denormalized)
User [DOCTOR] (1) ──── (0..*) DoctorLeave                        via DoctorLeave.doctorId
User [DOCTOR] (1) ──── (0..*) Appointment                        via Appointment.doctorId
User [PATIENT] (1) ──── (0..*) Appointment                       via Appointment.patientId
Appointment (1) ──── (1..2) AppointmentSlot                      via AppointmentSlot.appointmentId
```

- A Clinic always has exactly 7 `ClinicWorkingHours` rows (research.md #8).
- A Doctor has zero or more `DoctorLeave` rows and zero or more `Appointment` rows.
- A Patient has zero or more `Appointment` rows, across one or more Clinics (consistent with
  Feature 001's existing Patient-may-belong-to-multiple-Clinics model).
- Every `Appointment` has 1 or 2 `AppointmentSlot` rows (30- or 60-minute duration).

## Migration notes (Flyway)

`V3__add_appointment_scheduling.sql` creates, in order: `clinic_working_hours` (FK to `clinics`,
unique on `(clinic_id, day_of_week)`), `doctor_leaves` (FK to `users`), `appointments` (FKs to
`users` twice — `patient_id`, `doctor_id` — and to `clinics`), then `appointment_slots` (FK to
`appointments`, unique on `(doctor_id, date, slot_start_time)` — the migration's one
concurrency-critical constraint, per research.md #3). No changes to any existing table; no
destructive changes.
