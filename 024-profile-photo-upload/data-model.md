# Phase 1 Data Model: Profile Photo Upload

## Entity change: `User` / `users`

Gains one new, nullable column:

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `profile_photo_key` | `VARCHAR(255)` | Yes | The S3 object key only — never a full URL (research.md #4). A random UUID plus file extension (e.g. `f47ac10b-58cc-4372-a567-0e02b2c3d479.png`), not derived from the user's own id. |

No new indexes: this column is never queried/filtered by, only read alongside the rest of a
user's own row on the existing `/me/profile` lookup.

No uniqueness constraint (each key is already globally unique by construction — a fresh UUID per
upload).

## New external resource: S3 bucket

One bucket, one object per user with a current photo (at most), object key = `profile_photo_key`.
Public read via a bucket policy, not a per-object ACL (research.md #5). Not a PostgreSQL table —
tracked here for completeness since it's a durable resource this feature creates and depends on,
per Constitution Principle IV's
spirit of governing all persistent state, not just relational schema.

## DTO changes

`ProfileDtos.MyProfileResponse` — gains `profilePhotoUrl` (`String`, nullable — `null` when the
user has never uploaded a photo, per FR-007's placeholder requirement being a frontend concern
once the value is `null`).

New `ProfilePhotoDtos.UploadProfilePhotoResponse(String profilePhotoUrl)` — the direct response to
a successful upload, letting the frontend update immediately without waiting for a separate
`/me/profile` re-fetch.

## Frontend model changes (`shared/models.ts`)

```typescript
// MyProfileResponse gains:
profilePhotoUrl: string | null;

// New:
export interface UploadProfilePhotoResponse {
  profilePhotoUrl: string;
}
```

## State / lifecycle

A user's `profile_photo_key` starts `NULL` (no photo). Each successful upload sets it to a fresh
UUID-derived key and (research.md #8) deletes the S3 object at whatever key was there
before, if any. There is no "pending" or "processing" state (spec.md Assumptions — no image
processing) — an upload is either accepted in full (validated, stored, key persisted) or rejected
in full (nothing stored, nothing changed).
