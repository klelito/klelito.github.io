---
title: Automatyczny kalendarz nieobecności z systemu kadrowego
summary: Aplikacja w zasobniku Windows, która odczytuje wnioski urlopowe z Symfonii R2Płatnik i sama wpisuje je do kalendarza nieobecności w Excelu, nie naruszając ręcznych wpisów kierownika.
kind: company
year: 2026
role: Projekt, implementacja i wydania
stack: [Python, MS SQL, Excel COM, SQLite, PyInstaller, Windows, pytest]
metric: { value: "600+", label: "testów automatycznych" }
results:
  - { value: "co 1 h", label: "sprawdzanie nowych wniosków w dni robocze" }
  - { value: "600+", label: "testów automatycznych" }
order: 19
---

## Kontekst

Kierownik w firmie produkującej elektronikę prowadził kalendarz nieobecności w Excelu. Wnioski urlopowe trafiały do systemu kadrowego Symfonia R2Płatnik, a do arkusza trzeba je było przepisywać ręcznie.

## Problem

Arkusz jest narzędziem pracy kierownika: ma komentarze, kolory, formuły i wpisy, których program nie może naruszyć. Automatyzacja musiała więc działać ostrożniej niż człowiek. Nie mogła niczego nadpisać, zgubić wniosku ani zostawić zawieszonego Excela.

## Rozwiązanie

Program działa w zasobniku Windows. W dni robocze co godzinę odczytuje nowe i zmienione wnioski z widoku SQL, wyłącznie zapytaniami `SELECT`. Kody nieobecności wpisuje w komórki dzień × pracownik. Obsługuje zmiany statusu, dat, odrzucenia i anulowania, a urlop, który jeszcze się nie zaczął, oznacza osobno.

Przed każdym zapisem program robi kopię pliku i sprawdza, czy arkusz nie jest otwarty ani niezsynchronizowany z OneDrive. Zapis wykonuje w prywatnej instancji Excela ze strażnikiem czasu. Każdą zmianę zapisuje w dzienniku. Dzięki temu można cofnąć ostatni zapis programu albo przywrócić całą kopię. Po instalacji program przez tydzień działa w trybie podglądu, a zapis włącza się dopiero po decyzji.

Hasło jest przechowywane w Menedżerze poświadczeń Windows. Logi nie zawierają imion i nazwisk. Aktualizacje program pobiera z firmowego udziału sieciowego: podmienia pliki transakcyjnie i wycofuje zmiany, gdy coś się nie powiedzie. Logika jest oddzielona od Excela i bazy, więc testy działają bez nich.

## Efekt

Wydanie 1.2.0 obsługuje urlopy i zwolnienia chorobowe dla wybranych kont. Wdrożenie jest stopniowe: najpierw tydzień podglądu, potem zapis po akceptacji. Ponad 600 testów sprawdza reguły zapisu, cofanie zmian i aktualizacje.

## Moja rola

- rozpoznanie arkusza i źródła danych, specyfikacja i plan implementacji,
- implementacja z agentami AI według planu, z przeglądem zmian,
- pakiet instalacyjny, mechanizm aktualizacji i dokumentacja dla kierownika i administratora.
