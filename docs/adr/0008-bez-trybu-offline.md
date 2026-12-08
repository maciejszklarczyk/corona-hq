# ADR-0008: Bez trybu offline

- **Status:** Przyjęta
- **Data:** 2026-12-08

## Kontekst

Lista zakupów jest używana w sklepie, gdzie zasięg bywa słaby. Tryb offline wymagałby lokalnego zapisu i kolejki synchronizacji.

## Decyzja

Aplikacja wymaga połączenia z internetem.

## Konsekwencje

- Znacznie prostsza architektura frontendu i brak konfliktów synchronizacji.
- Bez zasięgu nie da się odhaczyć produktu.

## Odrzucone alternatywy

- **Lokalny zapis (IndexedDB) z kolejką synchronizacji:** nie jest potrzebny ekipie.
