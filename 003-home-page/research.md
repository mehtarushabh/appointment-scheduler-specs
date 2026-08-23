# Phase 0 Research: Home Page

All items below were decided from the spec, the project constitution, and inspection of the
existing `modules/appointment-scheduler-backend` and `modules/appointment-scheduler-web-ui`
codebases (feature 001) and the shared theme (feature 002) — none require external
NEEDS CLARIFICATION follow-up (the one scope-defining question was already resolved with the
requester during `/speckit-specify`).

## 1. Where the title bar/nav "user name" and "clinic name" come from

- **Decision** (revised after discussion with the requester): `POST /auth/login` stays exactly as
  Feature 001 defined it (`token`, `role`, `clinicId` — unchanged, no new fields). A new
  `GET /api/v1/me` endpoint returns the display-only profile fields — `firstName`, `lastName`
  (always present, FR-003), and `clinicName` (nullable, populated for `CLINIC_ADMIN`/`DOCTOR` by
  looking up the user's `Clinic` via the existing `ClinicRepository`, null for
  `SYSTEM_ADMIN`/`PATIENT`, FR-002). This follows the naming convention Feature 001 already
  established for the current user's own data (`GET /me/clinics`, `PATCH /me/password`), rather
  than a new `/user/details`-style path. On the frontend, `AuthService.login()` chains
  `POST /auth/login` → `GET /me` (authenticated with the token the login call just returned) and
  merges both responses into one `AuthSession` before resolving — from every other part of the app's
  perspective (the shell, the guards, `sessionStorage`), nothing changes: there is still exactly one
  fully-populated session object.
- **Rationale**: `role` and `clinicId` are authorization data — Angular's `roleGuard`/`authGuard`
  read them synchronously (as a plain signal check) to decide which route can even match, so they
  must stay available the instant login succeeds; they don't have the "grows over time" problem the
  requester was concerned about. `firstName`/`lastName`/`clinicName` are true profile/display data,
  which is exactly the kind of payload that tends to grow (title, avatar, preferences, etc.) as an
  app matures — keeping it off the auth response is a reasonable, standard separation of concerns
  (authentication vs. profile), and the codebase already has a `/me/*` namespace for "data about the
  current user" to extend rather than inventing a new one. The one real cost is an extra sequential
  HTTP call, but it only happens once, at login — `sessionStorage` still caches the fully merged
  session, so a page refresh (`AuthService.restoreSession()`) costs zero extra requests, exactly as
  before.
- **Alternatives considered**: The originally planned additive fields on `/auth/login` — rejected
  per the requester's feedback, since it would keep coupling the auth response's size to how much
  profile data the app eventually wants to show; a literal "token only" login response (dropping
  `role`/`clinicId` too) — rejected because it would force every route guard to become asynchronous
  and handle a "profile still loading" state, adding real complexity for data that isn't actually
  the "grows large" concern being solved for; a dedicated `GET /clinics/{clinicId}` endpoint for
  Clinic Admin/Doctor to fetch their own clinic's name — rejected as an unnecessary second new
  endpoint when `GET /me` can return the clinic's name directly alongside the rest of the profile.
- **Contract impact**: `POST /auth/login` is unchanged (no contract delta needed for it). The new
  `GET /api/v1/me` is a brand-new endpoint, so — per Constitution Principle II — it is fully
  specified in `contracts/home-page-api.yaml` before any backend code is written.

## 2. System Admin's "Registered Clinics" table needs no new backend work

- **Decision**: Reuse the existing `GET /api/v1/clinics` endpoint and its `ClinicResponse` shape
  (already includes `address.city`, `address.state`, and the full `firstClinicAdmin` object)
  unchanged. The table's name/city/state columns and the row-expansion detail (full address,
  registered ID, and clinic admin info) both come from the *same* already-fetched list — expanding
  a row reveals fields already present in memory, with no second network call per row.
- **Rationale**: Feature 001 already built exactly the data shape this feature's richest screen
  needs (`ClinicOnboardingService.listClinics()` on the frontend, `GET /clinics` on the backend);
  building anything new here would duplicate what already exists, against Constitution Principle
  VI.
- **Alternatives considered**: A new, richer "clinics summary" endpoint — rejected as unnecessary;
  a per-row detail fetch on expand — rejected as an avoidable extra round-trip when the list
  response already contains everything needed.

## 3. Retiring the plain `/clinics` list screen

