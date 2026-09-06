# ARMM Wiki

This wiki documents the **practical operation** of **Arma Reforger Mod Manager (ARMM)**.

## Recommended reading order

If you want to deploy ARMM from scratch, use this order:

1. [[Architecture and Components]]
2. [[Requirements]]
3. [[Environment Variables]]
4. [[Deployment with Docker Compose]]
5. [[Traefik and Reverse Proxy]]
6. [[Initial Setup After First Start]]
7. [[Operations and Maintenance]]
8. [[Modsets and Workflow]]
9. [[Discord Webhooks]]
10. [[OIDC Login]]
11. [[API and Automation]]
12. [[Backup and Recovery]]
13. [[Troubleshooting]]

## Source of truth

This wiki is aligned to the **repository code and tracked example files**.

For deployment-related defaults, the authoritative references are:

- `.env.example`
- `docker-compose.example.yml`
- `README.md`

Local productive files such as a real `.env` or a local productive `docker-compose.yml` are **not** the documentation baseline for this wiki.

## Functional scope

ARMM:

- tracks Workshop mods by mod ID
- manages mods per modset
- compares `Installed Version` against `Latest Version`
- tracks dependencies and `Required by`
- supports the `No installed version` state
- controls export load order per modset with a numeric `load_order`
- previews the selected modset's export order before downloading the JSON
- supports optional OIDC login alongside local login
- can send Discord notifications for updates
- maintains audit logs and modset activity history

## Important operating principles

- modsets are user-scoped and can optionally be `shared`
- automatic update checks run **twice per day** and use Workshop scraping only
- Discord update notifications are only emitted from those automatic runs
- productive `.env` and productive `docker-compose.yml` remain **local** and must not be committed
