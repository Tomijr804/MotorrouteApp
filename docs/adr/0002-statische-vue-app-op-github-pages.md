# 0002. Statische Vue-app op GitHub Pages, zonder eigen server

- **Status:** Geaccepteerd (achteraf vastgelegd)
- **Datum:** 2026-10-09

## Context

De app moet op de pc en op de telefoon werken, gratis te hosten zijn en weinig onderhoud
vragen. Het rekenwerk voor routes doet een externe dienst (zie [0003](0003-tomtom-routing-api.md)).

## Beslissing

We bouwen een statische webapp met Vue 3 en Vite in de map `app/`. Een GitHub Actions-workflow
(`.github/workflows/deploy.yml`) bouwt de app bij elke push naar `main` en zet hem op GitHub
Pages. Er is geen eigen backend; de browser praat rechtstreeks met TomTom en OpenFreeMap.

`server.js` is alleen een lokaal hulpmiddel voor de proefpagina in `proef/` en hoort niet bij
de gepubliceerde app.

## Overwogen alternatieven

- **Eigen server/backend**: kan de sleutel verbergen, maar kost hosting en onderhoud.
- **Native app**: meer werk, en publiceren via app-winkels is niet nodig.

## Gevolgen

- Gratis hosting en automatisch publiceren.
- Alles wat de app doet is zichtbaar in de browser, dus ook de API-sleutel
  (zie [0005](0005-api-sleutel-in-de-browser.md)).
- Functies die geheimen of opslag op een server nodig hebben, vragen een nieuwe beslissing.
