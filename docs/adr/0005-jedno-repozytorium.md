# ADR-0005: Jedno repozytorium

- **Status:** Przyjęta
- **Data:** 2026-12-08

## Kontekst

Projekt ma backend Symfony i frontend React rozwijane przez jedną osobę.

## Decyzja

Jedno repozytorium na GitHubie z katalogami `backend/` i `frontend/`.

## Konsekwencje

- Jeden `compose.yaml`, jeden pipeline CI (GitHub Actions).
- Zmiana API i frontendu w jednym commicie.

## Odrzucone alternatywy

- **Osobne repo dla frontu i backendu:** podwójna konfiguracja i trudniejsza synchronizacja zmian.
