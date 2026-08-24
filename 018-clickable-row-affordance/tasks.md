---

description: "Task list for Clickable Row Hover Affordance & Leave Button Placement"
---

# Tasks: Clickable Row Hover Affordance & Leave Button Placement

**Input**: Design documents from `appointment-scheduler-specs/018-clickable-row-affordance/`

**Prerequisites**: plan.md, spec.md, research.md, quickstart.md (`data-model.md`/`contracts/` are
not produced for this feature — plan.md explains why: no entity, state, or API of any kind)

**Tests**: This project's constitution (Principle V) requires tests for new frontend behavior, but
also establishes (Testing Standards) that real cursor rendering and real flexbox layout are not
meaningfully observable through this app's jsdom-based component tests — so the meaningfully
testable part of User Story 1 (does the row actually carry the new class) gets a unit assertion,
sequenced alongside its template change per this project's own established precedent (Feature 017
tasks.md); the visual outcome for both stories is verified manually via `quickstart.md` instead.

**Organization**: Tasks are grouped by user story (spec.md) to enable independent implementation
and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: Which user story this task belongs to (US1, US2)
- Every task names its exact file path(s)

## Path Conventions

- Frontend only: `modules/appointment-scheduler-web-ui/src/...` — this feature makes no backend change.

---

## Phase 1: Setup — not applicable

No new dependency, build tool, or project scaffolding (plan.md Technical Context). Task numbering
starts at Phase 3.

## Phase 2: Foundational — not applicable

Nothing is shared/blocking between the two user stories — they touch entirely different files
(four unrelated table components for User Story 1; one unrelated schedule screen for User Story
2). Per Constitution Principle I, this is stated explicitly rather than left as a silent gap.

---

## Phase 3: User Story 1 - A clickable table row visibly invites clicking (Priority: P1) 🎯 MVP

**Goal**: Every table row that already has its own click behavior today shows a pointer/hand
cursor on hover, via one new shared CSS class applied in each of the four places that need it.

