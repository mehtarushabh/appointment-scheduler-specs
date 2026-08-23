---

description: "Task list template for feature implementation"
---

# Tasks: Home Page

**Input**: Design documents from `appointment-scheduler-specs/003-home-page/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md,
contracts/home-page-api.yaml, quickstart.md

**Tests**: Constitution Principle V requires tests be written before or alongside new backend and
frontend behavior, and fail before the implementation that makes them pass — this feature has real
new behavior on both tiers (unlike feature 002's styling-only changes), so every implementation
task below is preceded by its own failing test task, following the codebase's existing patterns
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
`modules/appointment-scheduler-web-ui/`, both existing projects from Feature 001 (see plan.md
Project Structure — no new modules are introduced).

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Everything every user story's home page depends on — the new `GET /me` endpoint (so
the shell always knows the user's name/clinic without growing the auth response, per research.md
#1), the shared layout shell (FR-001's "title bar on every page"), the shared placeholder
component, and the restructured routing skeleton. No separate Foundational phase is needed beyond
this — it *is* the foundational work for this feature.

**⚠️ CRITICAL**: No user-story-specific home page can be added until this phase is complete.

### Backend

- [X] T001 [P] Create `modules/appointment-scheduler-backend/src/test/java/com/appointmentscheduler/integration/MeControllerIT.java` (mirroring the existing `*ControllerIT` Testcontainers style) with failing coverage for `GET /me`: a logged-in user's response includes non-null `firstName`/`lastName`; a `CLINIC_ADMIN` with a saved `Clinic` gets that clinic's name back as `clinicName`; a `SYSTEM_ADMIN` gets `clinicName: null`; an unauthenticated request gets `403` (matches this codebase's established convention — no custom `AuthenticationEntryPoint` is configured, confirmed against every other `*ControllerIT`'s missing-auth test)
- [X] T002 Create `MeResponse` (a standalone record — `firstName`, `lastName`, `clinicName` — matching the existing standalone `UserResponse`/`UserOnboardingRequest` style) in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/dto/MeResponse.java`, per `contracts/home-page-api.yaml`
- [X] T003 Add `getProfile(User user): MeResponse` to `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/service/AuthService.java` (inject `ClinicRepository`, look up the clinic's name when the user's existing `clinicId` is present); `login()` itself is unchanged (depends on T002)
- [X] T004 Create `MeController` in `modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/controller/MeController.java` — `GET /api/v1/me`, mirroring `PasswordController`'s shape (looks up the `User` via `UserRepository` by `principal.userId()`, delegates to `AuthService.getProfile()`), making T001 pass (depends on T003) — verified: full backend suite (33 tests) passes

### Frontend

