# Implementation Plan: Profile Photo Upload

**Branch**: `024-profile-photo-upload` | **Date**: 2026-08-25 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `appointment-scheduler-specs/024-profile-photo-upload/spec.md`

## Summary

Every logged-in user (any role) can upload a photo of themselves from Edit Profile, replacing any
prior one; the photo appears next to their name in the title bar. The backend receives the upload
as a normal multipart POST, verifies server-side that the bytes decode as a genuine JPEG or PNG
(not just trusting the file name/content-type header), and — only once verified — writes it to S3
under a random, unguessable key and records that key on the caller's own `users` row. Reads are
just as simple: the stored key is turned into a plain public S3 object URL and returned on the
already-existing, already-cached `GET /me/profile` response (022-role-details-endpoints) — no new
fetch, no new endpoint for reads, and no authenticated-proxy complexity, since FR-009 confines the
photo to the uploader's own title bar for now. Local/test S3 access goes through Testcontainers'
LocalStack module, mirroring `AbstractIntegrationTest`'s existing real-Postgres-via-Testcontainers
discipline (Constitution Principle V) instead of mocking the S3 client.

## Technical Context

**Language/Version**: Java 25 + Spring Boot 3 (backend); TypeScript 5.9 in Angular 21 strict mode
(frontend).

