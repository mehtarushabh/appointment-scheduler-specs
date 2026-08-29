---

description: "Task list template for feature implementation"
---

# Tasks: Profile Photo Upload

**Input**: Design documents from `appointment-scheduler-specs/024-profile-photo-upload/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required for user stories), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/profile-photo-api.yaml](./contracts/profile-photo-api.yaml), [quickstart.md](./quickstart.md)

**Tests**: Included — per Constitution Principle V and this project's established convention
(features 021-023). The backend test work runs against a real S3-compatible engine (LocalStack via
Testcontainers, research.md #6), not a mocked S3 client, matching this project's existing
real-Postgres-via-Testcontainers discipline.

**Organization**: This feature has exactly one user story (spec.md). Backend paths are relative to
`modules/appointment-scheduler-backend/src/main/java/com/appointmentscheduler/` (or
`src/test/java/com/appointmentscheduler/` for tests) unless given in full; frontend paths are
relative to `modules/appointment-scheduler-web-ui/src/app/` unless given in full.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: Which user story this task belongs to (US1)
- Exact file paths are included in every task description

---

## Phase 1: Setup — not applicable

A single user story; the new dependency/config/migration work below is scoped and sequenced
within that one story's own phase rather than split into a separate Setup phase.

## Phase 2: Foundational — not applicable

## Phase 3: User Story 1 - Any user uploads a photo and sees it in the title bar (Priority: P1) 🎯 MVP

**Goal**: Any logged-in user uploads a photo from Edit Profile; it's verified server-side as a
genuine JPEG/PNG under 40MB, stored in S3, and shown next to their name in the title bar
immediately and on every future login, replacing any prior photo.

**Independent Test**: Log in as any role, upload a valid photo under 40MB via Edit Profile, confirm
it appears in the title bar without a reload; reload and confirm it persists; attempt an oversized
or non-image upload and confirm both are cleanly rejected with nothing stored.

### Tests for User Story 1

> **NOTE**: Write these tests FIRST, ensure they FAIL before implementation

- [X] T001 [US1] Create `src/test/java/com/appointmentscheduler/integration/ProfilePhotoControllerIT.java`: starts its own LocalStack container alongside the shared Postgres one `AbstractIntegrationTest` already provides (research.md #6, same "start once statically" pattern as `AbstractIntegrationTest.POSTGRES`); covers `POST /me/profile-photo` succeeding with a valid small JPEG/PNG and the resulting `profilePhotoUrl` reading back correctly on a subsequent `GET /me/profile`; rejecting a file over 40MB (nothing stored); rejecting a file whose bytes don't decode as a genuine image regardless of declared content-type/filename (e.g. a `.txt` file renamed `.jpg`) and rejecting a genuine SVG (spec.md Assumptions); uploading a second photo deletes the first one's S3 object (research.md #8) — write first, confirm it fails (nothing exists yet)
- [X] T002 [US1] Extend `src/test/java/com/appointmentscheduler/integration/UserInfoControllerIT.java`: `GET /me/profile` for a freshly onboarded account (no photo ever uploaded) returns `profilePhotoUrl: null` — write first, confirm it fails (the field doesn't exist yet)

### Implementation for User Story 1 — Dependency, migration, and config

- [X] T003 [P] [US1] Update `modules/appointment-scheduler-backend/build.gradle`: add the AWS SDK v2 BOM (`software.amazon.awssdk:bom`) via `dependencyManagement`, `implementation 'software.amazon.awssdk:s3'`, and `testImplementation 'org.testcontainers:localstack'` (version managed by the existing `testcontainers-bom` import, research.md #6)
- [X] T004 [P] [US1] Create `src/main/resources/db/migration/V19__add_profile_photo_key_to_users.sql`: `ALTER TABLE users ADD COLUMN profile_photo_key VARCHAR(255)` — nullable, purely additive (Constitution Principle IV — no destructive step needed)
- [X] T005 [P] [US1] Update `src/main/resources/application.yml`: add an `appointment-scheduler.integrations.s3` config block (`bucket`, `region`, optional `endpoint-override` for LocalStack/local dev, research.md #1, #6 — following the same env-var-overridable pattern already used for the Google Maps API key); add `spring.servlet.multipart.max-file-size: 45MB` and `max-request-size: 45MB` (research.md #7 — a small margin above the 40MB business limit)

### Implementation for User Story 1 — Backend core

- [X] T006 [US1] Create `config/S3Config.java`: an `S3Client` bean built from the default credential provider chain (research.md #1 — no static keys), region and optional endpoint-override read from the config block T005 added; `.forcePathStyle(true)` set only when an endpoint-override is present (research.md #1 — LocalStack needs path-style addressing, real AWS doesn't) so the same bean works unmodified against LocalStack locally and real AWS in production, switched purely by which config/env vars are set. Depends on T003, T005
- [X] T007 [P] [US1] Update `model/User.java`: add `profilePhotoKey` (`String`, nullable) field + getter/setter — not a constructor parameter, matching the `biologicalSex` precedent (022-role-details-endpoints research.md #1)
- [X] T008 [P] [US1] Create `dto/ProfilePhotoDtos.java`: `UploadProfilePhotoResponse(String profilePhotoUrl)`
- [X] T009 [US1] Create `service/ProfilePhotoService.java`: `uploadProfilePhoto(userId, MultipartFile file)` — rejects (with this project's structured error response) a file over 40MB or one that fails `ImageIO.read(...)` (research.md #3 — null/exception means not a genuine JPEG/PNG); on success, generates a random UUID-based object key (research.md #4), streams the file directly to S3 `PutObject` (research.md #2 — no full in-memory buffering), records the new key on the user's own `User` row, and — only after both succeed — deletes the previous S3 object at the user's prior key if one existed (research.md #8); returns the constructed public URL (research.md #5). Depends on T006, T007, T008
- [X] T010 [US1] Create `controller/ProfilePhotoController.java`: `POST /api/v1/me/profile-photo`, multipart, delegating to `ProfilePhotoService`, returning `UploadProfilePhotoResponse`. Makes T001 pass. Depends on T009
- [X] T011 [P] [US1] Update `dto/ProfileDtos.java`: `MyProfileResponse` gains `profilePhotoUrl` (`String`, nullable)
- [X] T012 [US1] Update `service/ProfileService.java`: `toResponse()` constructs the public photo URL from the user's `profilePhotoKey` (null when the key is null, research.md #5) and includes it. Makes T002 pass. Depends on T007, T011
- [X] T013 [US1] Update `modules/appointment-scheduler-backend/rest-api.http`: add `POST /me/profile-photo` (multipart sample); note `profilePhotoUrl` in the existing `GET /me/profile` entry's sample response comment

### Implementation for User Story 1 — Frontend

- [X] T014 [P] [US1] Update `shared/models.ts`: `MyProfileResponse` gains `profilePhotoUrl: string | null`; new `UploadProfilePhotoResponse { profilePhotoUrl: string }`
- [X] T015 [US1] Update `shared/profile/profile.service.ts`: new `uploadProfilePhoto(file: File): Observable<UploadProfilePhotoResponse>` (posts a `FormData` multipart body to `/api/v1/me/profile-photo`); on success, updates the same in-memory cache's `profilePhotoUrl` (022-role-details-endpoints research.md #7's cache, extended here) so every consumer of `getMyProfile()` reflects the new photo without a re-fetch. Depends on T014
- [X] T016 [US1] Create `shared/profile/profile-photo-section/profile-photo-section.component.ts(+.html+.spec.ts)`: a self-contained, independently-saved panel (matching every other Edit Profile section's pattern) with a file input, a client-side pre-check (file size, `accept="image/jpeg,image/png"` — a UX convenience only, not the real enforcement, research.md #2) rejecting an obviously-oversized or wrong-type file before attempting upload, a preview of the current photo (or placeholder) via its `profilePhotoUrl` input, and a `sectionSaved`-style output emitting the new URL on success. Depends on T015
- [X] T017 [US1] Update `core/edit-profile/edit-profile.component.ts(+.html)`: import and render `<app-profile-photo-section>` in **both** role branches (the Patient branch and the non-Patient `@else` branch) since FR-001 applies to every role identically — not nested inside either role-specific section. Depends on T016
- [X] T018 [US1] Update `core/shell/app-shell.component.ts(+.html+.spec.ts)`: the existing `syncProfileCompletion` effect (which already calls `profileService.getMyProfile()` for every role, 022-role-details-endpoints) also sets a new `profilePhotoUrl` signal from the same response — no second fetch; the title bar template shows the photo next to `userName()` when set, and a consistent placeholder (FR-007) when `null`. Depends on T014

**Checkpoint**: User Story 1 — this feature's only story — is fully functional and independently
testable: any role can upload, see, and replace their own profile photo, with genuine server-side
content validation and no image left behind after a replace.

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency and quality-gate verification.

- [X] T019 [P] Run `./gradlew.bat test` in `modules/appointment-scheduler-backend` and confirm the full suite passes — full suite now genuinely green: 183/183 tests pass against real Postgres + real LocalStack S3 via Testcontainers. Docker became available mid-implementation; the first real run of the full suite surfaced 9 pre-existing failures in files this feature never touches (test-data collisions and stale endpoint paths/assertions left over from features 016-023, never previously exercised for real since Docker wasn't available before now) — all 9 fixed directly (not spun off) at the user's request; see git history for each file for the specific fix
- [X] T020 [P] Run `npm test` and `npm run stylelint` in `modules/appointment-scheduler-web-ui` and confirm the full suite passes, including the new `profile-photo-section` spec and the extended `app-shell.component.spec.ts`
- [ ] T021 Execute `quickstart.md` Scenarios 1-7 against the running app (requires a local LocalStack container per quickstart.md Prerequisites)
- [X] T022 Stop any local dev servers (and the LocalStack container) started for this feature's verification (Constitution Development Workflow & Quality Gates) — unless verification instead reused servers a human developer already had running, in which case leave them running — N/A: no `bootRun`/`npm start` was started; verification used Testcontainers-managed ephemeral Postgres/LocalStack containers only, auto-reaped by Testcontainers' Ryuk on JVM exit (confirmed via `docker ps` — nothing lingering)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup / Foundational (Phases 1-2)**: Not applicable — see notes above.
- **User Story 1 (Phase 3)**: The only story. No dependency on anything but Phase 1/2 (which have
  no tasks).
- **Polish (Phase 4)**: Depends on User Story 1 being complete.

### Within User Story 1

- T001, T002 (tests) before T003-T018 (implementation).
- T003, T004, T005 are independent files — parallel.
- T006 depends on T003, T005. T007, T008 are independent of each other and of T006 — parallel.
- T009 depends on T006, T007, T008. T010 depends on T009.
- T011 is independent of T006-T010 — parallel with the whole S3-upload chain. T012 depends on
  T007, T011.
- T014 (frontend types) can proceed any time, independent of the backend chain.
- T015 depends on T014. T016 depends on T015. T017 depends on T016. T018 depends on T014 only
  (not T015/T016/T017 — the shell only needs the type shape, not the upload panel).

### Parallel Opportunities

- T003, T004, T005 within US1 (dependency, migration, config — three independent files).
- T007 and T008 within US1 (entity field, new DTO file).
- T011 alongside the entire S3-upload backend chain (T006-T010) — a different file, no shared
  dependency.
- T014 alongside the whole backend chain — frontend types have no backend dependency.
- T019 and T020 (Polish gate checks) in parallel.

---

## Implementation Strategy

### MVP First — User Story 1 (the whole feature)

1. Complete Phase 3 (User Story 1) — Phases 1-2 have no tasks.
2. **STOP and VALIDATE**: `quickstart.md` Scenarios 1-4, in particular Scenario 4 (non-image
   content rejected regardless of file name — this feature's highest-risk validation guarantee).
3. Complete Phase 4: Polish (automated gates + full quickstart pass, stop dev servers/LocalStack).

---

## Notes

- [P] tasks touch different files with no dependency on an incomplete task.
- [Story] labels map every implementation task to spec.md's one user story for traceability.
- This feature adds one purely additive migration (`V19`) — no backfill/drop pair is needed, since
  nothing existing is being moved or destroyed.
- T009's genuine-image check and 40MB rejection are this feature's single most important piece of
  test coverage (spec.md SC-002) — T001 covers both directly against a real S3-compatible engine,
  not a mock, so the actual `PutObject` behavior (or its correct absence, on rejection) is verified.
- Commit after each task or logical group.
