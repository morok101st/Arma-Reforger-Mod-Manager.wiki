# Upgrading

The current deployment examples select **0.2.7**, including the redesigned interface and durable manual checks. Set `ARMM_IMAGE_TAG=0.2.7` when upgrading from 0.2.6. A [source build](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/v0.2.7/docs/development.md) remains available for reviewing selected revisions.

| Starting point | Attention required |
| --- | --- |
| 0.2.4 → 0.2.5 | Replace legacy global Shared access with explicit group membership/grants. See [group migration](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/v0.2.7/docs/group-sharing-upgrade.md). |
| 0.2.5 → 0.2.6 | Redesign/navigation/resource recovery and atomic user editor; durable manual jobs add `002_mod_refresh_jobs`. See [upgrade overview](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/v0.2.7/docs/upgrading.md). |

| 0.2.6 → 0.2.7 | Parent/child inheritance and sequence ordering add `003_base_modsets` and `004_base_export_order`. Existing sets retain independent order and installed versions. See [[Parent and Child Modsets]]. |

1. Record the old image tag/build commit; retain images, database backup and matching `.env`, especially `ARMM_SECRET_KEY`.
2. Verify restore in a separate database. Let checks finish, stop the old backend, then take a final backup. In-memory 0.2.5 checks cannot be imported.
3. Pull matching published images or build the chosen source. Keep data volumes; do not use `down -v` or mix old/new backends.
4. Start services and inspect migration/startup logs and `/api/health`. Reload browser tabs.
5. Verify login, group permissions, webhook scopes, a known JSON export, URL reload/history and an individual check across reload/another tab.

The additive job migration runs automatically, rolls back failed creation and can retry on restart. No manual SQL, Redis or new required environment variable is needed. Direct PostgreSQL/session pooling is required for execution locks. Existing synchronous single-mod refresh responses and Discord links remain supported.

For rollback, use the verified backup, matching `.env` and previous images with backends stopped. Restore into a clean database; changes after backup are lost. Application-only downgrade against the expanded schema is not certified. Never delete migration ledger entries. See [[Backup and Recovery]] and the [manual-job guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/v0.2.7/docs/manual-refresh-upgrade.md).

The 0.2.7 migrations run automatically and are additive/retryable: nullable parent reference, per-modset export ordering, mode and fallback anchors. No new service or required environment variable is needed. Compare an existing export before/after migration. New child modsets default to parent-following order; grant parent read access separately. Application-only rollback after using inheritance is unsupported: restore the matching backup and previous images.
