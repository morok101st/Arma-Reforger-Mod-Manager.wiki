# Modsets and Workflow

Modsets are user-owned and private by default. Workshop metadata can be shared internally, but installed versions, dependency tracking and export order belong to each modset.

## Ownership and group grants

Administrators manage groups/memberships in **Administration → Groups** or the user editor. Owners/admins use **Modsets → Edit → Group access** to grant Read or Write. Strongest access wins. Global `shared` access was removed in 0.2.5; it never grants access now.

| Operation | Read | Write | Owner / admin |
| --- | --- | --- | --- |
| View/export/copy JSON/read job status | Yes | Yes | Yes |
| Duplicate into own private copy | Yes | Yes | Yes |
| Edit name/mods/installed versions/order/start checks | No | Yes | Yes |
| Delete source or manage group grants | No | No | Yes |

Administrators have emergency access without changing ownership. See the [group migration and integration guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/19416640a4b8bba5d2deb7a57fe861b4841a530c/docs/group-sharing-upgrade.md) for pre-0.2.5 upgrades.

## Management and duplication

The Modsets page supports name/owner search and All/Owned by me/With group access filters. A name opens the workspace. Edit combines name and group permissions; Export is visible. More actions contains Duplicate/Delete. Copies receive ` (copy)` and start without group grants or inherited webhook scope membership. Non-empty modsets can be deleted after confirmation; the last remaining modset is protected.

## Installed versions, dependencies and export

No installed version is intentional and excluded from exports. Setting an installed version can automatically track dependencies; required active dependencies cannot be removed without handling their dependents. Removing/deactivating a parent can offer to deactivate orphaned dependency-origin mods.

Use **Overview → Export order** for numeric edit, top/up/down/bottom movements and Reset order. Default is `500`; lower values export earlier, equal values stabilize by name then mod ID. Browser sorting never changes export order. The export includes only installed versions as `modId`, `name`, `version`; mod details can copy one such entry.

A production modset and a separate testing copy allow changes without altering the production installed-version/order choices. Configure Discord scopes explicitly for new copies. See the [full user guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/19416640a4b8bba5d2deb7a57fe861b4841a530c/docs/user-guide.md).
