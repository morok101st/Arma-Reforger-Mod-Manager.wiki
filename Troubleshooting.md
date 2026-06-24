# Troubleshooting

## Backend does not start

### Typical reason: `ARMM_SECRET_KEY`

If the backend container runs in `production` and `ARMM_SECRET_KEY` is missing or still a placeholder, startup fails intentionally.

## `/api` or Swagger behaves incorrectly

Check:

- reverse proxy routing
- that the public domain really points to the frontend container
- that `/api` is routed through the frontend and not directly to the backend

## Discord link points to the wrong domain

Check:

- `ARMM_PUBLIC_URL`

## Scheduler times are wrong

Check:

- `ARMM_SCHEDULER_TIMEZONE`
- do not confuse server/container time with scheduler timezone interpretation

## No Discord notification despite an update

Check:

- is the webhook active?
- is the correct modset selected on the webhook?
- did the update occur in an automatic run or only during a manual action?
- was the same `latest_version` already notified earlier?

## `/api/auth/me` returns `502`

Typical pattern:

- frontend is up
- backend is down or unreachable
- frontend cannot reach the backend upstream

In that case, inspect backend logs first.

## Useful commands

```bash
docker compose ps
docker compose logs backend --tail=200
docker compose logs frontend --tail=200
docker compose logs db --tail=200
```
