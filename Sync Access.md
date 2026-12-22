# Sync Access

Sync access lets a compatible sync app retrieve an explicitly released modset without an ARMM account. Administrators create and manage these accesses; regular users keep their existing session-authenticated API rights.

**Version scope:** Sync access was introduced in **0.2.8**. **1.0.0** added permanent deletion. The screenshots and lifecycle actions below show **1.1.0**.

All images use fictional accounts, modsets and server addresses. No live data, passwords or access keys are shown.

## Overview

Open **Administration → Sync access**. The overview lists configured accesses, including disabled and blocked entries. **Create sync access** starts the setup wizard. There is at most one access per modset, including disabled accesses.

![Sync access overview showing one configured Community Server access, its connection, status and last use](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/sync-main-overview.png)

The row shows the access name, assigned modset, connection hints, current status, issuing administrator and last successful export. A modset with an existing access is excluded from the creation wizard; edit its existing entry instead.

## Create an access

### Select the modset and display name

Choose **Create sync access**, select an eligible modset and enter a name users will recognize in the sync app. If the selected modset inherits from a parent, the wizard explains that its parent mods and binding versions are included.

![First wizard step with Training Server selected and a note about inherited mods from Everon Operations](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/sync-main-wizard-modset.png)

Select **Next** to continue. At this point no access or key has been created.

### Enter connection details

Set **ARMM public URL** to the externally reachable HTTPS origin, optionally including a port. Do not add an API path; ARMM supplies the current export path in the import file.

Optionally enable **Include game server details** and enter the server host and port. **The game server requires a password** records only that requirement: the sync app asks for the actual password, and ARMM does not store it.

![Connection step with an example HTTPS URL, training server address, port 2001 and password requirement](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/sync-main-wizard-connection.png)

These settings are saved so later downloads do not require entering them again. Use **Back** to revise an earlier step without losing the draft.

### Review and confirm

Check the name, modset, ARMM URL and optional game server details. Confirm that the app may read this modset, including inherited mods, then choose **Create sync access**.

![Wizard review displaying the proposed configuration and the explicit export authorization checkbox](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/sync-main-wizard-review.png)

Only the final confirmation creates the access. **Cancel** discards the draft. If saving fails, entered values remain available for correction and retry.

## Manage an access

Open the row's **More actions** (three-dot) menu.

![Open three-dot menu containing Edit, Download, Disable, Renew key and Delete for a configured sync access](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/sync-main-actions.png)

- **Edit** reopens the wizard with saved values. Changes to the name, URL or server hints preserve the key. The assigned modset stays fixed.
- **Download** creates `armm-sync.json` for import in the compatible app. Repeated downloads use the same current key. Download and re-import after changing connection details; old files keep their previous settings.
- **Disable** blocks exports and configuration downloads while keeping the settings and key.
- **Enable** resumes access with the same key if the original authorization still applies. Existing configurations can reconnect.
- **Renew key** invalidates the previous key. Download and import the new configuration. Disabled access stays disabled until you select **Enable**.
- **Delete** permanently removes the saved access after confirmation.

The import file contains `format`, `formatVersion`, `name`, `armm.baseUrl`, `armm.modsetId`, `armm.exportPath` and `armm.accessKey`, plus optional `gameServer.host`, `port` and `passwordRequired`. The app uses the imported export path and sends the key in an Authorization Bearer header. Keep the file private: anyone possessing it can read the released modset export.

Explicit key replacement invalidates previous app configurations. Merely editing connection settings does not rotate the key. Older entries marked **Setup needed** can be completed with **Finish setup**, supplying their existing key once or using **Renew key** from the row menu.

## Permanently delete an access

Choose **More actions → Delete**. The confirmation names the access and explains the effect. **Delete permanently** removes its key and saved settings, invalidates existing app configurations and makes the modset eligible for a new access. The modset itself, its mods and its parent/child relationship are preserved.

![Delete confirmation explaining that the key and connection settings are removed while the modset and mods are retained](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/sync-main-delete.png)

Use **Cancel** to retain the access. If deletion fails, the dialog stays open for retry. This differs from Disable, which keeps settings for later use. Permanent deletion is available starting in 1.0.0.

## Permissions and recovery

Child exports include inherited parent mods, binding parent versions and the effective export order. Attaching, changing or detaching a parent keeps the key valid and the next export reflects the new contents. The key belongs to the modset and keeps working if the issuing administrator is disabled, demoted or deleted. Administrators can disable access or renew its key. Keys grant read access to that modset’s export only.

Startup applies additive migrations `005_modset_sync_access`, `006_sync_configuration` and `008_sync_access_without_user`. The latter requires renewal for older keys whose creator was missing, disabled or no longer an administrator at upgrade time. If an earlier release disabled an access after a parent change, use **Enable** to restore it once any required renewal is complete. Existing 0.2.7 installations start with no accesses. Back up the database together with the matching `.env`; `ARMM_SECRET_KEY` protects saved key recovery.

See the [release 0.2.8 import/API guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/v0.2.8/docs/sync-access.md), the [current import and API guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/main/docs/sync-access.md), [[Upgrading]] and [[Backup and Recovery]].

## Screenshot provenance

Captured from the real ARMM React interface on `main` at `d8c6996`, in dark mode, with deterministic fictional GET-only API responses. Overview/menu captures use a 1440×1000 viewport; wizard and confirmation images capture the dialog itself for readability. No credentials are generated and no writes reach a live API. These are application screenshots, not generated mockups.

The reproducible [capture script](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/tools/capture-sync-access.cjs) is stored with this wiki. With Playwright/Chromium installed, run it against a local frontend started with `VITE_API_BASE_URL=/api`:

```bash
ARMM_DOCS_URL=http://localhost:5173 ARMM_DOCS_OUTPUT=images node tools/capture-sync-access.cjs
```
