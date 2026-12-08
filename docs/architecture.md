# CoronaHQ — architektura

Aplikacja to modularny monolit: jeden backend Symfony z wyraźnie oddzielonym rdzeniem i modułami oraz osobny frontend React, który rozmawia z nim przez REST. Oba żyją w jednym repozytorium i są serwowane spod jednej domeny.

```mermaid
flowchart TB
    client["Telefon: React + TypeScript jako PWA"]
    subgraph server["Symfony 8.2 na FrankenPHP (API + hub Mercure)"]
        direction TB
        subgraph modules["Moduły"]
            shopping["Lista zakupów"]
            settlements["Rozliczenia"]
            santa["Secret Santa"]
            birthdays["Urodziny"]
            chronicle["Kronika"]
        end
        core["Rdzeń: członkowie, członkostwa, zaproszenia, logowanie magic linkiem,<br/>dziennik zdarzeń, powiadomienia (mail i push), widgety dashboardu"]
        shopping -- zdarzenia domenowe --> core
        settlements --> core
        santa --> core
        birthdays --> core
        chronicle --> core
    end
    db[("PostgreSQL")]
    messenger["Messenger: mail i push (async)"]

    client -- "REST /api, sesja w ciasteczku" --> server
    server -- "Mercure: zmiany na żywo" --> client
    server -- "Web Push" --> client
    server --> db
    server --> messenger
```

Moduły nie wywołują się nawzajem. Publikują zdarzenia domenowe, a rdzeń zapisuje je w dzienniku i rozsyła powiadomienia.

- **Struktura katalogów:** `src/Core/…` oraz `src/Module/<Nazwa>/…`, każdy moduł z własnymi encjami, kontrolerami i testami.
- **Rejestracja modułu:** interfejs (np. `ModuleInterface`) oznaczony tagiem (autoconfigure + tagged iterator). Moduł sam dodaje pozycję w menu i widget na dashboardzie, np. „najbliższe urodziny” albo „twoje saldo”.
- **Na żywo:** po zmianie backend publikuje zdarzenie do Mercure, a frontend odświeża dane w TanStack Query.
- **Powiadomienia:** jedna usługa w rdzeniu, wysyłka asynchroniczna przez Messenger. Kanał (mail, push, oba) zależy od ustawień członka.

## Stack technologiczny

| Obszar | Wybór |
| --- | --- |
| Backend | Symfony 8.2, PHP 8.4, Doctrine ORM, PostgreSQL |
| API | Ręczne kontrolery z akcjami biznesowymi (bez API Platform), opis w OpenAPI (np. NelmioApiDocBundle) |
| Frontend | React + TypeScript, Vite |
| Dane i routing we froncie | TanStack Query, TanStack Router albo React Router (do decyzji) |
| UI | Tailwind CSS + shadcn/ui (z własnym motywem) |
| Typy frontendu | Generowane z OpenAPI przez openapi-typescript |
| Aktualizacje na żywo | Mercure wbudowany we FrankenPHP, frontend słucha przez EventSource |
| Powiadomienia | Symfony Mailer + Web Push (minishlink/web-push), wysyłka async przez Messenger |
| Zadania cykliczne | Symfony Scheduler (np. przypomnienia o urodzinach) |
| Mobile | Manifest PWA + service worker (plugin PWA do Vite), bez trybu offline |
| Logowanie | Magic link z maila, sesja Symfony w ciasteczku HttpOnly (bez JWT) |
| Środowisko | Docker Compose: FrankenPHP + PostgreSQL |
| Jakość | PHPStan, PHP-CS-Fixer, PHPUnit, ESLint, GitHub Actions |
| Repozytorium | Jedno repo na GitHubie: katalogi `backend/` i `frontend/` |
| Zarządzanie projektem | GitHub Issues + Projects, kamienie milowe = kroki roadmapy |

## Model rdzenia

Rdzeń zna tylko członków ekipy, ich członkostwo i sposób logowania. Wszystko inne należy do modułów.

| Encja | Pola (szkic) | Uwagi |
| --- | --- | --- |
| Member | id, imię, e-mail, data urodzin, role, preferencje powiadomień | Nigdy nie usuwany na twardo |
| Membership | member, joinedAt, leftAt, kto dodał | Encja pośrednia z datami zamiast flagi „aktywny”. Pozwala odpowiedzieć, kto był w ekipie w danym roku |
| Invitation | e-mail, token, ważny do, kto zaprosił, wykorzystane | Admin zaprasza mailem, link zakłada konto |
| PushSubscription | member, endpoint, klucze, urządzenie | Jeden członek może mieć kilka urządzeń |
| ActivityEntry | typ zdarzenia, autor, data, dane | Feed aktywności zapisywany ze zdarzeń domenowych, zalążek kroniki |

**Logowanie:**

1. Użytkownik podaje e-mail na ekranie logowania.
2. Symfony wysyła jednorazowy link logowania (wbudowany login link).
3. Kliknięcie linku tworzy sesję w ciasteczku HttpOnly, wspólną dla frontendu i API pod jedną domeną.

**Role:** `ROLE_ADMIN` (zaproszenia, zarządzanie składem) oraz `ROLE_MEMBER`.

## Zasady, które obowiązują w całym kodzie

- **Kwoty w groszach** jako liczby całkowite (albo `brick/money`), nigdy float.
- **Bilans liczony z historii** (wydatki, udziały, spłaty), nie przechowywany jako saldo.
- **Członków i ich dane historyczne nie usuwa się na twardo.**
- **Walidacja tylko w Symfony.** Backend zwraca 422 z listą błędów, frontend przypina je do pól formularza.
- **Moduły komunikują się zdarzeniami,** a nie bezpośrednimi wywołaniami.
