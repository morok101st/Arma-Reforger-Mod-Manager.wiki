# API and Automation

Release **0.2.7**, including additions made after 0.2.5. The deployed authenticated `/api/docs` and `/api/openapi.json` are the exhaustive payload reference. See the [detailed API guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/v0.2.7/docs/api.md).

## Cookie authentication and permissions

The frontend proxies `/api/...`; `/api` redirects to `/api/docs`. Health and login/configuration/OIDC entry/callback flows do not require an existing session. Management data requires the signed HttpOnly `armm_session` cookie, not bearer tokens. Production uses HTTPS/Secure cookies and Origin validation for unsafe methods.

Illustrative credentials only; replace them and protect the cookie jar:

```bash
curl --fail-with-body --cookie-jar cookies.txt \
  --header 'Content-Type: application/json' \
  --data '{"username":"service-account","password":"replace-with-real-password"}' \
  https://armm.example.com/api/auth/login

curl --fail-with-body --cookie cookies.txt \
  'https://armm.example.com/api/mods?modset_id=42'
```

Use explicit API `modset_id` rather than relying on an account's active modset. Browser URLs use `modset` instead. Readers can view/export/duplicate/read job status; writers can edit/start checks; owners/admins manage grants/delete source modsets. Inaccessible modsets return 404, read-only writes 403 and invalid/disabled sessions 401. Service accounts are ordinary accounts with group grants.

## Main endpoint groups

| Area | Routes |
| --- | --- |
| Auth | `/api/auth/login`, `/logout`, `/me`, `/config`, `/password`, `/theme`, `/oidc/login`, `/oidc/callback` under auth prefix |
| Mods | `/api/mods`, `/api/mods/{mod_id}`; PATCH/DELETE accept `deactivate_orphan_dependencies=true` |
| Manual checks | POST `/api/mods/{mod_id}/refresh`, POST `/api/mods/{mod_id}/refresh-job`, GET `/api/refresh-jobs`, POST `/api/refresh` |
| Modsets | `/api/modsets`, `/api/modsets/{id}`, POST `activate`/`duplicate`, GET `export`/`activity`, PATCH `load-order` below a modset |
| Groups | GET `/api/groups`; admin `/api/admin/groups`; PUT `/api/admin/users/{id}/groups`; GET/PUT `/api/modsets/{id}/group-permissions` |
| Admin | `/api/users`, `/api/users/{id}`, `/api/users/{id}/password`, `/api/discord-webhooks`, webhook `test`, `/api/admin/modsets`, `/api/audit` |
| Scheduler | GET `/api/scheduler/status` |

Methods/payloads beyond these summaries are in OpenAPI. Group grants and historical Shared behavior are described in [[Modsets and Workflow]].

## Asynchronous individual checks

POST `refresh-job` returns 202 with the new or active mod/modset attempt. Poll GET `refresh-jobs` until `succeeded` or `failed`; reread the mod after success. Do not poll with POST: after a terminal state it starts a new attempt. Status fields include attempt/state/timestamps/error; raw provider errors remain server-side.

The legacy synchronous `refresh` route waits for the same durable job and returns `ModRead`; HTTP/proxy timeouts can still affect it. Disconnecting does not cancel accepted work. POST `/api/refresh` is a separate synchronous selected-modset bulk check. Only individual manual checks use the new deduplication path. Manual refreshes do not send Discord update alerts; scheduled runs at 10:00/19:00 use scraping only and send scoped/deduplicated alerts.

## Atomic user updates

Administrator PATCH `/api/users/{id}` can combine changed `role`, `is_active`, `password` and `group_ids`. Account changes, memberships and success audit commit together or roll back together. Omitted fields stay unchanged; `group_ids: []` removes memberships, while null/duplicate/unknown group IDs are rejected. Passwords require 12–256 characters. Existing separate password and membership endpoints remain supported.

Export includes installed versions only and resolves the effective independent or parent-following sequence. Save complete sequences with `PUT /api/modsets/{id}/export-order` and `{ "mod_ids": [...] }`; duplicate IDs return 400, incomplete/stale sets or reordered parent entries return 409. `export_position` gives the 1-based final rank. Legacy numeric routes remain supported. Parent read access is required for child API access and exports; missing access returns 403. New clients use `parent_modset_id`, `confirm_parent_conflicts` and `order_mode` (`parent`/`independent`). See [[Parent and Child Modsets]]. Modset activity and audit support `limit`/`offset`; UI audit-category filtering is client-side.
