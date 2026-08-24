# Implementation Plan: Edit Profile Page Redesign

**Branch**: `017-edit-profile-redesign` | **Date**: 2026-08-23 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/017-edit-profile-redesign/spec.md`

## Summary

Redesigns the Edit Profile page from a single scrolling form (Section 1) followed by an
always-expanded accordion (Sections 2-5, Feature 016) into a section-list-plus-detail-view layout:
a Patient sees all five sections listed with a green completion checkmark next to each finished
one, and works on exactly one section at a time in a detail area beside the list. Every other role
(System Admin, Clinic Admin, Doctor) — each of whom has only the one section, Basic Information —
keeps a single-panel page, now consistently labeled "Basic Information" instead of unlabeled.
Technical approach: this is overwhelmingly a frontend presentation change. `EditProfileComponent`
gains a `selectedSection` signal driving an `@switch` over the same four existing Feature 016
section components (reused completely unchanged) plus its own existing Section 1 form;
`MatExpansionModule`'s accordion is removed from this component. The one backend change is
additive and low-risk: `ProfileCompletionService` already computes each section's completeness
internally as five private checks — this feature extracts the sixth (Biological Sex/Personal
Phone) into its own named method and exposes all five together as a new
`sectionCompletionStatus()` method, returned as a new `sectionStatus` field on `MyProfileResponse`
(Patient-only, additive, `null` for other roles, same pattern as `insurance`/`emergencyContact`
already use). The existing aggregate `profileComplete` field, and everywhere it's already used
(the scheduling gate, Feature 016 FR-020; the shared `ProfileCompletionStatusService` driving the
shell's nav-link disable and the home page's incomplete-profile banner) are completely unaffected —
same value, same behavior, now just derived from the same per-section checks instead of a second
pass over them.

## Technical Context

**Language/Version**: Java 25 + Spring Boot 3 (backend); TypeScript 5.9 in Angular 21 strict mode
(frontend) — unchanged from every prior feature.

**Primary Dependencies**: No new dependency on either side. Backend — no new dependency; the one
new type (`SectionCompletionStatus`) is a plain record alongside the existing DTOs. Frontend — no
new dependency; the completion checkmark reuses FontAwesome's `faCircleCheck`
(`@fortawesome/free-solid-svg-icons`, already imported for the booking page's Confirm action) via
the already-used `FaIconComponent`; `MatExpansionModule` is *removed* from `EditProfileComponent`'s
imports (the accordion it enabled is what this feature replaces) — no other Angular Material module
is newly introduced (research.md #5).

**Storage**: PostgreSQL. No schema change — this feature adds no migration, no column, no table.
Every field the redesigned page shows already exists (Feature 011's Section 1, Feature 016's
Sections 2-5).

**Testing**: Backend — extended `ProfileCompletionServiceTest` (new cases for the new
`sectionCompletionStatus()` method, alongside its existing `isComplete()` cases) and extended
`ProfileControllerIT` (asserts `GET /me/profile`'s `sectionStatus` for a Patient, and that it's
`null` for another role). Frontend — extended `edit-profile.component.spec.ts` (selection
defaulting/switching, checkmarks reflecting `sectionStatus`, no section list for non-Patient roles);
`insurance-section.component.spec.ts`/`emergency-contact-section.component.spec.ts`/
`clinical-history-section.component.spec.ts`/`consents-section.component.spec.ts` are unchanged —
those components' own contracts don't change (research.md #7).

**Target Platform**: Unchanged — Spring Boot backend as a Docker image on AWS ECS; Angular frontend
via `ng build`, served from S3/CloudFront.

**Project Type**: web (both `modules/appointment-scheduler-backend` and
`modules/appointment-scheduler-web-ui` are touched, though the backend change is small).

**Performance Goals**: No feature-specific target. `sectionCompletionStatus()` performs the exact
same five lookups `isComplete()` already performed, all keyed on an already-indexed `user_id` — no
new query pattern, no additional database round trip versus before this feature.

**Constraints**: Principle II — `contracts/patient-profile-api.yaml` (this feature's delta) is
written before the corresponding `ProfileDtos.java`/`ProfileService.java` changes; layered
architecture is unaffected (no controller logic changes — `ProfileController`'s `GET /me/profile`
method is untouched, only what `ProfileService.toResponse()` puts in the response it already
builds); `sectionStatus` is added to the existing purpose-built `MyProfileResponse`, not a new
role-branched shape; `rest-api.http` needs no new entry since `GET /me/profile` is not a new or
request-shape-changed endpoint — its existing entry already documents it. Principle III — the
section list is small templated markup within `EditProfileComponent`, not a new abstraction species;
the four existing section components stay untouched and independently testable; any color/icon used
reuses an existing token (`--app-sys-success`) and this app's one icon library (FontAwesome),
never a new one (research.md #5). Principle VI — Basic Information is deliberately *not* extracted
into a fifth section component (research.md #4, avoiding a migration with real risk and no second
consumer); `SectionCompletionStatus` is used directly as both the service's return type and the API
DTO, skipping an unneeded mapping layer (data-model.md); no new responsive breakpoint is introduced,
consistent with every other screen in this app (research.md #6).

**Scale/Scope**: Backend — 0 new migrations, 0 new endpoints, 1 new record type
(`ProfileDtos.SectionCompletionStatus`), 1 extracted + 1 new method on `ProfileCompletionService`
(existing `isComplete(UUID)` signature/behavior unchanged), 1 new field on `MyProfileResponse`
wired through `ProfileService.toResponse()`. Frontend — 0 new components, 1 substantially reworked
component (`EditProfileComponent`: new selection signal, new template structure, new
component-scoped stylesheet), `shared/models.ts` gains 1 new interface and 1 new field on
`MyProfileResponse`; the four Feature 016 section components, `PatientProfileService`,
`app-shell.component.ts`, and `patient-home.component.ts` are all unchanged.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved with zero unresolved `[NEEDS CLARIFICATION]` markers (three judgment calls documented as Assumptions instead); `research.md` cites the precedents it builds directly on (Feature 011's Edit Profile foundation, Feature 016's five-section model and its `ProfileCompletionService`) rather than re-deriving them | PASS |
| II. Contract-First Backend (Spring Boot) | `contracts/patient-profile-api.yaml` (this feature's delta) written before the DTO/service code change; layered architecture preserved — no controller logic change at all; `sectionStatus` is additive on the existing purpose-built `MyProfileResponse`, never branched by caller role; no new endpoint, so no new `rest-api.http` entry is required (the existing `GET /me/profile` entry already covers it) | PASS |
| III. Component-Driven Frontend (Angular) | `EditProfileComponent` stays the one place Section 1 lives, now also orchestrating (not absorbing) the four existing, unchanged Feature 016 section components; no component calls `HttpClient` directly; shared shell/state-management pattern (`ProfileCompletionStatusService`) untouched; the completion checkmark reuses the existing `--app-sys-success` token and this app's one icon library (FontAwesome) — no new color, no new icon library | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | No schema change of any kind — no migration, column, or table added, altered, or removed. Gate trivially satisfied; nothing to review | PASS |
| V. Test-First & Automated Quality Gates | `ProfileCompletionServiceTest` and `ProfileControllerIT` both gain cases for the new `sectionCompletionStatus()`/`sectionStatus` behavior; `edit-profile.component.spec.ts` is extended for the new selection-based template, with existing Section 1 behavior still asserted (Testing Standards' restyle-selector-update allowance) | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Basic Information deliberately stays inline rather than becoming a fifth extracted component (research.md #4 — no second consumer to justify the migration risk); `SectionCompletionStatus` serves as both service return type and DTO, no unneeded mapping step; no new responsive-breakpoint machinery introduced where none exists elsewhere in the app (research.md #6) | PASS |

No violations identified. Complexity Tracking table below is intentionally empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (`data-model.md`, `contracts/`,
`quickstart.md`) — no new violations. The one existing contract field this feature's design touches
(`profileComplete`) keeps returning the exact same value for the exact same input as before this
feature (data-model.md, research.md #2), so this is confirmed as a purely additive contract change,
not a divergence requiring further justification under Principle I.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/017-edit-profile-redesign/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md         # Phase 1 output (/speckit-plan command) — one derived concept, no new entity
├── quickstart.md         # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── patient-profile-api.yaml   # Phase 1 output — OpenAPI delta: one changed response schema
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/          # Java 25 + Spring Boot 3
├── src/main/java/com/appointmentscheduler/
│   ├── dto/
│   │   └── ProfileDtos.java                # CHANGED — +SectionCompletionStatus record (basicInformation/
│   │   │                                   # emergencyContact/insurance/clinicalHistory/consents booleans,
│   │   │                                   # +isFullyComplete()); MyProfileResponse +sectionStatus field
│   └── service/
│       ├── ProfileCompletionService.java   # CHANGED — extracts isBasicInformationComplete(UUID) from the
│       │                                   # inline check in isComplete(); adds public
│       │                                   # sectionCompletionStatus(UUID) built from all five per-section
│       │                                   # checks; isComplete(UUID) becomes a one-line delegate — its
│       │                                   # signature and behavior for every existing caller are unchanged
│       └── ProfileService.java             # CHANGED — toResponse() populates sectionStatus for a Patient
│                                            # (null otherwise); profileComplete now derived from
│                                            # sectionStatus.isFullyComplete() instead of a second call
├── src/test/java/com/appointmentscheduler/
│   ├── service/
│   │   └── ProfileCompletionServiceTest.java   # CHANGED — +cases for sectionCompletionStatus(): each
│   │                                           # section's flag independently true/false, matching its
│   │                                           # already-covered isComplete() branch
│   └── integration/
│       └── ProfileControllerIT.java            # CHANGED — +assertion: GET /me/profile's sectionStatus for
│                                                # a Patient reflects saved sections; null for another role
└── rest-api.http                           # Unchanged — GET /me/profile's existing entry already covers
                                             # this endpoint; no new/changed request shape to document

modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material
├── src/app/
│   ├── shared/
│   │   └── models.ts                       # CHANGED — +SectionCompletionStatus interface;
│   │                                        # MyProfileResponse +sectionStatus field
│   ├── core/
│   │   └── edit-profile/
│   │       ├── edit-profile.component.ts        # CHANGED — +selectedSection signal (defaults to
│   │       │                                    # 'basicInformation'), +sections computed (id/label/
│   │       │                                    # complete, from profile().sectionStatus); MatExpansionModule
│   │       │                                    # removed from imports
│   │       ├── edit-profile.component.html      # CHANGED — Patient: section list + @switch(selectedSection())
│   │       │                                    # detail view (Basic Information form, or one of the four
│   │       │                                    # existing section components); every other role: Basic
│   │       │                                    # Information's form shown directly, no section list
│   │       ├── edit-profile.component.scss      # NEW — section-list layout and selected/complete-state
│   │       │                                    # styling only, reusing --app-sys-success and the existing
│   │       │                                    # color="accent"/--mat-sys-primary selected-state treatment
│   │       │                                    # already established for the shell's active nav link
│   │       │                                    # (app-shell.component.scss) — no new color token
│   │       └── edit-profile.component.spec.ts   # CHANGED — +selection/switching/checkmark tests; existing
│   │                                            # Section 1 field/validation/save tests keep asserting the
│   │                                            # same behavior, selectors updated where markup changed
│   │                                            # (Testing Standards' restyle allowance)
│   └── patient-profile/                    # Unchanged — insurance-section/, emergency-contact-section/,
│                                            # clinical-history-section/, consents-section/, and
│                                            # patient-profile.service.ts keep their existing [input]/
│                                            # (output) contracts and specs untouched (research.md #3, #7)
└── package.json                            # No change — no new dependency
```

**Structure Decision**: A frontend-heavy, single-page redesign plus one small, purely additive
backend contract change. No new frontend module, component folder, or backend module is introduced;
the existing `core/edit-profile/` and `patient-profile/` folders keep their present roles exactly —
only `EditProfileComponent`'s own internals (how it selects and displays a section) change. This is
the smallest-footprint structure that satisfies spec.md's FR-012 ("navigation and presentation
change only").

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
