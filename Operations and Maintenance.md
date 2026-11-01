# Operations and Maintenance

## Refresh paths

| Path | Behavior | Discord update alerts |
| --- | --- | --- |
| Individual Check updates | Configured provider; durable mod/modset job, status polling, duplicate POST joins active attempt | No |
| Add mod / installed-version edit | Initial add scrape, then existing background metadata/dependency queue | No |
| Manual bulk API `/api/refresh` | Existing synchronous selected-modset check | No |
| Scheduler | 10:00 and 19:00 in `ARMM_SCHEDULER_TIMEZONE`; scraping only, no CLI | Yes, scoped/deduplicated |

![Individual manual refresh lifecycle](https://raw.githubusercontent.com/wiki/morok101st/Arma-Reforger-Mod-Manager/images/manual-refresh.svg)

Individual manual checks survive browser reload/reconnect. Queued jobs survive backend restart. A worker marks an interrupted running job failed after its owner loses the execution lock; it does not replay it automatically. Explicit retry creates a new attempt. Status failures reconnect automatically. A slow active worker remains protected by its lock; do not clear jobs/locks manually to bypass it.

## Overview and audit

Version health distinguishes Up to date, Update available, No installed version and No latest version. Needs attention includes available updates and missing latest versions, not intentionally uninstalled mods. Export order and the paged modset Changelog are collapsed by default. **Administration → Audit log** provides central events and paging; it is not the same Changelog.

## Update safely

See [[Upgrading]] before changing `ARMM_IMAGE_TAG`. Back up PostgreSQL and the matching `.env`, verify restoration, stop old backends and keep data volumes. Use an actual published release tag; examples still select 0.2.5 and do not contain unreleased `main` behavior. Reload browser tabs after updating. See [job compatibility/recovery](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/19416640a4b8bba5d2deb7a57fe861b4841a530c/docs/manual-refresh-upgrade.md).

```bash
docker compose ps
docker compose logs --tail=200 backend
docker compose logs --tail=200 frontend
docker compose logs --tail=200 db
```
