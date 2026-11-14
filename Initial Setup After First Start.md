# Initial Setup After First Start

Use the bootstrap admin configured by `ARMM_ADMIN_USERNAME`/`ARMM_ADMIN_PASSWORD`. Production must use real secrets. See [[Workspace and Navigation]] for the interface and [[Upgrading]] before updating an existing installation.

1. Open Workspace, create/select a modset if needed, and verify the schedule/timezone. Use the account menu to switch theme or open Account settings.
2. Add a mod through the toolbar. Set an installed version deliberately; No installed version is valid tracking without an export entry. Inspect dependencies and a known JSON export.
3. In Administration → Users/Groups, create accounts and membership only as needed. Modset owners/admins grant groups Read/Write from Modsets → More actions → Edit. Global Shared access is not available.
4. If needed, configure Administration → Discord, choose scope deliberately and use the explicit Test action. It sends a test message; manual mod checks do not send update alerts.
5. If enabling OIDC, retain a working local fallback, register the callback URI, let new users sign in, then assign roles/group grants inside ARMM. See [[OIDC Login]].
6. Verify `/api/health`, authenticated `/api/docs`, copied mod URLs and read-only permissions. Keep a database/config backup before updates.

See [[Workspace and Navigation]], [[Modsets and Workflow]] and [[Upgrading]].
