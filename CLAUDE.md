# CoronaHQ

Prywatny panel dla ekipy znajomych „corona” (~16 osób): listy zakupów na wyjazdy, rozliczenia, Secret Santa, urodziny, kronika. Głównie na telefonach (iPhone), jako PWA.

**Etap:** koncepcja gotowa, kodu jeszcze nie ma. Pierwszy krok to szkielet infrastruktury (kamień milowy 1).

## Zanim zaczniesz

- Przeczytaj [`docs/vision.md`](docs/vision.md) (cel, zakres, roadmapa) i [`docs/architecture.md`](docs/architecture.md) (architektura, stack, model rdzenia).
- Decyzje i ich uzasadnienia są w [`docs/adr/`](docs/adr/README.md). Nie zmieniaj ustalonej decyzji po cichu: zaproponuj nowy ADR.
- **Gdy coś jest niejasne, zapytaj, zanim zaczniesz pisać kod.**
- Zadania są w GitHub Issues, pogrupowane w kamienie milowe zgodne z roadmapą.

## Stack (skrót)

- Backend: Symfony 8.2, PHP 8.4, Doctrine ORM, PostgreSQL, FrankenPHP (z wbudowanym Mercure).
- Frontend: React + TypeScript, Vite, TanStack Query, Tailwind CSS + shadcn/ui (własny motyw).
- Komunikacja: REST z opisem OpenAPI, typy frontendu generowane przez `openapi-typescript`.
- Logowanie: magic link, sesja w ciasteczku HttpOnly, frontend i API pod jedną domeną.
- Powiadomienia: Mailer + Web Push przez Messenger (async). Zadania cykliczne: Scheduler.
- Środowisko: Docker Compose. Jakość: PHPStan, PHP-CS-Fixer, PHPUnit, ESLint, GitHub Actions.

## Struktura (planowana)

```
backend/    # Symfony: src/Core/ (rdzeń) i src/Module/<Nazwa>/ (moduły)
frontend/   # React + Vite
docs/       # wizja, architektura, ADR-y
```

## Zasady

- Kwoty w groszach jako int (albo `brick/money`), nigdy float.
- Bilans liczony z historii (wydatki, udziały, spłaty), nie przechowywany.
- Członków i ich danych historycznych nie usuwa się na twardo. Członkostwo ma daty `joinedAt` / `leftAt`.
- Relacje z metadanymi przez encje pośrednie, nie gołe `ManyToMany`.
- API to akcje biznesowe (np. `POST /trips/{id}/expenses`), ręczne kontrolery, bez API Platform.
- Walidacja tylko w Symfony: odpowiedź 422 z listą błędów, frontend przypina je do pól.
- Moduły nie wywołują się nawzajem i nie sięgają do cudzych encji. Komunikują się zdarzeniami domenowymi.
- Bez trybu offline.
- Design: bez generycznego wyglądu „AI” (żadnych fioletowych gradientów ani domyślnego motywu shadcn).

## Komendy

Do uzupełnienia, gdy powstanie szkielet (Docker Compose, testy, lintery).
