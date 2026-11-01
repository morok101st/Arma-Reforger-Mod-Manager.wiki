# Discord Webhooks

## Goal

Discord webhooks allow update notifications to be managed through the admin UI without touching code.

## Management

Open **Administration → Discord** on current `main`. Webhooks can be:

- created
- edited
- disabled
- deleted
- tested

## Modset scope

Each webhook can be limited to selected modsets. An empty scope on creation defaults to all current modsets. New duplicated modsets do not inherit webhook scope membership.

This matters when:

- multiple users work with different modsets
- not every modset should generate notifications

## Delivery behavior

### When alerts are sent

Only during scheduled automatic runs. These scheduled runs use Workshop scraping only and do not trigger Reforger CLI metadata probes.

Not during:

- manual refresh
- manual installed-version changes
- simply adding a mod through the UI

### Scheduled times

- `10:00`
- `19:00`

in `ARMM_SCHEDULER_TIMEZONE`

### Deduplication

An alert is sent only once per combination of:

- webhook
- modset
- mod
- `latest_version`

## Notification content

A typical notification contains:

- mod name
- mod ID
- modset
- installed version
- latest version
- Workshop link
- direct link back into ARMM

## Important requirement for correct links

Set in `.env`:

- `ARMM_PUBLIC_URL=https://your-domain`

Without this, Discord links can fall back to the wrong public address.

## Security

Discord webhooks are secrets.

Important points:

- only admins can manage them
- URLs are stored encrypted server-side
- rotate them if exposed
- if `ARMM_SECRET_KEY` changes, existing webhook entries must be saved again
