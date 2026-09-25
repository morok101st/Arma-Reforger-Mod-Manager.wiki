# Operations and Maintenance

## Daily operation

### Scheduler

Automatic Workshop refresh runs occur twice per day:

- `10:00`
- `19:00`

The timezone is controlled by:

- `ARMM_SCHEDULER_TIMEZONE`

### What happens during a scheduled run

- Workshop data is refreshed through Workshop scraping only
- affected modsets are re-evaluated
- update states are recalculated
- Discord alerts are sent for `UPDATE_AVAILABLE`
- the Reforger CLI metadata service is not called during scheduled runs

## Dashboard and activity

### Dashboard

The dashboard shows:

- tracked mod count
- dependency links
- auto schedule
- version health
- needs-attention list
- a collapsible export-order editor for the active modset, collapsed by default
- a collapsible Changelog for modset changes, collapsed by default

### Changelog

This area shows user-driven changes within the active modset, for example:

- mod added
- installed version changed
- mod deleted

The list uses compact responsive rows and supports paging.

## Central audit log

The Security/Admin area contains the central audit log.

It includes events such as:

- login / logout
- password actions
- user changes
- mod changes
- modset changes
- Discord webhook changes

The audit log also supports paging.

## Updating the application

For GHCR-based usage:

1. set `ARMM_IMAGE_TAG` to the desired release tag
2. restart the stack

```bash
docker compose pull
docker compose up -d
```

If your compose setup already pulls the new tag without an explicit `pull`, this may also be enough:

```bash
docker compose up -d
```

## Useful operational commands

```bash
docker compose ps
docker compose logs backend --tail=200
docker compose logs frontend --tail=200
docker compose logs db --tail=200
```
