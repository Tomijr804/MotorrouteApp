# 0003. TomTom Routing API voor het berekenen van routes

- **Status:** Geaccepteerd (achteraf vastgelegd)
- **Datum:** 2026-10-09

## Context

Een motorroute moet leuke, bochtige wegen kiezen in plaats van de snelste weg. Daarvoor is een
routeplanner nodig die daar een instelling voor heeft.

## Beslissing

We gebruiken de TomTom Routing API (Calculate Route, versie 1) met `routeType=thrilling`,
`windingness` (laag/normaal/hoog) en `travelMode` (motor/auto). De proefpagina in `proef/` is
gebruikt om de drie bochtigheidsstanden naast elkaar te vergelijken.

## Gevolgen

- Bochtigheid is direct instelbaar zonder eigen rekenwerk.
- De app hangt af van TomTom: een sleutel is nodig en het gratis tegoed is beperkt. Elke
  aanvraag telt mee (belangrijk voor de generator, zie [0006](0006-rondrit-generator-met-lus-van-tussenpunten.md)).
- TomTom maakt zelf geen rondrit op richting en afstand; dat doet de app.