- [X] T005 [P] Update `modules/appointment-scheduler-web-ui/src/app/core/auth.service.spec.ts` to cover the new chained `login()` behavior: mocks `POST /auth/login` then `GET /me`, asserts the merged session (`token`/`role`/`clinicId`/`firstName`/`lastName`/`clinicName`) is set on the signal and persisted to `sessionStorage`
- [X] T006 In `modules/appointment-scheduler-web-ui/src/app/core/auth.service.ts`: add `LoginResponse`/`MeResponse` types, extend the `AuthSession` interface with `firstName`, `lastName`, `clinicName`, and rewrite `login()` to chain `POST /auth/login` → `GET /me` (attaching the token the login call just returned via an explicit request header, so the call succeeds before the session signal itself is updated) and merge both responses into the one stored session, making T005 pass (depends on T005) — verified: 28/28 frontend tests pass
- [X] T007 [P] Write `modules/appointment-scheduler-web-ui/src/app/core/role.guard.spec.ts` covering the new `guestGuard`: returns `true` when no session exists; returns a `UrlTree` to `/home` when a session exists
- [X] T008 Add `guestGuard` (`CanMatchFn`) to `modules/appointment-scheduler-web-ui/src/app/core/role.guard.ts`, alongside the existing `authGuard`/`roleGuard`, making T007 pass (depends on T007) — verified: 30/30 frontend tests pass
- [X] T009 [P] Write `modules/appointment-scheduler-web-ui/src/app/shared/coming-soon/coming-soon.component.spec.ts` covering: renders a "not yet available" message using the `featureName` read from the route's `data`
- [X] T010 Create `ComingSoonComponent` in `modules/appointment-scheduler-web-ui/src/app/shared/coming-soon/coming-soon.component.ts` + `.html`, making T009 pass (depends on T009)
- [X] T011 [P] Write `modules/appointment-scheduler-web-ui/src/app/core/shell/app-shell.component.spec.ts` covering: title text is "Appointment scheduler" for `SYSTEM_ADMIN`/`PATIENT` and the session's `clinicName` for `CLINIC_ADMIN`/`DOCTOR`; nav links match FR-005 per role; selecting "Logout" calls `AuthService.logout()` and navigates to `/login` (depends on T006 for the extended `AuthSession` shape). Implementation note: the "Home" active state and hover feedback (FR-006/FR-007) are delegated entirely to Angular Material's built-in `routerLinkActive` + `mat-button` `color` binding and default ripple/hover states (research.md #5 — no custom CSS/color logic), so they're covered structurally via template wiring rather than a unit assertion
- [X] T012 Create `AppShellComponent` in `modules/appointment-scheduler-web-ui/src/app/core/shell/app-shell.component.ts` + `.html` + `.scss` (Material `MatToolbar` + `MatMenu`, title/nav links computed from `AuthService.currentUser()`, a `<router-outlet>` for children), making T011 pass (depends on T011) — verified: 41/41 frontend tests pass
- [X] T013 Restructure `modules/appointment-scheduler-web-ui/src/app/app.routes.ts`: wrap every authenticated route under a shell route (`path: ''`, `canMatch: [authGuard]`, `loadComponent: AppShellComponent`, with `children` including `{ path: '', pathMatch: 'full', redirectTo: 'home' }` first); apply `guestGuard` to the `login` route; remove the old standalone `{ path: '', redirectTo: 'login' }` entry (now redundant, per research.md #4) and the `/clinics` route entirely (research.md #3); add `appointments` and `schedule-appointment` children (`ComingSoonComponent`, route `data.featureName` set, no extra role guard — any authenticated user) and a `doctor/patients` child (`ComingSoonComponent`, `canMatch: [roleGuard('DOCTOR')]`, `data.featureName: 'Patients'`) (depends on T008, T010, T012). The four role-specific `home` entries are intentionally not added yet — each user story phase adds its own
- [X] T014 Simplify `modules/appointment-scheduler-web-ui/src/app/core/login/login.component.ts`: remove the per-role `landingRouteForRole()` switch added as an earlier hotfix, and navigate to `/home` directly on successful login (role dispatch now lives in `app.routes.ts`'s `home` `canMatch` entries) (depends on T013) — verified: `ng build` compiles cleanly, 41/41 frontend tests pass

**Checkpoint**: The shell renders correctly for any authenticated role, an already-logged-in user is
bounced away from `/login`, and the placeholder/routing skeleton exists. Each user story below now
only needs to add its own home component plus its own `home` route entry.

---

## Phase 2: User Story 1 - System Admin reviews and manages registered clinics from Home (Priority: P1) 🎯 MVP

**Goal**: The System Admin's Home page shows the shared shell (title "Appointment scheduler",
"Register new clinic" link) plus a "Registered Clinics" table (name/city/state) with expandable
rows showing full clinic + clinic admin detail, replacing the old plain `/clinics` list.

**Independent Test**: Log in as the System Admin and confirm the title bar, "Register new clinic"
link, and "Registered Clinics" table (including row expand/collapse) all work — quickstart.md
Scenario 1.

- [X] T015 [P] [US1] Write `modules/appointment-scheduler-web-ui/src/app/home/system-admin-home/system-admin-home.component.spec.ts` covering: table renders name/city/state columns from `ClinicOnboardingService.listClinics()`; a row expands to show full address, registered ID, and `firstClinicAdmin` info, and collapses again on a second click; two different rows can be expanded independently at once; an empty clinics list shows a clear empty-state message instead of an empty table
- [X] T016 [US1] Create `SystemAdminHomeComponent` in `modules/appointment-scheduler-web-ui/src/app/home/system-admin-home/system-admin-home.component.ts` + `.html` (`MatTable` with an expandable detail row, reusing the existing `ClinicOnboardingService.listClinics()` — no new HTTP call), making T015 pass (depends on T015)
- [X] T017 [US1] In `modules/appointment-scheduler-web-ui/src/app/app.routes.ts`, add the `SYSTEM_ADMIN` `home` child route entry (`canMatch: [roleGuard('SYSTEM_ADMIN')]`, `loadComponent: SystemAdminHomeComponent`) inside the shell's `children` (sequential with T013/T014 — same file)
- [X] T018 [US1] Delete the now-superseded `modules/appointment-scheduler-web-ui/src/app/onboarding/clinic-onboarding/clinic-list.component.ts` and `.html` (research.md #3 — nothing references them once T013 removed the `/clinics` route) — verified: `ng build` compiles cleanly, 45/45 frontend tests pass
- [ ] T019 [US1] Execute `appointment-scheduler-specs/003-home-page/quickstart.md` Scenario 1 (all 6 steps) against the running app + backend and confirm every expectation

**Checkpoint**: User Story 1 is fully functional and independently testable — the System Admin's
entire clinic-review workflow works end-to-end through the new Home page.

---

## Phase 3: User Story 2 - Clinic Admin reaches their clinic's sections from Home (Priority: P2)

**Goal**: The Clinic Admin's Home page shows the shared shell with the clinic's name as the title,
followed by Doctors/Patients (wired to the existing Feature 001 screens) and Appointments (the
shared placeholder).

**Independent Test**: Log in as a Clinic Admin and confirm the title bar, the Doctors/Patients
links, and the Appointments placeholder all work — quickstart.md Scenario 2.

- [X] T020 [P] [US2] Write `modules/appointment-scheduler-web-ui/src/app/home/clinic-admin-home/clinic-admin-home.component.spec.ts` covering: the component renders (minimal placeholder body per spec Assumptions — upcoming appointments are out of scope for this feature)
- [X] T021 [US2] Create `ClinicAdminHomeComponent` in `modules/appointment-scheduler-web-ui/src/app/home/clinic-admin-home/clinic-admin-home.component.ts` + `.html`, making T020 pass (depends on T020)
- [X] T022 [US2] In `modules/appointment-scheduler-web-ui/src/app/app.routes.ts`, add the `CLINIC_ADMIN` `home` child route entry (`canMatch: [roleGuard('CLINIC_ADMIN')]`, `loadComponent: ClinicAdminHomeComponent`) (sequential with T017 — same file) — verified: build + 48/48 tests pass
- [ ] T023 [US2] Execute `appointment-scheduler-specs/003-home-page/quickstart.md` Scenario 2 (all 4 steps) and confirm every expectation

**Checkpoint**: User Stories 1 and 2 both work independently.

---

## Phase 4: User Story 3 - Doctor reaches their sections from Home (Priority: P3)

**Goal**: The Doctor's Home page shows the shared shell with the clinic's name as the title,
followed by Patients and Appointments (both the shared placeholder, since no Doctor-facing page
exists yet for either).

**Independent Test**: Log in as a Doctor and confirm the title bar and both placeholder links work
— quickstart.md Scenario 3.

- [X] T024 [P] [US3] Write `modules/appointment-scheduler-web-ui/src/app/home/doctor-home/doctor-home.component.spec.ts` covering: the component renders (minimal placeholder body)
- [X] T025 [US3] Create `DoctorHomeComponent` in `modules/appointment-scheduler-web-ui/src/app/home/doctor-home/doctor-home.component.ts` + `.html`, making T024 pass (depends on T024)
- [X] T026 [US3] In `modules/appointment-scheduler-web-ui/src/app/app.routes.ts`, add the `DOCTOR` `home` child route entry (`canMatch: [roleGuard('DOCTOR')]`, `loadComponent: DoctorHomeComponent`) (sequential with T022 — same file) — verified: build + 48/48 tests pass
- [ ] T027 [US3] Execute `appointment-scheduler-specs/003-home-page/quickstart.md` Scenario 3 (both steps) and confirm every expectation

**Checkpoint**: User Stories 1, 2, and 3 all work independently.

---

## Phase 5: User Story 4 - Patient reaches their sections from Home (Priority: P4)

**Goal**: The Patient's Home page shows the shared shell with "Appointment scheduler" as the title,
followed by Schedule appointment and Appointments (both the shared placeholder).

**Independent Test**: Log in as a Patient and confirm the title bar and both placeholder links work
— quickstart.md Scenario 4.

- [X] T028 [P] [US4] Write `modules/appointment-scheduler-web-ui/src/app/home/patient-home/patient-home.component.spec.ts` covering: the component renders (minimal placeholder body)
- [X] T029 [US4] Create `PatientHomeComponent` in `modules/appointment-scheduler-web-ui/src/app/home/patient-home/patient-home.component.ts` + `.html`, making T028 pass (depends on T028)
- [X] T030 [US4] In `modules/appointment-scheduler-web-ui/src/app/app.routes.ts`, add the `PATIENT` `home` child route entry (`canMatch: [roleGuard('PATIENT')]`, `loadComponent: PatientHomeComponent`) (sequential with T026 — same file) — verified: build + 48/48 tests pass
- [ ] T031 [US4] Execute `appointment-scheduler-specs/003-home-page/quickstart.md` Scenario 4 (both steps) and confirm every expectation

**Checkpoint**: All four user stories now work independently — every role has a working Home page.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Final regression pass across all four stories together.

- [X] T032 Run the full backend test suite (`./gradlew test` in `modules/appointment-scheduler-backend`) and the full frontend test suite (`ng test` in `modules/appointment-scheduler-web-ui`) and confirm everything passes together — verified: 33/33 backend, 48/48 frontend
- [X] T033 [P] Run `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the new shell/home/`coming-soon` components introduce zero hardcoded colors (Feature 002's drift guard still holds) — verified: zero violations
- [ ] T034 Execute `appointment-scheduler-specs/003-home-page/quickstart.md`'s "Cross-cutting checks" section (persistent shell verified across every reachable page per role; theme conformance) as a final combined regression pass across all four stories

---

## Phase 7: Title Bar on Login, and Making It More Prominent (FR-014, FR-015, FR-016)

**Purpose**: Requested after initial delivery — show the same title bar on the login screen (title
only, no nav/dropdown), give it a strong visible background color, and keep it pinned to the top of
the viewport on scroll. See research.md #8 for the full design rationale.

- [X] T035 [P] Add `rootRedirectGuard` coverage to `modules/appointment-scheduler-web-ui/src/app/core/role.guard.spec.ts`: redirects the bare root to `/login` when no session exists, to `/home` when one does
- [X] T036 Add `rootRedirectGuard` (`CanMatchFn`) to `modules/appointment-scheduler-web-ui/src/app/core/role.guard.ts`, making T035 pass — replaces the old static `{ path: '', redirectTo: 'home' }` child redirect now that the shell can no longer assume authentication (depends on T035)
- [X] T037 [P] Update `modules/appointment-scheduler-web-ui/src/app/core/shell/app-shell.component.spec.ts` to cover the logged-out ("guest") case: `title()` defaults to "Appointment scheduler" with no session, and no "Home"/nav links/"Logout" render
- [X] T038 Update `AppShellComponent` (`modules/appointment-scheduler-web-ui/src/app/core/shell/app-shell.component.ts` + `.html` + `.scss`) to render the reduced guest bar, making T037 pass: `title()` defaults to "Appointment scheduler" when logged out; nav links and the user menu are wrapped in `@if (loggedIn())`; the toolbar gets `color="primary"` (FR-015 — the shared theme's color, not a hardcoded value) and `position: sticky; top: 0;` (FR-016); the active-link highlight moves from `color="primary"` to `color="accent"` since `primary` would now be invisible against a primary-colored toolbar (depends on T037)
- [X] T039 Restructure `modules/appointment-scheduler-web-ui/src/app/app.routes.ts`: move the `login` route inside the shell's `children` (so it renders the shell too, FR-014); remove `canMatch: [authGuard]` from the shell's own route (it can no longer gate access to itself, since `login` must render unauthenticated); replace the child `{ path: '', pathMatch: 'full', redirectTo: 'home' }` with `{ path: '', pathMatch: 'full', canMatch: [rootRedirectGuard] }`; add an explicit `canMatch: [authGuard]` to `change-password`, `appointments`, and `schedule-appointment` (they previously relied on the parent's blanket guard) (depends on T036, T038)
- [X] T040 Run the full backend test suite, the full frontend test suite, `ng build`, and `npm run stylelint` together and confirm everything still passes after the routing restructure — verified: 33/33 backend, 51/51 frontend, clean build, zero lint violations
- [X] T041 Fix: the `rootRedirectGuard` route (`{ path: '', pathMatch: 'full', canMatch: [rootRedirectGuard] }`) crashed the app at startup (`NG04014`) because Angular's route validator requires one of `component`/`loadComponent`/`redirectTo`/`children`/`loadChildren` on every route, and this one had none — add `children: []` (never actually rendered, since the guard always returns a `UrlTree`) in `modules/appointment-scheduler-web-ui/src/app/app.routes.ts`. Add `modules/appointment-scheduler-web-ui/src/app/app.routes.spec.ts`, a regression test that builds the real `Router` with the real `routes` config — the guard-level unit tests in T035 call `rootRedirectGuard` directly and never exercise Angular's route-shape validation, so this class of bug needs its own test — verified: 52/52 frontend tests pass, manual browser check confirms the app loads

**Checkpoint**: The title bar now appears everywhere, including login, styled prominently and
pinned to the top of the viewport; every prior user story's behavior is unaffected.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — can start immediately. No separate Foundational phase
  exists for this feature (see Phase 1 note above). Backend (T001–T004) and frontend (T005–T014)
  work streams are independent of each other and can proceed in parallel.
- **User Story 1 (Phase 2)**: Depends on Setup (Phase 1) completion — needs the shell, the routing
  skeleton, and the merged session data to render correctly.
- **User Story 2 (Phase 3)**: Depends on Setup (Phase 1). Not dependent on User Story 1, but its
  route-entry task (T022) touches the same `app.routes.ts` file as T017, so must be applied after
  it (file-based sequencing, not a business dependency).
- **User Story 3 (Phase 4)**: Same as User Story 2 — depends on Setup only; its route-entry task
  (T026) sequences after T022 for the same file-based reason.
- **User Story 4 (Phase 5)**: Same pattern — depends on Setup only; its route-entry task (T030)
  sequences after T026.
- **Polish (Phase 6)**: Depends on all four user stories being complete.

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Setup (Phase 1). No dependency on Users Stories 2–4.
- **User Story 2 (P2)**: Can start after Setup (Phase 1). No dependency on User Story 1's *content*,
  only file-sequencing on `app.routes.ts` as noted above.
- **User Story 3 (P3)**: Same — no content dependency on Stories 1–2, only file-sequencing.
- **User Story 4 (P4)**: Same — no content dependency on Stories 1–3, only file-sequencing.

### Parallel Opportunities

- T001 (backend test), T005 (auth.service.spec.ts update), T007 (guard test), T009 (coming-soon
  test) have no prerequisites and can all start in parallel; T011 depends only on T006.
- Each story's spec-writing task (T015, T020, T024, T028) can be written in parallel with the other
  stories' spec-writing tasks — different files, no dependency between stories' content.
- A team of four could take one story each in parallel after Setup completes, integrating their
  `app.routes.ts` route-entry additions sequentially at the end.

---

## Parallel Example: Setup

```bash
# These have no prerequisites and can start together:
Task: "Create MeControllerIT.java with failing GET /me coverage"
Task: "Update auth.service.spec.ts for the new chained login() behavior"
Task: "Write role.guard.spec.ts for the new guestGuard"
Task: "Write coming-soon.component.spec.ts"
```

---

## Implementation Strategy

### MVP First (Setup + User Story 1 Only)

1. Complete Phase 1: Setup (T001–T014)
2. Complete Phase 2: User Story 1 (T015–T019)
3. **STOP and VALIDATE**: The System Admin's entire Home experience works end-to-end
4. Every other authenticated screen already renders correctly under the shared shell even before
   Stories 2–4 add their own home content, since Setup wired the shell to every route already

### Incremental Delivery

1. Setup → `GET /me` + shell + routing skeleton ready
2. Add User Story 1 → test independently → System Admin's Home is fully real (MVP!)
3. Add User Story 2 → test independently → Clinic Admin's Home works
4. Add User Story 3 → test independently → Doctor's Home works
5. Add User Story 4 → test independently → Patient's Home works
6. Polish → one final combined regression pass across all four

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Every implementation task is preceded by its own test task per Constitution Principle V —
  write the test, confirm it fails, then implement until it passes
- `app.routes.ts` is touched by Setup and by every user story's route-entry task; these must run
  sequentially regardless of which stories are otherwise being worked in parallel
- Commit after each task or logical group
- Stop at each phase's checkpoint to validate that story independently before starting the next
