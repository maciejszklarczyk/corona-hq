# ADR-0010: Zarządzanie projektem w GitHub Issues + Projects

- **Status:** Przyjęta
- **Data:** 2026-12-08

## Kontekst

Projekt potrzebuje miejsca na zadania i plan. Repozytorium jest na GitHubie.

## Decyzja

GitHub Issues + Projects. Kamienie milowe odpowiadają krokom roadmapy z `docs/vision.md`.

## Konsekwencje

- Zadania żyją obok kodu: commit `Closes #12` zamyka issue, PR-y są podpięte automatycznie.
- Brak limitów zadań i osobnego narzędzia.
- Etykiety: `backend`, `frontend`, `design`, `infra`, `core`, `module:*`.

## Odrzucone alternatywy

- **Linear:** świetny UX, ale osobne narzędzie i limit 250 aktywnych zadań na darmowym planie.
- **Jira:** przerost formy.
- **Plane:** kolejna usługa do utrzymania.
- **Monday:** narzędzie ogólne, bez naturalnego połączenia z kodem.
