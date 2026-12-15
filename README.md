DOKUMENTACJA TECHNICZNA PROGRAMU
SYSTEM REZERWACJI BILETÓW
1. Cel i przeznaczenie programu

Celem programu jest stworzenie konsolowego systemu rezerwacji biletów, który umożliwia zarządzanie wydarzeniami oraz kontrolowanie dostępności miejsc. Aplikacja pozwala użytkownikowi:

Dodawać nowe wydarzenia.
Rezerwować bilety.
Anulować istniejące rezerwacje.
Wyszukiwać wydarzenia.
Wyświetlać listę dostępnych wydarzeń.

Program umożliwia również zapisywanie danych do pliku tekstowego i ponowne ich odczytywanie. Dzięki temu informacje o wydarzeniach i liczbie zarezerwowanych miejsc mogą być przechowywane również po zamknięciu aplikacji.

2. Zastosowane technologie i biblioteki

Program został napisany w języku C# z wykorzystaniem platformy .NET.

W projekcie zastosowano następujące biblioteki i przestrzenie nazw:

System – podstawowe funkcje języka, obsługa konsoli i wyjątków.
System.Collections.Generic – wykorzystanie kolekcji List.
System.Globalization – obsługa formatowania i odczytywania dat.
System.IO – operacje zapisu i odczytu plików.
System.Linq – wyszukiwanie, filtrowanie i sortowanie danych.
System.Text – obsługa tekstu oraz kodowania UTF-8.

Zastosowane rozwiązania pozwalają na uporządkowanie kodu, zarządzanie danymi oraz obsługę operacji wykonywanych przez użytkownika.

3. Opis struktury programu i zastosowanych klas

Program został podzielony na kilka klas, z których każda odpowiada za określone zadania. Takie rozwiązanie ułatwia organizację kodu, jego czytelność oraz późniejszą rozbudowę.

3.1. Klasa WynikOperacji

Klasa WynikOperacji odpowiada za przechowywanie informacji o rezultacie wykonanej operacji.

Zawiera dwie właściwości:

Sukces – określa, czy wykonana operacja zakończyła się powodzeniem.
Komunikat – przechowuje wiadomość informującą o wyniku działania.

Klasa posiada prywatny konstruktor oraz dwie metody statyczne:

Ok() – tworzy obiekt informujący o poprawnym wykonaniu operacji.
Blad() – tworzy obiekt informujący o wystąpieniu błędu.

Dzięki tej klasie pozostałe elementy programu mogą w jednolity sposób przekazywać informacje o powodzeniu lub niepowodzeniu wykonywanych czynności.

3.2. Klasa Wydarzenie

Klasa Wydarzenie przechowuje wszystkie podstawowe informacje dotyczące pojedynczego wydarzenia.

Zawiera następujące właściwości:

Nazwa – nazwa wydarzenia.
Data – data i godzina wydarzenia.
LiczbaMiejsc – całkowita liczba dostępnych miejsc.
LiczbaZarezerwowanych – liczba aktualnie zarezerwowanych miejsc.

Klasa posiada dwa konstruktory. Pierwszy przyjmuje nazwę, datę i liczbę miejsc, a następnie ustawia liczbę rezerwacji na zero. Drugi umożliwia również przekazanie początkowej liczby zarezerwowanych miejsc.

Konstruktory sprawdzają poprawność przekazanych danych. Nazwa nie może być pusta ani zawierać znaku średnika, liczba miejsc musi być większa od zera, a liczba rezerwacji musi mieścić się w dozwolonym zakresie.

Najważniejsze metody klasy:

Zarezerwuj() – zwiększa liczbę zarezerwowanych miejsc, jeśli dostępna jest wystarczająca liczba wolnych miejsc.
Anuluj() – zmniejsza liczbę zarezerwowanych miejsc, jeśli można anulować wskazaną liczbę.
LiczbaWolnychMiejsc() – oblicza liczbę wolnych miejsc poprzez odjęcie rezerwacji od całkowitej liczby miejsc.
ToString() – zwraca informacje o wydarzeniu w czytelnej postaci tekstowej.
DoLiniiPliku() – przygotowuje dane wydarzenia do zapisania w pliku tekstowym.
ZLiniiPliku() – odczytuje dane wydarzenia z pojedynczej linii pliku i sprawdza ich poprawność.
3.3. Klasa SystemRezerwacji

