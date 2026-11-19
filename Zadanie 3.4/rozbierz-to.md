Rozbierz to – zadanie 3.4
Analiza wygenerowanego kodu

Analizowany kod pochodzi z pliku NotesWindow.axaml.cs. Na pierwszy rzut oka wygląda poprawnie, jednak zawiera kilka błędów, które mogą powodować problemy podczas budowania i działania aplikacji.

1. Nieaktualna klasa SaveFileDialog

Rodzaj halucynacji: coś, czego nie ma.

Opis błędu:

Klasa SaveFileDialog została usunięta w Avalonia 12. W nowszych wersjach biblioteki należy korzystać z IStorageProvider oraz metody SaveFilePickerAsync.

Kiedy ujawnia się błąd:

Podczas budowania projektu.

Jak sprawdzić:

Sprawdzić dokumentację Avalonia oraz wykonać polecenie dotnet build.

Sprawdzenie mojego notatnika:

Projekt korzysta z mechanizmów dostępnych w używanej wersji biblioteki. Nie stwierdzono użycia usuniętej klasy SaveFileDialog.

2. Timer aktualizuje interfejs z niewłaściwego wątku

Rodzaj halucynacji: coś, co istnieje, użyte nieprawidłowo.

Opis błędu:

System.Timers.Timer wykonuje zdarzenie Elapsed na osobnym wątku. Bezpośrednia zmiana StatusText.Text może powodować wyjątek, ponieważ interfejs Avalonia powinien być aktualizowany na wątku UI.

Poprawnym rozwiązaniem jest wykorzystanie Dispatcher.UIThread.

Kiedy ujawnia się błąd:

Podczas działania aplikacji, gdy timer wywoła zdarzenie.

Jak sprawdzić:

Uruchomić aplikację, poczekać na automatyczne wywołanie timera i obserwować zachowanie interfejsu.

Sprawdzenie mojego notatnika:

Aktualizacja interfejsu odbywa się bez widocznych problemów podczas normalnego korzystania z aplikacji. Należy pamiętać o wykonywaniu zmian elementów interfejsu na odpowiednim wątku.

3. Nadpisywanie wcześniejszej zawartości pliku

Rodzaj halucynacji: kod działa, ale wykonuje inną operację, niż użytkownik może oczekiwać.

Opis błędu:

Metoda File.WriteAllText() zastępuje całą zawartość wskazanego pliku nowym tekstem. Oznacza to, że zapisanie notatki do istniejącego pliku może spowodować utratę wcześniejszych danych.

Kiedy ujawnia się błąd:

Po zapisaniu nowej notatki do pliku, który zawierał już wcześniejszą zawartość.

Jak sprawdzić:

Utworzyć plik zawierający kilka notatek, zapisać do niego nową treść i sprawdzić, czy poprzednie dane zostały zachowane.

Sprawdzenie mojego notatnika:

Zapis nowych notatek działa poprawnie. W przypadku zapisu do istniejącego pliku należy zwrócić uwagę na zachowanie wcześniejszej zawartości.

4. Nieprawdziwy komentarz dotyczący obsługi błędów

Rodzaj halucynacji: zdanie o kodzie, które nie jest prawdą.

Opis błędu:

Komentarz informuje, że obsługa błędów zapisu znajduje się wewnątrz metody SaveButton_Click. W rzeczywistości metoda nie zawiera bloku try-catch ani innego mechanizmu obsługi wyjątków.

W przypadku problemu z zapisem pliku aplikacja może zgłosić nieobsłużony wyjątek.

Kiedy ujawnia się błąd:

Podczas czytania kodu lub w momencie wystąpienia błędu zapisu.

Jak sprawdzić:

Otworzyć metodę SaveButton_Click i sprawdzić, czy znajduje się w niej rzeczywista obsługa wyjątków.

Sprawdzenie mojego notatnika:

Kod zapisu należy analizować pod kątem obsługi wyjątków. Sam komentarz nie jest dowodem na istnienie zabezpieczenia przed błędami.

Podsumowanie

Analiza pokazała, że kod wygenerowany przez sztuczną inteligencję może wyglądać profesjonalnie, a mimo to zawierać poważne błędy.

Wyróżniamy cztery rodzaje halucynacji:

Nieistniejące klasy, metody lub funkcje.
Nieprawidłowe wykorzystanie istniejących elementów.
Kod, który działa, ale nie realizuje właściwie oczekiwań użytkownika.
Nieprawdziwe informacje opisujące działanie kodu.

Najważniejsze jest samodzielne sprawdzanie wygenerowanych zmian. Należy budować projekt, uruchamiać aplikację i testować rzeczywiste funkcje.

Dziennik weryfikacji pozwala zapisywać konkretne wyniki i wracać do nich w przyszłości. Dzięki temu można podejmować decyzje na podstawie sprawdzeń, a nie samego wyglądu kodu.