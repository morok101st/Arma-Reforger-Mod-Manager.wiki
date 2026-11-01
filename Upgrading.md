# Upgrading

The current deployment examples select **0.2.5**. `main` documentation/screenshots include later changes, not a published new release. Do not select an invented image tag; use a [source build](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/19416640a4b8bba5d2deb7a57fe861b4841a530c/docs/development.md) or a real release containing the changes.

| Starting point | Attention required |
| --- | --- |
| 0.2.4 → 0.2.5 | Replace legacy global Shared access with explicit group membership/grants. See [group migration](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/19416640a4b8bba5d2deb7a57fe861b4841a530c/docs/group-sharing-upgrade.md). |
| 0.2.5 → current main / a future release containing it | Redesign/navigation/resource recovery and atomic user editor; durable manual jobs add `002_mod_refresh_jobs`. See [upgrade overview](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/19416640a4b8bba5d2deb7a57fe861b4841a530c/docs/upgrading.md). |

1. Record the old image tag/build commit; retain images, database backup and matching `.env`, especially `ARMM_SECRET_KEY`.
2. Verify restore in a separate database. Let checks finish, stop the old backend, then take a final backup. In-memory 0.2.5 checks cannot be imported.
3. Pull matching published images or build the chosen source. Keep data volumes; do not use `down -v` or mix old/new backends.
4. Start services and inspect migration/startup logs and `/api/health`. Reload browser tabs.
5. Verify login, group permissions, webhook scopes, a known JSON export, URL reload/history and an individual check across reload/another tab.

The additive job migration runs automatically, rolls back failed creation and can retry on restart. No manual SQL, Redis or new required environment variable is needed. Direct PostgreSQL/session pooling is required for execution locks. Existing synchronous single-mod refresh responses and Discord links remain supported.

For rollback, use the verified backup, matching `.env` and previous images with backends stopped. Restore into a clean database; changes after backup are lost. Application-only downgrade against the expanded schema is not certified. Never delete migration ledger entries. See [[Backup and Recovery]] and the [manual-job guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/19416640a4b8bba5d2deb7a57fe861b4841a530c/docs/manual-refresh-upgrade.md).
