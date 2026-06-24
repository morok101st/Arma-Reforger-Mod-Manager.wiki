# Discord Webhooks

## Behavior

Discord webhooks are managed in the admin UI.

They can be:

- created
- edited
- disabled
- deleted
- tested

## Modset scope

Each webhook can be limited to selected modsets.

## Delivery behavior

- Alerts are only sent during scheduled automatic runs
- Alerts are deduplicated per webhook, modset, mod, and latest version
- Notifications can link directly back into ARMM when `ARMM_PUBLIC_URL` is configured