**Independent Test**: Hover over a row in each of the Patients (Clinic Admin), Patients (Doctor),
Doctors, and Registered Clinics tables and confirm the pointer/hand cursor in all four; hover over
a row in a non-clickable table (Appointments, a Doctor's leave tables) and confirm no change — per
quickstart.md Scenarios 1-2.

- [X] T001 [P] [US1] Add `.app-clickable-row { cursor: pointer; }` to the shared stylesheet, alongside the existing "Feature 008: shared layout conventions" rules (`.app-page`, `.app-page-header`, `.app-field-row`) in `modules/appointment-scheduler-web-ui/src/styles.scss`
- [X] T002 [P] [US1] Add `class="app-clickable-row"` to the `<tr mat-row>` element in `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-list.component.html`; add an assertion to `modules/appointment-scheduler-web-ui/src/app/onboarding/patient-onboarding/patient-list.component.spec.ts` confirming the rendered row carries that class
- [X] T003 [P] [US1] Same as T002 for the Doctor's own Patients list, in `modules/appointment-scheduler-web-ui/src/app/doctor/patients/doctor-patient-list.component.html` and `.../doctor-patient-list.component.spec.ts`
- [X] T004 [P] [US1] Same as T002 for the Doctors list, in `modules/appointment-scheduler-web-ui/src/app/onboarding/doctor-onboarding/doctor-list.component.html` and `.../doctor-list.component.spec.ts`
- [X] T005 [P] [US1] Same as T002 for the Registered Clinics table specifically (System Admin home has only this one clickable-row table today), in `modules/appointment-scheduler-web-ui/src/app/home/system-admin-home/system-admin-home.component.html` and `.../system-admin-home.component.spec.ts`

**Checkpoint**: User Story 1 is fully functional and independently testable — every currently-
clickable table row shows the pointer/hand cursor; no non-clickable table is affected.

---

## Phase 4: User Story 2 - The "Add leave" action sits beside the "My schedule" heading (Priority: P2)

**Goal**: The Doctor's My Schedule screen's existing `.app-page-header` markup (heading + "Add
leave" button) gets the same flex/right-aligned layout every other screen using that shared class
already has, via a small component-scoped style addition — not a change to the shared rule itself
(research.md #1 explains why: broadening the shared rule would double-pad `clinic-settings`'
unrelated header, which has the identical DOM shape but no button).

**Independent Test**: Log in as a Doctor, open My Schedule, and confirm "Add leave" appears on the
same line as the "My schedule" heading, at the right — per quickstart.md Scenario 3.

- [X] T006 [US2] Add `display: flex; align-items: center; justify-content: space-between;` scoped to `.app-page-header` in `modules/appointment-scheduler-web-ui/src/app/scheduling/doctor-schedule/doctor-schedule.component.scss` (currently empty apart from a comment). No `.ts` or `.html` change — the existing markup already has the right shape (research.md #1)

**Checkpoint**: User Stories 1 AND 2 both work — every clickable row shows the pointer/hand cursor,
and My Schedule's primary action sits beside its heading.

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency and quality-gate verification across both stories.

- [X] T007 [P] Execute quickstart.md Scenarios 1-3 end-to-end against the running app and confirm every expected outcome (the actual verification for this feature's visual/layout outcome — research.md #4). **Verified live**, via real computed styles (not just class presence): all four clickable tables (Patients [Clinic Admin], Doctors, Patients [Doctor], Registered Clinics [System Admin]) show `getComputedStyle(row).cursor === 'pointer'`; Appointments' rows show `cursor: 'auto'` (unaffected); My Schedule's "Add leave" button and heading share the same vertical center (`display: flex`/`align-items: center`/`justify-content: space-between` all confirmed applied); `clinic-settings`' header confirmed completely unaffected (`display: block`, zero padding change) — the specific regression research.md #1/#2 was written to avoid.
- [X] T008 [P] Run the full frontend suite and stylelint (`npm test`, `npm run stylelint`) and confirm the existing suite passes unchanged alongside the four new class-presence assertions, with zero hardcoded-color violations (this feature introduces no color, only a cursor property and a flex layout)
- [X] T009 Stop any local dev servers started for manual verification (Constitution Development Workflow & Quality Gates). Both the frontend and backend dev servers used for T007's verification were already running before this implementation session touched them (this feature makes no backend change, so the backend's state is irrelevant to it either way) — per the constitution's rule, servers a human developer already had running are left alone, not stopped.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup / Foundational (Phases 1-2)**: Not applicable — see notes above.
- **User Story 1 (Phase 3)**: No dependency on User Story 2. This is the MVP.
- **User Story 2 (Phase 4)**: No dependency on User Story 1 — entirely different files.
- **Polish (Phase 5)**: Depends on both user stories being complete.

### Within User Story 1

- T001 (the shared CSS rule) has no file-level dependency on T002-T005 (each is a template
  attribute addition, which compiles and renders fine — just without the visual effect — whether
  or not the class is defined yet) and vice versa; all five are listed [P]. In practice, doing
  T001 first makes the others visually confirmable as you go, but nothing blocks working in any
  order.
- T002-T005 touch four entirely different components — fully parallel with each other.

### Parallel Opportunities

- All of Phase 3 (T001-T005) in parallel — five different files, no dependency between them.
- T007 and T008 in parallel in Phase 5 (independent verification checks).

---

## Parallel Example: User Story 1

```bash
# All five can start together:
Task: "Add .app-clickable-row to styles.scss"
Task: "Add the class to patient-list's row + spec assertion"
Task: "Add the class to doctor-patient-list's row + spec assertion"
Task: "Add the class to doctor-list's row + spec assertion"
Task: "Add the class to system-admin-home's Registered Clinics row + spec assertion"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 3 (User Story 1) — Phases 1-2 have no tasks.
2. **STOP and VALIDATE**: quickstart.md Scenarios 1-2, independently.
3. Deploy/demo if ready — this alone delivers the hover-cursor affordance across every clickable table.

### Incremental Delivery

1. User Story 1 → validate → deploy/demo (MVP: hover cursor on all four clickable tables).
2. User Story 2 → validate → deploy/demo ("Add leave" repositioned).
3. Polish → full regression + quickstart pass.

### Parallel Team Strategy

Given this feature's size (6 implementation tasks, each a few lines), splitting it across multiple
developers offers no real benefit — one person can complete both stories faster than the
coordination overhead of splitting them would cost. If staffed anyway, User Story 1 (five
independent files) and User Story 2 (one unrelated file) can be taken by two different people with
zero risk of conflict.

---

## Notes

- [P] tasks touch different files with no dependency on an incomplete task.
- [Story] labels map every implementation task to spec.md's user stories for traceability.
- Commit after each task or logical group.
- Stop at the Phase 3 checkpoint to validate User Story 1 independently before continuing.
- This feature adds no migration, no new endpoint, and no new npm dependency — Phase 1 and Phase 2
  having zero tasks is a direct, intentional consequence of that small footprint, not an oversight.
