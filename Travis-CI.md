# Czym tak właściwie Continuous Integration(CI) ?

**Continuous Integration (pl. ciągła integracja)** to praktyka stosowana podczas rozwoju oprogramowania, polegająca na częstym, regularnym włączaniu (integracji) bieżących zmian w kodzie do głównego repozytorium i każdorazowej weryfikacji zmian, poprzez zbudowanie projektu.
Warto podkreślić, że prawidłowy proces budowania to nie tylko kompilacja ale jednoczesne wykonanie testów, inspekcja kodu oraz wdrożenie.

## Zalety stosowania ciągłej integracji:

* spadek kosztów i ilości pracy niezbędnej do łączenia prac wykonanych przez różne osoby
* wcześniejsze wykrycie błędów i lokalizacja przyczyny
* stała kontrola nad stanem projektu
* dostęp do zawsze aktualnych wersji tworzonego oprogramowania
* powtarzalność procesu oraz zmniejszenie ryzyka niepowodzenia projektu
* automatyzacja procesu testowania i budowania, co ułatwia refaktoryzację i zdejmuje z programistów obowiązek powtarzania tych czynności
* obrona przed różnicami między środowiskiem developerskim a docelowym(**_"u mnie działa"_**)

## Jak zacząć?

Proces ciągłej integracji wymaga wsparcia kilku narzędzi: **repozytorium kodu**