- **Decision**: Remove Feature 001's plain `ClinicListComponent`/`/clinics` route entirely. The
  System Admin's Home page (this feature) becomes the one and only "list of clinics" screen,
  built directly with the richer table (city/state columns, expandable rows) this spec calls for.
- **Rationale**: The spec's System Admin nav is just "Home" and "Register new clinic" — no separate
  "Clinics" link — so nothing in this feature points at `/clinics` any more, and keeping two
  divergent "list of clinics" screens around (an old plain one nothing links to, and a new richer
  one) would be exactly the kind of unnecessary duplication Constitution Principle VI warns against.
  A repo-wide search confirmed nothing else references the `/clinics` route or the component (no
  spec test exists for it either), so removing it is safe.
- **Alternatives considered**: Keeping `/clinics` alongside the new Home page — rejected as
  redundant; redirecting `/clinics` to `/home` for compatibility — unnecessary since nothing links
  to the old path.

## 4. One shared layout shell instead of a title bar per page

- **Decision**: Build a single `AppShellComponent` (Material `MatToolbar` for the bar, `MatMenu`
  for the user dropdown) that wraps every authenticated route via a parent route with its own
  `<router-outlet>` for children:
  ```
  { path: '', canMatch: [authGuard], loadComponent: AppShellComponent, children: [...] }
  ```
  The shell computes its title text and nav links reactively from `AuthService.currentUser()`, so
  it automatically renders correctly on *every* authenticated page — including the placeholder
  pages — without each page needing its own copy.
