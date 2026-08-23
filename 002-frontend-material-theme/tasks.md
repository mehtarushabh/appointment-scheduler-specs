---

description: "Task list template for feature implementation"
---

# Tasks: Consistent Material Design Theme Across the Web App

**Input**: Design documents from `appointment-scheduler-specs/002-frontend-material-theme/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, quickstart.md

**Tests**: This feature adds one automated quality gate (a Stylelint rule) per plan.md's Constitution
Check (Principle V); beyond that, verification is the manual quickstart.md scenarios rather than
new unit/integration tests, since no component behavior changes — only styling.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing
of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2)
- Include exact file paths in descriptions

## Path Conventions

All paths are inside the existing `modules/appointment-scheduler-web-ui/` Angular project (the only
module touched by this feature — see plan.md Project Structure). No backend paths are involved.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Add the style-drift guard (research.md #3) that both user stories rely on to keep the
shared theme from being undermined by future one-off styling. No Foundational (Phase 2) work is
needed beyond this — the theme itself already exists (research.md #1), so there is no shared
core infrastructure left to build before user story work can start.

- [X] T001 Add `stylelint` and `postcss-scss` as new devDependencies in `modules/appointment-scheduler-web-ui/package.json`, then run `npm install` (implementation note: `stylelint-config-standard-scss` was swapped for a direct, minimal rule set — see `.stylelintrc.json` — because its full standard ruleset flagged pre-existing, unrelated formatting style in `styles.scss`/`app.scss` that is out of this feature's scope; `postcss-scss` alone provides the SCSS syntax parser needed)
- [X] T002 Create `modules/appointment-scheduler-web-ui/.stylelintrc.json` with rules disallowing hardcoded hex colors, named colors, and `rgb()`/`rgba()`/`hsl()`/`hsla()` literals in `.scss`/`.css` files (so component styling must use the shared theme's Material system tokens instead)
- [X] T003 Add an npm script `"stylelint": "stylelint \"src/**/*.scss\""` to `modules/appointment-scheduler-web-ui/package.json`
- [X] T004 Run `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm zero violations against the current codebase (baseline pass, per research.md #2's finding that no hardcoded colors exist today) — confirmed, exit code 0

**Checkpoint**: The drift guard is in place and passing on a clean baseline — user story work can now begin.

---

## Phase 2: User Story 1 - Consistent look and feel while using the app (Priority: P1) 🎯 MVP

**Goal**: Every screen in the application draws its colors, typography, and component styling from
the single shared Material theme, and any new screen inherits it automatically with no extra work.

**Independent Test**: Navigate every route in the app and confirm colors/typography/component
styling match across all of them (quickstart.md Scenario 1); confirm the drift guard rejects a
deliberately introduced hardcoded color and that a trivial new component matches the theme with
zero custom CSS (quickstart.md Scenario 2).

### Implementation for User Story 1

- [X] T005 [US1] In `modules/appointment-scheduler-web-ui/src/styles.scss`, add a rule styling `[role="alert"]` with the theme's system error color token (`var(--mat-sys-error)`), closing the one styling gap found in research.md #2 — this is the single central-place fix (FR-002) that brings all six existing inline validation-error messages into the shared theme (FR-005, FR-006): `src/app/core/login/login.component.html`, `src/app/core/change-password/change-password.component.html`, `src/app/onboarding/clinic-admin-onboarding/clinic-admin-onboarding-form.component.html`, `src/app/onboarding/clinic-onboarding/clinic-onboarding-form.component.html`, `src/app/onboarding/doctor-onboarding/doctor-onboarding-form.component.html`, `src/app/onboarding/patient-onboarding/patient-onboarding-form.component.html` — verified `npm run stylelint` still passes and `ng build` compiles cleanly
- [ ] T006 [P] [US1] Run `ng serve` in `modules/appointment-scheduler-web-ui` and execute quickstart.md Scenario 1: visit every route (`/login`, `/clinics`, `/clinics/new`, `/doctors`, `/doctors/new`, `/patients`, `/patients/new`, `/my-clinics`, `/clinic-admins/new`, `/change-password`) and confirm colors, typography, and component styling are visually consistent across all of them (FR-001, SC-001)
- [ ] T007 [US1] In `modules/appointment-scheduler-web-ui`, execute quickstart.md Scenario 2 steps 1–2: run `npm run stylelint` (expect pass), then temporarily add a hardcoded color (e.g. `color: #ff0000;`) to `src/app/app.scss`, re-run `npm run stylelint` (expect it to fail on that declaration), then revert the temporary change — proves the guard added in Phase 1 actually catches drift (FR-002, FR-003, SC-001)
- [ ] T008 [P] [US1] In `modules/appointment-scheduler-web-ui/src/app/app.html`, temporarily add a trivial placeholder element built only from standard Angular Material components (e.g. a `mat-card` with a `mat-flat-button`) with zero custom CSS, confirm in the running app (T006) that it visually matches the rest of the application with no additional styling required, then remove the placeholder (FR-003, SC-003)

- [X] T013 [US1] In `modules/appointment-scheduler-web-ui/src/styles.scss`, add a rule constraining every `form` element to a centered, comfortable-width layout (`max-width` + `margin: ... auto`), so login, change password, and every onboarding form are horizontally centered instead of left-aligned against the browser edge (FR-007, added after manual testing surfaced this gap; does not affect the list/table screens, which use `<table>` rather than `<form>`) — verified `npm run stylelint` and `ng build` both pass

**Checkpoint**: At this point, User Story 1 is fully functional and independently verified — every existing screen is visually consistent and the guard against future drift is proven to work.

---

## Phase 3: User Story 2 - Readable, accessible styling (Priority: P2)

**Goal**: Text and interactive controls across the application meet WCAG 2.1 AA color-contrast
requirements, and interaction states (hover, focus, disabled, error) render consistently everywhere.

**Independent Test**: Run a Lighthouse accessibility audit against every screen and confirm no
color-contrast findings; confirm error text and hover/focus states look the same on every screen
(quickstart.md Scenario 3).

### Implementation for User Story 2

- [ ] T009 [US2] With `ng serve` running in `modules/appointment-scheduler-web-ui` (T006) and the error-text fix in place (`src/styles.scss`, T005), open Chrome DevTools' Lighthouse panel and run an Accessibility audit against each of the ten routes listed in T006, confirming no color-contrast findings (FR-004, SC-002, quickstart.md Scenario 3 step 1)
- [ ] T010 [P] [US2] On each of the six screens edited in T005 (`login.component.html`, `change-password.component.html`, `clinic-admin-onboarding-form.component.html`, `clinic-onboarding-form.component.html`, `doctor-onboarding-form.component.html`, `patient-onboarding-form.component.html`, all under `modules/appointment-scheduler-web-ui/src/app/`), submit invalid input to trigger the inline validation error and confirm the message now renders in the theme's system error color rather than default unstyled text (verifies T005; FR-004, FR-005, quickstart.md Scenario 3 step 2)
- [ ] T011 [P] [US2] In the running app (`modules/appointment-scheduler-web-ui`, T006), tab through each form's fields and buttons with the keyboard and hover each button with the mouse, confirming focus and hover states render with the same visual treatment (outline/ripple/color shift) on every screen, per research.md #5's decision to rely on Angular Material's built-in state handling — no code change expected, verification only (FR-005, quickstart.md Scenario 3 step 3)

**Checkpoint**: All user stories are now independently functional — the application is both visually consistent and accessible.

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Final regression pass across both user stories together.

- [ ] T012 Re-run `appointment-scheduler-specs/002-frontend-material-theme/quickstart.md` Scenarios 1–3 end-to-end in `modules/appointment-scheduler-web-ui` after T005–T011 are complete, confirming nothing regressed between stories (full app: consistent theme, working drift guard, passing accessibility audit)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — can start immediately. No separate Foundational phase exists for this feature (see Phase 1 note above).
- **User Story 1 (Phase 2)**: Depends on Setup (Phase 1) completion — the drift guard (T001–T004) must exist before T007 can demonstrate it catches a violation.
- **User Story 2 (Phase 3)**: Depends on Setup (Phase 1); T009 and T010 also depend on T005 (the error-text fix) being in place, since they verify its contrast and styling. T011 has no dependency on User Story 1 beyond the app running.
- **Polish (Phase 4)**: Depends on both user stories (Phases 2 and 3) being complete.

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Setup (Phase 1). No dependency on User Story 2.
- **User Story 2 (P2)**: Can start after Setup (Phase 1) for T011; T009 and T010 additionally need T005 (from User Story 1) done first, since they verify that specific fix. In practice, complete User Story 1 first (it's the MVP) and User Story 2 immediately after.

### Parallel Opportunities

- T006 and T008 (both [US1]) can run in parallel once T005 is done — different verification activities, no file conflicts.
- T010 and T011 (both [US2]) can run in parallel — different verification activities, no file conflicts.
- T001–T004 (Setup) are a short linear chain (each depends on the previous) and are not marked [P].

---

## Parallel Example: User Story 1

```bash
# After T005 (error-text fix) is complete, run these together:
Task: "Visit every route and confirm consistent styling (quickstart.md Scenario 1)"
Task: "Add a placeholder Material-only component and confirm it matches the theme with zero custom CSS (quickstart.md Scenario 2 step 3)"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (T001–T004)
2. Complete Phase 2: User Story 1 (T005–T008)
3. **STOP and VALIDATE**: Every screen is visually consistent and the drift guard works
4. This alone delivers the feature's primary value (SC-001, SC-003, SC-004)

### Incremental Delivery

1. Setup → drift guard ready
2. Add User Story 1 → test independently → the app is visually consistent (MVP!)
3. Add User Story 2 → test independently → the app is also verified accessible
4. Polish → one final combined regression pass

## Notes

- [P] tasks = different files/activities, no dependencies
- [Story] label maps task to specific user story for traceability
- This feature has no backend, data-model, or contracts work — all tasks are frontend-only, per plan.md
- SC-004 (usability-review agreement on visual consistency) is a qualitative stakeholder review metric, not an engineering task, and is intentionally not represented as a task above
- Commit after each task or logical group
- Stop at the Phase 2 checkpoint to validate User Story 1 independently before starting User Story 2
