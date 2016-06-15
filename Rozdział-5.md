## Dokumentacja testowa

Aplikacja ICalendar została sprawdzona w sposób fizyczny przy pomocy oprogramowania komputerowego ASP.NET MVC 5 oraz przeglądarek internetowych takich jak Google Chrome w wersji 48.0, Mozilla Firefox 47.0, Safari 9  oraz przy pomocy przeglądarki internetowej Internet Explorer 10. Aplikacja została przetestowana na powyższych środowiskach, gdyż to właśnie one cieszą się największą popularnością pośród użytkowników.

Jedną z opcji programu jest wprowadzenie danych z pliku do kalendarza. W tym celu wykonano 15 prób wprowadzenia danych do aplikacji w każdej przeglądarce. Za każdym razem podczas tego procesu odnotowano jako zakończony powodzeniem.
Kolejną częścią testu było generowanie pliku .ics z kopią wydarzeń z naszego kalendarza. Plik za każdym razem był generowany poprawnie, a odczyt danych był możliwy przy pomocy odpowiednich rozwiązań dla rozszerzenia pliku .ics. Nie odnotowano żadnych błędów aplikacji w tym kroku.

Po udanych próbach generowania oraz przywracania danych, została sprawdzona poprawność dodawania wydarzeń oraz możliwość ich edycji. Wszystkie opcje działały poprawnie, zaś program, nawet przy dużej ilości danych, pracował stabilnie.
Bez problemów przebiegł również proces usuwania wydarzeń, zarówno pojedynczych jak  i usuwania wszystkich wydarzeń jednocześnie.

Wszystkie powyżej opisane testy, poprzedzone były testami wewnątrz programu przy użyciu, m.in. takich narzędzi, jak NUnit oraz Travis CI. Testy aplikacji zostały zakończone pozytywnym wynikiem, co oznacza, iż aplikacja jest w pełni sprawna i nie zawiera błędów.