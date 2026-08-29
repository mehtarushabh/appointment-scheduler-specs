---

description: "Task list template for feature implementation"
---

# Tasks: User Preferences

**Input**: Design documents from `appointment-scheduler-specs/026-user-preferences/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/user-preferences-api.yaml](./contracts/user-preferences-api.yaml), [quickstart.md](./quickstart.md)

**Tests**: Included — per Constitution Principle V and this project's established convention.
Backend paths are relative to
`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/` (or
`src/test/java/com/appointmentscheduler/` for tests) unless given in full; frontend paths are
relative to `modules/appointment-scheduler-web-ui/src/app/` unless given in full.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: Which user story this task belongs to (US1)
- Exact file paths are included in every task description

---

## Phase 1: Setup — not applicable

No new dependency (plan.md Technical Context). Task numbering starts at Phase 3.

## Phase 2: Foundational — not applicable

A single user story — no shared prerequisite work beyond that story's own tasks.

---

## Phase 3: User Story 1 - Choosing where you land after logging in (Priority: P1) 🎯 MVP

**Goal**: A "Preferences" section in Edit Profile (every role) with a "Default landing page"
dropdown, scoped to that role's own navigable pages plus Home; saving a non-Home choice takes
effect on the user's next login, never mid-session; a saved value that's no longer valid for the
caller falls back to Home automatically.

**Independent Test**: Log in as a Clinic Admin, set Default landing page to Appointments, log out
and back in, confirm landing on Appointments; confirm normal in-app navigation and page refresh
are unaffected; confirm a fresh account still lands on Home with no preference set.

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T001 [US1] Create `src/test/java/com/appointmentscheduler/integration/UserPreferencesControllerIT.java`: `GET /me/preferences` for a fresh account returns `defaultLandingPage: "/home"`; `PATCH /me/preferences` with a path already on the caller's own role's nav list saves and reads back correctly; `PATCH` with a path belonging to a *different* role (or a nonsense path) is rejected (400) with nothing changed; a value saved while valid that's no longer in the caller's current role's nav list (simulate by saving as one role, then re-checking the read path's fallback logic directly, or by asserting the service-level fallback — see research.md #5) reads back as `/home` rather than the stale value — write first, confirm it fails (nothing exists yet)

### Implementation for User Story 1 — Migration and entity

- [X] T002 [P] [US1] Create `src/main/resources/db/migration/V20__add_preferences_to_users.sql`: `ALTER TABLE users ADD COLUMN preferences JSONB NOT NULL DEFAULT '{}'` — additive, no destructive step needed (Constitution Principle IV)
- [X] T003 [P] [US1] Update `model/User.java`: add `preferences` field — `@Column(columnDefinition = "jsonb") @JdbcTypeCode(SqlTypes.JSON) private String preferences;` (research.md #1 — raw JSON text, not a typed object-graph mapping) + getter/setter, not a constructor parameter

### Implementation for User Story 1 — DTOs and service

- [X] T004 [P] [US1] Create `dto/UserPreferencesDtos.java`: `UserPreferencesResponse(String defaultLandingPage)`, `UpdateUserPreferencesRequest(@NotBlank String defaultLandingPage)`
- [X] T005 [US1] Create `service/UserPreferencesService.java`: a `Map<Role, Set<String>>` of each role's valid paths mirroring `shared/nav-links.ts` (research.md #5, `/home` always valid for every role); `getPreferences(userId)` deserializes the caller's stored `preferences` JSON via Jackson, returns `/home` if empty or if the stored value isn't in the caller's current valid set (research.md #5); `updatePreferences(userId, request)` rejects (`BadRequestException`) a submitted path outside the caller's valid set, otherwise serializes `{"defaultLandingPage": "..."}` back into the `preferences` column and returns the result. Makes T001 pass. Depends on T003, T004
- [X] T006 [US1] Create `controller/UserPreferencesController.java`: `GET/PATCH /api/v1/me/preferences`, delegating to `UserPreferencesService`. Depends on T005
- [X] T007 [US1] Update `modules/appointment-scheduler-backend/rest-api.http`: add `GET/PATCH /me/preferences` entries

### Implementation for User Story 1 — Frontend

- [X] T008 [P] [US1] Update `shared/models.ts`: new `UserPreferencesResponse { defaultLandingPage: string }`, `UpdateUserPreferencesRequest { defaultLandingPage: string }`
- [X] T009 [P] [US1] Create `shared/nav-links.ts`: move `NavLink`/`ROLE_NAV_LINKS` out of `core/shell/app-shell.component.ts` verbatim (research.md #4); update `app-shell.component.ts` to import them instead of declaring its own copy — no behavior change, `app-shell.component.spec.ts`'s existing nav-link assertions should keep passing unmodified since they test `navLinks()`'s output, not where the constant lives
- [X] T010 [US1] Create `shared/preferences/user-preferences.service.ts`: `getPreferences()`/`updatePreferences(request)`, following `ProfileService`'s page-load in-memory cache pattern (fetch once, reuse; update the cache on a successful save). Depends on T008
- [X] T011 [US1] Create `shared/preferences/preferences-section/preferences-section.component.ts(+.html+.spec.ts)`: a self-contained, independently-saved panel (matching every other Edit Profile section) with a dropdown listing "Home page" plus `ROLE_NAV_LINKS` for the current user's role (from `shared/nav-links.ts`), pre-filled from the input `UserPreferencesResponse`, saving via `UserPreferencesService.updatePreferences()` and emitting the result. Depends on T009, T010
- [X] T012 [US1] Update `core/edit-profile/edit-profile.component.ts(+.html)`: import and render `<app-preferences-section>` in **both** role branches, matching how the Photo section already appears in both (FR-001 applies to every role). Depends on T011
- [X] T013 [US1] Update `core/login/login.component.ts(+.spec.ts)`: on a successful `auth.login()`, call `userPreferencesService.getPreferences()` and `navigateByUrl(response.defaultLandingPage)` instead of the hardcoded `'/home'`; if that fetch errors, fall back to `navigateByUrl('/home')` rather than blocking the already-successful login (research.md #3, FR-006's "never prevent a successful login from completing"). Depends on T010

**Checkpoint**: User Story 1 — this feature's only story — is fully functional and independently
testable: every role can set, save, and use a default landing page, scoped correctly to their own
navigable pages, applied only at login, with a safe fallback to Home in every edge case.

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency and quality-gate verification.

- [X] T014 [P] Run `./gradlew.bat test` in `modules/appointment-scheduler-backend` and confirm the full suite passes
- [X] T015 [P] Run `npm test` and `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the full suite passes, including the new preferences service/component specs, the extended `login.component.spec.ts`, and the unmodified-but-now-differently-sourced `app-shell.component.spec.ts` nav-link assertions
- [X] T016 Execute `quickstart.md` Scenarios 1-6 against the running app. The in-session Browser pane could not render a live page this run (navigation/screenshot both failed against a confirmed-running dev server), so Scenarios 1, 2, and 4 were instead verified directly against the running backend via curl, using a throwaway-seeded Clinic Admin account (same seed-then-delete technique used earlier for feature 025): GET /me/preferences on a fresh account returned `/home`; PATCH to `/appointments` (a valid Clinic Admin page) saved and read back correctly; PATCH to `/my-schedule` (a Doctor-only page) and to a nonsense path both returned 400; the stale-value-falls-back-to-Home check was re-run directly via `UserPreferencesControllerIT`, passing standalone. Scenarios 2, 3, and 5 (dropdown scoping, login-only effect, section independence) are covered by `login.component.spec.ts` and `preferences-section.component.spec.ts`, both passing (T015). Scenario 6 (automated gates) already confirmed in T014/T015.
- [X] T017 Stop any local dev servers started for this feature's verification (Constitution Development Workflow & Quality Gates) — the backend (`bootRun`) and frontend (`ng serve`) dev servers started for T016 were both confirmed stopped (connection refused on 8080 and 5000) once verification completed; the throwaway `ScratchSeedTest.java` used to seed the verification account was deleted

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup / Foundational (Phases 1-2)**: Not applicable — see notes above.
- **User Story 1 (Phase 3)**: The only story. No dependency on anything but Phase 1/2 (which have
  no tasks).
