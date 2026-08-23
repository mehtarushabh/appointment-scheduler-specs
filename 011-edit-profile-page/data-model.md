# Phase 1 Data Model: Edit Profile Page

## Entity: `users` (existing table, feature 001) — one column removed

| Field | Column | Editable via this feature? | Notes |
|---|---|---|---|
| `firstName` | `first_name` | Yes (FR-002/FR-003) | Required, non-blank |
| `lastName` | `last_name` | Yes (FR-002/FR-003) | Required, non-blank |
| `email` | `email` | **No — read-only** (FR-006) | Display only; never accepted on write |
| `dateOfBirth` | `date_of_birth` | Yes (FR-002/FR-003) | Required |
| `address` | embedded `Address` | Yes (FR-002/FR-003) | Reuses the existing `Address`/`AddressDto` unchanged |
| ~~`specialty`~~ | ~~`specialty`~~ | — | **Removed from `users`** (migration V7) — moved to `doctor_details` (below). `User.getSpecialty()` still exists as a Java method, now delegating to the new table (research.md #3); no other column changes. |
| `role`, `clinicId` | `role`, `clinic_id` | No | Out of scope (FR-005) |

## Entity: `DoctorDetails` (new table `doctor_details`)

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `user_id` | `UUID` | No (PK) | Also a FK to `users.id`; one row per Doctor |
| `specialty` | `VARCHAR(255)` | No | Same content/constraint as the old `users.specialty` — required whenever a row exists |

- **Relationship**: `User` ↔ `DoctorDetails` is `@OneToOne`, mapped so `DoctorDetails` owns the FK
  (`user_id`). `User.getSpecialty()` delegates to it (`null` if no `DoctorDetails` row exists — i.e.
  every non-Doctor role). `User`'s existing constructor is unchanged; when constructed with a
  non-null `specialty`, it now creates and cascades a linked `DoctorDetails` row instead of setting a
  plain column (research.md #3).
- **Migration (V6)**: `CREATE TABLE doctor_details (user_id UUID PRIMARY KEY REFERENCES
  users(id), specialty VARCHAR(255) NOT NULL);` followed by a backfill:
  `INSERT INTO doctor_details (user_id, specialty) SELECT id, specialty FROM users WHERE specialty
  IS NOT NULL;`
- **Migration (V7, separate/destructive)**: `ALTER TABLE users DROP COLUMN specialty;` — shipped as
  its own migration, strictly after V6's backfill, per Constitution Principle IV (research.md #5).

## Entity: `PatientDetails` (new table `patient_details`)

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `user_id` | `UUID` | No (PK) | Also a FK to `users.id`; **at most one row per Patient — a row may not exist at all** if the Patient has never saved any insurance info |
| `insurance_name` | `VARCHAR(255)` | Yes | Optional (FR-013) |
| `group_id` | `VARCHAR(255)` | Yes | Optional (FR-013) |
| `member_id` | `VARCHAR(255)` | Yes | Optional (FR-013) |

- **Relationship**: No relationship is added to `User` for this one (research.md #4) — `ProfileService`
  queries `PatientDetailsRepository.findById(userId)` directly (an `Optional<PatientDetails>`).
  Reading returns all-null insurance fields when no row exists; saving upserts (creates the row on
  first save, updates it thereafter).
- **Migration (V8)**: `CREATE TABLE patient_details (user_id UUID PRIMARY KEY REFERENCES users(id),
  insurance_name VARCHAR(255), group_id VARCHAR(255), member_id VARCHAR(255));` — no backfill; this
  data never existed before.

## Per-role extensibility shape (FR-012 / SC-005), now built with two real examples

```text
MyProfileResponse
├── firstName          (all roles)
├── lastName            (all roles)
├── email                (all roles, read-only)
├── dateOfBirth         (all roles)
├── address               (all roles)
├── doctorDetails        (DOCTOR only; null otherwise)
│     └── specialty
└── patientDetails       (PATIENT only; null otherwise)
      ├── insuranceName  (optional)
      ├── groupId          (optional)
      └── memberId         (optional)
```

`UpdateMyProfileRequest` mirrors this shape (minus `email`). See
`contracts/edit-profile-api.yaml` for the full schema. A future third role-specific section (if one
is ever specified) follows the same pattern: a new nested object here, and a new dedicated table —
never a new nullable column on the shared `users` table.

## Validation Rules

- `firstName`, `lastName`, `dateOfBirth`, `address`: required, matching existing onboarding rules.
- `doctorDetails.specialty`: required and non-blank **only** when the caller's role is `DOCTOR`;
  service-layer check (research.md #6), not a DTO-level annotation.
- `patientDetails.insuranceName` / `.groupId` / `.memberId`: always optional, for any Patient. No
  format/length validation beyond that (spec Assumptions).
- `email`: not part of the request DTO at all.

## State Transitions

None — this is a plain read/update of existing/new records' mutable fields, with no lifecycle or
state machine involved.
