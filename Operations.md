# Operations

## Automatic checks

ARMM performs automatic Workshop refreshes twice per day in the configured deployment timezone.

Set the timezone with:

- `ARMM_SCHEDULER_TIMEZONE=Europe/Berlin`

## Modset activity and audit log

- The dashboard shows the active modset's collapsible export-order editor before the **Changelog**.
- The **Changelog** is collapsed by default, uses compact responsive rows, and supports paging.
- The admin area contains the central **Audit log**, also with paging.

## Security notes

- Keep `.env` and the productive `docker-compose.yml` local only.
- Treat Discord webhooks as secrets.
- If `ARMM_SECRET_KEY` changes, existing sessions become invalid and encrypted webhook URLs must be re-entered.
