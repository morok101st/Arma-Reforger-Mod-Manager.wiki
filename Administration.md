# Administration

Current `main` replaces the old Security feed with separate **Users**, **Groups**, **Discord** and **Audit log** sections. Regular users see Settings and personal account controls, not administrator data.

![Users section with fictional demo accounts](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/administration-dark.png)

- **Users:** search accounts, create/edit/delete, set role/status, manage memberships and optionally reset a password. The editor saves changed account fields and memberships in one transaction; failure rolls back and retains the draft. Current-account disable/delete and last-active-admin safeguards remain.
- **Groups:** search groups and manage descriptions/members. Filtering candidates does not discard selected members. Owners then grant these groups access from Modsets → Edit.
- **Discord:** create/edit/disable/delete scoped webhooks and send an explicit test. Background reloads do not overwrite an open dialog's scope draft.
- **Audit log:** filter categories, refresh and page through events. This is separate from a modset's Changelog.

The account menu independently offers Account settings, theme switching and Sign out. Local password changes require the current password; OIDC-only users do not have a local-password action until one is configured. Password/role/status changes invalidate sessions as applicable. Membership changes affect subsequent permission checks.

See [user guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/19416640a4b8bba5d2deb7a57fe861b4841a530c/docs/user-guide.md#administration-and-account-settings) and [[API and Automation]].
