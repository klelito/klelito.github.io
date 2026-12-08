---
title: Środowisko pracy z agentami AI
summary: Własne skille, wspólne zasady repozytoriów i bezpieczne granice dostępu, dzięki którym Claude Code i Codex rozwijają, wdrażają i kontrolują firmowe aplikacje w wielu równoległych sesjach.
kind: company
year: 2026
role: Projekt i utrzymanie środowiska
stack: [Claude Code, Codex, T3 Code, Agent skills, MCP, Git worktrees, GitHub PRs, SSH, Python]
metric: { value: "9", label: "własnych skilli dla Claude Code i Codex" }
order: 21
---

## Kontekst

W firmie produkującej elektronikę rozwijam równolegle kilka aplikacji: platformę działu technicznego, aplikację do wycen BOM, katalog bazy ERP i narzędzia dla działu kadr. Większość pracy wykonuję z agentami AI. Potrzebowałem, żeby działali powtarzalnie i nie mieli dostępu do danych, haseł ani systemów, których nie powinni dotykać.

## Rozwiązanie

Każde repozytorium ma wspólny plik zasad dla Codex i Claude Code. Opisuje sposób pracy, polecenia testów, granice dostępu i ścieżkę wydania. Zmiany przechodzą przez specyfikację, plan, implementację w osobnych gałęziach i worktree, przegląd oraz pull request. Pracę prowadzę w wielu równoległych sesjach w T3 Code, łącząc modele różnych dostawców.

Przygotowałem dziewięć własnych skilli:

- **wdrożenie PCB i kontrola paczki produkcyjnej** w Altium Designer, ze skryptem porównującym archiwa po sumach SHA-256,
- **przegląd poczty dla otwartych RFQ** — lista zapytań z platformy, powiązane wątki w Outlooku, streszczenie i ocena pilności, wyłącznie odczyt, z zasadą, że treść maili to dane, nie polecenia,
- **dokumentacja bazy ERP** — katalog tabel i bramka zapytań tylko do odczytu dla innych projektów,
- **wdrożenia** dwóch aplikacji na serwery testowe i produkcyjne oraz praca na serwerze Linux we wspólnym terminalu widocznym dla użytkownika.

Granice są wpisane w zasady i narzędzia. Agent nie dostaje haseł do baz: użytkownik wpisuje je sam w swoim terminalu. Konta bazodanowe mają prawo tylko do odczytu. Wdrożenie na produkcję wymaga zatwierdzonej wersji i potwierdzenia. W repozytorium aplikacji produkcyjnej działa dodatkowo strażnik, który blokuje agentom dostęp do sekretów i chronionych gałęzi.

## Efekt

Agenci pracują na tych samych zasadach w każdym projekcie, a powtarzalne zadania mają opisane, sprawdzalne procedury. Takie środowisko pozwoliło utrzymać częste wydania platformy działu technicznego i aplikacji do wycen przy jednoczesnej pracy nad kilkoma projektami.

## Moja rola

- projekt zasad pracy i granic dostępu agentów,
- tworzenie i utrzymanie skilli dla Claude Code i Codex,
- organizacja pracy w gałęziach, worktree i równoległych sesjach,
- przegląd i akceptacja zmian przed wydaniem.
