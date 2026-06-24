# Modsets und Arbeitsweise

## Grundprinzip

ARMM organisiert Mods nicht global, sondern pro Modset.

Ein Modset kann:

- privat sein
- `shared` sein

## Besitz und Freigabe

- ein privates Modset sieht und bearbeitet nur der Owner
- ein `shared`-Modset können andere Nutzer ebenfalls sehen und bearbeiten

## Typische Arbeitsweise

### Produktions-Modset

- stabiles Modset
- konservative Versionspflege
- meist das Ziel für Discord-Alerts

### Test-/Arbeits-Modset

- zum Probieren neuer Stände
- Änderungen ohne Risiko für das Produktiv-Modset

## Duplizieren

Modsets können dupliziert werden.

Dabei gilt:

- Name bekommt Suffix ` (copy)`
- Kopie ist standardmäßig **nicht shared**
- Discord-Webhooks übernehmen die neue Kopie **nicht automatisch** in ihre Modset-Auswahl

## Löschen

- nicht-leere Modsets dürfen gelöscht werden
- das letzte verbleibende Modset ist geschützt

## Export

Ein Modset kann als JSON exportiert werden.

Exportiert werden nur Mods mit definierter installierter Version.
