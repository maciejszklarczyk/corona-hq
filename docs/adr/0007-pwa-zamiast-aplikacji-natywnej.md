# ADR-0007: PWA zamiast aplikacji natywnej

- **Status:** Przyjęta
- **Data:** 2026-12-08

## Kontekst

Większość ekipy ma iPhone'a. Potrzebne są powiadomienia push, ale dystrybucja aplikacji natywnej dla 16 znajomych to App Store lub TestFlight, płatne konto deweloperskie i review przy każdej aktualizacji.

## Decyzja

Aplikacja webowa z manifestem PWA i service workerem. Powiadomienia: mail dla wszystkich, Web Push dla chętnych.

## Konsekwencje

- Na iOS Web Push działa tylko po dodaniu strony do ekranu głównego, więc mail jest kanałem podstawowym, a aplikacja powinna mieć ekran „jak zainstalować”.
- Aktualizacje trafiają do wszystkich od razu, bez review.

## Odrzucone alternatywy

- **React Native, Flutter:** wymagają sklepów z aplikacjami i osobnego cyklu wydań.
