# Deployment mit Docker Compose

Diese Anleitung orientiert sich am **vorgesehenen Standardweg**: Example-Dateien aus dem Repo nehmen, Werte anpassen, Stack starten.

## 1. Dateien vorbereiten

```bash
cp .env.example .env
cp docker-compose.example.yml docker-compose.yml
```

## 2. `.env` anpassen

Mindestens diese Werte müssen gesetzt oder geprüft werden:

- `ARMM_SECRET_KEY`
- `ARMM_ADMIN_PASSWORD`
- `ARMM_PUBLIC_URL`
- `ARMM_SCHEDULER_TIMEZONE`
- `POSTGRES_PASSWORD`
- `DATABASE_URL`
- `CORS_ORIGINS`
- `ARMM_IMAGE_TAG`

## 3. Beispiel einer sinnvollen Grundkonfiguration

```env
ARMM_ENV=production
ARMM_SECRET_KEY=<langer-zufälliger-secret-wert>
ARMM_ADMIN_USERNAME=admin
ARMM_ADMIN_PASSWORD=<starkes-admin-passwort>
ARMM_PUBLIC_URL=https://armm.example.com
POSTGRES_DB=armm
POSTGRES_USER=armm
POSTGRES_PASSWORD=<db-passwort>
DATABASE_URL=postgresql+psycopg://armm:<db-passwort>@db:5432/armm
WORKSHOP_BASE_URL=https://reforger.armaplatform.com/workshop
ARMM_SCHEDULER_TIMEZONE=Europe/Berlin
ARMM_IMAGE_TAG=0.1.5
CORS_ORIGINS=https://armm.example.com
```

## 4. Traefik-Labels anpassen

In `docker-compose.yml` müssen die Domain-bezogenen Labels zu deiner Umgebung passen, insbesondere:

- `traefik.http.routers.armm.rule=Host(...)`
- `traefik.http.routers.armm.tls.domains...`
- ggf. `certresolver`

## 5. Stack starten

```bash
docker compose up -d
```

## 6. Containerstatus prüfen

```bash
docker compose ps
docker compose logs backend --tail=100
docker compose logs frontend --tail=100
docker compose logs db --tail=100
```

## 7. Funktion prüfen

- Frontend: `https://<deine-domain>/`
- Health: `https://<deine-domain>/api/health`
- API-Doku: `https://<deine-domain>/api/docs`

## Typische Fehler beim Erststart

### Backend startet nicht

Häufige Ursache:

- `ARMM_SECRET_KEY` ist leer oder noch Platzhalter

### `/api` funktioniert im Browser nicht wie erwartet

Prüfen:

- `ARMM_PUBLIC_URL`
- Reverse-Proxy-Routing
- dass wirklich das Frontend unter der öffentlichen Domain hängt

### GHCR-Images werden nicht gezogen

Prüfen:

- ausgehender Internetzugriff des Servers
- korrekter `ARMM_IMAGE_TAG`
