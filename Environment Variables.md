# Environment Variables

This page reflects the variables currently present in the tracked repository file:

- `.env.example`

## Important rule

For documentation purposes, treat `.env.example` as the repo-side source of truth for supported deployment variables.

A local production `.env` may contain real secrets or environment-specific overrides, but it is not the baseline for this wiki.

## Current variables from `.env.example`

### `ARMM_ENV`

- Default in `.env.example`: `production`
- Purpose:
  - controls production vs. development behavior
  - enables production security checks such as strict secret validation

### `ARMM_SECRET_KEY`

- Example value: `change-me-long-random-secret`
- Purpose:
  - signs session cookies
  - protects session integrity
  - is also relevant for decrypting stored Discord webhook URLs
- Production note:
  - must be replaced with a real unique secret
  - startup fails in production if this value is still insecure

### `ARMM_ADMIN_USERNAME`

- Example value: `admin`
- Purpose:
  - bootstrap admin username at startup

### `ARMM_ADMIN_PASSWORD`

- Example value: `change-me-admin-password`
- Purpose:
  - bootstrap admin password at startup
- Production note:
  - must be replaced before real use

Once any administrator exists, the bootstrap variables do not overwrite that account or reset its password. Use Account settings or Administration → Users for subsequent changes.

### `ARMM_PUBLIC_URL`

- Example value: `https://armm.example.com`
- Purpose:
  - public application URL
  - used for Discord deep links back into ARMM

### `POSTGRES_DB`

- Example value: `armm`
- Purpose:
  - database name used by PostgreSQL

### `POSTGRES_USER`

- Example value: `armm`
- Purpose:
  - database user for PostgreSQL

### `POSTGRES_PASSWORD`

- Example value: `change-me-db-password`
- Purpose:
  - database password for PostgreSQL
- Production note:
  - must be replaced

### `DATABASE_URL`

- Example value:
  - `postgresql+psycopg://armm:change-me-db-password@db:5432/armm`
- Purpose:
  - SQLAlchemy/Backend connection string to PostgreSQL
- Important:
  - must stay consistent with `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB`

### `WORKSHOP_BASE_URL`

- Example value:
  - `https://reforger.armaplatform.com/workshop`
- Purpose:
  - base URL used by the backend scraper for Workshop data

### `WORKSHOP_METADATA_PROVIDER`

- Example value: `reforger`
- Purpose:
  - selects the metadata provider for reliable/manual metadata refreshes
- Supported values:
  - `reforger`: hybrid flow using Workshop scraping plus the internal Reforger metadata service
  - `scraper`: Workshop scraping only
- Recommendation:
  - keep `reforger` for standard Docker Compose deployments

### `REFORGER_METADATA_URL`

- Example value:
  - `http://reforger-cli:8081`
- Purpose:
  - internal URL used by the backend to call the Reforger metadata service
- Important:
  - this is a Docker-internal URL, not a public browser URL
  - keep this value unchanged unless the service name or port is changed in compose

### `REFORGER_METADATA_TIMEOUT_SECONDS`

- Example value: `180`
- Purpose:
  - timeout for backend calls to the internal Reforger metadata service
- Operational note:
  - metadata probes can take time because they start the Arma Reforger server tooling in headless mode

### `ARMM_SCHEDULER_TIMEZONE`

- Example value: `Europe/Berlin`
- Purpose:
  - deployment timezone used for scheduled automatic runs
- Behavior:
  - ARMM runs automatic checks at `10:00` and `19:00` in this timezone

### `ARMM_IMAGE_TAG`

- Current example value: `1.1.1`
- Purpose:
  - selects the backend, frontend and Reforger CLI GHCR image tag in `docker-compose.example.yml`
- Note:
  - this value can change with future releases

### `CORS_ORIGINS`

- Example value:
  - `https://armm.example.com,http://localhost:5173,http://127.0.0.1:5173`
- Purpose:
  - allowed frontend origins for backend CORS handling
- Production note:
  - must match your real frontend origin(s)

### `OIDC_ENABLED`

- Example value: `false`
- Purpose:
  - enables optional OIDC login alongside local login

### `OIDC_ISSUER_URL`

- Example value: empty
- Purpose:
  - OIDC issuer base URL used for discovery at `/.well-known/openid-configuration`

### `OIDC_CLIENT_ID`

- Example value: empty
- Purpose:
  - client ID registered at the OIDC provider

### `OIDC_CLIENT_SECRET`

- Example value: empty
- Purpose:
  - client secret registered at the OIDC provider
- Production note:
  - treat this as a secret

### `OIDC_REDIRECT_URI`

- Example value: empty
- Purpose:
  - optional explicit callback URL
- Default behavior:
  - if empty, ARMM appends `/api/auth/oidc/callback` to `ARMM_PUBLIC_URL`

### `OIDC_SCOPES`

- Example value: `openid email profile`
- Purpose:
  - scopes requested during OIDC login

### `OIDC_USERNAME_CLAIM`

- Example value: `preferred_username`
- Purpose:
  - claim used as preferred ARMM username for auto-created OIDC users

### `OIDC_EMAIL_CLAIM`

- Example value: `email`
- Purpose:
  - claim stored as optional email metadata for OIDC users

### `OIDC_GROUP_MAPPING`

- Default: `{}`
- Example: `'{"ARMM Dev Freeplay":"Freeplay"}'`
- Maps identity-provider group names to existing ARMM group names. Names are case-sensitive. ARMM reads the `groups` array from the verified ID token and updates OIDC memberships at sign-in. See [[OIDC Login#match-authentik-groups-to-armm-groups|OIDC Login]]. This option requires a source build containing the group mapping feature.

## Variables used by `docker-compose.example.yml`

The example compose file consumes the same variable set and maps them into the containers.

In addition:

- backend, frontend, and reforger-cli images are selected through `ARMM_IMAGE_TAG`
- backend enforces `ARMM_SECRET_KEY` via compose substitution (`:?ARMM_SECRET_KEY must be set`)
- backend receives `WORKSHOP_METADATA_PROVIDER`, `REFORGER_METADATA_URL`, and `REFORGER_METADATA_TIMEOUT_SECONDS`
- OIDC settings are passed into the backend container but remain disabled unless `OIDC_ENABLED=true`
- the `reforger-cli` service also uses fixed compose-side defaults for `REFORGER_INSTALL_DIR`, `REFORGER_METADATA_PORT`, `REFORGER_METADATA_TIMEOUT_SECONDS`, `REFORGER_METADATA_SETTLE_SECONDS`, `REFORGER_METADATA_POLL_SECONDS`, `REFORGER_UPDATE_TIMEOUT_SECONDS`, `REFORGER_UPDATE_ON_START`, `REFORGER_KEEP_WORKDIR`, and `REFORGER_WORKDIR`
- `REFORGER_SERVER_APPID` can override the default Steam app ID `1874900` used by the `reforger-cli` service

## Configuration reference

Check supported settings in `backend/app/config.py` against `.env.example` and `docker-compose.example.yml`. Production overrides matter for diagnosis but must never be copied into public documentation. The current example tag is 1.1.1. These jobs add no new required variable; see [[Upgrading]].
