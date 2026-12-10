# 0001. Beslissingen vastleggen in ADR's

- **Status:** Geaccepteerd
- **Datum:** 2026-12-10

## Context

In de code en de commits staat wát er gebouwd is, maar vaak niet waarom er voor die aanpak is
gekozen en welke andere mogelijkheden zijn afgevallen. Later (of voor iemand anders) is dat
lastig terug te vinden.

## Beslissing

We leggen elke belangrijke beslissing vast in een Architecture Decision Record (ADR) in
`docs/adr/`. Belangrijk betekent: een keuze voor een dienst, bibliotheek of techniek, een
keuze die moeilijk terug te draaien is, of een keuze waarbij serieuze alternatieven bestonden.

- Eén bestand per beslissing: `NNNN-korte-titel.md`, doorlopend genummerd.
- Gebruik [template.md](template.md) en voeg de ADR toe aan de lijst in [README.md](README.md).
- Een geaccepteerde ADR wordt niet meer inhoudelijk aangepast. Verandert de beslissing, dan
  komt er een nieuwe ADR en krijgt de oude de status "Vervangen door ...".
- Beslissingen die al vóór deze ADR genomen waren, zijn achteraf vastgelegd (0002 t/m 0007).

## Gevolgen

- De redenen achter keuzes blijven bewaard, ook als de code verandert.
- Het kost een paar minuten extra per beslissing.
