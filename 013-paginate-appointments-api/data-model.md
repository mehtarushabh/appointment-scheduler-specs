# Phase 1 Data Model: Paginate Appointments API

No entity, column, or migration is added or changed by this feature — `Appointment` (existing,
`data-model.md` from feature 007) already carries every field the new criteria filters on
(`state`, `date`). What's new here are two request/response *shapes*, never persisted.

## Request shape: `AppointmentSearchRequest` / `AppointmentCriteria`

| Field | Type | Notes |
|---|---|---|
| `criteria.states` | `List<AppointmentState>`, nullable/empty | Empty or absent = any state. Matches with an `IN` predicate when present. |
| `criteria.dateOnOrAfter` | `LocalDate`, nullable | Inclusive lower bound on `date`. Absent = no lower bound. |
| `criteria.dateOnOrBefore` | `LocalDate`, nullable | Inclusive upper bound on `date`. Absent = no upper bound. |
| `page` | `int`, required, `>= 0` | 0-indexed page number. |
| `size` | `int`, required, `>= 1` | Requested page size; the server clamps anything above 100 down to 100 rather than rejecting it — only a non-positive value is a validation error (research.md #5). |

- **Combined with, never replacing, the caller's own scope**: every existing scope rule still
  applies underneath the criteria — `POST /me/appointments/search` still only ever searches the
  caller's own appointments (as Patient or Doctor), and `POST /clinics/me/appointments/search`
  still only ever searches the caller's own clinic's appointments. The criteria narrows further
  within that scope; it can never widen it to see anyone else's data.
- **Every current call site expressed with just these three criteria fields** (research.md #2):

  | Caller | `states` | `dateOnOrAfter` | `dateOnOrBefore` | `page`/`size` |
  |---|---|---|---|---|
  | Clinic Admin/Doctor home | `[SCHEDULED]` | *(absent)* | today | `0` / `100` |
  | Patient home | `[SCHEDULED]` | today | today + 6 | `0` / `100` |
  | Appointments tab, Scheduled table | `[SCHEDULED]` | *(absent)* | *(absent)* | current page / `50` |
  | Appointments tab, Past-appointments table | `[CANCELLED, COMPLETED]` | *(absent)* | *(absent)* | current page / `50` |

## Response shape: `PageResponse<AppointmentResponse>`

| Field | Type | Notes |
|---|---|---|
| `items` | `List<AppointmentResponse>` | This page's appointments — `AppointmentResponse`'s own shape is unchanged from today. |
| `page` | `int` | Echoes the requested page number. |
| `size` | `int` | The page size actually used (after any server-side clamping). |
| `totalElements` | `long` | Total appointments matching the criteria across all pages, within the caller's scope. |
| `totalPages` | `int` | `ceil(totalElements / size)`, `0` when `totalElements` is `0`. |

- `PageResponse<T>` is a small, generic shape — this feature only instantiates it for
  `AppointmentResponse`, but nothing about it is Appointment-specific, so a future paginated list
  elsewhere in the app could reuse it without changes.

## Sort order

Query results are ordered by `date, startTime` ascending, matching the Appointments tab's existing
sort (soonest-first) and feature 012's "most-overdue-first" ordering for the home dashboards'
overdue section (an ascending sort over a past-only slice is already oldest-first, research.md #3
of feature 012) — evaluated server-side as part of each query instead of client-side over an
already-fully-fetched list.

## State transitions

None new. Cancel/Complete continue to transition a single `Appointment` exactly as they do today;
this feature only changes how appointments are *listed*, not how their state changes.
