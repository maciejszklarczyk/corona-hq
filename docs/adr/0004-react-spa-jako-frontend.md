# ADR-0004: React jako osobny frontend (API + SPA)

- **Status:** Przyjęta
- **Data:** 2026-12-08

## Kontekst

Większość użytkowników korzysta z telefonu. Jednym z celów projektu jest nauka nowoczesnego frontendu.

## Decyzja

Symfony udostępnia API (ręczne kontrolery, opis w OpenAPI), a frontend to osobna aplikacja React + TypeScript na Vite, z TanStack Query, Tailwind CSS i shadcn/ui.

## Konsekwencje

- Typy frontendu generowane z OpenAPI (`openapi-typescript`), żeby nie pisać DTO dwa razy.
- Walidacja tylko w Symfony: backend zwraca 422 z listą błędów.
- Dłuższy start niż przy Twig + Symfony UX.

## Odrzucone alternatywy

- **Twig + Symfony UX (Turbo, Live Components):** szybciej do działającej aplikacji, ale bez nauki Reacta.
- **Inertia.js:** wygodne, ale w Symfony opiera się na niszowych bundle'ach społeczności (oryginalny bundle porzucony).
- **Astro:** framework do stron nastawionych na treść, a nie aplikacji z logowaniem i danymi na żywo.
