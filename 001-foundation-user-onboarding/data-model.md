# Phase 1 Data Model: Foundation & User Onboarding

Derived from spec.md's Key Entities and Functional Requirements, refined per research.md decision #1
(single `users` table with a role discriminator, plus a Patient↔Clinic join table) and decision #8
(shared `Address` value type, embedded — not a separate table).

## Value Object: Address

Not a standalone entity — `Address` has no identity or lifecycle of its own (research.md #8). It is
defined once and embedded directly into both `User` and `Clinic` as plain columns on their own
tables (JPA `@Embeddable`; a single shared TypeScript interface on the frontend; a single `Address`
schema in the API contract).

| Field | Type | Rules |
|---|---|---|
| `addressLine1` | string | Required |
| `addressLine2` | string | Optional |
| `city` | string | Required |
| `state` | string | Required |
| `zip` | string | Required |
| `country` | string | Required |

## Entity: User

Represents every login-capable account (System Admin, Clinic Admin, Doctor, Patient). One row per
account; role-specific fields are nullable and populated only for the roles that use them.

| Field | Type | Rules |
|---|---|---|
| `id` | UUID (PK) | Generated on creation |
| `firstName` | string | Required (FR-017) |
| `lastName` | string | Required (FR-017) |
| `email` | string | Required, unique system-wide across all roles (FR-009), immutable after creation (FR-022) — used as the login username |
| `passwordHash` | string | Required; system-generated password (FR-020), hashed at rest, never returned by the API |
| `dateOfBirth` | date | Required (FR-017) |
| `address` | Address (embedded) | Required (FR-017) — embedded columns, not a foreign key (see Value Object: Address above) |
| `role` | enum (`SYSTEM_ADMIN`, `CLINIC_ADMIN`, `DOCTOR`, `PATIENT`) | Required, immutable after creation |
| `clinicId` | UUID (FK → Clinic) | Required and single-valued for `CLINIC_ADMIN` and `DOCTOR` (FR-011, FR-012); null for `SYSTEM_ADMIN` and `PATIENT` (Patient's clinics live in `ClinicPatientAssociation` instead) |
| `specialty` | string | Required for `DOCTOR` (FR-019); null for all other roles |
| `createdAt` | timestamp | Set on creation |

**Validation rules**:
- `email` format must be a valid email address; uniqueness enforced by a database unique constraint
  (FR-009) — violating it is rejected with a field-level error, not a generic failure.
- `role = SYSTEM_ADMIN` rows are never created by the application (FR-002); no API path produces them.
- `clinicId` is required when `role` is `CLINIC_ADMIN` or `DOCTOR`, and forbidden (must be null)
  otherwise — enforced at the service layer, since a role-conditional constraint isn't expressible
  as a single database column constraint.
- `specialty` is required when `role` is `DOCTOR`, and forbidden otherwise (same enforcement point).

**Lifecycle**: Create-only in this feature. No update/deactivate/delete transitions are in scope
(spec Assumptions) except: `passwordHash` may be updated by the owning user (FR-021), and account
creation may trigger a subsequent welcome-email resend (FR-020a) which does not alter this entity.

## Entity: Clinic

| Field | Type | Rules |
|---|---|---|
| `id` | UUID (PK) | Generated on creation |
| `name` | string | Required (FR-018) |
| `address` | Address (embedded) | Required (FR-018) — embedded columns, not a foreign key (see Value Object: Address above) |
| `registeredId` | string | Required, unique system-wide (FR-018a) — a government-issued identifier |
| `createdAt` | timestamp | Set on creation |

**Validation rules**: `registeredId` uniqueness enforced by a database unique constraint; violating
it is rejected with a field-level error (FR-018a, and the corresponding Edge Case in spec.md).

**Lifecycle**: Create-only in this feature (no edit/deactivate).

**Relationships**:
- One Clinic has many Users with `role IN (CLINIC_ADMIN, DOCTOR)` via `User.clinicId` (one-to-many).
- One Clinic has many `ClinicPatientAssociation` rows (one-to-many), linking it to its Patients.
- A Clinic's onboarding (FR-003, FR-016) atomically creates exactly one Clinic row and one
  `CLINIC_ADMIN` User row in the same transaction — partial success (one without the other) is
  never persisted.

## Entity: ClinicPatientAssociation

The many-to-many bridge between Clinics and Patients, since — unlike Clinic Admins and Doctors —
a Patient may belong to more than one Clinic (FR-013).

| Field | Type | Rules |
|---|---|---|
| `id` | UUID (PK) | Generated on creation |
| `clinicId` | UUID (FK → Clinic) | Required |
| `patientId` | UUID (FK → User, where `role = PATIENT`) | Required |
| `createdAt` | timestamp | Set when the association is created |

**Validation rules**: The pair (`clinicId`, `patientId`) is unique — onboarding the same Patient
into the same Clinic twice does not create a duplicate association.

**Lifecycle**:
- Created when a Clinic Admin onboards a Patient whose email does not yet exist in the system: a
  new `PATIENT` User row is created, then one association row links it to that Clinic Admin's
  Clinic (FR-006).
- Created (without creating a new User row) when a Clinic Admin onboards a Patient whose email
  already exists as a Patient elsewhere: the existing `PATIENT` User is matched by email (FR-007,
  FR-008) and a new association row links it to the additional Clinic.
- No removal/deactivation transition is in scope for this feature.

## Entity relationship summary

```text
Clinic (1) ──── (0..*) User [role = CLINIC_ADMIN | DOCTOR]     via User.clinicId
Clinic (1) ──── (0..*) ClinicPatientAssociation ──── (1) User [role = PATIENT]
```

- A `CLINIC_ADMIN` or `DOCTOR` User belongs to exactly one Clinic.
- A `PATIENT` User belongs to zero or more Clinics, each represented by one
  `ClinicPatientAssociation` row.
- A `SYSTEM_ADMIN` User belongs to no Clinic.

## Migration notes (Flyway)

`V1__init_schema.sql` creates, in order: `clinics`, `users` (with a foreign key to `clinics` on
`clinic_id`, nullable), then `clinic_patient_associations` (foreign keys to both `clinics` and
`users`, unique on the pair). Both `clinics` and `users` get the same six `Address` columns
(`address_line1`, `address_line2`, `city`, `state`, `zip`, `country`) inlined directly on the table
— there is no `addresses` table (research.md #8). Unique constraints on `users.email` and
`clinics.registered_id` are part of this same migration. No destructive changes are introduced by
this feature.
