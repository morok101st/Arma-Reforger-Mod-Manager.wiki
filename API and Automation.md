# API and Automation

This page describes how to work with the current ARMM API as implemented in the repository code.

## Base path

ARMM is exposed behind the frontend proxy under:

- `/api`

Important browser paths:

- `/api/health`
- `/api/docs`
- `/api/openapi.json`

`/api` itself redirects to `/api/docs` through the frontend container.

## Authentication model

ARMM uses **session-cookie authentication**, not bearer tokens.

### Login flow

1. send `POST /api/auth/login`
2. backend sets the signed `armm_session` cookie
3. reuse that cookie on later requests

### Important consequence for automation

If you automate against the API, you usually need a client that supports cookies.

Typical examples:

- `curl` with `-c` / `-b`
- browser-based scripts
- API clients that persist cookies

### Session properties

- session cookie is HttpOnly
- cookie lifetime is 7 days
- password changes, password resets, and role changes invalidate old sessions immediately

## Public vs protected routes

### Public

- `GET /api/health`

### Authenticated

Most application routes require a valid session.

### Admin-only

User management, Discord webhook management, and the central audit log require an admin account.

## Common API groups

## Auth

- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/auth/me`
- `PATCH /api/auth/password`
- `PATCH /api/auth/theme`

## Mods

- `GET /api/mods`
- `POST /api/mods`
- `GET /api/mods/{mod_id}`
- `PATCH /api/mods/{mod_id}`
- `DELETE /api/mods/{mod_id}`
- `POST /api/mods/{mod_id}/refresh`
- `POST /api/refresh`

`PATCH /api/mods/{mod_id}` accepts `load_order` to control export order for the selected modset. The default value is `500`; lower values load earlier and higher values load later.

## Modsets

- `GET /api/modsets`
- `POST /api/modsets`
- `PATCH /api/modsets/{modset_id}`
- `DELETE /api/modsets/{modset_id}`
- `POST /api/modsets/{modset_id}/activate`
- `POST /api/modsets/{modset_id}/duplicate`
- `GET /api/modsets/{modset_id}/export`
- `GET /api/modsets/{modset_id}/activity`

`GET /api/modsets/{modset_id}/export` keeps the existing JSON entry shape but orders the array by each tracked mod's `load_order`, then by mod name and mod ID.

## Admin

- `GET /api/users`
- `POST /api/users`
- `PATCH /api/users/{user_id}`
- `DELETE /api/users/{user_id}`
- `PATCH /api/users/{user_id}/password`
- `GET /api/discord-webhooks`
- `POST /api/discord-webhooks`
- `PATCH /api/discord-webhooks/{webhook_id}`
- `DELETE /api/discord-webhooks/{webhook_id}`
- `POST /api/discord-webhooks/{webhook_id}/test`
- `GET /api/admin/modsets`
- `GET /api/audit`

## Scheduler

- `GET /api/scheduler/status`

## Working with the active modset

A lot of ARMM behavior depends on the current modset context.

### Default behavior

If a route supports modset context and no explicit `modset_id` is supplied, the backend resolves the request against the user’s active modset.

### Explicit modset selection

Many mod routes support:

- `?modset_id=<id>`

That is useful for automation when you do not want to rely on the user’s currently active modset.

## Pagination and filtering

### Modset activity

`GET /api/modsets/{modset_id}/activity`

Supports:

- `limit`
- `offset`

### Audit log

`GET /api/audit`

Supports:

- `limit`
- `offset`

Filtering of audit categories in the UI is currently client-side, but the backend route supports paging.

## Behavior relevant for automation

## Manual refresh vs scheduled refresh

This matters especially for Discord and monitoring expectations.

### Manual API/UI refresh

- `POST /api/mods/{mod_id}/refresh`
- `POST /api/refresh`

These refresh data with the normal manual metadata path. `POST /api/mods/{mod_id}/refresh` can use the Reforger CLI metadata service for reliable latest-version correction, but Discord update alerts are **not** emitted from manual refresh actions.

### Scheduled automatic refresh

Only the backend scheduler emits Discord update notifications.

Current schedule:

- `10:00`
- `19:00`

in `ARMM_SCHEDULER_TIMEZONE`

Scheduled automatic refreshes use Workshop scraping only. They intentionally skip the Reforger CLI metadata service to reduce recurring load.

## Dependency-aware mod operations

Some mod update and delete flows interact with dependency-origin tracking.

Relevant query options:

- `PATCH /api/mods/{mod_id}?deactivate_orphan_dependencies=true`
- `DELETE /api/mods/{mod_id}?deactivate_orphan_dependencies=true`

This allows automation to explicitly choose whether orphaned dependency-origin mods should also be deactivated.

## Suggested curl pattern

Example login flow with cookie persistence:

```bash
curl -c cookies.txt -X POST https://armm.example.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d username:admin
```

Then reuse the session:

```bash
curl -b cookies.txt https://armm.example.com/api/auth/me
```

Example mod list for a specific modset:

```bash
curl -b cookies.txt "https://armm.example.com/api/mods?modset_id=12"
```

## Swagger / OpenAPI

Swagger is available at:

- `/api/docs`

Important:

- docs are authenticated
- Swagger uses the correct `/api` server base path
- in a healthy deployment, `Try it out` should call `/api/...`, not `/...`

## Practical limits

ARMM has an API, but its primary auth model is still browser-style session handling.

That means:

- API automation is possible
- but it is not shaped like a stateless token API
- cookie/session handling is the key requirement
