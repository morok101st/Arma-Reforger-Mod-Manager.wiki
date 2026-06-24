# Backup und Recovery

## Was gesichert werden muss

### 1. PostgreSQL-Daten

Die Datenbank enthält unter anderem:

- Benutzer
- Sessions
- Modsets
- getrackte Mods
- Audit-Logs
- Versionseinträge / Changelog-Daten
- verschlüsselte Discord-Webhooks

### 2. Produktions-`.env`

Diese Datei enthält die betriebsrelevanten Secrets und URLs.

Ohne sie ist ein vollständiger Restore oft nicht möglich.

## Mindeststrategie

- regelmäßiges Backup des PostgreSQL-Volumes
- sichere Kopie der produktiven `.env`
- Restore-Test in einer separaten Umgebung

## Wichtiger Hinweis zu `ARMM_SECRET_KEY`

Wenn sich `ARMM_SECRET_KEY` ändert:

- bestehende Sessions werden ungültig
- verschlüsselte Discord-Webhook-URLs können nicht mehr verwendet werden
- diese Webhooks müssen neu gespeichert werden

## Recovery-Grundablauf

1. Datenbank wiederherstellen
2. passende `.env` wiederherstellen
3. Stack starten
4. Health prüfen
5. Login prüfen
6. Discord-Webhooks und Scheduler-Verhalten prüfen
