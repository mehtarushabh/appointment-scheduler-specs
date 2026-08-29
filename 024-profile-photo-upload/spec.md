# Feature Specification: Profile Photo Upload

**Feature Branch**: `024-profile-photo-upload`

**Created**: 2026-08-25

**Status**: Draft

**Input**: User description: "Want to add a profile photo for all users. Want to store the photos in an s3 bucket. In the edit profile, a user can upload a profile photo up to 40MB max in size. Currently we will not do any kind of photo processing. We will just upload and display it next to the user name on the top bar."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Any user uploads a photo and sees it in the title bar (Priority: P1)

Any logged-in user — Patient, Doctor, Clinic Admin, or System Admin — opens their own Edit Profile
page, uploads a photo of themselves, and immediately sees it appear next to their name in the
title bar at the top of the application, replacing the plain text-only name shown there today.

**Why this priority**: This is the entire feature. There is nothing else to build once this
works — a Doctor, a Patient, and every other role uploads and sees their photo the same way.

**Independent Test**: Log in as any role, open Edit Profile, upload a valid photo under 40MB, and
confirm it appears next to the user's name in the title bar without needing to reload the page.
Reload the page and confirm the same photo is still shown.

**Acceptance Scenarios**:

1. **Given** a user who has never uploaded a photo, **When** they open Edit Profile, **Then** they
   see an upload control and a placeholder indicating no photo is set.
2. **Given** a user uploading a valid image file under 40MB, **When** the upload completes,
   **Then** it succeeds and the same photo appears next to their name in the title bar right away.
3. **Given** a user who already has a photo, **When** they upload a different one, **Then** the
   new photo replaces the old one everywhere it's shown — there is never more than one profile
   photo per user at a time.
4. **Given** a user attempting to upload a file over 40MB, **When** they try, **Then** the upload
   is rejected with a clear explanation and nothing is stored.
5. **Given** a user attempting to upload a file that isn't a genuine photo (e.g., a document, a
   video, or a mislabeled file), **When** they try, **Then** the upload is rejected with a clear
   explanation and nothing is stored.
6. **Given** a user reloads the application or logs in again after previously uploading a photo,
   **When** the title bar renders, **Then** their photo is shown, not a placeholder.

---

### Edge Cases

- What happens when an upload is interrupted partway (e.g., the network drops)? The upload fails
  cleanly; whatever photo (if any) the user had before the attempt remains unchanged and displayed.
- What happens when a user uploads a file with an image file extension that isn't actually a valid
  image (corrupted or mislabeled)? The upload is rejected — see FR-002.
- What happens on a slow connection uploading a large (near 40MB) file? The user sees a clear
  in-progress indication for the upload rather than an unresponsive screen.
- What happens if a user has no profile photo at all? The title bar shows a clear, consistent
  placeholder in its place — never a broken-image icon or empty gap.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow any logged-in user, regardless of role, to upload a photo of
  themselves from their own Edit Profile page.
- **FR-002**: System MUST accept only genuine image files and MUST reject any file that is not a
  valid image, regardless of its file name or extension.
- **FR-003**: System MUST reject an upload larger than 40MB, with nothing stored as a result.
- **FR-004**: System MUST NOT resize, crop, compress, or otherwise transform the uploaded photo —
  it is stored and later shown exactly as uploaded.
- **FR-005**: System MUST display the current user's own uploaded photo next to their name in the
  application's title bar, on every page, for as long as they're logged in.
- **FR-006**: Uploading a new photo MUST replace the user's previous photo. A user has at most one
  profile photo at a time; the prior one is not kept anywhere.
- **FR-007**: A user who has never uploaded a photo, or whose upload has never succeeded, MUST see
  a consistent placeholder in the title bar instead of their photo — never a broken image or a
  visibly empty space where the photo would be.
- **FR-008**: An uploaded photo MUST remain available and correctly displayed after the uploading
  user logs out and back in, and after an application restart.
- **FR-009**: A user's own uploaded photo MUST be visible only to that user's own logged-in
  session in this version — this feature does not add the photo to any other screen (a doctor
  roster, a patient list, an appointment record, a doctor-picker) beyond the uploader's own title
  bar.

### Key Entities *(include if feature involves data)*

- **Profile Photo**: A reference to one durably-stored image file, associated with exactly one
  user account, replacing any prior reference on that same account when a new photo is uploaded.
  Carries no editable metadata of its own (no caption, no crop settings) — this feature stores and
  serves the file exactly as the user uploaded it.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user can upload a valid photo and see it reflected next to their name in the title
  bar without reloading the page, for a file at or near the 40MB limit as reliably as for a small
  one.
- **SC-002**: 100% of upload attempts that are not a genuine image, or that exceed 40MB, are
  rejected with nothing stored — never a partial or corrupt file.
- **SC-003**: 100% of users who have never uploaded a photo see a consistent placeholder in the
  title bar — zero broken-image icons across the application.
- **SC-004**: A photo uploaded in one session is still shown correctly after logging out and back
  in, or after the application has been restarted.

## Assumptions

- **Accepted image formats**: Only genuine JPEG and PNG files are accepted (narrowed from an
  initial JPEG/PNG/WebP draft during `/speckit-plan` once research.md #3 confirmed the standard
  library this project would use to verify uploaded bytes are a genuine image has no built-in WebP
  support — adding a third-party decoder for it is a disproportionate dependency for this version,
  Constitution Principle VI; JPEG/PNG already cover the overwhelming majority of real personal
  photos). SVG is explicitly excluded even though it's technically an image format, because an SVG
  file can embed executable script content — accepting user-uploaded SVGs is a well-known
  cross-site-scripting risk. Both exclusions are treated as established defaults, not open
  questions.
- **No removal capability in this version**: The feature as described ("upload and display") only
  covers adding and replacing a photo. There is no separate "remove my photo" action in this
  version — a user who wants to go back to the placeholder has no supported way to do so yet. This
  can be added later without disrupting anything built here.
- **Durable storage, no new system of record**: The photo file itself lives in the durable object
  storage the user specified (S3); only a reference to it is kept in the application's own
  database. This keeps PostgreSQL as the sole system of record for structured data (Constitution
  Principle IV/Technology Stack Requirements) — the object store holds a binary asset, not
  application data, the same distinction most systems draw between a database and a file/blob
  store. `/speckit-plan` will document this as a deliberate, justified addition.
- **No image processing**: Per the feature description, the photo is stored and served exactly as
  uploaded — no resizing, thumbnailing, cropping, or re-encoding, even though the file could be
  quite large (up to 40MB) and shown at a small size in the title bar. Optimizing this is
  explicitly out of scope for this version.
- **No malware/content scanning**: Beyond confirming the upload is a genuine image of an accepted
  format, no virus/malware scanning or content moderation is added. The application has already
  been assessed as a low-threat-profile system (Constitution Principle VI), and in this version
  the photo is visible only to the uploading user themselves (FR-009) — there is no exposure to
  other users that would change that risk assessment.
- **Scope of display**: The photo appears only in the title bar next to its owner's own name, as
  explicitly described. Showing a user's photo anywhere else (a Clinic Admin's doctor roster, a
  Patient's doctor-picker when booking, an appointment record) is a natural future extension but
  is not part of this version (FR-009).
