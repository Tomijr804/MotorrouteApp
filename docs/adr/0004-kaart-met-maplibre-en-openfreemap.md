# 0004. Kaart met MapLibre GL en OpenFreeMap

- **Status:** Geaccepteerd (achteraf vastgelegd)
- **Datum:** 2026-10-09

## Context

De app moet een kaart tonen waarop je punten kiest en de route ziet.

## Beslissing

We tonen de kaart met MapLibre GL (vaste versie in `app/package.json`) en de stijl `liberty`
van OpenFreeMap (`https://tiles.openfreemap.org/styles/liberty`).

## Overwogen alternatieven

- **Kaart van TomTom**: kost extra aanvragen op dezelfde sleutel.

## Gevolgen

- Geen sleutel of account nodig voor de kaart, en geen kosten.
- De kaart en de routes komen van verschillende bronnen; kleine verschillen in wegen zijn mogelijk.
