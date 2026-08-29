# Quickstart: Validating Profile Photo Upload

Documents how to run and check the result — design decisions live in `research.md`/`data-model.md`,
the contract in `contracts/profile-photo-api.yaml`.

## Prerequisites

- Java 25 + Gradle wrapper, PostgreSQL with all migrations through `V18` already applied
- Node.js + npm
- A local S3-compatible endpoint (research.md #6): run LocalStack, e.g.
  `docker run -p 4566:4566 -e SERVICES=s3 localstack/localstack`, then create the bucket once and
  apply the same public-read bucket policy production will need (research.md #5 — not a per-object
  ACL):

  ```bash
  aws --endpoint-url=http://localhost:4566 s3 mb s3://appointment-scheduler-profile-photos
  aws --endpoint-url=http://localhost:4566 s3api put-bucket-policy \
    --bucket appointment-scheduler-profile-photos \
    --policy '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":"*","Action":"s3:GetObject","Resource":"arn:aws:s3:::appointment-scheduler-profile-photos/*"}]}'
  ```
- A seeded user account for any role

## Setup

```bash
cd modules/appointment-scheduler-backend
APPOINTMENT_SCHEDULER_INTEGRATIONS_S3_ENDPOINT_OVERRIDE=http://localhost:4566 \
APPOINTMENT_SCHEDULER_INTEGRATIONS_S3_BUCKET=appointment-scheduler-profile-photos \
./gradlew.bat bootRun
```

```bash
cd modules/appointment-scheduler-web-ui
npm start
```

Flyway applies `V19` automatically on `bootRun` startup — no separate migration step.

**Reminder**: stop both dev servers (and the LocalStack container) once validation is complete.

## Scenario 1: A user uploads their first photo (FR-001, FR-005, SC-001)

1. As any role, open Edit Profile. **Expected**: an upload control and a placeholder (no photo
   yet).
2. Upload a valid JPEG or PNG under 40MB. **Expected**: the upload succeeds, and the same photo
   appears next to the user's name in the title bar without a page reload.
3. Reload the page. **Expected**: the photo is still shown (FR-008).

## Scenario 2: Replacing an existing photo (FR-006)

1. As the same user from Scenario 1, upload a different valid photo.
2. **Expected**: the new photo replaces the old one in the title bar; there is never a moment
   where both or neither are shown.

## Scenario 3: Oversized upload is rejected (FR-003, SC-002)

1. Attempt to upload a file over 40MB.
2. **Expected**: the upload is rejected with a clear message; nothing changes in the title bar;
   nothing is stored.

## Scenario 4: Non-image content is rejected regardless of file name (FR-002, SC-002)

1. Rename a non-image file (e.g., a `.txt` or `.pdf`) to have a `.jpg` extension and attempt to
   upload it.
2. **Expected**: the upload is rejected — the server verifies actual file content, not just the
   name/extension. Also try a genuine SVG file (even though it's technically an image format).
   **Expected**: rejected too (spec.md Assumptions — SVG is explicitly excluded).

## Scenario 5: A user with no photo sees a placeholder, never a broken image (FR-007, SC-003)

1. As a user (or a freshly onboarded account) who has never uploaded a photo, view the title bar.
2. **Expected**: a consistent placeholder is shown — never a broken-image icon or an empty gap.

## Scenario 6: The photo is not shown anywhere else yet (FR-009)

1. As a Clinic Admin, open your doctor roster; as a Patient, open the doctor-picker used when
   booking. **Expected**: no photo appears in either place — only the uploader's own title bar
   shows it, in this version.

## Scenario 7: Automated gates still pass

```bash
cd modules/appointment-scheduler-backend
./gradlew.bat test
```

```bash
cd modules/appointment-scheduler-web-ui
npm test
npm run stylelint
```

**Expected outcome**: the new `ProfilePhotoControllerIT` (against a real LocalStack S3 via
Testcontainers, research.md #6) covers Scenarios 1-4; the new
`ProfilePhotoSectionComponent`/`app-shell.component.spec.ts` coverage covers Scenarios 1, 2, and 5
at the component level. Every existing test touching `User`/`MyProfileResponse`/`ProfileService`/
`AppShellComponent` still passes, updated only where the shape changed.
