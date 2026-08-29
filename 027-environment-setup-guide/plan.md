# Implementation Plan: Environment Setup Guide

**Branch**: `027-environment-setup-guide` | **Date**: 2026-08-29 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/027-environment-setup-guide/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Produce one README (`appointment-scheduler-specs/README.md`) that tells anyone setting up Dev,
Demo, Test, or Prod exactly what tools they need and the ordered commands to run, for that
environment alone — linking into the two documents already produced this session
(`appointment-scheduler-backend/README.md`'s Dev section, in that sibling repo, and this same
`appointment-scheduler-specs` repo's own `deployment-environments.md`'s full property/architecture
reference) rather than duplicating their detail. This is a documentation-only deliverable: no
application code, schema, or API surface changes.

## Technical Context

**Language/Version**: N/A — no application code is produced by this feature; the deliverable is a
single Markdown file. The tool *versions the README documents* (for the reader to install) are:
Java 25 (Gradle toolchain), Node.js compatible with Angular 21 (no exact version pinned in this
repo today — the Angular CLI itself enforces its minimum at build time), Gradle wrapper 9.5.1, npm
11.16.0 (pinned via `package.json`'s `packageManager` field).

**Primary Dependencies**: N/A for the feature itself. Referenced tooling the README must document:
Docker (LocalStack for Dev/Demo S3; building the backend's Docker image for Test/Prod per this
project's own Technology Stack Requirements), PostgreSQL 16 (matching the version this project's own
integration tests already run against via Testcontainers — `postgres:16-alpine`), AWS CLI (Test/Prod
only).

**Storage**: N/A — no schema or data changes.

**Testing**: N/A in the automated sense — a README has no code to unit-test. Per the Testing
Standards' own allowance for "manual, repeatable verification" as a deliberate substitute where
automated tooling doesn't apply, this feature's validation is manually walking through each
environment's section end-to-end (captured as `quickstart.md` scenarios) and confirming every
command succeeds as written.

**Target Platform**: The README itself targets whoever is setting up one of this project's four
environments: a developer's laptop (Dev), a local-network Ubuntu machine (Demo), and AWS (Test,
Prod).

**Project Type**: Documentation (single Markdown file), for a web application (Angular frontend +
Spring Boot backend + PostgreSQL, per this project's Technology Stack Requirements).

**Performance Goals**: N/A.

**Constraints**: MUST NOT duplicate content already documented in the sibling
`appointment-scheduler-backend/README.md` or this repo's own `deployment-environments.md` (spec.md
FR-005) — link into those instead. MUST stay accurate to this project's actual pinned tool
versions (Java 25, Spring Boot 3.5.16, Angular 21, Gradle 9.5.1, PostgreSQL 16, Docker/ECS per the
Constitution's Technology Stack Requirements) rather than inventing or guessing versions.

**Scale/Scope**: One Markdown file, four environment sections (Dev, Demo, Test, Prod), each a short
tool list + ordered commands.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Applies? | Assessment |
|---|---|---|
| I. Spec-Driven Development | Yes | This feature has an approved `spec.md`, this `plan.md`, and will get `tasks.md` before the README is written — the SDD cycle is followed even though the deliverable is documentation, not code. |
| II. Contract-First Backend | No | No backend endpoint, DTO, or contract is added or changed. |
| III. Component-Driven Frontend | No | No Angular component, service, or route is added or changed. |
| IV. Data Integrity & Schema Governance | No | No migration or schema change. |
| V. Test-First & Automated Quality Gates | Modified | No automated test applies to prose; validation is the manual `quickstart.md` walkthrough per environment (Testing Standards' explicit allowance for manual, repeatable verification where automated tooling doesn't fit). |
| VI. Simplicity, Naming Clarity & Proportionate Security | Yes | The README links to existing detailed docs rather than re-deriving or duplicating them (FR-005) — the proportionate, non-duplicative choice. |
| Technology Stack Requirements | Yes | The README must state the project's actual pinned versions (Java 25/Spring Boot 3.5.16/Gradle 9.5.1/Angular 21/PostgreSQL 16, Docker image + AWS ECS for backend deployment) rather than generic or invented ones — verified against `build.gradle`, `gradle-wrapper.properties`, and `package.json` in research.md. |

No violations — nothing in Complexity Tracking below.

**Post-Phase-1 re-check**: research.md #2 adds one new artifact beyond the README itself — a
backend `Dockerfile`. Re-running the table above against that addition: it's a build artifact, not
an endpoint/component/schema change, so Principles II-IV still don't apply; it's small enough
(standard two-stage Gradle→JRE build) that Principle VI's simplicity bar is unaffected. No new
violation; no change to the table above.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/027-environment-setup-guide/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output — states "Not applicable" (no entities; see below)
├── quickstart.md        # Phase 1 output — manual validation walkthrough per environment
├── contracts/           # Not created — no API/interface surface; see below
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

`data-model.md` and `contracts/` don't apply to this feature (Principle I: stated explicitly here
rather than silently omitted) — there is no data entity and no API/interface contract involved in
producing a README file. `quickstart.md` is repurposed as this feature's actual test plan: since no
automated test can validate prose, it documents the manual walkthrough (one scenario per
environment) that stands in for Principle V's usual automated gate, per the Testing Standards'
explicit allowance for manual, repeatable verification.

### Deliverable (three separate sibling repos — same topology `028-cicd-pipeline-versioning`'s
### research.md #5 documents in depth)

```text
appointment-scheduler-specs/            # its own repo
├── README.md                           # NEW — the actual feature deliverable: tools + ordered
│                                       #   commands per environment (Dev, Demo, Test, Prod)
└── deployment-environments.md          # existing (this same repo) — full config-property
                                        #   reference, same-origin routing rule, ECS/CloudFront
                                        #   architecture rationale for Demo/Test/Prod

appointment-scheduler-backend/          # its own sibling repo
└── README.md                           # existing — Dev's detailed LocalStack/Postgres steps
```

**Structure Decision**: This is a documentation-only feature — no `src/`, `tests/`, `backend/`, or
`frontend/` structure applies. The single deliverable file lives at the top of the
`appointment-scheduler-specs` repo per spec.md's Assumptions (a project-wide entry point, not nested
under this feature's own numbered subfolder), and links into the two existing documents named above
— one in this same repo, one in the sibling backend repo — rather than restating their content
(FR-005).

## Complexity Tracking

*No violations — this section is not applicable to this plan.*