Klasa SystemRezerwacji odpowiada za zarządzanie wszystkimi wydarzeniami znajdującymi się w programie.

Wykorzystuje kolekcję List<Wydarzenie>, w której przechowywane są obiekty reprezentujące poszczególne wydarzenia.

Najważniejsze metody klasy:

DodajWydarzenie() – tworzy nowe wydarzenie i dodaje je do listy. Sprawdza również, czy wydarzenie o takiej samej nazwie już istnieje.
WyswietlWydarzenia() – wyświetla wszystkie zapisane wydarzenia w kolejności od najwcześniejszej daty.
ZnajdzWydarzenie() – wyszukuje wydarzenie na podstawie jego nazwy. Wyszukiwanie nie uwzględnia wielkości liter.
Zarezerwuj() – wyszukuje wydarzenie i przekazuje żądanie rezerwacji do odpowiedniego obiektu.
Anuluj() – wyszukuje wydarzenie i przekazuje żądanie anulowania rezerwacji.
ZapiszDoPliku() – zapisuje wszystkie wydarzenia do wskazanego pliku tekstowego.
WczytajZPliku() – odczytuje wydarzenia z pliku, sprawdza poprawność danych i dodaje prawidłowe wpisy do listy.

Właściwość Wydarzenia udostępnia listę wydarzeń w postaci tylko do odczytu, dzięki czemu nie można bezpośrednio modyfikować wewnętrznej kolekcji z zewnątrz klasy.

3.4. Klasa MenuKonsoli

Klasa MenuKonsoli odpowiada za komunikację z użytkownikiem. Wyświetla menu główne, pobiera dane z klawiatury i wywołuje odpowiednie metody klasy SystemRezerwacji.

W menu dostępne są następujące opcje:

Dodaj wydarzenie.
Zarezerwuj bilety.
Anuluj rezerwację.
Wyświetl listę wydarzeń.
Wyszukaj wydarzenie po nazwie.
Zapisz wydarzenia do pliku.
Wczytaj wydarzenia z pliku.
Wyjście z programu.

Klasa zawiera również metody pomocnicze:

Uruchom() – uruchamia główną pętlę menu i obsługuje wybór użytkownika.
WyswietlMenu() – wyświetla dostępne opcje programu.
DodajWydarzenie() – pobiera dane potrzebne do utworzenia wydarzenia.
Rezerwuj() – pobiera nazwę wydarzenia i liczbę miejsc do rezerwacji.
AnulujRezerwacje() – pobiera dane potrzebne do anulowania rezerwacji.
WyszukajWydarzenie() – wyszukuje wydarzenie po nazwie.
ZapiszDoPliku() – uruchamia zapis danych.
WczytajZPliku() – uruchamia odczyt danych.
Pokaz() – wyświetla wynik wykonanej operacji.
WczytajSciezke() – pobiera nazwę pliku lub ścieżkę do niego.
WczytajTekst() – pobiera tekst od użytkownika i sprawdza, czy nie jest pusty.
WczytajLiczbe() – pobiera dodatnią liczbę całkowitą.
WczytajDate() – pobiera datę i sprawdza jej poprawność.
3.5. Klasa TestyAutomatyczne

Klasa TestyAutomatyczne służy do sprawdzania poprawności działania najważniejszych funkcji programu.

Zawiera dwie zmienne przechowujące liczbę testów zaliczonych i niezaliczonych.

Główna metoda Uruchom() przygotowuje dane testowe, wykonuje poszczególne operacje i sprawdza, czy ich wyniki są zgodne z oczekiwaniami.

W programie przygotowano osiem testów:

Dodanie wydarzenia – sprawdza, czy wydarzenie zostało poprawnie dodane do listy.
Rezerwacja miejsc – sprawdza, czy liczba zarezerwowanych miejsc została prawidłowo zwiększona.
Nadmierna rezerwacja – sprawdza, czy program blokuje próbę zarezerwowania większej liczby miejsc niż dostępna.
Anulowanie rezerwacji – sprawdza, czy liczba zarezerwowanych miejsc została prawidłowo zmniejszona.
Anulowanie zbyt wielu miejsc – sprawdza, czy program nie pozwala anulować większej liczby miejsc niż wcześniej zarezerwowano.
Zapis do pliku – sprawdza, czy dane wydarzenia zostały prawidłowo zapisane.
Wczytanie z pliku – sprawdza, czy zapisane wcześniej wydarzenia można poprawnie odczytać.
Wyświetlenie listy – sprawdza, czy lista wydarzeń zawiera prawidłowe informacje o liczbie miejsc i rezerwacjach.

