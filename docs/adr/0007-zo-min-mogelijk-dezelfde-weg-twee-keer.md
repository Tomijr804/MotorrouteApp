# 0007. Zo min mogelijk twee keer over dezelfde weg

- **Status:** Geaccepteerd (achteraf vastgelegd)
- **Datum:** 2026-11-20

## Context

In rondritten reed de route soms een stuk heen en terug over dezelfde weg.

## Beslissing

We sturen bij elke routeaanvraag `avoid=alreadyUsedRoads` mee (`app/src/tomtom.js`).

## Gevolgen

- In een test met echte routes daalde het dubbel gereden deel van 4% naar 1% (rondrit O, 40 km)
  en van 1% naar 0% (ZW, 80 km).
- Geldt ook voor ritten van A naar B, waar het weinig uitmaakt.
