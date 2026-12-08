---
title: Analiza i wycena BOM dla produkcji
summary: Aplikacja webowa, która prowadzi BOM klienta od importu przez dopasowanie do kartoteki SAP Business One po wycenę komponentów z ofert, zakupów i cen dystrybutorów pobieranych przez API.
kind: company
year: 2026
role: Projekt, implementacja i wdrożenia
stack: [Python, FastAPI, PostgreSQL, MS SQL, SAP Business One, REST API, Docker, Caddy]
metric: { value: "6", label: "API dystrybutorów z cenami i dostępnością" }
results:
  - { value: "6", label: "API dystrybutorów z cenami i dostępnością" }
  - { value: "0", label: "zapisów do SAP — wyłącznie odczyt" }
featured: true
order: 2
---

## Kontekst

Dział ofertowania w firmie produkującej elektronikę przygotowuje wyceny na podstawie list materiałowych (BOM) przysyłanych przez klientów w różnych formatach.

## Problem

Każdy plik ma inny układ kolumn. Każdą pozycję trzeba odszukać w kartotece ERP, sprawdzić stany i historię zakupów, a potem zebrać aktualne ceny od kilku dystrybutorów. Ręcznie zajmuje to dużo czasu i łatwo o pomyłkę.

## Rozwiązanie

Aplikacja rozpoznaje arkusz i kolumny BOM w plikach XLSX, XLS i CSV. Pokazuje przy tym, które kolumny wybrała i dlaczego. Pozycje dopasowuje do kartoteki SAP Business One własnym, deterministycznym silnikiem. Silnik działa na migawce danych pobranej z SAP wyłącznie do odczytu i uwzględnia kody producenta, numery katalogowe oraz pary powiązanych kodów.

Moduł wyceny komponentów zbiera dla każdej pozycji oferty, ostatnie przyjęcia magazynowe, cenniki dostawców i ceny z API sześciu dystrybutorów. Dystrybutorów odpytuje równolegle, z limitem czasu na każdego z nich. Do API wysyła tylko numery MPN. Każda pozycja ma jeden z sześciu czytelnych statusów, np. „Wyceniona”, „Wybierz cenę” albo „Do wyjaśnienia”, oraz krótki powód. Wycena jest zapisywana w rewizjach i eksportowana do Excela.

Aplikacja ma też moduły wyceny montażu i wyceny wiązek kablowych z rysunków (osobna karta). Obsługuje logowanie i uprawnienia, działa w Dockerze z PostgreSQL i HTTPS przez Caddy, a wydania są wersjonowane.

## Efekt

Od pierwszego etapu we wrześniu 2026 roku aplikacja przeszła od MVP do wydania 4.6. Obejmuje pełną ścieżkę od pliku klienta do wyceny komponentów, bez zapisu do systemu ERP.

## Moja rola

- architektura, silnik dopasowania i integracja z SAP Business One (tylko odczyt),
- integracje z API dystrybutorów i moduł wyceny komponentów,
- wdrożenia w Dockerze, wydania i dokumentacja,
- praca z agentami AI (Claude Code, Codex) według wspólnych zasad repozytorium.