Metoda Sprawdz() odpowiada za ocenę wyników poszczególnych testów. Po zakończeniu wszystkich prób program wyświetla liczbę testów zaliczonych i niezaliczonych.

3.6. Klasa Program

Klasa Program stanowi główny punkt uruchomienia aplikacji.

Zawiera metodę Main(), która odpowiada za rozpoczęcie działania programu.

Na początku ustawiane jest kodowanie znaków UTF-8, aby polskie znaki były prawidłowo wyświetlane w konsoli.

Następnie program sprawdza argumenty uruchomienia. Jeżeli przekazany został argument --testy, uruchamiana jest klasa TestyAutomatyczne. W przeciwnym przypadku tworzony jest obiekt SystemRezerwacji i uruchamiane jest menu konsoli.

Dodatkowo zastosowano obsługę wyjątków, dzięki której program może wyświetlić komunikat o nieoczekiwanym błędzie.

4. Walidacja danych i obsługa błędów

W programie zastosowano mechanizmy sprawdzania poprawności danych, aby zapobiec wykonywaniu nieprawidłowych operacji.

Najważniejsze zabezpieczenia:

Nazwa wydarzenia nie może być pusta.
Nazwa wydarzenia nie może zawierać znaku średnika, który jest separatorem danych w pliku.
Liczba wszystkich miejsc musi być większa od zera.
Liczba rezerwowanych miejsc musi być dodatnia.
Nie można zarezerwować większej liczby miejsc niż aktualnie dostępna.
Nie można anulować większej liczby miejsc niż wcześniej zarezerwowano.
Data musi być podana w odpowiednim formacie.
Nie można dodać dwóch wydarzeń o takiej samej nazwie.
Podczas odczytu pliku sprawdzana jest poprawność wszystkich zapisanych informacji.

Do sprawdzania danych liczbowych i dat wykorzystano między innymi metody int.TryParse() oraz DateTime.TryParseExact(). Dzięki nim program może wykryć niepoprawne dane bez przerywania działania aplikacji.

Zastosowano również instrukcje try-catch, które przechwytują wyjątki występujące podczas wykonywania operacji na plikach oraz tworzenia wydarzeń.

Komunikaty wyświetlane użytkownikowi:

[OK] – informuje o powodzeniu operacji.
[BŁĄD] – informuje o wystąpieniu błędu.
5. Zapis i odczyt danych

Program posiada funkcję zapisywania oraz odczytywania danych z pliku tekstowego. Rozwiązanie to pozwala zachować wszystkie dodane wydarzenia wraz z informacjami o liczbie miejsc i aktualnie wykonanych rezerwacjach.

Dzięki temu po ponownym uruchomieniu aplikacji użytkownik nie musi wprowadzać wszystkich danych od początku.

Domyślnie program korzysta z pliku o nazwie wydarzenia.txt. Użytkownik może również podać własną nazwę pliku lub ścieżkę do jego lokalizacji.

5.1. Struktura zapisywanych danych

Każde wydarzenie zapisywane jest w osobnej linii pliku. Poszczególne informacje oddzielone są znakiem średnika (;).

Dane zapisywane są w następującej kolejności:

Nazwa wydarzenia.
Data i godzina wydarzenia.
Całkowita liczba dostępnych miejsc.
Liczba zarezerwowanych miejsc.
5.2. Przykładowa zawartość pliku

Poniżej przedstawiono przykładowe dane zapisane w pliku wydarzenia.txt:

text
Koncert;24.12.2026 18:00;100;20
Spektakl teatralny;31.12.2026 19:30;80;35
Mecz pilki noznej;05.01.2027 16:00;500;250
Stand-up;10.01.2027 20:00;120;75
Festiwal muzyczny;15.01.2027 17:00;1000;800
Wystawa fotografii;20.01.2027 12:00;60;15
Konferencja IT;25.01.2027 10:00;200;90
Pokaz filmowy;30.01.2027 18:30;150;110


Każda linia zawiera informacje o jednym wydarzeniu. Dzięki zastosowaniu stałej kolejności pól program może łatwo odczytać i przypisać poszczególne wartości do odpowiednich właściwości obiektu.

5.3. Przykładowa interpretacja danych

Przykładowo linia:

