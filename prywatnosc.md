# SF Face — prywatność

Wersja 0.6.0, 19 grudnia 2026 r.

[English](privacy.en.md)

SF Face wyświetla informacje dostępne na zegarku. Tarcza nie zakłada konta użytkownika, nie zawiera reklam ani analityki i nie wysyła danych na serwer autora. Nie wykonuje własnych żądań internetowych.

- **SensorHistory** udostępnia próbki tętna do wykresu ostatniej godziny lub czterech godzin oraz zapasowe odczyty Body Battery i wysokości.
- **ComplicationSubscriber** umożliwia odczyt wartości systemowych i przejście do funkcji zegarka po przytrzymaniu pola. Są to między innymi tygodniowy dystans biegu i jazdy rowerem, minuty intensywnej aktywności, piętra, SpO₂, częstość oddechów, Body Battery, stres, kalorie, wysokość, wynik snu, VO₂max oraz czasy wschodu i zachodu.
- **Positioning** umożliwia użycie współrzędnych miejsca obserwacji pogodowej do uzupełnienia godzin wschodu i zachodu, także dla kolejnego dnia. Miejsce ostatniej obserwacji może być użyte również po wygaśnięciu pogody. Tarcza nie zapisuje współrzędnych na stałe, nie uruchamia odbiornika GPS i nie zapisuje śladu. Przy braku pozycji korzysta z dostępnych godzin systemowych lub wyświetla kreski.

Odczyty zdrowotne, czas regeneracji, aktywność, informacje o baterii, połączeniu, pogodzie, liczbie alarmów, trybie Nie przeszkadzać i liczbie powiadomień służą do wyświetlania na ekranie. Tarcza nie odczytuje treści wiadomości. W pamięci roboczej utrzymuje bieżące wartości i dane potrzebne do narysowania wykresu. Nie tworzy własnego trwałego archiwum pomiarów. Diagnostyka niedostępnego skrótu zawiera identyfikator typu pola, bez wartości pomiaru.

Ustawienia obejmują dzienną liczbę kalorii spoczynkowych, wybór wartości w siedmiu polach, zakres wykresu tętna, sposób pokazywania baterii, tryb temperatury oraz kolor akcentu. Są przechowywane przez Connect IQ jako właściwości tarczy. Można je zmienić w ustawieniach tarczy, a po instalacji ze sklepu również w aplikacji Connect IQ. Działanie usług Garmina, w tym synchronizacja, podlega zasadom Garmina.
