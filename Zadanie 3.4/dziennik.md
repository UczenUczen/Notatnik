Dziennik weryfikacji
2026-10-29 — Budowa 2 (wpis wsteczny)
Sprawdzone: Budowanie projektu za pomocą polecenia dotnet build.
Wynik: Projekt zbudował się poprawnie.
Sprawdzone: Uruchomienie aplikacji.
Wynik: Aplikacja uruchomiła się i wyświetliła główne okno.
Sprawdzone: Podstawowe działanie notatnika.
Wynik: Możliwe było tworzenie i zapisywanie notatek.
Nie wiadomo: Czy wszystkie zapisane dane zostają zachowane po ponownym uruchomieniu aplikacji.
Nie wiadomo: Czy zapis do istniejącego pliku nie powoduje utraty wcześniejszej zawartości.
Nie sprawdzono: Czy wszystkie użyte klasy i metody są zgodne z dokumentacją aktualnej wersji Avalonia.
2026-11-19 — Dzisiejsza weryfikacja
Sprawdzone: Budowanie projektu poleceniem dotnet build.
Wynik: Projekt buduje się poprawnie, bez błędów.
Sprawdzone: Uruchomienie aplikacji.
Wynik: Aplikacja uruchamia się poprawnie i wyświetla główne okno notatnika.
Sprawdzone: Zapis pięciu notatek i sprawdzenie ich zawartości.
Wynik: Notatki zostały zapisane, a ich treść jest dostępna w plikach.
Sprawdzone: Działanie podstawowych funkcji aplikacji.
Wynik: Aplikacja umożliwia tworzenie, edytowanie i zapisywanie notatek.
Nie wiadomo: Jak aplikacja zachowa się, gdy plik będzie jednocześnie otwarty w innym programie.
Sprawdzenie dokumentacji
Sprawdzona nazwa: IStorageProvider.
Biblioteka: Avalonia.
Dokumentacja: https://docs.avaloniaui.net/docs/services/storage/storage-provider
Data odczytania: 2026-11-19.
Sprawdzona metoda: SaveFilePickerAsync.
Opis: IStorageProvider jest interfejsem odpowiedzialnym za operacje związane z wyborem plików i folderów. Metoda SaveFilePickerAsync umożliwia wyświetlenie okna wyboru miejsca zapisania pliku.
Wynik: W nowszych wersjach Avalonia mechanizm IStorageProvider zastępuje starszy sposób korzystania z SaveFileDialog.
Wnioski

Prowadzenie dziennika weryfikacji pomaga kontrolować jakość projektu i zapobiegać przyjmowaniu zmian bez sprawdzenia.

Najważniejsze są trzy podstawowe czynności:

Sprawdzenie, czy projekt się buduje.
Sprawdzenie, czy aplikacja się uruchamia.
Sprawdzenie, czy aplikacja wykonuje dokładnie te czynności, do których została stworzona.

Dzięki zapisywaniu wyników można łatwiej wykrywać błędy, porównywać kolejne wersje aplikacji i kontrolować poprawność działania wygenerowanego kodu.