- **Polish (Phase 4)**: Depends on User Story 1 being complete.

### Within User Story 1

- T001 (test) before T002-T013 (implementation).
- T002, T003 are independent files — parallel.
- T004 is independent of T002/T003 — parallel. T005 depends on T003, T004. T006 depends on T005.
  T007 depends on T006.
- T008 (frontend types) and T009 (nav-links extraction) are independent of the backend chain and
  of each other — parallel.
- T010 depends on T008. T011 depends on T009, T010. T012 depends on T011. T013 depends on T010
  (not T011/T012 — the login flow only needs the service, not the Edit Profile panel).

### Parallel Opportunities

- T002 and T003 within US1 (migration, entity field — independent files).
- T004 alongside T002/T003 — a different file, no shared dependency.
- T008 and T009 alongside the entire backend chain (T002-T007) — frontend types and the nav-links
  extraction have no backend dependency.
- T014 and T015 (Polish gate checks) in parallel.

---

## Implementation Strategy

### MVP First — User Story 1 (the whole feature)

1. Complete Phase 3 (User Story 1) — Phases 1-2 have no tasks.
2. **STOP and VALIDATE**: `quickstart.md` Scenarios 1-4, in particular Scenario 3 (the
   login-only-scoping guarantee) and Scenario 4 (the stale-value fallback).
3. Complete Phase 4: Polish (automated gates + full quickstart pass, stop dev servers).

---

## Notes

- [P] tasks touch different files with no dependency on an incomplete task.
- [Story] labels map every implementation task to spec.md's one user story for traceability.
- T009's `shared/nav-links.ts` extraction is a pure move, not a behavior change — its own
  correctness is covered by `app-shell.component.spec.ts`'s existing, unmodified assertions
  continuing to pass.
- This feature adds one purely additive migration (`V20`) — no backfill/drop pair is needed.
- Commit after each task or logical group.
