---

description: "Task list for Color-Coded Appointment Status"
---

# Tasks: Color-Coded Appointment Status

**Input**: Design documents from `appointment-scheduler-specs/014-appointment-status-colors/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, quickstart.md (no `contracts/` — frontend-only, no API change)

**Tests**: Included — plan.md/research.md explicitly call for a new `appointment-status-utils.spec.ts` and updated `appointments-list.component.spec.ts` cases (Constitution Principle V).

**Organization**: This feature has a single user story (P1). Tasks are grouped Setup → User Story 1 → Polish.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Maps the task to the user story it belongs to (US1)
- Include exact file paths in descriptions

## Path Conventions

Single web project — all paths are under `modules/appointment-scheduler-web-ui/`. `modules/appointment-scheduler-backend/` is not touched by this feature.

---

## Phase 1: Setup

**Purpose**: Confirm the existing inputs this feature reuses are in place — no new dependency, token, or scaffolding is needed (research.md #1, #3).

- [X] T001 Confirm the `AppointmentState` type exists in `modules/appointment-scheduler-web-ui/src/app/shared/models.ts` and that CSS custom properties `--mat-sys-error` and `--app-sys-success` are already defined in `modules/appointment-scheduler-web-ui/src/styles.scss` — both are reused as-is, nothing new to add here.

**Note**: No separate Foundational phase — this feature has only one user story, and it introduces no shared infrastructure beyond its own implementation tasks below.

---

## Phase 2: User Story 1 - Telling an appointment's status apart at a glance (Priority: P1) 🎯 MVP

**Goal**: Color an appointment's status *word* to match its state — red for CANCELLED, green for COMPLETED, the application's normal unchanged color for SCHEDULED — wherever status is shown as text (today: both tables in the Appointments tab), via one shared helper and two shared CSS classes, so a future screen inherits the same rule for free (FR-006).

**Independent Test**: Execute quickstart.md Scenarios 1-3 — log in as Clinic Admin, Doctor, and Patient in turn, open the Appointments tab, and confirm every CANCELLED row's status word is red, every COMPLETED row's is green, every SCHEDULED row's is unchanged, no row or cell background is tinted, and completing/cancelling an appointment updates its color once it appears in the Past-appointments table.

### Tests for User Story 1

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation (Constitution Principle V)**

- [X] T002 [P] [US1] Write unit tests for all three states in new file `modules/appointment-scheduler-web-ui/src/app/shared/appointment-status-utils.spec.ts`: `SCHEDULED` → `''`, `CANCELLED` → `'app-status-cancelled'`, `COMPLETED` → `'app-status-completed'` (fails until T004 creates the module)
- [X] T003 [P] [US1] Add rendered-status-class cases to `modules/appointment-scheduler-web-ui/src/app/scheduling/appointments/appointments-list.component.spec.ts`, asserting the status `<span>` in a CANCELLED row carries class `app-status-cancelled`, a COMPLETED row carries `app-status-completed`, and a SCHEDULED row carries neither — for both the Scheduled table and the Past-appointments table (fails until T007 updates the template)

### Implementation for User Story 1

- [X] T004 [US1] Create `appointmentStatusClass(state: AppointmentState): string` in new file `modules/appointment-scheduler-web-ui/src/app/shared/appointment-status-utils.ts`, matching the existing pure-function style of `shared/date-utils.ts`, to make T002 pass
- [X] T005 [P] [US1] Add `.app-status-cancelled { color: var(--mat-sys-error); }` and `.app-status-completed { color: var(--app-sys-success); }` to `modules/appointment-scheduler-web-ui/src/styles.scss`
- [X] T006 [US1] Import `appointmentStatusClass` and expose it on the component class in `modules/appointment-scheduler-web-ui/src/app/scheduling/appointments/appointments-list.component.ts` so the template can call it (depends on T004)
- [X] T007 [US1] In `modules/appointment-scheduler-web-ui/src/app/scheduling/appointments/appointments-list.component.html`, in both `matColumnDef="state"` blocks (Scheduled table and Past-appointments table), replace the bare `{{ appointment.state }}` with `<span [class]="appointmentStatusClass(appointment.state)">{{ appointment.state }}</span>` — coloring only the word, never the `<td>`/`<tr>` (depends on T005, T006; makes T003 pass)

**Checkpoint**: User Story 1 is fully functional and independently testable — T002/T003 now pass, and quickstart.md Scenarios 1-3 can be run live.

---

## Phase 3: Polish & Cross-Cutting Concerns

**Purpose**: Confirm automated gates and run final live validation.

- [X] T008 [P] Run `npm test` in `modules/appointment-scheduler-web-ui` — confirm T002/T003's new cases and the full existing suite all pass
- [X] T009 [P] Run `npm run stylelint` in `modules/appointment-scheduler-web-ui` — confirm no hardcoded-color violations in the two new rules from T005
- [X] T010 Execute quickstart.md Scenarios 1-3 live end-to-end (Clinic Admin, Doctor, and Patient logins) per `appointment-scheduler-specs/014-appointment-status-colors/quickstart.md` — per-status colors, word-only coloring (no row/background tint), and a live color update after Complete/Cancel
- [X] T011 Stop both local dev servers (backend `bootRun`, frontend `npm start`) started for live verification, per the project's Development Workflow & Quality Gates — N/A this run: both servers were already running under the developer's own IntelliJ debug session / `ng serve`, not started by this implementation, so they were left running rather than stopped

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — can start immediately
- **User Story 1 (Phase 2)**: Depends on Setup (T001) only
- **Polish (Phase 3)**: Depends on User Story 1 (Phase 2) being complete

### Within User Story 1

- T002 and T003 (tests) MUST be written and failing before their corresponding implementation tasks
- T004 makes T002 pass; T007 makes T003 pass
- T006 depends on T004 (imports the helper)
- T007 depends on T005 (CSS classes must exist) and T006 (component must expose the helper)

### Parallel Opportunities

- T002 and T003 can run in parallel (different files: a new spec file vs. an existing one)
- T005 can run in parallel with T002/T003/T004 (different file, no shared dependency — the CSS classes don't depend on the TS helper)
- T008 and T009 can run in parallel (independent commands, no shared file)

---

## Parallel Example: User Story 1

```bash
# Launch both test tasks together:
Task: "Write unit tests for appointmentStatusClass in shared/appointment-status-utils.spec.ts"
Task: "Add rendered-status-class cases to appointments-list.component.spec.ts"

# T005 can run alongside T004 (or the tests above) — different file, no dependency:
Task: "Add .app-status-cancelled/.app-status-completed to styles.scss"
```

---

## Implementation Strategy

### MVP First (and Only) Scope

This feature is a single P1 user story — there is no incremental multi-story delivery plan. Complete Setup → User Story 1 → Polish, in order:

1. Complete Phase 1: Setup (T001)
2. Complete Phase 2: User Story 1 (T002-T007) — test-first, then implementation
3. **STOP and VALIDATE**: Run the checkpoint after T007 — T002/T003 pass, quickstart.md Scenarios 1-3 confirmed live
4. Complete Phase 3: Polish (T008-T011)

## Notes

- [P] tasks = different files, no dependencies
- [US1] label maps every Phase 2 task to the feature's single user story
- Verify T002/T003 fail before implementing T004/T007
- No backend task exists in this list — nothing on the backend changes (research.md #1)
