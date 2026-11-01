# Traefik and Reverse Proxy

This chapter focuses on the reverse proxy layer used by the example deployment.

## Important alignment rule

This page is based on the tracked repository file:

- `docker-compose.example.yml`

If your productive routing differs, your local deployment may still work, but this wiki intentionally describes the tracked example structure first.

## Why Traefik matters here

ARMM is designed so that the **frontend container** is the public entry point.

That means:

- browser traffic should hit Traefik
- Traefik should route to `armm-frontend`
- frontend should proxy `/api/...` to the backend internally

The backend is not meant to be exposed directly.

## Expected traffic model

Public path behavior should look like this:

- `/` -> frontend app
- `/api` -> redirected by frontend to `/api/docs`
- `/api/...` -> proxied internally to backend

## Network requirement from the example compose

The tracked `docker-compose.example.yml` expects an external network named:

- `traefik_default`

The frontend joins:

- `default`
- `traefik_default`

## Current example labels in the tracked compose file

The frontend service currently includes these labels:

- `traefik.enable=true`
- `traefik.docker.network=traefik_default`
- `traefik.http.routers.armm.entrypoints=websecure`
- ``traefik.http.routers.armm.rule=Host(`armm.example.com`)``
- `traefik.http.services.armm.loadbalancer.server.port=8080`
- `traefik.http.routers.armm.tls=true`
- `traefik.http.routers.armm.tls.certresolver=production`
- `traefik.http.routers.armm.tls.domains[0].main=example.com`
- `traefik.http.routers.armm.tls.domains[0].sans=*.example.com`

## What you must adapt

At minimum, review and change:

- host rule
- TLS domains
- certificate resolver

## Step-by-step Traefik adaptation

1. confirm the external network exists
2. confirm Traefik is attached to that network
3. change the `Host(...)` rule to your real domain
4. change TLS domains to your real certificate scope
5. confirm Traefik serves the frontend container on port `8080`
6. test `/`, `/api/health`, and `/api/docs`

## HTTP to HTTPS

Your Traefik setup should redirect HTTP to HTTPS.

Without this, you can easily validate the wrong behavior on the wrong origin.

## Common proxy mistakes

### 1. Backend exposed directly

This breaks the intended `/api` behavior and can lead to wrong docs routing.

### 2. Wrong public domain in Discord deep links

Set:

- `ARMM_PUBLIC_URL`

Do not rely on a guessed external URL.

### 3. Public browser sees container port or wrong origin

That usually points to proxy or redirect setup, not to normal application logic.

### 4. `/api/auth/me` returns `502`

Typical reason:

- frontend is up
- backend is down or unreachable
- frontend cannot connect to the backend upstream

In that case, inspect backend container logs first.

## Browser navigation and manual jobs

Current `main` uses query-based UI links such as `/?modset=42&mod=MOD_ID`; no new public route or port is required. Keep `/api/...` going to the backend. New async manual checks return quickly and poll `/api/refresh-jobs`; the legacy synchronous endpoint remains subject to your proxy timeout. See [[API and Automation]].
