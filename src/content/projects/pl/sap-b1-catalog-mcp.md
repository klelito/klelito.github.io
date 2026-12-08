---
title: Katalog bazy SAP Business One i serwer MCP dla agentów
summary: Opis bazy ERP dla ludzi i agentów AI, bramka zapytań tylko do odczytu oraz serwer MCP z logowaniem pracownika przez Microsoft Entra ID dla agenta w Copilot Studio.
kind: company
year: 2026
role: Projekt i implementacja
stack: [Python, MS SQL, SAP Business One, MCP, Microsoft Entra ID, Microsoft Graph, Copilot Studio, pytest]
metric: { value: "779", label: "testów automatycznych, w tym 42 dla serwera MCP" }
results:
  - { value: "2 776", label: "tabel w katalogu struktury bazy" }
  - { value: "779", label: "testów automatycznych" }
  - { value: "0", label: "zapisów do bazy — wyłącznie odczyt" }
order: 18
---

## Kontekst

Coraz więcej narzędzi w firmie produkującej elektronikę korzysta z danych SAP Business One: raporty, aplikacje do wycen i agenci AI. Każde zapytanie wymagało ponownego ustalania, gdzie ERP zapisuje dany dokument, jak łączą się tabele i co znaczą kody. Agentów nie można było przy tym dopuścić do bazy bez ograniczeń.

## Rozwiązanie

Narzędzie `b1spec` buduje z migawki struktury bazy katalog dla ludzi i agentów. Każda tabela ma własną stronę z kolumnami, kluczami i indeksami. Strona pokazuje też wypełnienie pól, zakresy dat, wartości kodów z liczbą wystąpień i sprawdzone powiązania. Statystyki użycia zapisanych zapytań nie ujawniają ich treści. Kolejka priorytetów wskazuje, które tabele opisać jako następne. Wartości pól użytkownika trafiają do katalogu dopiero po przeglądzie przez człowieka.

Dostęp do aktualnych danych daje bramka zapytań. Hasło jest wpisywane raz przy starcie i zostaje tylko w pamięci procesu. Strażnik przepuszcza wyłącznie pojedyncze zapytania `SELECT`. Odrzuca `SELECT *`, kolumny wrażliwe oraz hasła i tokeny. Z katalogu i bramki korzystają inne projekty przez skill dla agentów.

Dla agenta w Copilot Studio przygotowałem serwer MCP z autoryzacją pracownika w Microsoft Entra ID. Serwer działa w przepływie On-Behalf-Of i sprawdza członkostwo w grupach przez Microsoft Graph. Udostępnia dwa profile, planisty i analityka, z raportami planu i wydania komponentów do zleceń produkcyjnych. Zapytania są budowane wyłącznie z dozwolonych źródeł, pól i złączeń, z wartościami przekazywanymi jako parametry. Każde żądanie ma identyfikator w dzienniku.

## Efekt

Katalog obejmuje 2 776 tabel i 173 widoki, z czego 775 tabel zawiera dane. Przeszło 779 testów projektu, w tym 42 testy serwera MCP uruchomione także po instalacji paczki w czystym środowisku. Serwer jest gotowy do odbioru w testowym środowisku firmy na dwóch kontach pracowników.

## Moja rola

- projekt i implementacja katalogu, bramki i strażnika zapytań,
- serwer MCP z autoryzacją Entra ID i dokumentacja wdrożenia dla administratorów,
- skill, dzięki któremu agenci w innych projektach korzystają z katalogu,
- testy i przegląd prywatności danych.
