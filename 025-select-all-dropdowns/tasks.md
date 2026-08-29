---

description: "Task list template for feature implementation"
---

# Tasks: Select All in Multi-Select Dropdowns

**Input**: Design documents from `appointment-scheduler-specs/025-select-all-dropdowns/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md) (states plainly it doesn't apply)

**Tests**: Included — per Constitution Principle V and this project's established convention.
This feature's entire test surface is one component's existing spec file.

**Organization**: This feature has exactly one user story (spec.md). Every task lives inside
`modules/appointment-scheduler-web-ui/src/app/scheduling/appointments/multi-select-filter/` —
paths below are relative to that directory unless given in full.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: Which user story this task belongs to (US1)
- Exact file paths are included in every task description

---

## Phase 1: Setup — not applicable

No new dependency, no backend involvement (plan.md Technical Context). Task numbering starts at
Phase 3.

## Phase 2: Foundational — not applicable

A single user story, entirely inside one already-existing component — no shared prerequisite work.

---

## Phase 3: User Story 1 - Selecting or clearing every option in one action (Priority: P1) 🎯 MVP

**Goal**: A "select all" checkbox inside `MultiSelectFilterComponent`'s panel — the one reusable
multi-select dropdown the whole application has today, already used for both the Appointments
page's Doctor and Patient filters (research.md #1) — that selects/clears every currently
search-visible option in one action, without disturbing a selection a search term is hiding.

**Independent Test**: Open the Doctor filter on the Appointments page, click "select all", confirm
every doctor becomes checked and the appointment list re-filters; click it again, confirm every
doctor becomes unchecked. Repeat for Patient. Type a search term first and confirm "select all"
only affects the options currently shown.

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T001 [US1] Extend `multi-select-filter.component.spec.ts`: `toggleSelectAll()` selects every
  currently-filtered option when none or only some are selected (Acceptance Scenarios 1, 3);
  calling it again when every filtered option is already selected clears exactly those (Acceptance
  Scenario 2); with a search term narrowing `filteredOptions()`, `toggleSelectAll()` leaves an
  already-selected id that the search is currently hiding untouched, in both the
  select-all-visible and clear-all-visible directions (FR-003, Acceptance Scenario 4, Edge Case 1);
  `allVisibleSelected()`/`someVisibleSelected()` report the correct checked/indeterminate state in
  each of the above cases; both report `false` when `filteredOptions()` is empty; each
  `toggleSelectAll()` call that changes the selection emits `selectionChange` with the full
  resulting id list, matching how every other selection change already emits (Edge Case 2 —
  manually unchecking one option afterward only affects that one) — write first, confirm it fails
  (`toggleSelectAll`/`allVisibleSelected`/`someVisibleSelected` don't exist yet)

### Implementation for User Story 1

- [X] T002 [US1] Update `multi-select-filter.component.ts`: import `MatCheckboxModule`; add
  `allVisibleSelected(): boolean` (non-empty `filteredOptions()` and every filtered id present in
  `selectedIds()`) and `someVisibleSelected(): boolean` (at least one, but not all, filtered ids
  selected) (research.md #4); add `toggleSelectAll(): void` — when `allVisibleSelected()`, removes
  every filtered id from `selectedIds()`; otherwise adds every filtered id to `selectedIds()` (a
  set union) — either way routed through the existing `onSelectionChange()` so
  `selectionChange` keeps emitting from exactly one place (research.md #3, #5). Makes T001 pass
- [X] T003 [US1] Update `multi-select-filter.component.html`: add a `<mat-checkbox>` row directly
  below the existing search `<input>`'s wrapper `<div>` and above the `@for` options loop, wrapped
  in its own `(click)="$event.stopPropagation()"` / `(keydown)="$event.stopPropagation()"` div
  matching the search box's existing pattern (research.md #2) — not a `mat-option`, so it never
  becomes part of `mat-select`'s own reported selection; `[checked]="allVisibleSelected()"`,
  `[indeterminate]="someVisibleSelected()"`, `(change)="toggleSelectAll()"`, labeled "Select all".
  Depends on T002

**Checkpoint**: User Story 1 — this feature's only story — is fully functional and independently
testable: the Doctor and Patient filters on the Appointments page (and any future consumer of this
same shared component) both offer select/clear-all, scoped correctly to whatever search is active.

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency and quality-gate verification.

- [X] T004 Run `npm test` and `npm run stylelint` in `modules/appointment-scheduler-web-ui` and
  confirm the full suite passes, including the extended `multi-select-filter.component.spec.ts`
  and the two existing `appointments-list.component.spec.ts` cases that already exercise this
  component indirectly
- [X] T005 Manually verify in a running app: open the Appointments page, exercise "select all" on
  both the Doctor and Patient filters, with and without an active search term, confirming the
  appointment list itself re-filters correctly each time — the one thing the component-level tests
  in T001 can't observe on their own (Constitution Development Workflow & Quality Gates — verify
  UI changes in a real browser). Stop any dev server started for this check once done —
  DONE: verified live against the real backend + Postgres (a seeded "Select-All QA Clinic" with 3
  doctors and 2 patients) — the checkbox renders inside the Doctor filter panel exactly as
  designed, selects all 3/clears all 3 on repeated clicks, and correctly leaves a
  search-hidden-but-already-selected option ("Sam Smith", hidden by a "da" search) untouched while
  selecting the two that matched — confirming FR-003 end-to-end, not just at the unit level. The
  frontend dev server was the user's own already-running instance (left running, not stopped, per
  Constitution's "don't stop a developer's own server" rule); the backend instance started for
  this check was stopped afterward

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup / Foundational (Phases 1-2)**: Not applicable — see notes above.
- **User Story 1 (Phase 3)**: The only story. No dependency on anything but Phase 1/2 (which have
  no tasks).
- **Polish (Phase 4)**: Depends on User Story 1 being complete.

### Within User Story 1

- T001 (test) before T002-T003 (implementation).
- T002 before T003 (the template binds to methods T002 adds).

### Parallel Opportunities

- None within this feature — every task touches one of three files in the same small,
  tightly-sequential chain (test → component logic → template). T004 and T005 within Polish are
  independent of each other.

---

## Implementation Strategy

### MVP First — User Story 1 (the whole feature)

1. Complete Phase 3 (User Story 1) — Phases 1-2 have no tasks.
2. **STOP and VALIDATE**: spec.md's five Acceptance Scenarios, in particular Scenario 4 (the
   search-scoping guarantee — this feature's one genuinely subtle behavior).
3. Complete Phase 4: Polish (automated gates + a real-browser check, stop any dev server).

---

## Notes

- [P] tasks touch different files with no dependency on an incomplete task — none apply here, this
  feature's three files form one strictly sequential chain.
- [Story] labels map every implementation task to spec.md's one user story for traceability.
- Commit after each task or logical group.
- No backend task exists in this list because this feature makes no backend change (plan.md
  Technical Context) — not an oversight.
