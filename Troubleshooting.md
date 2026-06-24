# Troubleshooting

## Backend startet nicht

### Typische Ursache: `ARMM_SECRET_KEY`

Wenn der Backend-Container in `production` startet und `ARMM_SECRET_KEY` fehlt oder noch ein Platzhalter ist, bricht der Start absichtlich ab.

## `/api` oder Swagger verhält sich falsch

Prüfen:

- Reverse-Proxy-Routing
- dass die öffentliche Domain wirklich auf den Frontend-Container zeigt
- dass `/api` über das Frontend und nicht direkt am Backend hängt

## Discord-Link zeigt falsche Domain

Prüfen:

- `ARMM_PUBLIC_URL`

## Scheduler-Zeiten passen nicht

Prüfen:

- `ARMM_SCHEDULER_TIMEZONE`
- Server-/Containerzeit nicht mit Scheduler-Zeitzone verwechseln

## Keine Discord-Benachrichtigung trotz Update

Prüfen:

- Webhook aktiv?
- richtiges Modset am Webhook ausgewählt?
- Update trat in einem automatischen Lauf auf oder nur bei manueller Aktion?
- wurde dieselbe `latest_version` eventuell bereits früher gemeldet?

## `/api/auth/me` gibt 502

Typischer Zusammenhang:

- Frontend läuft
- Backend ist down oder nicht erreichbar
- Frontend kann den API-Upstream nicht erreichen

Dann zuerst Backend-Logs prüfen.

## Nützliche Kommandos

```bash
docker compose ps
docker compose logs backend --tail=200
docker compose logs frontend --tail=200
docker compose logs db --tail=200
```
