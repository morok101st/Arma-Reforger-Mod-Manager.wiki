# Erstkonfiguration nach dem Start

## 1. Login mit Bootstrap-Admin

Nach dem ersten Start existiert ein initialer Admin-Benutzer aus `.env`.

Relevante Variablen:

- `ARMM_ADMIN_USERNAME`
- `ARMM_ADMIN_PASSWORD`

## 2. Sofort prüfen

Nach dem ersten Login prüfen:

- stimmt das aktive Modset?
- funktioniert das Umschalten zwischen Light/Dark Theme?
- ist die API-Doku erreichbar?
- funktionieren Modset-Anlage und Mod-Tracking?

## 3. Sicherheitsrelevante Sofortmaßnahmen

- sicherstellen, dass kein Platzhalter-Secret produktiv genutzt wird
- Admin-Passwort auf den finalen Betriebswert setzen
- bei Mehrbenutzerbetrieb zusätzliche User gezielt anlegen

## 4. Discord nur bei Bedarf aktivieren

Discord-Webhooks müssen nicht in `.env` gepflegt werden. Sie werden in der Admin-Oberfläche angelegt.

Sinnvoller erster Test:

- Webhook im UI anlegen
- Testnachricht senden
- Modset-Zuordnung prüfen