text
Koncert;24.12.2026 18:00;100;20


oznacza, że wydarzenie o nazwie „Koncert” odbędzie się 24 grudnia 2026 roku o godzinie 18:00. Całkowita liczba miejsc wynosi 100, z czego 20 zostało już zarezerwowanych.

Liczba wolnych miejsc jest obliczana automatycznie:

100 - 20 = 80 wolnych miejsc.

Przykładowe zestawienie wydarzeń:

Nazwa wydarzenia	Wszystkie miejsca	Zarezerwowane	Wolne
Koncert	100	20	80
Spektakl teatralny	80	35	45
Mecz piłki nożnej	500	250	250
Stand-up	120	75	45
Festiwal muzyczny	1000	800	200
Wystawa fotografii	60	15	45
Konferencja IT	200	90	110
Pokaz filmowy	150	110	40
5.4. Zapis danych do pliku

Za zapisywanie informacji odpowiada metoda ZapiszDoPliku() znajdująca się w klasie SystemRezerwacji.

Metoda pobiera wszystkie wydarzenia z listy, przekształca je do odpowiedniego formatu tekstowego za pomocą metody DoLiniiPliku(), a następnie zapisuje w wybranym pliku.

Do zapisu wykorzystywana jest metoda File.WriteAllLines(). Dane zapisywane są z użyciem kodowania UTF-8 bez znacznika BOM.

Po zakończeniu operacji użytkownik otrzymuje komunikat informujący o powodzeniu zapisu oraz liczbie zapisanych wydarzeń.

5.5. Odczytywanie danych z pliku

Za odczytywanie informacji odpowiada metoda WczytajZPliku().

W pierwszej kolejności program sprawdza, czy wskazany plik istnieje. Następnie odczytuje wszystkie linie za pomocą metody File.ReadAllLines() i próbuje przekształcić je w obiekty klasy Wydarzenie.

Podczas odczytu wykonywane są następujące czynności:

Sprawdzenie poprawności liczby pól w każdej linii.
Sprawdzenie poprawności formatu daty.
Sprawdzenie, czy liczba wszystkich miejsc jest prawidłowa.
Sprawdzenie, czy liczba zarezerwowanych miejsc mieści się w dozwolonym zakresie.
Pominięcie niepoprawnych wpisów.
Pominięcie wydarzeń o powtarzających się nazwach.

Po zakończeniu odczytu dotychczasowa lista wydarzeń zostaje zastąpiona danymi z pliku. Program wyświetla komunikat zawierający liczbę poprawnie wczytanych wydarzeń oraz informację o ewentualnych pominiętych liniach.

5.6. Obsługa błędów podczas pracy z plikami

Program posiada zabezpieczenia na wypadek problemów z zapisem lub odczytem danych.

Jeżeli wskazany plik nie istnieje, użytkownik otrzymuje odpowiedni komunikat. W przypadku wystąpienia problemów z dostępem do pliku lub innym błędem podczas wykonywania operacji zastosowano obsługę wyjątków.

Dzięki temu aplikacja może poinformować użytkownika o problemie zamiast nieoczekiwanie zakończyć swoje działanie.

5.7. Podsumowanie

Zastosowanie zapisu i odczytu danych umożliwia trwałe przechowywanie informacji o wydarzeniach oraz rezerwacjach. Rozwiązanie to zwiększa funkcjonalność programu i pozwala użytkownikowi wygodnie zarządzać wydarzeniami bez konieczności ponownego wprowadzania danych po każdym uruchomieniu aplikacji.

6. Instrukcja uruchomienia programu

Program został napisany w języku C# z wykorzystaniem platformy .NET. Do jego uruchomienia wymagane jest zainstalowanie środowiska .NET SDK oraz posiadanie plików projektu.

6.1. Wymagania systemowe

Przed uruchomieniem programu należy upewnić się, że komputer posiada:

System operacyjny Windows, Linux lub macOS.
Zainstalowane środowisko .NET SDK.
Terminal lub wiersz poleceń umożliwiający wykonywanie poleceń.
Pliki źródłowe projektu.
6.2. Uruchomienie programu w środowisku Visual Studio

Aby uruchomić program za pomocą Visual Studio, należy wykonać następujące czynności:

