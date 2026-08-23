# Implementation Plan: Home Page

**Branch**: `003-home-page` | **Date**: 2026-08-19 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/003-home-page/spec.md`

## Summary

Give every role a Home page reachable immediately after login, wrapped in one persistent title bar
(role-appropriate title text, role-appropriate nav links, a user-name dropdown with Edit profile/
Logout) that stays present on every authenticated page. Technical approach: one shared Angular
layout shell component wraps all authenticated routes; a single `/home` path is dispatched to one
of four small, role-specific components via the existing `roleGuard` pattern; the System Admin's
Home page reuses Feature 001's already-complete `GET /clinics` data (no new backend endpoint) in a
richer, expandable table, replacing the now-redundant plain `/clinics` list screen; the one backend
change is a new `GET /me` endpoint (alongside Feature 001's existing `GET /me/clinics`,
`PATCH /me/password`) returning the display-only profile fields (`firstName`, `lastName`,
`clinicName`) the shell needs — deliberately kept separate from `POST /auth/login`, which stays
unchanged, so the auth response doesn't grow as profile data grows over time (research.md #1); the
frontend chains the two calls once at login and caches the merged result exactly as before, so a
page refresh costs no extra request. Destinations not yet built (Appointments, Schedule appointment,
Doctor's Patients) get a single reusable "not yet available" placeholder page rather than being
built out here.

## Technical Context

**Language/Version**: Java 25 (backend, Spring Boot 3) for one small new controller/service method/
DTO; TypeScript 5.x in Angular strict mode (frontend, Angular 21) for the shell, four home
components, and the placeholder component

**Primary Dependencies**: Backend — unchanged from Feature 001 (Spring Boot 3, the existing
`ClinicRepository`); Frontend — Angular Material's `MatToolbar`, `MatMenu`, `MatTable` (already a
dependency, already used by the retired `ClinicListComponent`), and the Feature 002 shared theme
(no new dependency)

**Storage**: PostgreSQL, unchanged — no new tables/columns/migrations (research.md #1 — the new
`GET /me` endpoint's fields are derived from existing `User`/`Clinic` columns, not new persisted
state)

**Testing**: JUnit 5 + Spring Boot Test (backend, existing pattern) for the new `MeController`/
`AuthService.getProfile()` behavior; the Angular CLI's existing vitest-based test runner (frontend,
existing pattern) for the shell, the four home components, the placeholder component, and the new
`guestGuard`

**Target Platform**: Unchanged from Feature 001 — backend as a Docker image on AWS ECS; frontend as
static assets on S3/CloudFront

**Project Type**: web (frontend + backend) — matches Option 2 in Project Structure below; the
backend touch is a single new endpoint reusing existing repositories, not a new service

**Performance Goals**: No feature-specific target; the new `GET /me` call happens once per login
(not per page load, since the merged session is cached in `sessionStorage` exactly as before); its
`clinicName` lookup is a single indexed primary-key read, not a measurable latency concern

**Constraints**: Constitution Principle II (the new `GET /me` endpoint needs a contract before
implementation — `contracts/home-page-api.yaml`; `POST /auth/login` itself is unchanged); Principle
III (one shared shell, not a title bar duplicated per page); Principle VI (reuse Feature 001's
`GET /clinics` and `ClinicOnboardingService` rather than new endpoints/services for the clinics
table; one reusable placeholder component, not three near-duplicates; retire the redundant plain
`/clinics` screen rather than keeping two divergent clinic-list UIs; keep the auth response minimal
and separate from growing profile data, per the requester's own steer during planning)

**Scale/Scope**: 4 roles × 1 shared shell; 4 new home components; 1 new reusable placeholder
component reused across 3 routes; 1 existing screen retired (`ClinicListComponent`/`/clinics`); 1
new backend endpoint (`GET /me`); no new roles, entities, or persisted data

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved (no open `[NEEDS CLARIFICATION]`, the one scope decision resolved with the requester) before this plan; plan precedes implementation | PASS |
| II. Contract-First Backend (Spring Boot) | The one backend change — a new `GET /me` endpoint — is fully defined in `contracts/home-page-api.yaml` before any controller/service code; `POST /auth/login` is untouched; layering preserved (new `MeController` → `AuthService.getProfile()` → `UserRepository`/`ClinicRepository`, mirroring the existing `PasswordController` → `AuthService` pattern); structured error format unchanged | PASS |
| III. Component-Driven Frontend (Angular) | One shared `AppShellComponent`, reused on the login screen too rather than a second title-bar component (no duplicated markup anywhere, research.md #8); four small, independently testable home components instead of one role-branching component; `SystemAdminHomeComponent` calls the existing `ClinicOnboardingService`, never `HttpClient` directly; state flows through the existing `AuthService` signal (now populated via two chained calls internally, still one signal externally), no new/ad hoc state mechanism | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | No schema changes — `GET /me`'s fields are derived from existing `users`/`clinics` columns via existing repositories; no Flyway migration in this feature | PASS |
| V. Test-First & Automated Quality Gates | JUnit integration test for the new `GET /me` endpoint (`MeControllerIT`, mirroring the existing `AuthControllerIT`/`PasswordController` IT style) required before/alongside the change; Angular component tests for `AppShellComponent`, the four home components, `ComingSoonComponent`, and `guestGuard` required before merge, following the existing `.spec.ts` co-location pattern | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Reuses `GET /clinics` and `ClinicOnboardingService` as-is (research.md #2); retires the now-redundant `/clinics` screen instead of keeping two clinic-list UIs (research.md #3); one shared shell instead of N copies (research.md #4); one shared placeholder component instead of three (research.md #6); placeholder routes gated only by `authGuard`/one `roleGuard` — proportionate for pages with no real data (research.md #6) | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: The table above reflects the design as finalized in `research.md`,
`contracts/home-page-api.yaml`, and `quickstart.md` (no `data-model.md` — see Project Structure
below for why). Re-reviewed after Phase 1 — no new violations were introduced; the backend touch
stayed one new, fully-contracted endpoint reusing existing repositories, and the frontend touch
stayed within the existing component/service layering.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/003-home-page/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── home-page-api.yaml   # Delta contract for the new GET /me endpoint
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

No `data-model.md` is produced for this feature: it introduces no new entities and no new persisted
fields — `GET /me`'s response is derived entirely from existing `users`/`clinics` columns via
existing repositories (research.md #1), so there is no schema to document.

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/
└── src/main/java/com/appointmentscheduler/
    ├── dto/MeResponse.java             # NEW — firstName, lastName, clinicName (standalone record,
    │                                   # matching the existing standalone UserResponse/UserOnboardingRequest style)
    ├── controller/MeController.java    # NEW — GET /me, mirrors PasswordController's shape
    │                                   # (looks up User via UserRepository, delegates to AuthService)
    ├── service/AuthService.java        # gains getProfile(User): MeResponse and a ClinicRepository
    │                                   # dependency; login() itself is unchanged
    └── repository/ClinicRepository.java   # existing — reused as-is, no changes

modules/appointment-scheduler-web-ui/
├── src/app/
│   ├── core/
│   │   ├── auth.service.ts          # AuthSession gains firstName, lastName, clinicName; login()
│   │   │                            # now chains POST /auth/login -> GET /me and merges both
│   │   ├── role.guard.ts            # NEW: guestGuard, rootRedirectGuard, alongside existing
│   │   │                            # authGuard/roleGuard (research.md #8)
│   │   ├── shell/                   # NEW — renders a reduced "guest" bar (title only) when
│   │   │   │                        # logged out, so login.component.ts uses it too (FR-014)
│   │   │   ├── app-shell.component.ts/.html/.scss
│   │   │   └── app-shell.component.spec.ts
│   │   └── login/login.component.ts # simplified: navigates to '/home' (role dispatch now lives in app.routes.ts)
│   ├── home/                        # NEW — one small component per role, matching the 4 user stories
│   │   ├── system-admin-home/
│   │   │   ├── system-admin-home.component.ts/.html   # reuses ClinicOnboardingService.listClinics()
│   │   │   └── system-admin-home.component.spec.ts
│   │   ├── clinic-admin-home/clinic-admin-home.component.ts/.html/.spec.ts
│   │   ├── doctor-home/doctor-home.component.ts/.html/.spec.ts
│   │   └── patient-home/patient-home.component.ts/.html/.spec.ts
│   ├── shared/
│   │   └── coming-soon/             # NEW — one reusable placeholder, driven by route `data.featureName`
│   │       ├── coming-soon.component.ts/.html
│   │       └── coming-soon.component.spec.ts
│   ├── onboarding/clinic-onboarding/
│   │   ├── clinic-list.component.ts/.html   # REMOVED — superseded by home/system-admin-home (research.md #3)
│   │   └── clinic-onboarding.service.ts     # unchanged — listClinics() now called from the new home component
│   └── app.routes.ts                # restructured: shell wraps EVERY route (including login) as
│                                     # children, gated per-child rather than on the shell itself
│                                     # (research.md #8); /clinics removed; /home (×4 canMatch),
│                                     # /appointments, /schedule-appointment, /doctor/patients added
```

**Structure Decision**: Both existing modules are touched, but narrowly. The backend gets exactly
one new, fully-contracted endpoint (`GET /me`, sourced via the already-existing `ClinicRepository`
plus one new small `AuthService` method) — no changes to `POST /auth/login` itself and no
migration. The frontend gets one new layout shell, four new small
home components (one per role, mirroring the spec's four independently-testable user stories), one
new reusable placeholder component, one new route guard, and a restructured `app.routes.ts` that
nests every authenticated route under the shell; the old plain `/clinics` screen is removed rather
than kept alongside the richer replacement (research.md #3), avoiding two divergent "list of
clinics" UIs. No new backend or frontend modules are introduced.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
