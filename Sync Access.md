# Sync Access

Available in **0.2.8**. This is an administrator task; regular users retain their existing session-authenticated API rights.

1. Open **Administration → Sync access → Create sync access**.
2. Select an eligible modset and access name.
3. Enter the public ARMM HTTPS origin and optional game server host, port and password requirement. No game server password is stored.
4. Review and confirm. Nothing is created until the final save.
5. Download `armm-sync.json` from the new row and import it in the compatible sync app.

The page lists configured accesses only. Edit saved connection details, download again without changing the key, or disable access after confirmation. One access is allowed per modset. Explicit key replacement invalidates previous app configurations; editing name/server details does not rotate the key.

Import files include `format`, `formatVersion`, `name`, `armm.baseUrl`, `armm.modsetId`, `armm.exportPath` and `armm.accessKey`, plus optional `gameServer.host`, `port`, `passwordRequired`. The app uses the imported export path and sends the key in an Authorization Bearer header. Keep the file private.

Child exports include binding parent versions and effective order; changing/detaching the parent disables access. Every export requires an active issuing administrator. Keys cannot edit, start refreshes, read other modsets or directly export the parent.

Startup applies additive migrations `005_modset_sync_access` and `006_sync_configuration`. Existing 0.2.7 installations start with no accesses. Back up the database with the matching `.env`; `ARMM_SECRET_KEY` protects saved key recovery. Old development entries can be completed using Finish setup.

See the [complete import/API and permission guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/v0.2.8/docs/sync-access.md), [[Upgrading]] and [[Backup and Recovery]].
