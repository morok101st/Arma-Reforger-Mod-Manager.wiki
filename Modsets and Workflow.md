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

Administrators have emergency access without changing ownership. See the [group migration and integration guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/v0.2.8/docs/group-sharing-upgrade.md) for pre-0.2.5 upgrades.

## Management and duplication

The Modsets page supports search by name or owner. A name opens the workspace. More actions contains Edit, Export, Duplicate and Delete. Edit combines name and group permissions; Export downloads the installed mod list. Copies receive ` (copy)` and start without group grants or inherited webhook scope membership. Non-empty modsets can be deleted after confirmation; the last remaining modset is protected.

## Installed versions, dependencies and export

No installed version is intentional and excluded from exports. Setting an installed version can automatically track dependencies; required active dependencies cannot be removed without handling their dependents. Removing/deactivating a parent can offer to deactivate orphaned dependency-origin mods.

Open **Overview → Export order** and drag the grip beside a position on desktop, or use the top, up, down and bottom buttons. Position numbers show the export sequence. Changes save automatically. Child modsets can follow parent order and insert local mods, or keep an independent order. Browser sorting never changes the exported sequence. Export includes installed versions as `modId`, `name`, `version`. Numeric API fields remain compatible. See [[Parent and Child Modsets]].

A production modset and a separate testing copy allow changes without altering the production installed-version/order choices. Configure Discord scopes explicitly for new copies. See the [full user guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/v0.2.8/docs/user-guide.md).

Child modsets require separate read access to their parent. Inherited versions and flags are binding; edit them in the parent. **Child mods first** defaults on and applies the selected browser sort within own/inherited groups.