Uruchomić program Visual Studio.
Otworzyć projekt Systemu Rezerwacji Biletów za pomocą pliku rozwiązania .sln lub pliku projektu .csproj.
Poczekać na załadowanie projektu i przywrócenie wymaganych zależności.
Wybrać konfigurację uruchomieniową.
Uruchomić program za pomocą klawisza F5 lub kombinacji Ctrl + F5.

Po uruchomieniu aplikacji w oknie konsoli zostanie wyświetlone menu główne programu.

6.3. Uruchomienie programu z poziomu terminala

Program można również uruchomić bezpośrednio z terminala.

W tym celu należy:

Otworzyć terminal lub wiersz poleceń.
Przejść do katalogu zawierającego plik projektu .csproj.
Wykonać następujące polecenie:
bash
dotnet run


Po zakończeniu kompilacji program zostanie uruchomiony i wyświetli menu główne.

6.4. Uruchomienie testów automatycznych

Aplikacja umożliwia również sprawdzenie poprawności działania najważniejszych funkcji za pomocą przygotowanych testów automatycznych.

Aby uruchomić testy, należy przejść do katalogu projektu w terminalu i wpisać polecenie:

bash
dotnet run -- --testy


Program uruchomi klasę TestyAutomatyczne, wykona przygotowane testy i wyświetli liczbę testów zaliczonych oraz niezaliczonych.

6.5. Obsługa programu po uruchomieniu

Po uruchomieniu aplikacji użytkownik otrzymuje dostęp do menu głównego, w którym może wybrać jedną z dostępnych funkcji:

Dodawanie nowego wydarzenia.
Rezerwowanie biletów.
Anulowanie rezerwacji.
Wyświetlanie listy wydarzeń.
Wyszukiwanie wydarzeń po nazwie.
Zapisywanie danych do pliku.
Wczytywanie danych z pliku.
Zakończenie działania programu.

Użytkownik wybiera odpowiednią funkcję, wpisując jej numer z klawiatury, a następnie postępuje zgodnie z komunikatami wyświetlanymi przez aplikację.

Aby zakończyć działanie programu, należy wybrać opcję 0.

6.6. Plik z danymi wydarzeń

Program umożliwia zapisywanie i odczytywanie informacji o wydarzeniach z pliku tekstowego. Domyślna nazwa pliku to wydarzenia.txt.

Jeżeli użytkownik chce zachować dane po zakończeniu działania aplikacji, powinien skorzystać z opcji zapisu do pliku. Przy kolejnym uruchomieniu programu może wczytać wcześniej zapisane informacje.

Dzięki temu wszystkie wydarzenia oraz informacje o zarezerwowanych miejscach mogą być przechowywane i wykorzystywane podczas kolejnych sesji pracy z aplikacją.

7. Sposób obsługi programu

Po uruchomieniu aplikacji w konsoli wyświetla się tytuł programu oraz menu główne z dostępnymi funkcjami.

Użytkownik wybiera interesującą go opcję, wpisując odpowiedni numer od 0 do 7.

W zależności od wybranej funkcji program pobiera wymagane informacje, wykonuje odpowiednią operację i wyświetla komunikat informujący o jej wyniku.

Aby zakończyć działanie aplikacji, należy wybrać opcję 0.

Program posiada również możliwość uruchomienia testów automatycznych poprzez przekazanie argumentu --testy podczas uruchamiania aplikacji.

8. Podsumowanie projektu

System Rezerwacji Biletów jest aplikacją konsolową napisaną w języku C#, która umożliwia podstawowe zarządzanie wydarzeniami oraz rezerwacjami miejsc.

Program został podzielony na kilka klas, dzięki czemu poszczególne elementy odpowiadają za konkretne zadania. Zastosowano kolekcje do przechowywania danych, metody do wykonywania operacji, mechanizmy walidacji oraz obsługę wyjątków.

Najważniejsze funkcjonalności programu to:

Dodawanie i wyszukiwanie wydarzeń.
Wyświetlanie listy wydarzeń posortowanej według daty.
Rezerwowanie i anulowanie miejsc.
Kontrolowanie dostępności miejsc.
Zapisywanie i odczytywanie danych z pliku tekstowego.
Sprawdzanie poprawności wprowadzanych danych.
Wykonywanie testów automatycznych.

Projekt realizuje założenia prostego systemu rezerwacji biletów i może stanowić podstawę do dalszej rozbudowy o dodatkowe funkcjonalności.

Autor dokumentacji: Szymon Wardas

Data: 11.12.2026
Data: 11.12.2026