**Primary Dependencies**: New — `software.amazon.awssdk:s3` (AWS SDK for Java v2) on the backend;
`org.testcontainers:localstack` as a test-only dependency (research.md #1, #6). No new frontend
dependency — a plain `<input type="file">` and `HttpClient`'s existing multipart support are
sufficient.

**Storage**: PostgreSQL gains one new, purely additive nullable column (`users.profile_photo_key`,
research.md #4) holding a reference only — the photo bytes themselves live in S3, a new object
store this feature deliberately introduces (justified below and in research.md #1, consistent with
Constitution's Technology Stack Requirements: "any additional data store... MUST be justified in
the relevant feature's plan as a deliberate addition, not a replacement for PostgreSQL" — S3 holds
a binary asset, not structured application data, so PostgreSQL remains the sole system of record
for the latter).

**Testing**: Backend — a new `ProfilePhotoControllerIT` starts its own LocalStack container
(alongside the existing shared Postgres container `AbstractIntegrationTest` already provides,
research.md #6) covering: successful upload + immediate readback of the resulting URL on
`GET /me/profile`; rejection of an oversized (>40MB) upload; rejection of a file whose bytes don't
actually decode as JPEG/PNG regardless of its declared content-type/extension (FR-002); replacing
an existing photo (old S3 object is not left referenced anywhere). Frontend — a new
`ProfilePhotoSectionComponent` gets its own spec (file-size/type client-side pre-check, upload
success updates the shared photo signal, upload failure shows the server's error message);
`AppShellComponent`'s spec extended to cover reading `profilePhotoUrl` off the already-mocked
`getMyProfile()` response and showing the placeholder when it's null.

**Target Platform**: Same as prior features — Spring Boot backend as a Docker image on AWS ECS
(an IAM role attached to the ECS task grants S3 access there, research.md #1 — no static
credentials anywhere); Angular frontend via `ng build`, served from S3/CloudFront (a *different*,
pre-existing bucket, unrelated to this feature's new photo bucket).

**Project Type**: web (both `modules/appointment-scheduler-backend` and
`modules/appointment-scheduler-web-ui` are touched).

**Performance Goals**: SC-001 — an upload at or near the 40MB limit must succeed as reliably as a
small one; achieved by raising Spring's multipart size limits (research.md #7) and keeping the
upload path a single, unbuffered-to-memory stream from request to S3 `PutObject` rather than
loading the whole file into a Java byte array first (research.md #2).

**Constraints**: Constitution Principle II (contract-first —
`contracts/profile-photo-api.yaml` before code; layered architecture preserved — a new
`ProfilePhotoService` does the S3 call and validation, the controller stays thin;
`rest-api.http` gains an entry). Principle III (`ProfilePhotoSectionComponent` is one
self-contained, independently-saved panel — the established pattern every other Edit Profile
section already uses — shared across every role rather than duplicated per role, since FR-001
applies to all four roles identically). Principle IV (single additive migration for
`profile_photo_key`; the new S3 object store is explicitly justified, not a PostgreSQL
replacement). Principle V (LocalStack via Testcontainers for the new IT tests, matching this
project's real-engine-over-mocks convention already established for PostgreSQL). Principle VI (no
image processing beyond confirming genuine JPEG/PNG — spec.md Assumptions; no presigned-URL/
authenticated-proxy complexity for reads, since the photo isn't shown to anyone but its owner in
this version, research.md #5; WebP dropped from the accepted-format list rather than adding a
third-party decoder dependency for a version that doesn't need it, research.md #3).

**Scale/Scope**: Backend — 1 new migration; `User` gains 1 field; 1 new DTO file
(`ProfilePhotoDtos`); 1 new controller (`ProfilePhotoController`), 1 new service
(`ProfilePhotoService`), 1 new S3 client configuration bean; `ProfileService`/`ProfileDtos`
changed (`MyProfileResponse` gains `profilePhotoUrl`); `application.yml` gains an S3 config block
and raised multipart limits; new `build.gradle` dependencies. Frontend — `models.ts` updated;
1 new shared component (`ProfilePhotoSectionComponent`, used from both branches of
`edit-profile.component.html`); `ProfileService` (frontend) and `AppShellComponent` updated to
surface `profilePhotoUrl`; a small avatar/placeholder addition to the shell's title bar template.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|---|---|---|
| I. Spec-Driven Development | Spec approved, zero open `[NEEDS CLARIFICATION]` markers; the WebP-format narrowing discovered during this plan is reflected back into spec.md's Assumptions in place, not silently dropped (Principle I's own requirement) | PASS |
| II. Contract-First Backend (Spring Boot) | `contracts/profile-photo-api.yaml` written before code; layered architecture preserved (`ProfilePhotoController` → `ProfilePhotoService`, no S3 SDK calls in the controller); `rest-api.http` entry added; `MyProfileResponse` stays one purpose-built response, not branched by role | PASS |
| III. Component-Driven Frontend (Angular) | `ProfilePhotoSectionComponent` is one self-contained, independently-saved panel reused identically across every role's Edit Profile branch, matching the existing section-component pattern | PASS |
| IV. Data Integrity & Schema Governance (PostgreSQL) | Single additive migration; the new S3 object store is explicitly justified in this plan as required by Technology Stack Requirements, not a replacement for PostgreSQL's role as system of record for structured data | PASS |
| V. Test-First & Automated Quality Gates | New coverage for upload success/readback, oversized rejection, non-image-content rejection, and photo replacement, all against a real S3-compatible engine via Testcontainers LocalStack rather than a mocked S3 client | PASS |
| VI. Simplicity, Naming Clarity & Proportionate Security | No image processing (spec.md Assumptions); no presigned-URL/signed-read complexity given the photo is self-facing only in this version (research.md #5); WebP dropped rather than adding a dependency for it (research.md #3); server-side content-sniffing (not just trusting the client) is the one piece of validation genuinely required at this system boundary, and nothing beyond it | PASS |

No violations identified. Complexity Tracking table below documents the one deliberate
Technology Stack addition (S3), which the constitution itself anticipates and requires to be
justified here rather than forbidding it outright.

**Post-Phase 1 re-check**: Reviewed after Phase 1 design (data-model.md, contracts/,
quickstart.md) — no new violations. Confirmed `MyProfileResponse` already flows through
`AppShellComponent`'s existing cached fetch (022-role-details-endpoints research.md #7), so adding
`profilePhotoUrl` to it introduces no second fetch and no new caching mechanism — the risk this
re-check was watching for (accidentally duplicating the profile-fetch pattern) does not occur.

## Project Structure

### Documentation (this feature)

```text
appointment-scheduler-specs/024-profile-photo-upload/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── profile-photo-api.yaml   # Phase 1 output — new endpoint
└── tasks.md              # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
modules/appointment-scheduler-backend/          # Java 25 + Spring Boot 3
├── build.gradle                              # CHANGED — AWS SDK v2 S3 + BOM, testcontainers-localstack (test only)
├── src/main/resources/
│   ├── db/migration/
│   │   └── V19__add_profile_photo_key_to_users.sql  # NEW — 1 nullable column
│   └── application.yml                       # CHANGED — S3 bucket/region/endpoint-override config block; raised multipart limits
├── src/main/java/com/appointmentscheduler/
│   ├── model/
│   │   └── User.java                         # CHANGED — profilePhotoKey field + getter/setter (not constructor-bound, matching biologicalSex precedent)
│   ├── dto/
│   │   ├── ProfileDtos.java                  # CHANGED — MyProfileResponse gains profilePhotoUrl
│   │   └── ProfilePhotoDtos.java              # NEW — upload response shape
│   ├── config/
│   │   └── S3Config.java                     # NEW — S3Client bean, region/endpoint-override from config (research.md #1)
│   ├── controller/
│   │   └── ProfilePhotoController.java       # NEW — POST /api/v1/me/profile-photo
│   └── service/
│       ├── ProfilePhotoService.java          # NEW — validate (size, genuine JPEG/PNG), upload to S3, persist key
│       └── ProfileService.java               # CHANGED — toResponse() includes the constructed photo URL
├── src/test/java/com/appointmentscheduler/integration/
│   └── ProfilePhotoControllerIT.java         # NEW — own LocalStack container (research.md #6)
└── rest-api.http                             # CHANGED — new endpoint entry

modules/appointment-scheduler-web-ui/           # Angular 21 + Angular Material
├── src/app/shared/
│   ├── models.ts                             # CHANGED — MyProfileResponse gains profilePhotoUrl; new upload response type
│   └── profile/
│       ├── profile.service.ts                 # CHANGED — new uploadProfilePhoto() call, updates the same cache
│       └── profile-photo-section/             # NEW
│           └── profile-photo-section.component.ts(+.html+.spec.ts)
├── src/app/core/
│   ├── edit-profile/edit-profile.component.html  # CHANGED — <app-profile-photo-section> added to both role branches
│   └── shell/app-shell.component.ts(+.html+.spec.ts)  # CHANGED — reads profilePhotoUrl off the same cached fetch, renders avatar/placeholder next to userName()
```

**Structure Decision**: A full-stack feature that's backend-heavier (a new external integration,
one new controller/service/config class, one migration) with a small, well-contained frontend
surface (one new shared panel used from both existing Edit Profile branches, and a small addition
to the already-existing shell title bar). No new route.

## Complexity Tracking

> One deliberate Technology Stack addition — required to be documented here per the constitution's
> own Technology Stack Requirements ("any additional data store... MUST be justified"), not a
> violation of a Core Principle.

| Addition | Why Needed | Simpler Alternative Rejected Because |
|---|---|---|
| S3 (object storage, alongside PostgreSQL) | User-uploaded binary photo files (up to 40MB each) need durable storage; PostgreSQL is the project's sole system of record for structured application data, not designed or intended for large binary blobs | Storing the photo bytes directly in a PostgreSQL `bytea` column was considered — rejected: it would make every `users` row potentially tens of megabytes, bloating routine queries/backups that touch that table for entirely unrelated reasons, and blurs the "PostgreSQL = structured system of record" line the constitution deliberately draws. This is exactly the "additional data store... justified... not a replacement" case the Technology Stack Requirements already anticipates, not a new precedent. |
