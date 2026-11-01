# Architecture and Components

![Service boundaries and update paths](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/architecture.svg)

| Component | Role |
| --- | --- |
| Traefik | HTTPS entry, routes to frontend port 8080. |
| Nginx/React frontend | Serves SPA, redirects `/api` to `/api/docs`, proxies `/api/...` to backend port 8000. |
| FastAPI backend | Auth, permissions, mods/modsets, user administration, jobs, scheduler, Discord and protected OpenAPI. |
| PostgreSQL 16 | Users/session-version counters, groups/grants, mods/modsets/order, history, audit, encrypted webhook targets/deduplication and durable manual jobs. |
| Internal Reforger CLI | Port 8081; SteamCMD/server installation in `reforger-server-data`, temporary headless probes and latest-version extraction. |

Session cookies live in clients; there is no database session table. The CLI is internal-only and must not be published through Traefik. PostgreSQL data lives in `armm-db-data`.

Individual manual checks use durable per-mod/modset jobs and session advisory locks, with two workers per backend process. Reloads query status rather than repeating work. Add/edit metadata work retains its existing process-local queue; manual bulk checks retain their separate execution path.

Scheduled checks at 10:00/19:00 in `ARMM_SCHEDULER_TIMEZONE` scrape Workshop pages without CLI probes and can send scoped Discord update alerts. Manual actions never emit those alerts. Durable jobs require direct PostgreSQL connections or session pooling; transaction-pooling proxies are unsupported.

See the [detailed architecture and lifecycle](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/19416640a4b8bba5d2deb7a57fe861b4841a530c/docs/architecture.md), [[Traefik and Reverse Proxy]], and [[Upgrading]].
