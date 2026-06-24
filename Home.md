# ARMM Wiki

This wiki documents the **practical operation** of **Arma Reforger Mod Manager (ARMM)**.

## Recommended reading order

If you want to deploy ARMM from scratch, use this order:

1. [[Architecture and Components]]
2. [[Requirements]]
3. [[Deployment with Docker Compose]]
4. [[Traefik and Reverse Proxy]]
5. [[Initial Setup After First Start]]
6. [[Operations and Maintenance]]
7. [[Modsets and Workflow]]
8. [[Discord Webhooks]]
9. [[Backup and Recovery]]
10. [[Troubleshooting]]

## Functional scope

ARMM:

- tracks Workshop mods by mod ID
- manages mods per modset
- compares `Installed Version` against `Latest Version`
- tracks dependencies and `Required by`
- supports the `No installed version` state
- can send Discord notifications for updates
- maintains audit logs and modset activity history

## Important operating principles

- modsets are user-scoped and can optionally be `shared`
- automatic update checks run **twice per day**
- Discord update notifications are only emitted from those automatic runs
- productive `.env` and productive `docker-compose.yml` remain **local** and must not be committed
