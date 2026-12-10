---
title: Standaryzacja wdrożeń PCB do produkcji
summary: Karta kontrolna przygotowania panelu PCB z danymi do SAP oraz skille AI, które prowadzą technologa przez wdrożenie w Altium Designer i sprawdzają paczkę produkcyjną przed przekazaniem.
kind: company
year: 2026
role: Projekt i implementacja
stack: [Python, NiceGUI, python-docx, Altium Designer, Gerber, NC Drill, Claude Code, Codex]
metric: { value: "5", label: "etapów przygotowania panelu z checklistami" }
order: 10
---

## Kontekst

Wdrożenie nowej płytki PCB albo kolejnej rewizji w firmie produkującej elektronikę obejmuje wiele kroków. Trzeba przygotować panel i szablon do pasty, BOM i pliki Pick&Place, dane dla maszyn SPI i AOI oraz karty ID i Value. Na końcu wpisuje się dane płytki do SAP. Pominięcie jednego kroku wychodzi dopiero na produkcji.

## Rozwiązanie

Lokalna aplikacja Panel Helper prowadzi jeden aktywny zestaw roboczy. Ma pięć etapów z checklistami i przypomnienia zależne od liczby warstw płytki. Postęp i notatki zapisuje automatycznie, atomową podmianą pliku. Uszkodzonego zapisu nie nadpisuje, tylko blokuje edycję i zachowuje oryginał do odzyskania. Osobny formularz składa z wymiarów i parametrów płytki trzy pola do wklejenia w SAP. Może też odczytać kartę techniczną DOCX jako propozycje, które technolog zatwierdza osobno.

Dla agentów AI przygotowałem dwa skille. Pierwszy prowadzi technologa przez wdrożenie w Altium Designer: geometrię panelu, szablon, BOM i Pick&Place oraz dokumentację. Drugi sprawdza gotową paczkę dla konkretnego odbiorcy. Porównuje archiwa ZIP po sumach SHA-256, czyta nagłówki Gerber i NC Drill, sprawdza pliki maszynowe i oddaje tabelę dowodów z otwartymi kontrolami.

## Efekt

Przygotowanie danych produkcyjnych ma jedną powtarzalną ścieżkę. Kontrolę paczki przed przekazaniem można zlecić agentowi, a wynik ma postać dowodów do sprawdzenia, nie ogólnej oceny.

## Moja rola

- analiza procesu wdrożenia PCB i projekt checklist,
- implementacja aplikacji i formularza danych do SAP,
- skille dla Claude Code i Codex do wdrożenia i kontroli paczki.
