# SF Light — prywatność

Wersja 0.1.0, 20 grudnia 2026 r.

[English](privacy-light.en.md)

SF Light wyświetla informacje dostępne na zegarku. Tarcza nie zakłada konta użytkownika, nie zawiera reklam ani analityki i nie wysyła danych na serwer autora. Nie wykonuje własnych żądań internetowych.

- **SensorHistory** udostępnia ostatnią próbkę tętna, gdy zegarek nie podaje bieżącego odczytu, oraz zapasowe odczyty Body Battery i wysokości. Na rodzinie fēnix 5 daje też ciśnienie i temperaturę z czujnika, a na fēnix 5 Plus także stres.
- **ComplicationSubscriber** umożliwia odczyt wartości systemowych i przejście do funkcji zegarka po przytrzymaniu pola. Są to między innymi tygodniowy dystans biegu i jazdy rowerem, minuty intensywnej aktywności, piętra, SpO₂, częstość oddechów, Body Battery, stres, kalorie, wysokość, wynik snu, VO₂max oraz czasy wschodu i zachodu.
- **Positioning** umożliwia użycie współrzędnych miejsca obserwacji pogodowej do uzupełnienia godzin wschodu i zachodu, także dla kolejnego dnia. Miejsce ostatniej obserwacji może być użyte również po wygaśnięciu pogody. Tarcza nie zapisuje współrzędnych na stałe, nie uruchamia odbiornika GPS i nie zapisuje śladu. Rodzina fēnix 5 nie ma pogody, więc tam tarcza liczy wschód i zachód z ostatniej pozycji zegarka, zapamiętanej przez system, np. po aktywności z GPS. Przy braku pozycji korzysta z dostępnych godzin systemowych lub wyświetla kreski.

Odczyty zdrowotne, czas regeneracji, aktywność, informacje o baterii, połączeniu, pogodzie, liczbie alarmów, trybie Nie przeszkadzać i liczbie powiadomień służą do wyświetlania na ekranie. Tarcza nie odczytuje treści wiadomości. Odczyty trzyma tymczasowo w pamięci roboczej. Nie tworzy własnego trwałego archiwum pomiarów. Diagnostyka niedostępnego skrótu zawiera identyfikator typu pola, bez wartości pomiaru.

Ustawienia obejmują dzienną liczbę kalorii spoczynkowych, wybór wartości w pięciu polach, motyw, sposób pokazywania baterii (poza rodziną fēnix 5) i włącznik odczytu tętna co 30 s w spoczynku (widoczny tylko na zegarkach MIP). Są przechowywane przez Connect IQ jako właściwości tarczy. Można je zmienić w ustawieniach tarczy, a po instalacji ze sklepu również w aplikacji Connect IQ. Na fēnix 5, 5X, quatix 5 i tactix Charlie tylko w aplikacji Connect IQ. Działanie usług Garmina, w tym synchronizacja, podlega zasadom Garmina.
