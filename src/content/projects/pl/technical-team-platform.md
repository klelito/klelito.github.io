---
title: Platforma działu technicznego i logistyki
summary: Wewnętrzna aplikacja webowa do zadań, zapytań ofertowych, przeglądów infrastruktury, rejestrów i umów, przeniesiona do Dockera i rozwijana w częstych, opisanych wydaniach.
kind: company
year: 2026
role: Rozwój, wdrożenia i utrzymanie
stack: [PHP, JavaScript, MariaDB, Rukovoditel, Docker, nginx, PowerShell, GPG]
metric: { value: "19", label: "wydań w siedem tygodni (2.0–2.9.5)" }
order: 7
---

## Kontekst

Dział techniczny i logistyka firmy produkującej elektronikę pracują w jednej aplikacji opartej na otwartym systemie Rukovoditel. Prowadzą w niej zadania, zapytania ofertowe (RFQ), wyceny działów i rejestry. Instalacja działała wcześniej na Windows z pakietem XAMPP, bez powtarzalnych wdrożeń i kopii zapasowych.

## Rozwiązanie

Przeniosłem produkcję do kontenerów Docker z osobnymi instancjami DEV, TEST i LIVE. Wdrożenie wybranej wersji wykonuje kreator: robi kopię, aktualizuje kontenery i stosuje migracje. Kopie zapasowe powstają bez zatrzymywania aplikacji i są szyfrowane kluczem publicznym GPG. Dziennik zmian bazy jest archiwizowany co 15 minut.

Rozbudowałem moduły aplikacji:

- **RFQ** — reguły statusów WIN i LOSE, zapis wygranej dopiero po potwierdzeniu wysyłki powiadomień przez SMTP, osobiste filtry raportów oraz foldery produkcyjne osobno dla każdej wersji projektu, ze wskaźnikami dostępności BOM, Gerberów i dokumentacji,
- **zadania działu technicznego** — szacowany czas pracy, potwierdzanie godzin przy zakończeniu i kopiowanie sumy czasu do SAP,
- **lista infrastruktury** — plan przeglądów, przypomnienia e-mail, raport terminowości i widoki PL/EN,
- **rejestr substancji chemicznych** — wycofywanie wpisów z podaniem przyczyny i zachowaniem historii,
- **umowy klientów** — statusy umów i folderów z możliwością odświeżenia wszystkich naraz.

Każde wydanie ma opis dla użytkowników na stronie „What's new” oraz numer wersji i commita w stopce. Dzięki temu łatwiej zgłosić błąd.

## Efekt

Od 23 października do 8 grudnia 2026 roku platforma dostała 19 wydań, od 2.0 do 2.9.5. Każde przeszło tę samą ścieżkę: kopia, aktualizacja kontenerów, migracje i sprawdzenie wyniku.

## Moja rola

- przeniesienie produkcji do Dockera, kopie zapasowe i odtwarzanie,
- rozwój modułów RFQ, zadań, infrastruktury, rejestrów i umów,
- wydania, historia zmian dla użytkowników i dokumentacja,
- praca z agentami AI (Codex, Claude Code) na gałęziach i pull requestach.
