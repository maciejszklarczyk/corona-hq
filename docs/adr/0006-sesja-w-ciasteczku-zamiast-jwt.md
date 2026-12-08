# ADR-0006: Sesja w ciasteczku i magic link zamiast JWT

- **Status:** Przyjęta
- **Data:** 2026-12-08

## Kontekst

Dostęp jest tylko na zaproszenie, a powiadomienia i tak idą mailem. Frontend i API są serwowane spod jednej domeny.

## Decyzja

Logowanie magic linkiem z maila (wbudowany login link Symfony), po którym powstaje zwykła sesja Symfony w ciasteczku HttpOnly.

## Konsekwencje

- Brak haseł do zapamiętania.
- Brak odświeżania tokenów i trzymania ich w JavaScripcie, co jest bezpieczniejsze.
- Frontend i API muszą działać pod jedną domeną.

## Odrzucone alternatywy

- **JWT w localStorage:** podatne na kradzież przez XSS, wymaga odświeżania tokenów.
