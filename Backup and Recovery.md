# Backup and Recovery

Back up PostgreSQL together with the matching production `.env`, including `ARMM_SECRET_KEY`, and record the deployed image tag/build commit. Keep copies securely outside the server and verify a restore into a separate database.

PostgreSQL contains users/session-version counters, groups/grants, modsets, installed versions/order, dependency metadata, history/audit, webhook scopes/encrypted URLs/deduplication and durable manual jobs. Signed session cookies live in clients, not a session table. The Reforger server installation has its own `reforger-server-data` volume; it does not replace the application database backup.

Before migration, stop the old backend and take a final backup:

```bash
docker compose exec -T db sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' > armm-before-upgrade.dump
```

To restore into an already prepared **empty recovery database**, while backends are stopped:

```bash
docker compose exec -T db sh -c 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --exit-on-error' < armm-before-upgrade.dump
```

Point the recovery configuration at that database; do not overlay a backup onto a running installation or delete production volumes as an update step. Restore the matching `.env` and previous images, start services, then verify health/login/group access/export/webhook selections. Edits since backup are lost.

Changing `ARMM_SECRET_KEY` invalidates sessions and makes old encrypted webhook URLs unusable; re-enter webhook targets if intentionally rotating it. An application-only downgrade against a migrated schema is not certified. See [[Upgrading]] and the [detailed recovery guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/v0.2.8/docs/group-sharing-upgrade.md#recovery).

## Sync credentials (0.2.8)

Sync settings and encrypted keys live in PostgreSQL. Preserve the matching `ARMM_SECRET_KEY` with the database backup so administrators can regenerate import files. If it changes, restore each existing sync key through Edit or explicitly replace it; previous imported keys are authenticated through their stored hashes.
