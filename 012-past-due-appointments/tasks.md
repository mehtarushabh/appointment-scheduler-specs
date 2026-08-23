---

description: "Task list template for feature implementation"
---

# Tasks: Past-Due Appointment Alerts

**Input**: Design documents from `appointment-scheduler-specs/012-past-due-appointments/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md), [quickstart.md](./quickstart.md)

**Tests**: Included — per Constitution Principle V and this project's established convention of
adding `*.spec.ts` coverage for every new/changed frontend behavior.

**Organization**: spec.md defines exactly **one** user story (US1, P1) — the whole feature. There is
no separate Foundational phase: the one piece of shared infrastructure (the new `isPastDue()`
helper) is small enough to sit as the first task inside User Story 1 rather than its own phase.
This is a **frontend-only** feature (research.md #1) — no backend file is touched. All paths are
relative to `modules/appointment-scheduler-web-ui/src/app/` unless given in full.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1)
- Exact file paths are included in every task description

---

## Phase 1: Setup

**Purpose**: Confirm nothing new needs installing before implementation starts

- [X] T001 Confirm no new npm dependency is needed for this feature — verify
      `modules/appointment-scheduler-web-ui/package.json` is unchanged from before this feature;
      `MatTooltipModule` (part of the existing `@angular/material` dependency) and
      `faTriangleExclamation` (part of the existing `@fortawesome/free-solid-svg-icons`
      dependency) are both already installed, just not yet imported anywhere (research.md #5)

**Checkpoint**: Confirmed no new dependency is required.

---

## Phase 2: User Story 1 - Staff clears appointments that were never finalized (Priority: P1) 🎯 MVP

**Goal**: A Clinic Admin's or Doctor's own SCHEDULED appointments whose date has already passed
appear in a new "Overdue appointments" section above "Today's appointments" on their dashboard,
each flagged with an alert icon (hover tooltip: "This appointment is past due, mark as complete or
cancelled") and working Complete/Cancel actions that resolve it live, without a page reload.

**Independent Test**: Backdate a SCHEDULED appointment's date directly in the database (per
quickstart.md's Setup step), open the affected role's dashboard, confirm it appears in a new
"Overdue appointments" section with the alert icon/tooltip, and confirm selecting Complete or
Cancel resolves it and removes it from that section immediately, without reloading the page.

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T002 [P] [US1] Add test cases to `shared/date-utils.spec.ts` for a new `isPastDue(dateStr)` helper: returns `true` for a date before today, `false` for today, and `false` for a future date
- [X] T003 [P] [US1] Add test cases to `home/clinic-admin-home/clinic-admin-home.component.spec.ts` covering: an "Overdue appointments" section appears only when at least one of the clinic's own SCHEDULED appointments is dated before today; the section is absent entirely when none are past-due; multiple past-due appointments sort oldest-date-first; selecting Complete/Cancel calls `AppointmentService.completeAppointment`/`cancelAppointment` and removes the appointment from the section on success with a success toast; a failed Complete/Cancel shows an error toast and leaves the appointment in the section; an appointment dated today or in the future never appears in this section
- [X] T004 [P] [US1] Add test cases to `home/doctor-home/doctor-home.component.spec.ts` covering the same scenarios as T003, scoped to the Doctor's own appointments (via `AppointmentService.listMyAppointments()`, already used by this component)

### Implementation for User Story 1

- [X] T005 [US1] Add `isPastDue(dateStr: string): boolean` to `shared/date-utils.ts` — returns `dateStr < toDateOnlyString(new Date())`, matching the existing `isToday`/`isWithinNextDays` string-comparison style exactly (research.md #2) — depends on T002
- [X] T006 [US1] Update `home/clinic-admin-home/clinic-admin-home.component.ts`: add a `pastDueAppointments` computed signal (`state === 'SCHEDULED' && isPastDue(date)`, sorted with the existing `compareBySoonest` comparator — already yields most-overdue-first for a past-only list, research.md #3); add `cancel(appointment)`/`complete(appointment)` methods mirroring `AppointmentsListComponent`'s existing implementation exactly (call `AppointmentService.cancelAppointment`/`completeAppointment`, replace the appointment in the component's own `appointments` signal on success with a `NotificationService` success toast, show an error toast on failure); inject `NotificationService` — depends on T005
- [X] T007 [US1] Update `home/clinic-admin-home/clinic-admin-home.component.html`: add a new "Overdue appointments" section, rendered only when `pastDueAppointments().length > 0`, positioned above the existing "Today's appointments" section; each card shows a `faTriangleExclamation` alert icon (`FaIconComponent`, `<fa-icon [icon]="faTriangleExclamation" matTooltip="This appointment is past due, mark as complete or cancelled" />`) plus Complete/Cancel buttons wired to the new methods; add `MatTooltipModule`/`FaIconComponent` to the component's `imports` array — depends on T006
- [X] T008 [US1] Update `home/doctor-home/doctor-home.component.ts`: same shape as T006 (own `pastDueAppointments` computed signal, `cancel()`/`complete()` methods, `NotificationService` injected), scoped to the Doctor's own appointments — depends on T005
- [X] T009 [US1] Update `home/doctor-home/doctor-home.component.html`: same shape as T007 (new "Overdue appointments" section above "Today's appointments", alert icon + tooltip + Complete/Cancel buttons, same module imports) — depends on T008

**Checkpoint**: User Story 1 is fully functional and independently testable — both dashboards
surface and resolve their own past-due appointments live, with no backend change involved.

---

## Phase 3: Polish & Cross-Cutting Concerns

**Purpose**: Verify the whole feature end-to-end per `quickstart.md`

- [X] T010 [P] Run `npm test` in `modules/appointment-scheduler-web-ui` and confirm the full suite passes, including the new/updated specs from T002-T004
- [X] T011 [P] Run `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm no hardcoded-color violations in any new styling
- [X] T012 Execute `quickstart.md` Scenarios 1-6: backdate a seed appointment for a Clinic Admin and a Doctor, confirm the alert/tooltip/sort-order/live-resolution behavior for both, and confirm a Patient's dashboard shows none of it
- [X] T013 N/A this run — verification was done against the user's own already-running backend (IntelliJ) and `ng serve` instances rather than agent-started servers, so there was nothing for the agent to stop (per the project's Development Workflow & Quality Gates, only agent-started servers must be stopped)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately (verification only)
- **User Story 1 (Phase 2)**: Depends on Setup completion
- **Polish (Phase 3)**: Depends on User Story 1 being complete

