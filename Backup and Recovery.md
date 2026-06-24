# Backup and Recovery

## What must be backed up

### 1. PostgreSQL data

The database contains, among other things:

- users
- sessions
- modsets
- tracked mods
- audit logs
- version history / changelog data
- encrypted Discord webhook targets

### 2. Production `.env`

This file contains the operational secrets and URLs.

Without it, a full restore is often incomplete.

## Minimum strategy

- regular backup of the PostgreSQL volume
- secure copy of the production `.env`
- restore test in a separate environment

## Important note about `ARMM_SECRET_KEY`

If `ARMM_SECRET_KEY` changes:

- existing sessions become invalid
- encrypted Discord webhook URLs can no longer be used
- webhook entries must be saved again

## Basic recovery sequence

1. restore the database
2. restore the matching `.env`
3. start the stack
4. verify health
5. verify login
6. verify Discord webhooks and scheduler behavior
