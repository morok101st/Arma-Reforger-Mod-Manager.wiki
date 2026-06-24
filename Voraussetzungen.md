# Voraussetzungen

## Technische Mindestvoraussetzungen

- Docker
- Docker Compose Plugin
- laufender Reverse Proxy oder zumindest ein klares Routing-Konzept
- DNS/Domain, wenn der Stack extern erreichbar sein soll

## Für das Beispiel-Compose zusätzlich nötig

- externes Docker-Netzwerk `traefik_default`
- ein Traefik-Setup, das dieses Netzwerk nutzt
- funktionierender TLS-Resolver, wenn die Labels aus der Example-Compose übernommen werden

## Externe Abhängigkeiten

### GitHub Container Registry

Die `docker-compose.example.yml` zieht Release-Images aus GHCR:

- `ghcr.io/morok101st/armm-backend:<tag>`
- `ghcr.io/morok101st/armm-frontend:<tag>`

Der Zielserver muss diese Images erreichen können.

### Arma Reforger Workshop

Das Backend fragt Workshop-Daten über `WORKSHOP_BASE_URL` ab.

Standard:

- `https://reforger.armaplatform.com/workshop`

### Discord

Nur relevant, wenn Webhooks genutzt werden.

## Empfohlene Vorabprüfung

Vor dem eigentlichen Start prüfen:

```bash
docker version
docker compose version
docker network ls | grep traefik_default
```
