# Phase 1 Data Model: Appointments Table Sorting

No new entity, table, or migration. This feature adds two read-only relationship mappings to the
existing `Appointment` entity (research.md #2) and extends the existing `AppointmentSearchRequest`
shape (feature 013, extended by feature 019) with a sort dimension. Every column this feature
sorts by already exists today, on `Appointment` (`date`, `startTime`, `state`) or on `User`
(`firstName`, `lastName`, reached through the new associations).

## Entity change: `Appointment` gains two read-only associations

| Field | Type | Notes |
|---|---|---|
| `patient` *(new)* | `User`, `@ManyToOne`, read-only | Mapped onto the existing `patient_id` column (`@JoinColumn(insertable = false, updatable = false)`) — exists only so `Sort` can join through it; never written to, never replaces the existing plain `patientId` field every current `Specification` already uses. |
| `doctor` *(new)* | `User`, `@ManyToOne`, read-only | Same, mapped onto the existing `doctor_id` column. |

No column is added, renamed, or removed. Both foreign keys already exist and are already enforced
at the database level (Constitution Principle IV) since `Appointment`'s creation in feature 007.

## Request shape: `AppointmentSearchRequest` (extended)

| Field | Type | Notes |
|---|---|---|
| `criteria` | `AppointmentCriteria`, nullable | Unchanged from feature 019. |
| `page` / `size` | `int` | Unchanged from feature 013. |
| `sortBy` *(new)* | `AppointmentSortField`, nullable | One of `PATIENT_NAME`, `DOCTOR_NAME`, `DATE_TIME`, `STATUS`. Absent = today's existing default order (FR-010). |
| `sortDirection` *(new)* | `Sort.Direction` (Spring Data's own `ASC`/`DESC` enum, reused directly — not a new type), nullable | Absent with a present `sortBy` means ascending. Ignored (has no effect) when `sortBy` is absent. |

- **`AppointmentSortField` → actual `Sort`, resolved in `AppointmentService`**:

  | `sortBy` | Resolves to | Notes |
  |---|---|---|
  | *(absent)* | `Sort.by(ASC, "date", "startTime")` | Unchanged existing default (FR-010). |
  | `PATIENT_NAME` | `Sort.by(direction, "patient.firstName", "patient.lastName")` | Sorted through the new `patient` association (research.md #2). |
  | `DOCTOR_NAME` | `Sort.by(direction, "doctor.firstName", "doctor.lastName")` | Sorted through the new `doctor` association. |
  | `DATE_TIME` | `Sort.by(direction, "date", "startTime")` | Same combined key regardless of whether the Date or the Time header was clicked (research.md #3) — the frontend always sends this one value for either. |
  | `STATUS` | `Sort.by(direction, "state")` | |

- **Combined with, never replacing, every existing behavior**: the `Sort` this feature builds is
  passed into the exact same `Pageable`/`findAll(specification, pageable)` call feature
  013/019 already use — the authorization scope and every filter criterion (`states`,
  `dateOnOrAfter`/`Before`, `doctorIds`, `patientIds`) are completely unaffected by which sort is
  active; sorting only changes row *order*, never which rows match.

## Frontend sort state (per Appointments-page session, alongside feature 019's filter state)

| Field | Default | Resets to default when |
|---|---|---|
| `sortBy` | *(unset — no active sort)* | The page is left and reopened, same as every filter (feature 019 precedent — no view state persists across visits). |
| `sortDirection` | *(unset)* | Same as above. |

- Clicking a column heading that is not the active sort sets `sortBy` to that column (or
  `'DATE_TIME'` for either the Date or the Time heading) and `sortDirection` to ascending
  (FR-002).
- Clicking the heading that *is* the active sort toggles `sortDirection` between ascending and
  descending (FR-003) — it is never cleared back to "no active sort" by clicking
  (`disableClear`, research.md #4).
- Changing `sortBy`/`sortDirection` triggers the same `search(0)` feature 019's filter changes
  already call (FR-008: back to the first page). Nothing about how a filter change works today
  clears `sortBy`/`sortDirection` (FR-009: filters preserve the active sort).

## Sort order (supersedes feature 013's fixed default, only when a sort is active)

Unchanged when no sort is active: `date, startTime` ascending (feature 013). When a sort is
active, the table above is the complete mapping — no other ordering exists.

## State transitions

None new. This feature only changes how the (already-filtered, already-paginated) list is
*ordered*; it does not change how an `Appointment`'s own state transitions (Cancel/Complete,
unaffected by this feature).
