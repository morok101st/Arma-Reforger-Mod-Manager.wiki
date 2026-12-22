# Administration

The current Administration view has separate **Users**, **Groups**, **Discord**, **Sync access** and **Audit log** sections. Regular users see Settings and personal account controls, not administrator data.

![Users section with fictional demo accounts](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/administration-dark.png)

- **Users:** search accounts, create/edit/delete, set role/status, manage memberships and optionally reset a password. The editor saves changed account fields and memberships in one transaction; failure rolls back and retains the draft. Current-account disable/delete and last-active-admin safeguards remain.
- **Groups:** manage group descriptions and members. The Modsets column lists direct **Read** and **Write** grants. Filtering candidates does not discard selected members. Owners then grant these groups access from Modsets → Edit.
- **Discord:** create/edit/disable/delete scoped webhooks and send an explicit test. Background reloads do not overwrite an open dialog's scope draft.
- **Audit log:** filter by category across all pages, refresh and page through events. Entries show mod and modset names when available. Expand a row to see saved details and before/after values where available. This is separate from a modset's Changelog.

The account menu independently offers Account settings, theme switching and Sign out. Local password changes require the current password; OIDC-only users do not have a local-password action until one is configured. Password/role/status changes invalidate sessions as applicable. Membership changes affect subsequent permission checks.

See [user guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/main/docs/user-guide.md#administration-and-account-settings) and [[API and Automation]].

## Sync access

Only administrators create and manage Sync access. Use the wizard to select a modset, display name, public URL and optional server hints; saved accesses appear as rows with a shared three-dot menu for **Edit**, **Download**, **Enable** or **Disable**, **Renew key** and **Delete**. Existing session-based API permissions for regular users are unchanged. See [[Sync Access]].
