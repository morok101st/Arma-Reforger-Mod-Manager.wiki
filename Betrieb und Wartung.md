# Betrieb und Wartung

## Täglicher Betrieb

### Scheduler

Der automatische Workshop-Refresh läuft zweimal täglich:

- `10:00`
- `19:00`

Die Zeitzone kommt aus:

- `ARMM_SCHEDULER_TIMEZONE`

### Was dabei passiert

- Workshop-Daten werden aktualisiert
- betroffene Modsets werden neu bewertet
- Update-Stati werden neu berechnet
- Discord-Alerts werden bei `UPDATE_AVAILABLE` versendet

## Dashboard und Aktivität

### Dashboard

Das Dashboard zeigt:

- Anzahl getrackter Mods
- Dependency-Links
- Auto-Schedule
- Version-Health
- Needs-Attention-Liste
- Recent modset changes

### Recent modset changes

Dort siehst du benutzerbezogene Änderungen an Mods im aktiven Modset, z. B.:

- Mod hinzugefügt
- Installed-Version geändert
- Mod gelöscht

Die Liste ist seitenweise blätterbar.

## Zentrales Audit-Log

Im Security-/Admin-Bereich befindet sich das zentrale Audit-Log.

Dort werden unter anderem protokolliert:

- Login / Logout
- Passwortaktionen
- User-Änderungen
- Mod-Änderungen
- Modset-Änderungen
- Discord-Webhook-Änderungen

Auch dieses Log ist seitenweise blätterbar.

## Updates der Anwendung

Bei GHCR-basierter Nutzung:

1. `ARMM_IMAGE_TAG` auf den gewünschten Release-Tag setzen
2. Stack neu starten

```bash
docker compose pull
docker compose up -d
```

Wenn die Example-Compose ohne `pull` schon die neuen Tags zieht, reicht oft auch direkt:

```bash
docker compose up -d
```

## Logs und Prüfung

Nützliche Kommandos:

```bash
docker compose ps
docker compose logs backend --tail=200
docker compose logs frontend --tail=200
docker compose logs db --tail=200
```
