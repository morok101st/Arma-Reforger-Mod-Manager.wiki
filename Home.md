# ARMM Wiki

Practical operation of Arma Reforger Mod Manager: deployment, private modsets with group grants, version checks, export and administration.

**Version scope:** these pages describe current `main`. The redesigned UI, URL navigation, resource recovery, atomic user editor and persistent individual manual checks were added **after 0.2.5**. Tracked GHCR examples still select `0.2.5`; do not expect those new features from that image tag. See [[Changes since 0.2.5]] and [[Upgrading]].

![Current ARMM workspace with fictional demo data](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/workspace-dark.png)

## Find a task

| Task | Pages |
| --- | --- |
| Deploy | [[Requirements]], [[Environment Variables]], [[Deployment with Docker Compose]], [[Traefik and Reverse Proxy]] |
| Start using ARMM | [[Initial Setup After First Start]], [[Workspace and Navigation]], [[Modsets and Workflow]] |
| Manage users and integrations | [[Administration]], [[Discord Webhooks]], [[OIDC Login]], [[API and Automation]] |
| Operate or upgrade | [[Architecture and Components]], [[Operations and Maintenance]], [[Upgrading]], [[Backup and Recovery]], [[Troubleshooting]] |
| Review the redesign | [[Screenshots]], [[Changes since 0.2.5]] |

## Source of truth

Documentation is checked against code, `.env.example` and `docker-compose.example.yml`, never production secrets or local routing overrides. The [repository documentation index](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/19416640a4b8bba5d2deb7a57fe861b4841a530c/docs/README.md) links the detailed handbooks. Historical release notes describe their release; `main` docs may include unreleased work.

## Operating principles

- Modsets are private by default. Owners/admins grant selected groups read/write access; the legacy global `shared` flag grants no access.
- Installed and latest versions have separate meanings. No installed version is intentional, neutral and excluded from exports.
- Automatic checks run at 10:00 and 19:00 in `ARMM_SCHEDULER_TIMEZONE`, use scraping only, and are the source of Discord update alerts.
- Individual manual checks use the configured reliable provider and persistent jobs; manual actions do not send update alerts.
- Keep production `.env` and `docker-compose.yml` local. Back up the database with the matching secrets before updates.
