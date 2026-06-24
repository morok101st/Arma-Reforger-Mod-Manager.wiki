# ARMM Wiki

Dieses Wiki beschreibt den **praktischen Betrieb** von **Arma Reforger Mod Manager (ARMM)**.

## Einstieg

Wenn du die Anwendung neu deployen willst, arbeite in dieser Reihenfolge:

1. [[Architektur und Komponenten]]
2. [[Voraussetzungen]]
3. [[Deployment mit Docker Compose]]
4. [[Erstkonfiguration nach dem Start]]
5. [[Betrieb und Wartung]]
6. [[Discord Webhooks]]
7. [[Backup und Recovery]]
8. [[Troubleshooting]]

## Was ARMM fachlich macht

- Tracks Workshop-Mods anhand der Mod-ID
- verwaltet Mods pro Modset
- vergleicht `Installed Version` gegen `Latest Version`
- verfolgt Dependencies und `Required by`
- kennt den Zustand `No installed version`
- kann Discord-Benachrichtigungen für Updates senden
- führt Audit-Logs und Modset-Aktivitätshistorie

## Wichtige Betriebsprinzipien

- Modsets sind benutzerbezogen und können optional `shared` sein
- automatische Update-Prüfungen laufen **zweimal täglich**
- Discord-Update-Benachrichtigungen werden **nur** aus diesen automatischen Läufen versendet
- produktive `.env` und produktive `docker-compose.yml` bleiben **lokal** und gehören nicht ins Repo
