# 0005. De TomTom-sleutel wordt per apparaat in de browser bewaard

- **Status:** Geaccepteerd (achteraf vastgelegd)
- **Datum:** 2026-10-09

## Context

TomTom vraagt een API-sleutel. De repository is openbaar en er is geen eigen server
(zie [0002](0002-statische-vue-app-op-github-pages.md)).

## Beslissing

De sleutel staat niet in de code en niet in git. De gebruiker voert hem in de app in en hij
wordt bewaard in `localStorage` van die browser (`app/src/sleutel.js`). Voor de proefpagina staat
hij in `proef/sleutel.js`, dat in `.gitignore` staat. Foutmeldingen halen de sleutel weg uit
teksten van TomTom.

## Overwogen alternatieven

- **Sleutel in de gebouwde app**: dan staat hij openbaar op GitHub Pages.
- **Eigen server die de sleutel toevoegt**: veiliger, maar in strijd met 0002.

## Gevolgen

- Op elk apparaat moet de sleutel apart worden ingevoerd.
- De sleutel is zichtbaar in de aanvragen van de browser. Alleen geschikt voor eigen gebruik;
  met meer gebruikers is een nieuwe beslissing nodig.
