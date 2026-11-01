# Deployment with Docker Compose

This guide follows the intended standard path: take the tracked example files from the repository, adjust values, and start the stack.

## Repo files used as deployment baseline

The deployment baseline in Git is:

- `.env.example`
- `docker-compose.example.yml`

This wiki intentionally follows those files.

**Version scope:** these tracked examples install release 0.2.5. Later redesign and persistent-job features documented on `main` require a source build or a later published release. See [[Changes since 0.2.5]] and [[Upgrading]].

## 1. Prepare files

```bash
cp .env.example .env
cp docker-compose.example.yml docker-compose.yml
```

## 2. Adjust `.env`

At minimum, set or verify these values:

- `ARMM_SECRET_KEY`
- `ARMM_ADMIN_PASSWORD`
- `ARMM_PUBLIC_URL`
- `ARMM_SCHEDULER_TIMEZONE`
- `POSTGRES_PASSWORD`
- `DATABASE_URL`
- `CORS_ORIGINS`
- `ARMM_IMAGE_TAG`
- optional OIDC variables if OIDC login should be enabled

For a detailed explanation of each variable, see [[Environment Variables]].

## 3. Example baseline configuration

The current tracked `.env.example` contains these defaults:

```env
ARMM_ENV=production
ARMM_SECRET_KEY=change-me-long-random-secret
ARMM_ADMIN_USERNAME=admin
ARMM_ADMIN_PASSWORD=change-me-admin-password
ARMM_PUBLIC_URL=https://armm.example.com
POSTGRES_DB=armm
POSTGRES_USER=armm
POSTGRES_PASSWORD=change-me-db-password
DATABASE_URL=postgresql+psycopg://armm:change-me-db-password@db:5432/armm
WORKSHOP_BASE_URL=https://reforger.armaplatform.com/workshop
WORKSHOP_METADATA_PROVIDER=reforger
REFORGER_METADATA_URL=http://reforger-cli:8081
REFORGER_METADATA_TIMEOUT_SECONDS=180
ARMM_SCHEDULER_TIMEZONE=Europe/Berlin
ARMM_IMAGE_TAG=0.2.5
CORS_ORIGINS=https://armm.example.com,http://localhost:5173,http://127.0.0.1:5173
OIDC_ENABLED=false
OIDC_ISSUER_URL=
OIDC_CLIENT_ID=
OIDC_CLIENT_SECRET=
OIDC_REDIRECT_URI=
OIDC_SCOPES=openid email profile
OIDC_USERNAME_CLAIM=preferred_username
OIDC_EMAIL_CLAIM=email
```

You should treat these as examples, not as production-ready values.

## 4. Understand what the example compose actually deploys

The tracked `docker-compose.example.yml` currently defines:

- `db`
  - `postgres:16-alpine`
- `backend`
  - `ghcr.io/morok101st/armm-backend:${ARMM_IMAGE_TAG:-0.2.5}`
- `reforger-cli`
  - `ghcr.io/morok101st/armm-reforger-cli:${ARMM_IMAGE_TAG:-0.2.5}`
  - internal-only metadata service on port `8081`
  - stores the Arma Reforger Dedicated Server installation in the `reforger-server-data` volume
- `frontend`
  - `ghcr.io/morok101st/armm-frontend:${ARMM_IMAGE_TAG:-0.2.5}`

That means the example deployment is GHCR-based and does not build locally.

## 5. Adjust routing labels

In `docker-compose.yml`, the domain-related labels must match your real environment, especially:

- `traefik.http.routers.armm.rule=Host(...)`
- `traefik.http.routers.armm.tls.domains...`
- optional `certresolver`

For details, see [[Traefik and Reverse Proxy]].

## 6. Start the stack

```bash
docker compose up -d
```

## 7. Verify container state

```bash
docker compose ps
docker compose logs backend --tail=100
docker compose logs frontend --tail=100
docker compose logs db --tail=100
```

## 8. Verify application behavior

- Frontend: `https://<your-domain>/`
- Health: `https://<your-domain>/api/health`
- API docs: `https://<your-domain>/api/docs`

## Common first-start problems

### Backend does not start

Common reason:

- `ARMM_SECRET_KEY` is empty or still a placeholder

### `/api` does not behave correctly in the browser

Check:

- `ARMM_PUBLIC_URL`
- reverse proxy routing
- that the public domain points to the frontend container, not directly to the backend

### GHCR images are not pulled

Check:

- outbound internet access from the server
- correct `ARMM_IMAGE_TAG`

## Optional OIDC

OIDC is disabled by default. To enable it, configure the provider variables in `.env` and register this callback URL at the provider:

```text
https://<your-domain>/api/auth/oidc/callback
```

See [[OIDC Login]] for the full behavior and security notes.
