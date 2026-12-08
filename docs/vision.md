# CoronaHQ — wizja projektu

CoronaHQ to prywatny panel dla ekipy znajomych „corona” (około 16 osób): jedno miejsce na wspólne wyjazdy, zakupy, rozliczenia i sprawy grupy, które dziś giną w czatach i arkuszach.

Projekt jest następcą SuperPlanner3000, aplikacji na TYPO3 z 2021 roku, która zbierała dane o wycieczkach, listy zakupów i atrakcji oraz wydatki. Z tamtego projektu najczęściej używane były lista zakupów i rozliczenia po wyjeździe, więc to one wyznaczają rdzeń wartości.

Celem nie jest ogólna aplikacja dla każdego. Gotowe narzędzia, jak TREK czy Splitwise, pokrywają typowe potrzeby. CoronaHQ ma robić rzeczy pod tę konkretną ekipę i dawać powód, żeby wracać do niej przez cały rok, nie tylko przed wyjazdem.

Drugi cel jest osobisty: zaprojektować projekt od zera i nauczyć się nowoczesnego frontendu w React.

## Użytkownicy i założenia

Użytkownikami jest zamknięta grupa około 16 znajomych, a dostęp jest wyłącznie na zaproszenie.

- **Skład się zmienia.** Ktoś dołącza, ktoś odchodzi. Historia (wydatki, losowania, wpisy w kronice) zostaje nawet po odejściu osoby.
- **Telefon przede wszystkim.** Większość korzysta z telefonu, głównie z iPhone'a. Układ jest projektowany mobile-first.
- **Przeglądarka, bez aplikacji natywnej.** Panel działa jako strona. Można go dodać do ekranu głównego jako PWA, bez App Store.
- **Powiadomienia:** mail dla wszystkich, push dla chętnych. Na iOS push działa tylko po dodaniu strony do ekranu głównego, więc mail zostaje kanałem podstawowym.
- **Na żywo:** lista zakupów aktualizuje się u wszystkich w trakcie zakupów w sklepie.
- **Bez trybu offline.** Aplikacja wymaga połączenia z internetem.

## Zakres

Panel składa się z rdzenia i niezależnych modułów. Pierwszym etapem jest sam fundament, moduły powstają po nim, jeden po drugim.

| Moduł | Co robi | Znaczenie |
| --- | --- | --- |
| Lista zakupów | Wspólna lista per wyjazd, przypisanie, kto co kupuje, odhaczanie na żywo w sklepie | Kluczowy, najczęściej używany w starym plannerze |
| Rozliczenia | Wydatki w groszach, podział równy lub na wybrane osoby, bilans i minimalna liczba przelewów, oznaczanie spłat | Kluczowy, najczęściej używany w starym plannerze |
| Secret Santa | Losowanie z wykluczeniami (np. pary), każdy widzi tylko swój wynik, lista życzeń | Sezonowy, coroczny |
| Urodziny | Daty urodzin członków, odliczanie, przypomnienia | Powód do odwiedzin przez cały rok |
| Kronika | Oś czasu przełomowych wydarzeń ekipy | Pamiątka, zasilana też zdarzeniami z innych modułów |

**Poza zakresem:** aplikacja natywna w App Store, tryb offline, wiele niezależnych grup na start (początkowo jedna ekipa, ale model nie blokuje późniejszej rozbudowy o kolejne grupy), mapy i planowanie tras, funkcje dla osób spoza ekipy.

## Design

Wygląd panelu trzeba świadomie zaprojektować przed budową frontendu. Projekt nie jest jeszcze gotowy.

- **Motyw przewodni:** pandemiczne początki ekipy, od których wzięła się nazwa „corona”.
- **Bez generycznego wyglądu „AI”:** żadnych fioletowych gradientów ani domyślnego motywu shadcn. Jeden kolor akcentu, wyrazista typografia, kontrast i hierarchia zamiast efektów.
- **Prawdziwa treść w makietach:** imiona z ekipy, realne produkty i kwoty zamiast lorem ipsum.
- **Pod jedną dłoń:** najważniejsze akcje (odhaczanie produktu, dodanie wydatku) w zasięgu kciuka.
- **Narzędzia:** artefakty Design System (kolory, typografia, odstępy, komponenty) i Design (ekrany telefonu) w Claude. Figma do ręcznych poprawek, bo jej serwer MCP na darmowym planie ma tylko kilka wywołań miesięcznie.
- **Most do kodu:** tokeny z Design Systemu przechodzą 1:1 do motywu Tailwinda i shadcn/ui.

Pierwsze ekrany do zaprojektowania: dashboard, lista zakupów w sklepie, rozliczenie wyjazdu, Secret Santa.

## Roadmapa

Najpierw powstaje fundament, a pierwszy moduł służy jako test, czy szkielet się sprawdza. Etapy nie mają jeszcze dat. Każdy etap to kamień milowy w GitHub Issues.

1. **Szkielet infrastruktury:** Docker Compose (FrankenPHP z Mercure, PostgreSQL), Symfony 8.2, Vite + React + TypeScript, PHPStan, PHP-CS-Fixer, ESLint, GitHub Actions.
2. **Rdzeń kont:** Member, Membership, zaproszenia, logowanie magic linkiem, ekran logowania w React.
3. **Design:** Design System (kolory, typografia, komponenty) i makiety kluczowych ekranów, przed budową layoutu.
4. **Layout panelu:** nawigacja mobile-first, dashboard z mechanizmem widgetów (na start pusty), manifest PWA.
5. **Usługi rdzenia:** dziennik zdarzeń i feed aktywności, usługa powiadomień (mail + Web Push), generowanie typów z OpenAPI.
6. **Pierwszy moduł** jako test szkieletu.
7. **Kolejne moduły**, jeden po drugim: lista zakupów z rozliczeniami, Secret Santa, urodziny, kronika.

## Otwarte pytania

- [ ] Który moduł będzie pierwszym testem szkieletu?
- [ ] Jak dzielić jeden paragon: całość po równo, cena przy każdej pozycji, czy suma paragonu plus ceny tylko pozycji „nie dla wszystkich”?
- [ ] Czy Secret Santa ma być tajny także przed adminem (szyfrowane przypisania)?
- [ ] Gdzie aplikacja będzie hostowana i skąd będą wysyłane maile?
- [ ] TanStack Router czy React Router?

Decyzje architektoniczne i ich uzasadnienia są w [`docs/adr/`](adr/README.md), a szczegóły techniczne w [`docs/architecture.md`](architecture.md).