- **Rationale**: FR-001 requires the title bar "on every page a user reaches after logging in," not
  just the four home pages. A single wrapping layout component is the only way to satisfy that
  without duplicating the bar's markup/logic across every existing and future authenticated screen
  — directly serving Constitution Principle III ("single, explicit state-management pattern... not
  ad hoc") and Principle VI (avoid repeating the same UI in N places). Using `authGuard` as the
  shell's own `canMatch` also cleanly replaces the standalone root-path redirect added earlier this
  session: if unauthenticated, `authGuard` returns a `UrlTree` to `/login` immediately (Angular
  does not try further top-level routes once a `canMatch` returns a `UrlTree`), so the old bare
  `{ path: '', redirectTo: 'login' }` entry becomes redundant and is removed; a new child
  `{ path: '', pathMatch: 'full', redirectTo: 'home' }` inside the shell sends an authenticated user
  at the bare root straight to their Home page.
- **Alternatives considered**: Repeating a `<app-title-bar>` component's markup inside each of the
  four home components and every existing page — rejected as exactly the duplication Principle VI
  and III warn against, and it would miss the existing non-home pages (Doctors, Patients, Change
  password, etc.) entirely, violating FR-001's "every page" requirement.

## 5. One `/home` route, dispatched by role via `canMatch` — not four different paths

- **Decision**: Register the same `home` path four times in the shell's children, each with a
  different `canMatch: [roleGuard(...)]` and a different `loadComponent`, exactly the pattern
  `role.guard.ts` already established in Feature 001 for other routes. Login always navigates to
  `/home` after success; the router tries each `home` entry in order and matches the one for the
  user's actual role.
- **Rationale**: Gives every role the same predictable "you're home" URL (matches the spec's own
  framing of one concept, "the Home page," with four different bodies) while keeping each role's
  page as its own small, independently testable component — directly matching the spec's four
  independently-testable user stories one-to-one, and Constitution Principle III's preference for
  small, focused components over one component with role-branching logic inside.
- **Alternatives considered**: One `HomeComponent` with an internal `@switch` on role — rejected
  because it mixes four independent concerns (and four independent future growth paths — e.g. each
  non-System-Admin home page will separately gain an "upcoming appointments" section once that
  feature exists) into a single file, against Principle III; four different URLs
  (`/home/system-admin`, etc.) — rejected as unnecessary, since the role-based `canMatch` dispatch
  already makes one shared URL work correctly and simply.

## 6. Placeholder ("not yet available") pages

- **Decision**: One small, generic `ComingSoonComponent` (reads a `featureName` string from the
  route's `data`), reused across three distinct routes: `appointments` (Clinic Admin, Doctor,
  Patient), `schedule-appointment` (Patient), and `doctor/patients` (Doctor's placeholder — kept at
  a different path than the existing, real, Clinic-Admin-only `patients` route so the two are never
  confused). All three are gated only by `authGuard` (`doctor/patients` by
  `roleGuard('DOCTOR')`) — proportionate for a page with no data to protect, per Constitution
  Principle VI.
- **Rationale**: FR-012 needs the same "not yet available" behavior in three different places; one
  small reusable component reused via route `data` avoids near-duplicate components (Principle VI)
  while still keeping each destination its own real, independently linkable route (FR-005, FR-012).
- **Alternatives considered**: A separate component per placeholder — rejected as unnecessary
  duplication for what is, in every case, the same "not built yet" message; showing an inline
  disabled-link state instead of a real page — rejected because it would not give the user
  somewhere to land if they open the link in a new tab, bookmark it, or hit it directly.

## 7. Redirecting an already-logged-in user away from `/login`

- **Decision**: Add a small `guestGuard` (`CanMatchFn`, alongside the existing `authGuard`/
  `roleGuard` in `role.guard.ts`) on the `login` route: if the user already has a valid session,
  redirect to `/home`; otherwise allow the login form to render.
- **Rationale**: Once `/home` exists, a still-logged-in user landing on `/login` directly (e.g. a
  stale bookmark, or opening `localhost:4200/login` in a fresh tab with `sessionStorage` still
  populated) would otherwise see the login form again despite being authenticated — a confusing gap
  this feature's own routing changes would otherwise introduce. This is a minimal, single-guard fix
  in the same file and style as the guards Feature 001 already established.
- **Alternatives considered**: Leaving this unhandled — rejected as an avoidable rough edge directly
  caused by introducing role-based home routing in this feature.

## 8. Showing the title bar on the login screen too (FR-014), and making it more prominent (FR-015, FR-016)

- **Decision**: Reuse `AppShellComponent` for the login screen as well, rather than building a
  second, separate title bar just for it. The shell renders the full bar (nav links + user menu)
  once logged in, or a reduced "guest" bar (just the title, defaulting to "Appointment scheduler")
  when nobody is. To make this possible, `app.routes.ts` is restructured: the shell itself no
  longer gates access with `authGuard` (since `/login` must render for a signed-out visitor); each
  child route below it now carries its own guard instead (the `roleGuard` entries already did;
  `change-password`/`appointments`/`schedule-appointment` gain an explicit `authGuard`, and `login`
  keeps `guestGuard`). A new `rootRedirectGuard` replaces the old child-level
  `{ path: '', redirectTo: 'home' }` static redirect with a conditional one — bare root goes to
  `/home` if a session exists, `/login` otherwise — since the shell can no longer assume
  authentication to make that call unconditionally. For visibility, the toolbar gets Angular
  Material's built-in `color="primary"` (the shared theme's primary/Azure color, not a hardcoded
  value — still passes Feature 002's Stylelint guard) instead of the default, and `position: sticky`
  so it stays pinned to the top of the viewport while a page's content scrolls (FR-016). The active
  nav link's highlight color moves from `primary` to `accent`, since `primary` would now be
  invisible against a toolbar that is itself primary-colored.
- **Rationale**: The requester asked for the *same* title-bar concept on the login screen, not a
  separately-styled one — reusing one component is what actually keeps them from drifting apart
  over time, directly serving Constitution Principle III/VI (single explicit pattern, no
  duplicated UI). Gating access per-child rather than on the shell as a whole is a small,
  contained change: every child already needed a guard for its own purpose (role or plain auth)
  except the three that relied on the parent's blanket `authGuard`, which now state that
  requirement explicitly instead.
- **Alternatives considered**: A second, dedicated "guest title bar" component just for
  `/login` — rejected as the exact kind of duplicated UI Principle III/VI warn against, and it
  would drift from the real shell's styling over time; keeping `authGuard` on the shell and
  rendering login *outside* the shell (as a sibling route, as it was before this change) —
  rejected because it is precisely what makes showing the title bar on login impossible without
  duplicating it.
- **Caught in manual verification (tasks.md T041)**: the bare-root route
  (`{ path: '', pathMatch: 'full', canMatch: [rootRedirectGuard] }`) crashed the app at startup
  with `NG04014` — Angular's route validator requires one of `component`/`loadComponent`/
  `redirectTo`/`children`/`loadChildren` on every route, and a `canMatch`-only route has none of
  those. Fixed by adding `children: []` (never actually rendered, since the guard always returns a
  `UrlTree`, so this is inert). None of the guard-level unit tests caught this because they call
  `rootRedirectGuard` directly rather than constructing the real `Router` with the real route
  config — `app.routes.spec.ts` (new) closes that gap by doing exactly that.
