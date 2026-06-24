# Architektur und Komponenten

ARMM besteht im Standard-Deployment aus drei technischen Hauptkomponenten und einem vorgeschalteten Reverse Proxy.

## Komponenten

### 1. Frontend

- Container: `armm-frontend`
- Basis: statisch gebautes Frontend + Nginx
- Aufgabe:
  - UI ausliefern
  - `/api` an das Backend proxyen
  - `/api` auf `/api/docs` umleiten

### 2. Backend

- Container: `armm-backend`
- Basis: FastAPI
- Aufgabe:
  - Authentifizierung und Session-Verwaltung
  - Mod-, Modset- und User-Logik
  - Discord-Webhook-Verwaltung
  - Scheduler für automatische Workshop-Refreshes
  - API und Swagger-Dokumentation

### 3. Datenbank

- Container: `armm-db`
- Basis: PostgreSQL 16
- Aufgabe:
  - Benutzer
  - Sessions
  - Modsets
  - getrackte Mods
  - Audit-Logs
  - Changelog-Daten
  - verschlüsselt gespeicherte Discord-Webhooks

### 4. Reverse Proxy

- im Beispiel: Traefik
- Aufgabe:
  - TLS/HTTPS
  - Domain-Routing
  - externe Erreichbarkeit des Frontends

## Datenfluss

1. Browser spricht den Reverse Proxy an
2. Reverse Proxy leitet zum `frontend`-Container
3. Frontend liefert UI aus
4. Requests auf `/api/...` laufen vom Frontend intern an das Backend weiter
5. Backend arbeitet gegen PostgreSQL

## Scheduler

Der Backend-Scheduler führt automatische Workshop-Prüfungen **zweimal täglich** aus:

- `10:00`
- `19:00`

Die Interpretation dieser Zeiten erfolgt in `ARMM_SCHEDULER_TIMEZONE`.

## Discord-Verhalten

Discord-Update-Benachrichtigungen werden nicht bei manuellen UI-Aktionen gesendet, sondern nur bei den automatischen Scheduler-Läufen.
