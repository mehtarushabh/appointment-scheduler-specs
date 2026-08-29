# Phase 1 Data Model: Doctor Professional Details

## Entity change: `DoctorDetails` / `doctor_details`

Gains three new, independently nullable columns alongside the existing `specialty`
(`NOT NULL`, unchanged):

| Column | Type | Nullable | Validation (application layer) |
|---|---|---|---|
| `professional_bio` | `TEXT` | Yes | Max 2000 characters (FR-006) |
| `npi_number` | `VARCHAR(10)` | Yes | Exactly 10 numeric digits when present (FR-005) |
| `state_license_number` | `VARCHAR(50)` | Yes | Max 50 characters (FR-007) |

No new indexes: this row is always looked up by its existing `user_id` primary key (the same
find-or-create-by-`user_id` pattern every other read/write against this table already uses), never
searched or filtered by any of these three new columns.

No uniqueness constraint on `npi_number` or `state_license_number` (spec.md Assumptions,
research.md of 022-role-details-endpoints precedent — `specialty` itself carries none).

## DTO changes

`DoctorDetailsDtos.DoctorDetailsResponse` — gains `professionalBio`, `npiNumber`,
`stateLicenseNumber` (all `String`, nullable), alongside the existing `specialty`.

`DoctorDetailsDtos.UpdateDoctorDetailsRequest` — gains the same three fields (all `String`,
nullable, format-validated when present per the table above), alongside the existing
`@NotBlank specialty`.

## Frontend model changes (`shared/models.ts`)

`DoctorDetailsResponse` and `UpdateDoctorDetailsRequest` each gain:

```typescript
professionalBio: string | null;
npiNumber: string | null;
stateLicenseNumber: string | null;
```

## State / lifecycle

No new state machine. A Doctor account's `doctor_details` row already exists-or-doesn't
(find-or-create-on-first-write, per `DoctorDetailsService.updateDoctorDetails`); these three
columns simply start `NULL` on that same row (whether the row is created fresh by this feature's
first save, or already exists from a prior `specialty` save) and are independently settable
thereafter, exactly like `specialty` already is. No field ever becomes required after the fact —
see spec.md "No completeness gating".
