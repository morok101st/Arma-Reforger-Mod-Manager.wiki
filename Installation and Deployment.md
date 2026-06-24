# Installation and Deployment

## Basic setup

```bash
cp .env.example .env
cp docker-compose.example.yml docker-compose.yml
```

## Required production values

At minimum, set these values in `.env`:

- `ARMM_SECRET_KEY`
- `ARMM_ADMIN_PASSWORD`
- `ARMM_PUBLIC_URL`
- `ARMM_SCHEDULER_TIMEZONE`
- `POSTGRES_PASSWORD`
- `DATABASE_URL`
- `CORS_ORIGINS`

## Start

```bash
docker compose up -d
```

## Verify

- Frontend: `/`
- Health: `/api/health`
- Docs: `/api/docs`
