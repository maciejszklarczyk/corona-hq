# ADR-0002: Panel dla ekipy zamiast ogólnego planera wyjazdów

- **Status:** Przyjęta
- **Data:** 2026-12-08

## Kontekst

Planer używany tylko przed wyjazdami łatwo idzie w zapomnienie między wyjazdami. Ekipa ma też inne wspólne sprawy: Secret Santa, urodziny, ważne wydarzenia.

## Decyzja

CoronaHQ to panel dla konkretnej ekipy: rdzeń i moduły (lista zakupów, rozliczenia, Secret Santa, urodziny, kronika).

## Konsekwencje

- Moduły całoroczne dają powód do regularnego używania.
- Architektura musi wspierać niezależne moduły (patrz ADR-0009).
- Na start jedna ekipa, ale model nie blokuje późniejszej obsługi wielu grup.

## Odrzucone alternatywy

- **Odtworzenie SuperPlanner3000 1:1:** te same ograniczenia, brak powodu do używania między wyjazdami.
