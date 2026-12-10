# 0006. Rondrit-generator met een lus van tussenpunten

- **Status:** Geaccepteerd (achteraf vastgelegd)
- **Datum:** 2026-11-18

## Context

De gebruiker wil een rondrit vanaf een startpunt in een gekozen windrichting en van ongeveer een
gekozen aantal kilometers. TomTom kan dat niet zelf (zie [0003](0003-tomtom-routing-api.md)).

## Beslissing

`app/src/generator.js` legt een lus van drie tussenpunten (een ruit, met het verste punt in de
gekozen richting) en laat TomTom de route berekenen. Is de route niet binnen ±10% van het
gevraagde aantal kilometers, dan wordt de lus groter of kleiner gemaakt met de echte afstand.
Maximaal 4 pogingen (4 TomTom-aanvragen); lukt het niet, dan toont de app de beste poging.
De eerste schatting gaat uit van een omwegfactor van 1,3. "Andere variant" draait de
tussenpunten een paar graden en kan de lus andersom laten rijden.

## Gevolgen

- Rondritten zonder eigen routeplanner.
- Elke rondrit kost 1 tot 4 aanvragen van het TomTom-tegoed.
- De route valt niet altijd binnen de marge; de app meldt dat.
