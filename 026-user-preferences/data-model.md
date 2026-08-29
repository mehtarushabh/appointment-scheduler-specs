# Phase 1 Data Model: User Preferences

## Entity change: `User` / `users`

Gains one new column, non-nullable with a database-level default:

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `preferences` | `JSONB` | No | `'{}'` | Mapped on `User` as a raw JSON `String` (research.md #1) — the entity never holds a typed preferences object, only the JSON text. An empty `{}` means "no preferences saved yet," resolved to defaults (Home page) at read time, not by seeding a value. |

No new indexes: never queried/filtered by; always read alongside the rest of the caller's own row.

## DTO shape (`UserPreferencesDtos`)

`UserPreferencesResponse(String defaultLandingPage)` — always a concrete, valid route path (never
`null`); `/home` when nothing has been saved or the saved value is no longer valid for the
caller's role (research.md #5).

`UpdateUserPreferencesRequest(String defaultLandingPage)` — whole-section replace, matching every
other role-detail-style write in this codebase; rejected if the submitted path isn't `/home` or
one of the caller's own role's navigable paths (research.md #5).

The internal JSON shape stored in the `preferences` column today is exactly
`{"defaultLandingPage": "/appointments"}` (or `{}` for "nothing saved") — a future preference is
simply one more key in that same object, read/written by extending
`UserPreferencesResponse`/`UpdateUserPreferencesRequest` with one more field, per FR-009.

## Frontend model changes (`shared/models.ts`)

```typescript
export interface UserPreferencesResponse {
  defaultLandingPage: string;
}

export interface UpdateUserPreferencesRequest {
  defaultLandingPage: string;
}
```

## New shared constant (`shared/nav-links.ts`)

```typescript
export interface NavLink {
  label: string;
  path: string;
}

export const ROLE_NAV_LINKS: Record<UserRole, NavLink[]> = { /* moved from app-shell.component.ts, unchanged */ };
```

## State / lifecycle

A user's `preferences` column starts as `{}` (set by the migration's own column default — no
backfill needed, every existing row already gets `{}` for free). Each save replaces the whole
JSON object with whatever the (currently single-field) request contains — the same
whole-section-replace discipline this project already uses everywhere else. There is no history
of past values (spec.md Assumptions) and no "pending"/intermediate state — a save either succeeds
in full or is rejected in full, nothing partial.
