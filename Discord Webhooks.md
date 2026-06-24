# Discord Webhooks

## Ziel

Discord-Webhooks dienen dazu, Update-Benachrichtigungen ohne Codeänderung aus der Admin-Oberfläche zu verwalten.

## Verwaltung

Im Admin-Bereich können Webhooks:

- erstellt
- bearbeitet
- deaktiviert
- gelöscht
- getestet

werden.

## Modset-Zuordnung

Jeder Webhook kann auf bestimmte Modsets eingeschränkt werden.

Das ist wichtig, wenn:

- mehrere Nutzer mit unterschiedlichen Modsets arbeiten
- nicht jedes Modset Benachrichtigungen erzeugen soll

## Versandlogik

### Wann gesendet wird

Nur bei automatischen Scheduler-Läufen.

Nicht bei:

- manuellem Refresh
- manueller Versionsänderung
- reinem Hinzufügen eines Mods durch UI-Aktion

### Wann genau

- `10:00`
- `19:00`

in `ARMM_SCHEDULER_TIMEZONE`

### Deduplizierung

Ein Alert wird pro Kombination aus:

- Webhook
- Modset
- Mod
- `latest_version`

nur einmal gesendet.

## Inhalt der Benachrichtigung

Die Nachricht enthält typischerweise:

- Modname
- Mod-ID
- Modset
- Installed-Version
- Latest-Version
- Workshop-Link
- direkten Link zurück in ARMM

## Wichtige Voraussetzung für korrekte Links

Setze in `.env`:

- `ARMM_PUBLIC_URL=https://deine-domain`

Ohne diesen Wert können Discord-Links auf einen falschen Fallback zeigen.

## Sicherheit

Discord-Webhooks sind Secrets.

Wichtig:

- nur Admins verwalten sie
- URLs werden serverseitig verschlüsselt gespeichert
- bei Exposure rotieren
- wenn `ARMM_SECRET_KEY` geändert wird, müssen vorhandene Webhooks neu gespeichert werden
