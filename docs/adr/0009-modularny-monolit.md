# ADR-0009: Modularny monolit

- **Status:** Przyjęta
- **Data:** 2026-12-08

## Kontekst

Panel składa się z rdzenia i kilku niezależnych modułów, rozwijanych po kolei przez jedną osobę.

## Decyzja

Jedna aplikacja Symfony z rdzeniem w `src/Core/` i modułami w `src/Module/<Nazwa>/`. Moduły rejestrują się przez otagowany interfejs (menu, widget na dashboardzie) i komunikują przez zdarzenia domenowe, a nie bezpośrednie wywołania.

## Konsekwencje

- Jeden deploy, a mimo to wyraźne granice modułów.
- Rdzeń zapisuje zdarzenia w dzienniku aktywności (zalążek kroniki) i rozsyła powiadomienia.
- Wymaga dyscypliny: moduł nie sięga do encji innego modułu.

## Odrzucone alternatywy

- **Mikroserwisy:** nieproporcjonalnie złożone przy 16 użytkownikach i jednym developerze.
