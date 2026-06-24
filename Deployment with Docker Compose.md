# Deployment with Docker Compose

This guide follows the intended standard path: take the example files from the repository, adjust values, and start the stack.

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

## 3. Example baseline configuration

```env
ARMM_ENV=production
ARMM_SECRET_KEY=<long-random-secret>
ARMM_ADMIN_USERNAME=admin
ARMM_ADMIN_PASSWORD=<strong-admin-password>
ARMM_PUBLIC_URL=https://armm.example.com
POSTGRES_DB=armm
POSTGRES_USER=armm
POSTGRES_PASSWORD=<db-password>
DATABASE_URL=postgresql+psycopg://armm:<db-password>@db:5432/armm
WORKSHOP_BASE_URL=https://reforger.armaplatform.com/workshop
ARMM_SCHEDULER_TIMEZONE=Europe/Berlin
ARMM_IMAGE_TAG=0.1.5
CORS_ORIGINS=https://armm.example.com
```

## 4. Adjust routing labels

In `docker-compose.yml`, the domain-related labels must match your real environment, especially:

- `traefik.http.routers.armm.rule=Host(...)`
- `traefik.http.routers.armm.tls.domains...`
- optional `certresolver`

## 5. Start the stack

```bash
docker compose up -d
```

## 6. Verify container state

```bash
docker compose ps
docker compose logs backend --tail=100
docker compose logs frontend --tail=100
docker compose logs db --tail=100
```

## 7. Verify application behavior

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
