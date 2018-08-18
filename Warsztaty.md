# Plan

## Organizacyjne

* przywitanie się
* projekt testowy "Wirtualny Kantor"

## Wprowadzenie do testowania

* dlaczego warto pisać testy
* dlaczego je nie piszemy (typowe wymówki)
* rodzaje testów
* piramida testowa

### Dlaczego warto pisać testy

* Wykrycie i naprawienie błędów w oprogramowaniu jest tańsze na wcześniejszych etapach dewelopmentu i szybko rośnie z czasem.
* Chronimy się przed regresjami (błędami powstającymi podczas modyfikacji kodu)
* Gwarantujemy że program działa zgodnie z założeniami
* Dobrze napisane testy dokumentują kod i system w całości

### Dlaczego je nie piszemy (typowe wymówki)

* nie mamy czasu
* szef lub klient nie pozwala
* nie wiemy od czego zacząć

### Poziomy testów

| Poziom wymagań | Rodzaj testów | Co testują | Kto definiuje | Kto wykonuje | Wartość dodana | Uwagi |
|----------------|---------------|------------|---------------|--------------|----------------|-------|
| Wymagania klientów | Akceptacyjne | całość systemu z punktu widzenia użytkownika | klient | klient | weryfikacja czy produkt spełnia wymagania klienta | blackbox |
| Architektura, wymagania systemowe | Systemowe | kompletny system | klient, architekt | deweloper | wykrycie błędów funkcjonalnych, problemów wydajnościowych itd. | blackbox |
| Ogólny design | Integracyjne | interakcje pomiędzy jednostkami kodu, ich API | deweloper, architekt | deweloper | wykrycie błędów pomiędzy modułami | whitebox |
| Szczegółowy design | Jednostkowe | pojedyncze jednostki kodu w izolacji | deweloper | deweloper | bardzo szybkie wykrycie błędów w kodzie | whitebox |

### Piramida testów

| Typ | Ilość |
|-----|-------|
| Jednostkowe | 70% |
| Integracyjne | 20% |
| End-to-end | 10% |

[Piramida testów Cohn-a](https://scr.sad.supinfo.com/articles/resources/175079/6621/0.jpg)

## Czym są testy end-to-end ?

* testy systemowe
* testują działanie całego systemu z punktu widzenia klienta
* uruchamiane na docelowych urządzeniach

## Jakie są cechy dobrych testów end-to-end

* proste w napisaniu
* przypadki testowe mogą być definiowane przez nie-progamistów
* łatwe w utrzymywaniu

## Dobre praktyki pisania testów end-to-end

* page object
* screenplay pattern

* patrzmy z punktu widzenia użytkownika (skupiając się na funkcjonalnościach aplikacji a nie na implementacji)
* testujmy przede wszystkim typowe scenariusze (większość przypadków brzegowych powinny być przetestowane na poziomie testów jednostkowych oraz integracyjnych)
* skupiamy się na najbardziej krytycznych (lub najmniej stabilnych) funkcjonalnościach lub modułach
* nie pomijajmy również scenariuszy negatywnych, bowiem testują one reakcje systemu na nieprawidłowe dane
* najpierw uruchamiamy testy jednostkowe, potem integracyjne, potem smoke tests, sanity checks, i na końcu najbardziej ryzykowne moduły
* proces przygotowania środowiska testowego powinien być jakbardziej zautomatyzowany (serwisy w chmurze, obrazy, wirtualne maszyny itd.)
* oddzielajmy logikę testów od definicji elementów interfejsu aplikacji (repozytoria obiektów)
* oddzielamy dane testowe od logiki testów
* dane testowe powinny zawierać dane graniczne
* testy powinny być modularne, żeby dało się je kombinować w bardziej realistyczne scenariusze (np. zamiast pisania jednego dużego testu weryfikującego czy działa mechanizm zakupu w sklepie internetowym warto je podzielić na mniejsze części - wyszukiwanie produktu, dodawanie do koszyka, cofanie się itd.)
* powinno być możliwe wykonanie testów w dowolnej kolejności
* tam gdzie jest potrzeba należy dodawać wait-y
* podczas testowania skupiajmy się na najbardziej popularnych modelach urządzeń, konfiguracjach sieci itd.
* automatyzujmy proces startu oraz zakończenia testów

* [Jak wymyślać przypadki testowe](http://testobsessed.com/wp-content/uploads/2011/04/testheuristicscheatsheetv1.pdf)

## Selenium

* co to jest
* wprowadzenie do TestCafe
* wprowadzenie do Nightwatch

## Inne interfejsy do sterowania przeglądarkami

* chrome devtools protocol
* wprowadzenie do Puppeteer
* Cypress

## Definiowanie przypadków testowych

* programistycznie (przygotuj środowisko, wykonaj operację, zweryfikuj wynik)
* akceptacyjne (Gherkin DSL - given, when, then przesuwamy fokus)

## Integracja z TravisCI oraz Heroku

## Inne

* DSL
* Fluent API
* Data driven testing

## Odnośniki
