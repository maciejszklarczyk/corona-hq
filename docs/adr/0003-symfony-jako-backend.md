# ADR-0003: Symfony jako backend

- **Status:** Przyjęta
- **Data:** 2026-12-08

## Kontekst

Autor projektu ma wieloletnie doświadczenie z PHP, Symfony i Doctrine. Wymagania obejmują aktualizacje na żywo, powiadomienia mailowe i push oraz zadania cykliczne.

## Decyzja

Backend w Symfony 8.2 na PHP 8.4, z Doctrine ORM i PostgreSQL, uruchamiany na FrankenPHP.

## Konsekwencje

- Mercure (wbudowany we FrankenPHP) obsługuje aktualizacje na żywo.
- Messenger, Mailer, Scheduler i biblioteka `minishlink/web-push` pokrywają powiadomienia i zadania cykliczne.
- Znajomy stack pozwala skupić naukę na frontendzie.

## Odrzucone alternatywy

- **Laravel:** podobne możliwości, ale bez przewagi przy znajomości Symfony.
- **Node.js:** nowy stack po obu stronach, więcej nauki naraz.
