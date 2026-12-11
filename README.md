# DOKUMENTACJA PROGRAMU
## System Rezerwacji Biletów

### 1. Cel programu

Celem programu jest stworzenie konsolowego systemu umożliwiającego zarządzanie wydarzeniami oraz rezerwacją miejsc. Program pozwala dodawać wydarzenia, rezerwować i anulować miejsca, wyszukiwać wydarzenia oraz zapisywać i odczytywać dane z pliku tekstowego.

### 2. Zastosowane technologie

- Język programowania: C#
- Środowisko: .NET
- Typ aplikacji: aplikacja konsolowa
- Przechowywanie danych: plik tekstowy TXT
- Obsługa danych: kolekcja List oraz LINQ
- Testowanie: testy automatyczne

### 3. Opis klas programu

**Klasa WynikOperacji**

Odpowiada za przechowywanie wyniku wykonanej operacji. Zawiera dwie właściwości:
- Sukces – informuje, czy operacja zakończyła się powodzeniem.
- Komunikat – przechowuje informację o wyniku operacji.

Posiada metody statyczne Ok() i Blad(), które tworzą odpowiednio wynik pozytywny lub negatywny.

**Klasa Wydarzenie**

Przechowuje informacje o pojedynczym wydarzeniu:
- Nazwa wydarzenia.
- Data i godzina.
- Całkowita liczba miejsc.
- Liczba zarezerwowanych miejsc.

Najważniejsze metody:
- Zarezerwuj() – rezerwuje określoną liczbę miejsc.
- Anuluj() – anuluje wcześniej wykonaną rezerwację.
- LiczbaWolnychMiejsc() – oblicza liczbę dostępnych miejsc.
- ToString() – zwraca informacje o wydarzeniu w postaci tekstowej.
- DoLiniiPliku() – przygotowuje dane wydarzenia do zapisania w pliku.
- ZLiniiPliku() – odczytuje dane wydarzenia z pojedynczej linii pliku.

Konstruktory sprawdzają poprawność przekazanych danych, np. nazwę wydarzenia oraz liczbę miejsc.

**Klasa SystemRezerwacji**

Odpowiada za zarządzanie wszystkimi wydarzeniami. Przechowuje je w kolekcji List.

Najważniejsze metody:
- DodajWydarzenie() – dodaje nowe wydarzenie i sprawdza, czy nie istnieje już wydarzenie o takiej samej nazwie.
- WyswietlWydarzenia() – wyświetla wszystkie wydarzenia posortowane według daty.
- ZnajdzWydarzenie() – wyszukuje wydarzenie po nazwie.
- Zarezerwuj() – wykonuje rezerwację miejsc dla wybranego wydarzenia.
- Anuluj() – anuluje rezerwację.
- ZapiszDoPliku() – zapisuje wydarzenia do pliku tekstowego.
- WczytajZPliku() – odczytuje wydarzenia z pliku i sprawdza poprawność danych.

**Klasa MenuKonsoli**

Odpowiada za komunikację z użytkownikiem. Wyświetla menu główne i obsługuje wybór poszczególnych funkcji programu.

Dostępne opcje:
1. Dodaj wydarzenie.
2. Zarezerwuj bilety.
3. Anuluj rezerwację.
4. Wyświetl listę wydarzeń.
5. Wyszukaj wydarzenie po nazwie.
6. Zapisz wydarzenia do pliku.
7. Wczytaj wydarzenia z pliku.
0. Wyjście z programu.

Klasa zawiera również metody pomocnicze do pobierania tekstu, liczb, dat i ścieżek plików oraz wyświetlania komunikatów.

**Klasa TestyAutomatyczne**

Odpowiada za sprawdzanie poprawności działania programu. Wykonuje osiem testów obejmujących:
1. Dodawanie wydarzenia.
2. Rezerwację miejsc.
3. Próbę rezerwacji większej liczby miejsc niż dostępna.
4. Anulowanie rezerwacji.
5. Próbę anulowania większej liczby miejsc niż zarezerwowana.
6. Zapis danych do pliku.
7. Odczyt danych z pliku.
8. Wyświetlanie listy wydarzeń.

Po zakończeniu testów program wyświetla liczbę testów zaliczonych i niezaliczonych.

**Klasa Program**

Jest głównym punktem uruchomienia aplikacji. Metoda Main() ustawia kodowanie znaków UTF-8, sprawdza argumenty uruchomienia i uruchamia odpowiednią część programu.

Jeżeli program zostanie uruchomiony z argumentem --testy, wykonywane są testy automatyczne. W przeciwnym przypadku uruchamiane jest menu konsoli.

### 4. Walidacja danych

Program sprawdza poprawność danych wprowadzanych przez użytkownika.

Zastosowane zabezpieczenia:
- Nazwa wydarzenia nie może być pusta.
- Nazwa nie może zawierać znaku separatora średnika.
- Liczba wszystkich miejsc musi być większa od zera.
- Liczba rezerwowanych miejsc musi być dodatnia.
- Nie można zarezerwować większej liczby miejsc niż dostępna.
- Nie można anulować większej liczby miejsc niż wcześniej zarezerwowano.
- Data musi być podana w formacie dd.MM.yyyy HH:mm.
- Nie można dodać dwóch wydarzeń o takiej samej nazwie.

### 5. Zapis i odczyt danych

Program umożliwia przechowywanie wydarzeń w pliku tekstowym.

Domyślna nazwa pliku to wydarzenia.txt.

Dane każdego wydarzenia zapisywane są w osobnej linii. Poszczególne informacje oddzielone są średnikiem.

Przykładowy zapis:

Koncert;24.12.2026 18:00;100;20

Oznacza to:
- Nazwa: Koncert.
- Data: 24.12.2026 o godzinie 18:00.
- Liczba wszystkich miejsc: 100.
- Liczba zarezerwowanych miejsc: 20.

Podczas odczytu program sprawdza poprawność danych oraz pomija niepoprawne linie i powtarzające się wydarzenia.

### 6. Sposób uruchomienia programu

Po uruchomieniu aplikacji wyświetla się menu główne. Użytkownik wybiera odpowiednią opcję, wpisując jej numer.

Program informuje o powodzeniu operacji za pomocą komunikatu [OK], a o błędach za pomocą komunikatu [BŁĄD].

Aby zakończyć działanie aplikacji, należy wybrać opcję 0.

Testy automatyczne można uruchomić, przekazując programowi argument --testy.

### 7. Podsumowanie

Program System Rezerwacji Biletów umożliwia podstawowe zarządzanie wydarzeniami oraz rezerwacjami miejsc. Został podzielony na kilka klas, dzięki czemu poszczególne elementy odpowiadają za konkretne zadania.

Aplikacja posiada mechanizm sprawdzania poprawności danych, obsługę błędów, możliwość zapisu i odczytu informacji z pliku oraz zestaw testów automatycznych sprawdzających najważniejsze funkcje programu.

---

**Autor:** Szymon Wardas

**Data:** 05.12.2026
