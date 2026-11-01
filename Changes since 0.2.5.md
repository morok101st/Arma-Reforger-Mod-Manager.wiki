# Changes since 0.2.5

These changes are included in release **0.2.6**, compared with **0.2.5**. Tracked deployment examples select 0.2.6. See [release notes](https://github.com/morok101st/Arma-Reforger-Mod-Manager/releases/tag/v0.2.6).

- Redesigned Workspace, mod details, full-width Modsets and focused Administration; neutral dark/gold styling, preserved light mode and mobile drawer.
- Shared selection/dropdown behavior, modal focus containment, Escape/focus return, keyboard controls and retained error drafts.
- Distinct loading/empty/error states, read Retry and protection from stale responses.
- Four Version health categories; No installed version is neutral and excluded from Needs attention.
- Atomic user account/membership/password edits, with rollback on failure and existing separate API routes retained.
- URL-driven view/modset/mod selection, Back/Forward and local/OIDC destination restoration.
- Persistent individual manual jobs, duplicate prevention across tabs/processes, interruption recovery and additive status/start API. Existing synchronous response remains available.

Group sharing already shipped in 0.2.5. Global Shared removal belongs to the earlier 0.2.4 → 0.2.5 migration. Of the later changes above, only persistent manual jobs add a schema migration (`002_mod_refresh_jobs`); no new required environment variable or service is introduced.

See [complete comparison](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/v0.2.6/docs/changes-since-0.2.5.md), [[Screenshots]], [[Workspace and Navigation]] and [[Upgrading]].
