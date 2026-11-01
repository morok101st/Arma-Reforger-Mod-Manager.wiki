# Requirements

## Minimum technical requirements

- Docker
- Docker Compose plugin
- a working reverse proxy setup, or at least a clear routing strategy
- DNS/domain if the stack should be reachable externally

## Additional requirements for the example compose setup

- external Docker network `traefik_default`
- a Traefik installation using that network
- a working TLS resolver if you keep the example Traefik labels

## External dependencies

### GitHub Container Registry

`docker-compose.example.yml` pulls release images from GHCR:

- `ghcr.io/morok101st/armm-backend:<tag>`
- `ghcr.io/morok101st/armm-frontend:<tag>`
- `ghcr.io/morok101st/armm-reforger-cli:<tag>`

The target server must be able to reach GHCR.

### Arma Reforger Workshop

The backend requests Workshop data through `WORKSHOP_BASE_URL`.

Default:

- `https://reforger.armaplatform.com/workshop`

### Reforger tooling

The internal CLI container installs/updates the dedicated server through SteamCMD; allow its required outbound Steam/Workshop access and retain `reforger-server-data`. No extra Redis/queue container is required for post-0.2.5 persistent jobs.

### Discord

Only required if Discord webhooks are used.

## Recommended pre-check

Before starting deployment, verify:

```bash
docker version
docker compose version
docker network ls | grep traefik_default
```
