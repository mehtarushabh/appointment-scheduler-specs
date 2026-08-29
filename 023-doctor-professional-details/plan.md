# Implementation Plan: Doctor Professional Details

**Branch**: `023-doctor-professional-details` | **Date**: 2026-08-25 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/023-doctor-professional-details/spec.md`

## Summary

Extends the existing `GET/PATCH /me/doctor-details` endpoint (introduced in
022-role-details-endpoints, today carrying only `specialty`) with three new, independently
optional fields: Professional Bio, NPI Number, and State License Number. All three live on the
same `doctor_details` row as `specialty`, are read/written through the same whole-section-replace
PATCH the panel already uses, and are visible only to the Doctor themselves (spec.md FR-009 —
resolved as self-service-only). Because the panel now covers four professional/credentialing
fields instead of one, `SpecialtySectionComponent` is renamed to
`ProfessionalDetailsSectionComponent` for naming clarity (Constitution Principle VI) — a pure
rename plus three new fields, not a restructuring.

## Technical Context

**Language/Version**: Java 25 + Spring Boot 3 (backend); TypeScript 5.9 in Angular 21 strict mode
(frontend).

**Primary Dependencies**: No new dependency on either side.

**Storage**: PostgreSQL. One new, purely additive forward-only migration (`V18`) adding three
nullable columns to the existing `doctor_details` table. Not a destructive change, so Constitution
Principle IV's multi-step (backfill-then-drop) treatment does not apply — a single migration file
is sufficient, unlike feature 022's V16/V17 pair.

**Testing**: Backend — extend `DoctorDetailsControllerIT.java` with round-trip save/read for each
new field, format-validation-rejection cases (malformed NPI, over-length bio/license), and a
no-clobber case updating only one of the four fields on the panel and confirming the other three
are unchanged (spec.md Acceptance Scenario 3, extending feature 021/022's established no-clobber
discipline to a fourth field sharing one section). Frontend — rename and extend
`specialty-section.component.spec.ts` (moving to `professional-details-section.component.spec.ts`)
with coverage for the three new fields and the no-clobber behavior at the form level;
`edit-profile.component.spec.ts` updated only for the renamed import/selector, since it already
treats `DoctorDetailsResponse` opaquely.

**Target Platform**: Same as prior features — Spring Boot backend as a Docker image on AWS ECS;
Angular frontend via `ng build`, served from S3/CloudFront.

**Project Type**: web (both `modules/appointment-scheduler-backend` and
`modules/appointment-scheduler-web-ui` are touched).

**Performance Goals**: N/A — no new query pattern, no new list/collection endpoint; same
single-row read/write this endpoint already does.

**Constraints**: Constitution Principle II (contract-first — `contracts/doctor-details-api.yaml`
delta written before code; layered architecture preserved, no new controller needed since the
endpoint already exists; `rest-api.http` sample body updated). Principle III
(`ProfessionalDetailsSectionComponent` stays the existing self-contained-panel pattern — still one
panel, still one save action — rather than splitting into four micro-sections, which would be
disproportionate for four fields that are all "this Doctor's professional/credentialing
information"). Principle IV (single additive migration; no destructive step). Principle V (test
coverage as described in Testing above). Principle VI (rename for naming clarity now that the
panel is no longer specialty-only; NPI's 10-digit format is a real, external standard so it is
validated directly rather than left as free text; State License Number is deliberately left as
unvalidated free text since license formats are not standardized across U.S. states — spec.md
Assumptions).

**Scale/Scope**: Backend — 1 new migration; `DoctorDetails` gains 3 fields;
`DoctorDetailsDtos.DoctorDetailsResponse`/`UpdateDoctorDetailsRequest` each gain 3 fields;
`DoctorDetailsService` updated to read/write the 3 new fields (no new methods — same
find-or-create-and-mutate body); no new controller, no new route. Frontend — `models.ts` updated
to match; one component/directory renamed (`specialty-section` →
`professional-details-section`) and extended with 3 new form fields; the one import/selector
reference in `edit-profile.component.ts`/`.html` updated to match.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved, zero open `[NEEDS CLARIFICATION]` markers (the one raised was resolved with the user — self-service-only, spec.md Assumptions); research.md cites 022-role-details-endpoints as the precedent it extends rather than re-deriving the whole-section-replace/find-or-create discipline from scratch | PASS |
| II. Contract-First Backend (Spring Boot) | `contracts/doctor-details-api.yaml` delta written before code; layered architecture preserved (no logic added to the controller, which is otherwise unchanged); `rest-api.http` entry updated for the changed sample body | PASS |
| III. Component-Driven Frontend (Angular) | `ProfessionalDetailsSectionComponent` (renamed from `SpecialtySectionComponent`) remains one self-contained, independently-saved panel — extending an existing pattern proportionate to four related fields, not inventing new section-list machinery | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | Single additive migration (`V18`, three nullable columns) — no destructive change, so the two-step backfill/drop treatment correctly does not apply here | PASS |
| V. Test-First & Automated Quality Gates | New coverage for the three fields' round-trip, format validation, and no-clobber behavior; existing tests touching `DoctorDetails`/`DoctorDetailsDtos`/the panel component updated only where the shape changed | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | Component renamed once its scope genuinely outgrew its old name, rather than left misleading; NPI validated against its real external standard (not speculative), State License Number deliberately left unvalidated since no universal format exists (spec.md Assumptions) — no over-engineering either direction | PASS |

No violations identified. Complexity Tracking table below is empty.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, contracts/,
quickstart.md) — no new violations. Confirmed the rename's full blast radius is exactly one
directory (3 files) plus one import/selector/template reference in `EditProfileComponent` — no
other file references `SpecialtySectionComponent`/`app-specialty-section` (verified by direct
search, not assumption).

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/023-doctor-professional-details/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── doctor-details-api.yaml   # Phase 1 output — OpenAPI delta
└── tasks.md              # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/          # Java 25 + Spring Boot 3
├── src/main/resources/db/migration/
│   └── V18__add_professional_details_to_doctor_details.sql  # NEW — 3 nullable columns
├── src/main/java/com/appointmentscheduler/
│   ├── model/
│   │   └── DoctorDetails.java               # CHANGED — 3 new fields + getters/setters
│   ├── dto/
│   │   └── DoctorDetailsDtos.java           # CHANGED — DoctorDetailsResponse/UpdateDoctorDetailsRequest each gain 3 fields, with format validation on the request
│   ├── controller/
│   │   └── DoctorDetailsController.java     # UNCHANGED — same GET/PATCH /me/doctor-details, richer payload only
│   └── service/
│       └── DoctorDetailsService.java        # CHANGED — find-or-create-and-mutate body covers the 3 new fields
├── src/test/java/com/appointmentscheduler/integration/
│   └── DoctorDetailsControllerIT.java       # CHANGED — round-trip, validation, no-clobber coverage for the 3 new fields
└── rest-api.http                            # CHANGED — PATCH /me/doctor-details sample body

modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material
├── src/app/shared/models.ts                 # CHANGED — DoctorDetailsResponse/UpdateDoctorDetailsRequest gain 3 fields
├── src/app/doctor-profile/
│   ├── specialty-section/                   # DELETED — renamed, see below
│   └── professional-details-section/        # NEW (renamed from specialty-section) — professional-details-section.component.ts(+.html+.spec.ts)
└── src/app/core/edit-profile/edit-profile.component.ts(+.html)  # CHANGED — import/selector updated for the renamed component only
```

**Structure Decision**: A small, backend-and-frontend-touching feature entirely within the shape
022-role-details-endpoints already established — no new endpoint, no new route, no new table. The
only structural change is the one component rename, sized to the panel's genuinely expanded scope.

## Complexity Tracking

*No Constitution Check violations — this table intentionally left empty.*
