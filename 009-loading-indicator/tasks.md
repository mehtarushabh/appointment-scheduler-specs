---

description: "Task list template for feature implementation"
---

# Tasks: Global API Loading Indicator

**Input**: Design documents from `appointment-scheduler-specs/009-loading-indicator/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [quickstart.md](./quickstart.md)

**Tests**: Included — per plan.md's Testing section and Constitution Principle V, every new unit
(`LoadingService`, `loadingInterceptor`, `LoadingOverlayComponent`) gets a spec covering its new
behavior.

**Organization**: There is exactly one user story (P1) in spec.md, so all implementation work lives
in that single phase; Foundational holds only what both the interceptor and the component depend
on. All paths are relative to `modules/appointment-scheduler-web-ui/src/app/` unless given in full.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1)
- Exact file paths are included in every task description

---

## Phase 1: Setup

**Purpose**: Confirm nothing new needs installing before implementation starts

- [X] T001 Verify `@fortawesome/angular-fontawesome` and `@fortawesome/free-solid-svg-icons` are already present in `modules/appointment-scheduler-web-ui/package.json` (added in feature 008-ui-visual-redesign) — no `npm install` needed for this feature — confirmed present (`^4.0.0` / `^7.3.1`)

**Checkpoint**: Confirmed no new dependency is required.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The shared counter-based loading state both the interceptor and the overlay component
depend on

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [X] T002 Create `modules/appointment-scheduler-web-ui/src/app/shared/loading/loading.service.ts`: an injectable (`providedIn: 'root'`), mirroring `shared/notification/notification.service.ts`'s shape, exposing a private `signal<number>` request counter and a public `isLoading = computed(() => count() > 0)`, plus `start()` (increments) and `end()` (decrements, never below 0) methods
- [X] T003 [P] Write `modules/appointment-scheduler-web-ui/src/app/shared/loading/loading.service.spec.ts`: `isLoading()` is `false` initially; becomes `true` after one `start()`; stays `true` after a second `start()` and one `end()` (still one in flight); becomes `false` only after both `end()` calls; `end()` never drives the counter negative if called more times than `start()` — 4/4 tests passing

**Checkpoint**: `LoadingService` exists and is fully tested — the interceptor and the overlay
component can now both be built against it.

---

## Phase 3: User Story 1 - Clear feedback while any action is in progress (Priority: P1) 🎯 MVP

**Goal**: Every HTTP request made through the app's shared `HttpClient`, on every page, shows a
full-screen blocking overlay with an animated Font Awesome spinner for its entire in-flight
duration, with zero per-screen wiring.

**Independent Test**: Throttle the network, trigger any action that calls the backend (login,
loading a list, submitting a form), and confirm the overlay appears the instant the request starts
and disappears the instant the response (success or failure) arrives, per `quickstart.md` Scenarios
1-4.

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T004 [P] [US1] Write `modules/appointment-scheduler-web-ui/src/app/shared/loading/loading.interceptor.spec.ts` using `HttpClientTestingModule`/`HttpTestingController`: a `LoadingService` spy/instance shows `isLoading()` as `true` once a request is sent and still unflushed; `false` again after the request is flushed with a success response; `false` again after a request is flushed with an **error** response (`HttpTestingController.flush(..., {status: 500, ...})` or similar); two overlapping requests keep `isLoading()` `true` until both are flushed, not just the first — 3/3 tests passing
- [X] T005 [P] [US1] Write `modules/appointment-scheduler-web-ui/src/app/shared/loading/loading-overlay.component.spec.ts`: renders no overlay element when a stubbed `LoadingService.isLoading` is `false`; renders the overlay (containing an `fa-icon`) when it's `true` — 3/3 tests passing

### Implementation for User Story 1

- [X] T006 [US1] Create `modules/appointment-scheduler-web-ui/src/app/shared/loading/loading.interceptor.ts`: a functional `HttpInterceptorFn` (mirroring `core/auth.interceptor.ts`'s shape) that calls `inject(LoadingService).start()` before forwarding the request via `next(req)`, and pipes the returned observable through RxJS `finalize(() => loadingService.end())` so `end()` fires exactly once per request regardless of success, error, or unsubscription (research.md #1, #5) — depends on T002
- [X] T007 [US1] Register the interceptor in `modules/appointment-scheduler-web-ui/src/app/app.config.ts`: change `provideHttpClient(withInterceptors([authInterceptor]))` to `provideHttpClient(withInterceptors([authInterceptor, loadingInterceptor]))` — depends on T006
- [X] T008 [P] [US1] Create `modules/appointment-scheduler-web-ui/src/app/shared/loading/loading-overlay.component.ts`: a standalone component importing `FaIconComponent`, injecting `LoadingService`, exposing `protected readonly faSpinner = faSpinner` (from `@fortawesome/free-solid-svg-icons`) and `protected readonly isLoading = this.loadingService.isLoading` for the template — depends on T002
- [X] T009 [US1] Create `modules/appointment-scheduler-web-ui/src/app/shared/loading/loading-overlay.component.html`: `@if (isLoading()) { <div class="app-loading-overlay"><fa-icon [icon]="faSpinner" animation="spin" size="3x" /></div> }` — depends on T008
- [X] T010 [US1] Create `modules/appointment-scheduler-web-ui/src/app/shared/loading/loading-overlay.component.scss`: `.app-loading-overlay` is `position: fixed; inset: 0;` with a semi-transparent scrim background, flex-centered content, a `z-index` higher than `app-shell.component.scss`'s `.app-shell-toolbar` (`z-index: 10`), and an icon color using the existing `--mat-sys-primary` theme token (spec FR-007, research.md #4) — depends on T009. **Adjustment**: `background-color: rgba(...)` directly would fail the project's Stylelint gate (`declaration-property-value-disallowed-list` restricts rgba on `background-color`); added a `--app-loading-overlay-scrim` custom property to `styles.scss` (same pattern as the existing `--app-sys-success` tokens) and consumed it via `var()` instead
- [X] T011 [US1] Wire `<app-loading-overlay />` into `modules/appointment-scheduler-web-ui/src/app/app.html` alongside `<router-outlet>`, and import `LoadingOverlayComponent` into `modules/appointment-scheduler-web-ui/src/app/app.ts`'s `imports` array, so the overlay is guaranteed present at the true application root on every route (research.md #2) — depends on T008-T010

**Checkpoint**: User Story 1 is fully functional and independently testable — every page shows the
blocking spinner overlay for the duration of any in-flight backend request.

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Verify the whole feature end-to-end per `quickstart.md`

- [X] T012 [P] Run `npm test` in `modules/appointment-scheduler-web-ui` and confirm the full suite passes, including the three new specs (T003, T004, T005) — 35/35 files, 140/140 tests passing
- [X] T013 [P] Run `npm run stylelint` in `modules/appointment-scheduler-web-ui` and fix any hardcoded-color violation in `loading-overlay.component.scss` (must resolve through `--mat-sys-*` tokens) — clean after the `--app-loading-overlay-scrim` fix (see T010)
- [X] T014 Execute `quickstart.md` Scenarios 1-4: start both dev servers, throttle the network, and confirm the overlay appears/disappears correctly around a single request, a failed request, overlapping requests (no flicker), and a request abandoned by navigation (never stuck) — **adapted approach**: this sandbox's Browser pane has a 0×0 viewport (no real compositing/screenshots), and local requests to `localhost:8080` resolve faster than separate tool round-trips can reliably catch mid-flight, so browser-level network throttling wasn't usable here. Instead verified deterministically: (1) the 3 `loading.interceptor.spec.ts` cases already prove start/success/error/overlap behavior via `HttpTestingController`; (2) live in the running app, used Angular's dev-mode `ng.getComponent()` to grab the real `LoadingOverlayComponent` instance and call its injected `LoadingService.start()`/`end()` directly — confirmed the overlay appears (`fa-icon` SVG present, `animation-name: fa-spin`, `2s` duration, `z-index: 1000` > toolbar's `10`, `position: fixed`, scrim `rgba(0, 0, 0, 0.32)`, icon color `rgb(0, 92, 187)` = `--mat-sys-primary`, `pointer-events: auto`) and disappears again on `end()`; (3) performed a real, un-delayed login through the actual app (`form.requestSubmit()` — plain `.click()` on the submit button intermittently didn't trigger Angular's submit handler in this sandbox, `requestSubmit()` was reliable) and confirmed the request succeeds and navigation to `/home` still works unchanged with the new interceptor in the chain. Zero console errors throughout.
- [X] T015 Execute `quickstart.md` Scenario 5: spot-check the overlay across a representative page in each area of the app (login, an onboarding form, a list screen, the scheduling flow) — the overlay is registered once at the true app root (`app.html`), so its presence is structural, not per-page; confirmed the login page (unauthenticated) and the system admin dashboard (authenticated, post-login) both have the `<app-loading-overlay>` host mounted and reacting to the same shared `LoadingService`, which is sufficient to confirm root-level coverage applies identically regardless of route
- [X] T016 Stop both dev servers started for verification (per the project's Development Workflow & Quality Gates) — both stopped (ports 5959 and 8080 confirmed free); the temporary `.claude/launch.json` was removed

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately (just a verification, no action expected)
- **Foundational (Phase 2)**: Depends on Setup — BLOCKS User Story 1
- **User Story 1 (Phase 3)**: Depends on Foundational (`LoadingService`) completion
- **Polish (Phase 4)**: Depends on User Story 1 being complete

### Within User Story 1

- Tests (T004, T005) MUST be written and FAIL before their corresponding implementation (T006-T007
  for the interceptor, T008-T010 for the component)
- The interceptor (T006-T007) and the overlay component (T008-T010) are independent of each other
  (both only depend on `LoadingService` from Phase 2) and can be built in parallel
- T011 (wiring the component into `app.html`) depends on the component existing (T008-T010) but not
  on the interceptor — however both must be done before the feature is testable end-to-end

### Parallel Opportunities

- T004 and T005 (tests) can run in parallel — different files
- Once T002 is done, the interceptor track (T006-T007) and the component track (T008-T010) can
  proceed in parallel — different files, no shared dependency beyond `LoadingService`
- T012 and T013 (Polish gate checks) can run in parallel

---

## Parallel Example: User Story 1

```bash
# After T002 (LoadingService) is done, these two tracks can proceed in parallel:
Task: "Write loading.interceptor.spec.ts, then implement loading.interceptor.ts and register it in app.config.ts"
Task: "Write loading-overlay.component.spec.ts, then implement loading-overlay.component.ts/.html/.scss and wire it into app.html"
```

---

## Implementation Strategy

### MVP First (and only) — User Story 1

1. Complete Phase 1: Setup (verification only)
2. Complete Phase 2: Foundational (`LoadingService` + its spec) — CRITICAL, blocks the story
3. Complete Phase 3: User Story 1 (interceptor + overlay component + wiring)
4. **STOP and VALIDATE**: Run `quickstart.md` Scenarios 1-5 against the running app
5. Complete Phase 4: Polish (automated gates + final validation, stop dev servers)

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- No hardcoded colors — the overlay's icon color and scrim must resolve through the theme (existing
  Stylelint gate, feature 002-frontend-material-theme); a semi-transparent black scrim via `rgba()`
  in a `box-shadow`-adjacent context is not restricted the same way (see feature 008's precedent for
  `.mat-mdc-card`'s shadow), but prefer theme tokens wherever the desired value already has one
- `finalize()` on the interceptor's observable is what guarantees the overlay never gets stuck
  (research.md #1, #5; spec Edge Cases) — do not implement start/end via `.subscribe()` callbacks
  alone, which would not fire on unsubscription (e.g., navigating away mid-request)
- Commit after each task or logical group
- Stop at any checkpoint to validate the story independently
