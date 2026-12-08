---
title: Wycena wiązek kablowych z rysunków technicznych
summary: Moduł, który zamienia rysunki wiązek w PDF lub ze zdjęć na sprawdzoną listę materiałową w Excelu. Odczyt odbywa się lokalnie przez OCR, a analizę modelem AI można włączyć opcjonalnie, z kontrolą kosztów.
kind: company
year: 2026
role: Projekt i implementacja
stack: [Python, FastAPI, Tesseract OCR, PyMuPDF, Claude API, OpenAI API, PostgreSQL, Docker]
metric: { value: "PDF → XLSX", label: "od rysunku wiązki do listy materiałowej" }
results:
  - { value: "PDF → XLSX", label: "od rysunku wiązki do listy materiałowej" }
  - { value: "2", label: "dostawców AI z przełączeniem awaryjnym" }
order: 20
---

## Kontekst

Dział wiązek w firmie produkującej elektronikę wycenia zapytania na podstawie rysunków technicznych od klientów. Rysunki przychodzą jako PDF, skany albo zdjęcia, a listę przewodów, złączy, końcówek i osłon trzeba było przepisywać ręcznie.

## Rozwiązanie

Moduł przyjmuje paczkę plików PDF, JPG i PNG. Strony bez warstwy tekstowej najpierw prostuje: koryguje przekrzywienie i, jeśli trzeba, obrót o 90°, 180° albo 270°. Następnie lokalny OCR odczytuje tabele materiałów, z tolerancją przerw w liniach i pojedynczych błędów w nagłówkach. Wynikiem jest lista materiałów na jedną wiązkę, z podziałem na grupy, ilościami i jednostkami.

Walidator zgłasza błędy, pytania i uwagi. Operator poprawia dane w tabeli obsługiwanej z klawiatury, a podgląd rysunku przybliża się do miejsca, z którego pochodzi aktywna komórka. Zatwierdzony Excel można pobrać dopiero po rozstrzygnięciu wszystkich spraw. Wcześniej dostępna jest wersja robocza z listą pytań do klienta.

Analizę modelem AI można włączyć osobno. Domyślnym dostawcą jest Anthropic, a OpenAI przejmuje pracę, gdy zabraknie środków albo klucz jest błędny. Pewność odczytu liczy program, nie model, a wynik AI nigdy sam nie staje się potwierdzony. Każde wywołanie trafia do rejestru kosztów z tokenami, kwotą w USD i PLN oraz miesięcznym limitem. Jakość odczytu sprawdza narzędzie benchmarku na prywatnych rysunkach, także w wariantach skanu, skosu i obrotu.

## Efekt

Moduł jest częścią aplikacji do analizy i wyceny BOM. Lokalny odczyt pozostaje punktem odniesienia. Analizę AI włącza się świadomie, z limitem kosztów i decyzją człowieka przy każdej niepewnej pozycji.

## Moja rola

- projekt przepływu od rysunku do zatwierdzonego Excela,
- przetwarzanie obrazu, OCR i walidacja danych,
- integracja z API modeli AI, rejestr kosztów i limity,
- benchmark jakości odczytu i dokumentacja dla operatora.
