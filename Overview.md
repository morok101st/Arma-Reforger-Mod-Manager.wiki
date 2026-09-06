# Overview

ARMM is a web application for managing and monitoring Arma Reforger Workshop mods.

## Core functions

- Track mods by Workshop mod ID
- Organize tracked mods into private or shared modsets
- Compare installed version vs. latest version
- Track dependency relationships and required-by references
- Export modsets as JSON
- Send Discord update alerts through admin-managed webhooks

## Scheduler

Automatic update checks run **twice per day**:

- `10:00`
- `19:00`

The run times are interpreted in `ARMM_SCHEDULER_TIMEZONE`.

Discord update alerts are only emitted from those scheduled automatic runs. Scheduled runs use Workshop scraping only and do not call the Reforger CLI metadata service.