### Within User Story 1

- Tests (T002-T004) MUST be written and FAIL before their corresponding implementation
- T005 (the shared `isPastDue` helper) blocks both T006 and T008, since both home components call it
- Clinic Admin track (T006 → T007) and Doctor track (T008 → T009) are independent of each other
  once T005 is done, and can proceed in parallel

### Parallel Opportunities

- T002, T003, T004 (all three test files) can run in parallel — different files, no shared dependency
- Once T005 is done, the Clinic Admin track (T006 → T007) and the Doctor track (T008 → T009) can
  proceed in parallel — different components, no shared files
- T010 and T011 (Polish gate checks) can run in parallel

---

## Parallel Example: User Story 1

```bash
# All three test files can be written in parallel:
Task: "Add isPastDue test cases to shared/date-utils.spec.ts"
Task: "Add past-due section test cases to clinic-admin-home.component.spec.ts"
Task: "Add past-due section test cases to doctor-home.component.spec.ts"

# Once isPastDue exists (T005), the two dashboards proceed independently:
Task: "Update clinic-admin-home.component.ts, then clinic-admin-home.component.html"
Task: "Update doctor-home.component.ts, then doctor-home.component.html"
```

---

## Implementation Strategy

### MVP First (and only) — User Story 1

1. Complete Phase 1: Setup (verification only)
2. Complete Phase 2: User Story 1 — the shared helper first, then the two dashboards (in parallel
   if staffed)
3. **STOP and VALIDATE**: Run `quickstart.md` Scenarios 1-6 against the running app
4. Complete Phase 3: Polish (automated gates + final validation, stop dev servers)

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- This feature touches no backend file at all (research.md #1) — there is nothing to verify with
  `./gradlew.bat test` for this feature specifically, though it never hurts to confirm the backend
  suite still passes if it's convenient to do so.
- Commit after each task or logical group
- Stop at any checkpoint to validate independently
