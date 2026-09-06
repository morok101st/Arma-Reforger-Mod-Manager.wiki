# Architecture and Components

In the standard deployment, ARMM consists of four application components plus a reverse proxy in front of them.

## Components

### 1. Frontend

- Container: `armm-frontend`
- Base: built frontend assets served by Nginx
- Responsibilities:
  - serve the UI
  - proxy `/api` to the backend
  - redirect `/api` to `/api/docs`

### 2. Backend

- Container: `armm-backend`
- Base: FastAPI
- Responsibilities:
  - authentication and session handling
  - mod, modset, and user logic
  - Discord webhook management
  - scheduler for automatic Workshop refreshes
  - API and Swagger documentation

### 3. Database

- Container: `armm-db`
- Base: PostgreSQL 16
- Responsibilities:
  - users
  - sessions
  - modsets
  - tracked mods
  - audit logs
  - changelog/version history
  - encrypted Discord webhook targets

### 4. Reforger metadata service

- Container: `armm-reforger-cli`
- Base: Debian with SteamCMD and the Arma Reforger Dedicated Server tooling
- Responsibilities:
  - install or update the Arma Reforger Dedicated Server into the `reforger-server-data` Docker volume
  - expose an internal metadata API on `http://reforger-cli:8081`
  - run short headless metadata probes and read generated `ServerData.json` files
  - return reliable latest-version data for manual refresh flows

The service is internal-only. It is not published through Traefik and should not be exposed to the internet.

### 5. Reverse proxy

- Example setup: Traefik
- Responsibilities:
  - TLS/HTTPS
  - domain routing
  - public entry point to the frontend

## Request flow

1. Browser talks to the reverse proxy
2. Reverse proxy routes traffic to the `frontend` container
3. Frontend serves the application shell
4. Requests to `/api/...` are proxied internally from frontend to backend
5. Backend persists state in PostgreSQL
6. For manual reliable mod refreshes, the backend can call `reforger-cli` internally

## Scheduler

The backend scheduler performs automatic Workshop checks **twice per day**:

- `10:00`
- `19:00`

Those times are interpreted in `ARMM_SCHEDULER_TIMEZONE`. Scheduled automatic checks use Workshop scraping only and intentionally do not call the Reforger CLI metadata service.

## Discord behavior

Discord update notifications are **not** sent for manual UI actions.
They are only sent during the scheduled automatic refresh runs. Those scheduled runs use scraping-only metadata, so Discord update detection during the schedule does not trigger Reforger CLI probes.
