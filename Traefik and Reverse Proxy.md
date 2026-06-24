# Traefik and Reverse Proxy

This chapter focuses on the reverse proxy layer used by the example deployment.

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

## Network requirement

The example compose expects an external network named:

- `traefik_default`

The frontend joins:

- `default`
- `traefik_default`

## Example Traefik labels in the frontend service

The example compose includes labels such as:

- `traefik.enable=true`
- `traefik.http.routers.armm.entrypoints=websecure`
- `traefik.http.routers.armm.rule=Host(...)`
- `traefik.http.services.armm.loadbalancer.server.port=8080`
- `traefik.http.routers.armm.tls=true`

## What you must adapt

At minimum, review and change:

- host rule
- TLS domains
- certificate resolver

Example areas:

- `traefik.http.routers.armm.rule=Host(`armm.example.com`)`
- `traefik.http.routers.armm.tls.domains[0].main=example.com`
- `traefik.http.routers.armm.tls.domains[0].sans=*.example.com`

## HTTP to HTTPS

Your Traefik configuration should redirect HTTP to HTTPS.

Without this, you can easily end up validating the wrong behavior at the wrong origin.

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
