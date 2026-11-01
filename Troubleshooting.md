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

## Screenshots do not match installed 0.2.5

The wiki and repository describe current main. The redesigned navigation and persistent individual checks were added after 0.2.5. Current example image tags intentionally remain 0.2.5 until another release is published. See [[Changes since 0.2.5]] and [[Upgrading]].

## A list failed or appears stale

Current main distinguishes read errors from successful empty data. Use the resource's Retry action; it repeats the read, not a successful prior edit. Refresh browser tabs after updating the frontend. Missing/inaccessible URL targets have a recovery screen; a copied link does not grant group access.

## Individual update check remains active or failed

Status reconnects automatically after network failure. An active owner holds a PostgreSQL session lock; slow CLI work must not be bypassed by manually clearing rows. A terminated owner releases its lock and a worker marks the interrupted running job failed. Explicit Check updates starts a new attempt after failure. Inspect backend and CLI logs for provider errors; do not delete migration ledger entries. Session-lock execution requires direct PostgreSQL or session pooling, not transaction pooling. Bulk/scheduled/add-edit checks retain separate paths.

## Group access disappeared after an older upgrade

0.2.5 removed global Shared access. Ask an owner/admin to grant an appropriate group Read/Write and verify membership; the historical shared column grants nothing. This is distinct from the later redesign. See [[Modsets and Workflow]] and [[Upgrading]].
