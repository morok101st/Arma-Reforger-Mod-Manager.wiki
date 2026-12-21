# Workspace and Navigation

Includes a preview of the development workspace. See the [complete user guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/main/docs/user-guide.md) and [[Screenshots]].

## Daily workflow

1. Open **Workspace** and choose the **Active modset**. **Export Modset** and **Add mod** are in the context toolbar.
2. Use Overview for Version health, Needs attention, Recently checked, Export order and the modset Changelog. Select a health category to filter the browser.
3. Search by name/Workshop ID, or use **Show filters** for the status **Filter** and **Sort by** (**Updates first** or **Name**). Open a mod to compare installed/latest versions, copy its Workshop ID, inspect dependencies or start Check updates. **Back to overview** returns to the summary.
4. On phones, **Open mod list** opens the drawer. Selection, Escape, close or backdrop dismisses it.

| Health label | Meaning |
| --- | --- |
| Up to date | Installed version is equal to or newer than the known latest version. |
| Update available | The known latest version is newer; comparison uses normalized parsed versions, with natural numeric/text fallback. |
| No installed version | Intentionally tracked without an installed target. Neutral; excluded from export/Needs attention. |
| No latest version | Installed version exists but no latest version is available. Included in Needs attention. |

An individual manual check stays visible after reload or in another tab. Duplicate requests for the same mod/modset join its queued/running attempt. Failure/interruption allows an explicit retry; network status errors reconnect automatically. See [[Operations and Maintenance]] and [[API and Automation]].

### Reviewing mod updates

**Development feature.** In Overview, **Review updates** appears next to **Export Modset** when you can edit the active modset and at least one installed mod has a newer known version that can be changed there.

1. Open **Review updates** to compare each installed version with its target version.
2. Leave the updates you want selected. Clear individual checkboxes or use **Deselect all** and pick the mods you want.
3. Select **Update 3 mods**, or the equivalent button for your selection, to save the versions together. If the versions changed while the dialog was open, review the refreshed list and confirm again.

Inherited versions are managed in the parent modset. Entries with **No installed version** stay outside the selection. ARMM updates the recorded versions used by modset export. The game server downloads and installs the mods separately. [Dialog screenshot](https://github.com/morok101st/Arma-Reforger-Mod-Manager/wiki/Screenshots#reviewing-mod-updates).

## ARMM version and release updates

Signed-in users can find the running ARMM version and a link to the GitHub repository at the bottom of the mod sidebar. On phones, select **Open mod list**. On pages without the sidebar, open the account menu. Local development builds show **Dev** and the build revision when available.

Administrators on a stable build see **Update to v… available** when GitHub has a newer stable ARMM release. The link opens its release notes. The backend caches a successful release lookup for six hours. If GitHub is unreachable, the version and repository link remain available. Development builds omit the notice. The operator installs updates.

See the [desktop and mobile examples](https://github.com/morok101st/Arma-Reforger-Mod-Manager/wiki/Screenshots#armm-version-and-release-updates).

## Copyable links and history

```text
/?modset=42
/?modset=42&mod=MOD_ID
/?view=modsets&modset=42
/?view=admin&section=groups&modset=42
/?view=account&modset=42
```

Sections are `users`, `groups`, `discord`, `sync`, `audit`. Reload and Back/Forward retain the view and explicit selection. Existing Discord links remain valid. URLs grant no permission and do not change the stored default modset; search/filter/sort and unsaved drafts are not encoded. The API uses `modset_id`, not browser parameter `modset`.

Local login preserves the destination. With available same-tab storage, OIDC stores the local destination for up to 15 minutes and restores it once after callback. Missing/inaccessible targets show recovery rather than another mod.

## Recovery and keyboard controls

Loading, empty lists and failed reads are distinct. **Retry** repeats the failed read, not the last successful write. Form errors retain drafts. Tab moves between controls; selects support arrows, Home/End, typeahead, Enter, Tab and Escape. Dialogs/mobile drawer contain focus and return it when closed. Use the account menu for theme, personal settings and Sign out.

## Size and keyboard navigation

Overview estimates installed modset size from Workshop metadata, including inherited mods and dependencies once per ID. Unknown sizes are marked; actual disk usage may differ. Focus a mod row and use Up/Down to navigate the displayed list. See [[Sync Access]] for app configuration exports.
