# Sync Access

Sync access lets a compatible sync app retrieve an explicitly released modset without an ARMM account. Administrators create and manage these accesses; regular users keep their existing session-authenticated API rights.

**Version scope:** the core feature is available in **0.2.8**. The screenshots below show the current source on `main` ([97acf7e](https://github.com/morok101st/Arma-Reforger-Mod-Manager/commit/97acf7eba123c1f7bf1358e7a061c4a7427dcff2)), including the three-dot actions menu and permanent deletion. Those two additions are not part of the published 0.2.8 images. In 0.2.8, Edit, Download and Disable are separate row buttons.

All images use fictional accounts, modsets and server addresses. No live data, passwords or access keys are shown.

## Overview

Open **Administration → Sync access**. Only configured accesses are listed; this is not another list of all modsets. Search by access name, modset or server, or filter by status. **Create sync access** starts the setup wizard. There is at most one access per modset, including disabled accesses.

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

## Edit, download or disable

On the current `main` interface, open the row's **More actions** (three-dot) menu. In release 0.2.8, use the corresponding visible row buttons.

![Open three-dot menu containing Edit, Download, Disable and Delete for a configured sync access](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/sync-main-actions.png)

- **Edit** reopens the wizard with saved values. Changes to the name, URL or server hints preserve the key. The assigned modset stays fixed.
- **Download** creates `armm-sync.json` for import in the compatible app. Repeated downloads use the same current key. Download and re-import after changing connection details; old files keep their previous settings.
- **Disable** asks for confirmation and blocks exports and configuration downloads while retaining the entry and settings. To enable it again, edit the access and explicitly replace its key.
- **Delete** is available on current `main` only; see below.

The import file contains `format`, `formatVersion`, `name`, `armm.baseUrl`, `armm.modsetId`, `armm.exportPath` and `armm.accessKey`, plus optional `gameServer.host`, `port` and `passwordRequired`. The app uses the imported export path and sends the key in an Authorization Bearer header. Keep the file private: anyone possessing it can read the released modset export.

Explicit key replacement invalidates previous app configurations. Merely editing connection settings does not rotate the key. Older entries marked **Setup needed** can be completed with **Finish setup**, supplying their existing key once or explicitly replacing it.

## Permanently delete an access — current main

Choose **More actions → Delete**. The confirmation names the access and explains the effect. **Delete permanently** removes its key and saved settings, invalidates existing app configurations and makes the modset eligible for a new access. The modset itself, its mods and its parent/child relationship are preserved.

![Delete confirmation explaining that the key and connection settings are removed while the modset and mods are retained](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/sync-main-delete.png)

Use **Cancel** to retain the access. If deletion fails, the dialog stays open for retry. This differs from Disable, which keeps settings for later use. Permanent deletion is not included in the published 0.2.8 images.

## Permissions and recovery

Child exports include binding parent versions and the effective export order. Changing or detaching the parent disables the access. Every export requires an active issuing administrator. Keys cannot edit data, start refreshes, read other modsets or directly export the parent.

Startup applies additive migrations `005_modset_sync_access` and `006_sync_configuration`. Existing 0.2.7 installations start with no accesses. Back up the database together with the matching `.env`; `ARMM_SECRET_KEY` protects saved key recovery.

See the [release 0.2.8 import/API guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/v0.2.8/docs/sync-access.md), the [current source guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/main/docs/sync-access.md), [[Upgrading]] and [[Backup and Recovery]].

## Screenshot provenance

Captured from the real ARMM React interface on `main` at `97acf7e`, in dark mode, with deterministic fictional GET-only API responses. Overview/menu captures use a 1440×1000 viewport; wizard and confirmation images capture the dialog itself for readability. No credentials are generated and no writes reach a live API. These are application screenshots, not generated mockups.

The reproducible [capture script](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/tools/capture-sync-access.cjs) is stored with this wiki. With Playwright/Chromium installed, run it against a local frontend started with `VITE_API_BASE_URL=/api`:

```bash
ARMM_DOCS_URL=http://localhost:5173 ARMM_DOCS_OUTPUT=images node tools/capture-sync-access.cjs
```
