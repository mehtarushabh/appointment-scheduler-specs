---

description: "Task list template for feature implementation"
---

# Tasks: Home Dashboard Scoping & Appointments Tab Split

**Input**: Design documents from `appointment-scheduler-specs/010-home-dashboard-scope/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [quickstart.md](./quickstart.md)

**Tests**: Included — per Constitution Principle V, the new/changed filtering behavior in each
component and the two new date-utils functions all get specs covering the new behavior.

**Organization**: Tasks are grouped by user story (spec.md), in priority order (P1-P4). All paths
are relative to `modules/appointment-scheduler-web-ui/src/app/` unless given in full.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1-US4)
- Exact file paths are included in every task description

---

## Phase 1: Setup

**Purpose**: Confirm nothing new needs installing before implementation starts

- [X] T001 Confirm no new npm dependency is needed for this feature — verify `modules/appointment-scheduler-web-ui/package.json` is unchanged from before this feature (reusing existing Angular Material components and the existing `shared/date-utils.ts` module only) — confirmed

**Checkpoint**: Confirmed no new dependency is required.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The shared date-range helpers every home-dashboard story depends on

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [X] T002 Add `isToday(dateStr: string): boolean` and `isWithinNextDays(dateStr: string, days: number): boolean` to `modules/appointment-scheduler-web-ui/src/app/shared/date-utils.ts`, both implemented via `toDateOnlyString(new Date())` and plain string comparison (no `Date` parsing of `dateStr` itself), matching the "today" convention already used by `book-appointment.component.ts`'s `dateFilter` (research.md #1)
- [X] T003 [P] Write `modules/appointment-scheduler-web-ui/src/app/shared/date-utils.spec.ts` (create if it doesn't already exist, otherwise extend it) covering: `isToday` true for today's date string, false for yesterday/tomorrow; `isWithinNextDays` true for today, true for exactly `days - 1` days from today (the inclusive boundary), false for `days` days from today (the first excluded day), false for a past date — 8/8 tests passing (used `vi.useFakeTimers()`/`vi.setSystemTime()` for a deterministic "today")

**Checkpoint**: `isToday`/`isWithinNextDays` exist and are fully tested — every home dashboard story
can now be built against them.

---

## Phase 3: User Story 1 - Clinic Admin sees only today's clinic-wide activity (Priority: P1) 🎯 MVP

**Goal**: The Clinic Admin home dashboard shows a "Today's appointments" heading and only the
clinic's still-scheduled appointments dated today — no past table, no preview cap.

**Independent Test**: Log in as a Clinic Admin with appointments today, in the future, and in the
past (some cancelled/completed); confirm only today's scheduled ones appear under "Today's
appointments," with a clear empty state when there are none, per `quickstart.md` Scenario 1.

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T004 [US1] Update `modules/appointment-scheduler-web-ui/src/app/home/clinic-admin-home/clinic-admin-home.component.spec.ts`: replace the existing "splits SCHEDULED from CANCELLED/COMPLETED" and "previews only the soonest 6" tests with new assertions — only today's-and-SCHEDULED appointments appear in the rendered output (mixing in appointments dated today-but-cancelled, dated tomorrow-and-scheduled, and dated yesterday, none of which should appear); a clear empty-state message shows when there are no appointments dated today — used `vi.setSystemTime()` for a deterministic "today"

### Implementation for User Story 1

- [X] T005 [US1] Update `modules/appointment-scheduler-web-ui/src/app/home/clinic-admin-home/clinic-admin-home.component.ts`: replace the `upcoming`/`past` computeds and `UPCOMING_PREVIEW_LIMIT` with a single `todaysAppointments = computed(() => this.appointments().filter(a => isToday(a.date) && a.state === 'SCHEDULED'))`; remove the now-unused `MatTableModule` import and `displayedColumns` field — depends on T002
- [X] T006 [US1] Update `modules/appointment-scheduler-web-ui/src/app/home/clinic-admin-home/clinic-admin-home.component.html`: change the `<h1>` to "Today's appointments"; remove the past-appointments `<table>` section entirely; render `todaysAppointments()` in the existing `.app-card-grid` in place of `upcoming()`; update the empty-state message text accordingly — depends on T005; full suite verified passing

**Checkpoint**: User Story 1 is fully functional and independently testable — the Clinic Admin home
dashboard genuinely shows only today's activity.

---

## Phase 4: Clinic Admin/Doctor/Patient's Appointments tab splits into two tables (Priority: P2)

**Goal**: The shared Appointments tab (Clinic Admin, Doctor, and Patient) shows a scheduled-state
table and a "Past appointments" table (cancelled/completed) below it, uniformly across all three
roles, with Cancel/Complete actions available only in the scheduled table and live row movement
between them.

**Independent Test**: Open the Appointments tab as each of a Clinic Admin, a Doctor, and a Patient
with a mix of scheduled and cancelled/completed appointments; confirm the two-table split, the
role-scoped columns, and that cancelling/completing a scheduled row moves it into "Past
appointments" without a reload, per `quickstart.md` Scenarios 4 and 5.

### Tests for User Story 2

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T007 [US2] Update `modules/appointment-scheduler-web-ui/src/app/scheduling/appointments/appointments-list.component.spec.ts`: add assertions that `scheduledAppointments()` contains only SCHEDULED rows and `pastAppointments()` contains only CANCELLED/COMPLETED rows (for a mixed-state input, across CLINIC_ADMIN, DOCTOR, and PATIENT role setups); that cancelling/completing a SCHEDULED appointment moves it out of `scheduledAppointments()` and into `pastAppointments()`; that the past table's column set never includes `'actions'` for any role — 4 new tests, all passing

### Implementation for User Story 2

- [X] T008 [US2] Update `modules/appointment-scheduler-web-ui/src/app/scheduling/appointments/appointments-list.component.ts`: add `scheduledAppointments = computed(() => this.sortedAppointments().filter(a => a.state === 'SCHEDULED'))` and `pastAppointments = computed(() => this.sortedAppointments().filter(a => a.state !== 'SCHEDULED'))`; split the existing `displayedColumns` signal into `scheduledColumns`/`pastColumns` (both role-scoped as today, but `pastColumns` never includes `'actions'` regardless of role) set together in `ngOnInit` (research.md #4, #5 — no change needed to `cancel()`/`complete()`/`replace()`, they already update the underlying signal these two computeds derive from)
- [X] T009 [US2] Update `modules/appointment-scheduler-web-ui/src/app/scheduling/appointments/appointments-list.component.html`: split the single `<table mat-table [dataSource]="sortedAppointments()">` into two — the first using `scheduledAppointments()`/`scheduledColumns()` (keeping the existing "actions" column definition), the second wrapped in a `mat-card class="app-section"` with a "Past appointments" heading, using `pastAppointments()`/`pastColumns()` and no actions column at all; each table keeps/gains its own "No … appointments" empty-state message — depends on T008; full suite verified passing (36/36 files, 155/155 tests), stylelint clean

**Checkpoint**: User Stories 1 AND 2 both work independently — the Appointments tab now shows the
fuller picture the home dashboards no longer do.

---

## Phase 5: User Story 3 - Doctor sees only today's own appointments (Priority: P3)

**Goal**: The Doctor home dashboard mirrors User Story 1 exactly, scoped to the Doctor's own
appointments.

**Independent Test**: Log in as a Doctor with their own appointments today, in the future, and in
the past; confirm only today's scheduled ones appear under "Today's appointments," per
`quickstart.md` Scenario 2.

### Tests for User Story 3

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T010 [US3] Update `modules/appointment-scheduler-web-ui/src/app/home/doctor-home/doctor-home.component.spec.ts`: same replacement as T004, scoped to `DoctorHomeComponent`

### Implementation for User Story 3

- [X] T011 [US3] Update `modules/appointment-scheduler-web-ui/src/app/home/doctor-home/doctor-home.component.ts`: same restructuring as T005, scoped to `DoctorHomeComponent` — depends on T002
- [X] T012 [US3] Update `modules/appointment-scheduler-web-ui/src/app/home/doctor-home/doctor-home.component.html`: same restructuring as T006, scoped to `DoctorHomeComponent` (existing empty-state copy already says "Patients and Appointments links," keep as-is aside from the title/table removal) — depends on T011; full suite verified passing (36/36 files, 154/154 tests)

**Checkpoint**: User Stories 1, 2, AND 3 all work independently.

---

## Phase 6: User Story 4 - Patient sees the upcoming week's appointments (Priority: P4)

**Goal**: The Patient home dashboard shows every scheduled appointment within the next 7 days
(today through 6 days from now, inclusive), replacing the previous fixed 6-item preview cap.

**Independent Test**: Log in as a Patient with appointments both within and beyond the next 7 days;
confirm only the within-7-days ones appear, however many that is, and that the exact 7th-day
boundary is inclusive while the 8th day is not, per `quickstart.md` Scenario 3.

### Tests for User Story 4

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T013 [US4] Update `modules/appointment-scheduler-web-ui/src/app/home/patient-home/patient-home.component.spec.ts`: replace the "previews only the soonest 6 upcoming appointments" test with assertions that an appointment dated today, one dated 6 days out, and one dated 7 days out are included, while one dated 8 days out and one in the past are excluded — regardless of how many total appointments fall within the window (i.e., no count-based cap) — **wording correction**: per spec.md's Edge Cases ("today + 6 full days later, i.e., the 7th day... is included; anything from the 8th day onward is not"), the correct boundary is today+6 included, today+7 excluded (7th vs 8th calendar day, counting today as day 1) — implemented and tested against that, not the task's looser "6/7 days out" phrasing
- [X] T013a [US4] Also added a 6th test verifying more than 6 same-day appointments within the window all appear (unordered input), confirming the old count-based preview cap is genuinely gone, not just widened

### Implementation for User Story 4

- [X] T014 [US4] Update `modules/appointment-scheduler-web-ui/src/app/home/patient-home/patient-home.component.ts`: replace `UPCOMING_PREVIEW_LIMIT = 6` and its `.slice(0, UPCOMING_PREVIEW_LIMIT)` with a named `PATIENT_HOME_WINDOW_DAYS = 7` constant and an `isWithinNextDays(a.date, PATIENT_HOME_WINDOW_DAYS)` filter (in addition to the existing `state === 'SCHEDULED'` filter and `compareBySoonest` sort, with no `.slice()` afterward) — depends on T002; per spec FR-008, `PATIENT_HOME_WINDOW_DAYS` must stay a single named constant, not an inlined literal, so a future profile-editing feature can source it from a per-user preference — full suite verified passing (36/36 files, 155/155 tests), stylelint clean

**Checkpoint**: All four user stories are independently functional.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Verify the whole feature end-to-end per `quickstart.md`

- [X] T015 [P] Run `npm test` in `modules/appointment-scheduler-web-ui` and confirm the full suite passes, including every new/updated spec from T003-T014 — 36/36 files, 155/155 tests passing
- [X] T016 [P] Run `npm run stylelint` in `modules/appointment-scheduler-web-ui` and fix any hardcoded-color violation introduced by the "Past appointments" section's styling — clean, no violations (no new styles were needed — reused existing `.app-section`/`.app-page-header` utility classes)
- [X] T017 Execute `quickstart.md` Scenarios 1-3: start both dev servers and confirm each home dashboard (Clinic Admin, Doctor, Patient) shows exactly its intended time-scoped slice, with correct empty states — verified live with real seeded data (a today-scheduled, a today-cancelled, a +5-day, and a +9-day test appointment): Clinic Admin and Doctor homes each showed exactly 1 card (today-scheduled only) under "Today's appointments"; Patient home showed exactly the today and +5-day cards, excluding the +9-day one
- [X] T018 Execute `quickstart.md` Scenarios 4-5: confirm the Appointments tab's two-table split and role-scoped columns for all three roles, and that cancel/complete moves a row between tables live — verified live: "Appointments"/"Past appointments" headings present, scheduled table included all 3 of the test patient's SCHEDULED rows (any date) with Cancel/Complete buttons, past table had only the pre-cancelled row with no buttons; cancelling a scheduled row moved it into the past table immediately with no reload
- [X] T019 Stop both dev servers started for verification (per the project's Development Workflow & Quality Gates) — stopped; also removed the temporary test appointments inserted for verification and the temporary `.claude/launch.json`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately (verification only)
- **Foundational (Phase 2)**: Depends on Setup — BLOCKS User Stories 1, 3, and 4 (User Story 2 does
  not depend on the date-utils helpers at all, since it splits by `state`, not by date)
- **User Story 1 (Phase 3)**: Depends on Foundational (T002) — no dependency on other stories
- **User Story 2 (Phase 4)**: No dependency on Foundational or on User Story 1/3/4 — can start
  immediately after Setup
- **User Story 3 (Phase 5)**: Depends on Foundational (T002) — no dependency on other stories
  (structurally identical to User Story 1, but a separate component/file)
- **User Story 4 (Phase 6)**: Depends on Foundational (T002) — no dependency on other stories
- **Polish (Phase 7)**: Depends on all four user stories being complete

### Parallel Opportunities

- T002 and T003 are sequential (T003 tests what T002 implements in the same file), but once both
  are done, User Stories 1, 3, and 4 can all proceed in parallel (different component files) — and
  User Story 2 could have started in parallel with Foundational the whole time, since it has no
  dependency on it
- Within each home-dashboard story, the test-update task and the two implementation tasks are
  sequential (test first, then `.ts`, then `.html`), but the three stories' file sets never overlap
- T015 and T016 (Polish gate checks) can run in parallel

---

## Parallel Example

```bash
# Once T002/T003 (Foundational) are done, these three stories' work can proceed in parallel by
# different people/sessions, and User Story 2 never had to wait at all:
Task: "US1 — update clinic-admin-home.component.{ts,html,spec.ts}"
Task: "US2 — update appointments-list.component.{ts,html,spec.ts}"
Task: "US3 — update doctor-home.component.{ts,html,spec.ts}"
Task: "US4 — update patient-home.component.{ts,spec.ts}"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (T001)
2. Complete Phase 2: Foundational (T002-T003) — CRITICAL, blocks US1/US3/US4
3. Complete Phase 3: User Story 1 (T004-T006)
4. **STOP and VALIDATE**: Run `quickstart.md` Scenario 1 against just the Clinic Admin home
5. Demo if ready

### Incremental Delivery

1. Setup + Foundational → shared date-range helpers ready
2. Add User Story 1 → validate independently → demo (MVP!)
3. Add User Story 2 (independent of the above — could be done first or in parallel) → validate →
   demo
4. Add User Story 3 → validate independently → demo
5. Add User Story 4 → validate independently → demo
6. Polish (Phase 7) → full quickstart.md pass across every screen

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- User Story 2 (the Appointments tab split) has no dependency on the Foundational phase or on the
  other three stories — it can be built and delivered independently and in any order relative to them
- Commit after each task or logical group
- Stop at any checkpoint to validate a story independently
