# Changes since 0.2.5

These changes are on `main` after release **0.2.5**. This page is not a release announcement. Tracked deployment examples still pin 0.2.5; a source build or a later published release is required for these changes.

- Redesigned Workspace, mod details, full-width Modsets and focused Administration; neutral dark/gold styling, preserved light mode and mobile drawer.
- Shared selection/dropdown behavior, modal focus containment, Escape/focus return, keyboard controls and retained error drafts.
- Distinct loading/empty/error states, read Retry and protection from stale responses.
- Four Version health categories; No installed version is neutral and excluded from Needs attention.
- Atomic user account/membership/password edits, with rollback on failure and existing separate API routes retained.
- URL-driven view/modset/mod selection, Back/Forward and local/OIDC destination restoration.
- Persistent individual manual jobs, duplicate prevention across tabs/processes, interruption recovery and additive status/start API. Existing synchronous response remains available.

Group sharing already shipped in 0.2.5. Global Shared removal belongs to the earlier 0.2.4 → 0.2.5 migration. Of the later changes above, only persistent manual jobs add a schema migration (`002_mod_refresh_jobs`); no new required environment variable or service is introduced.

See [complete comparison](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/19416640a4b8bba5d2deb7a57fe861b4841a530c/docs/changes-since-0.2.5.md), [[Screenshots]], [[Workspace and Navigation]] and [[Upgrading]].
