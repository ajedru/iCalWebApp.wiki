## API:

Grupa, poprzez API udostępnia zewnętrznym użytkownikom zaprogramowany przez nas kalendarz iCalender. Komunikacja API odbywa się za pomocą protokołu HTTPS, zaś dane przesyłane są w formacie ICS.
Obecnie, za pomocą ICal umożliwiamy tworzenie, przeglądanie oraz edytowanie eventów. Każdy użytkownik ma możliwość stworzenia własnego wydarzenia, ustalenia dnia oraz godziny zarówno rozpoczęcia, jak i jego zakończenia. Aplikacja zapewnia możliwość przypomnienia o owym wydarzeniu. Jeżeli zostanie ono odwołane, użytkownik ma możliwość w prosty sposób usunięcie eventu za pomocą zaledwie kilku kliknięć.
Wszelkie możliwości programu, zostały szerzej opisane poniżej, za pomocą odpowiednich Use case’ów.

## Use case:

Identyfikator:  UC01
Nazwa: Create
Aktor:  Klient
Zdarzenie inicjujące:  Zainicjowanie akcji dodawania wydarzenia
Warunki początkowe: Połączenie z serwerem
 Opis przebiegu interakcji: Zainicjowanie nowej akcji kalendarza pozwala na utworzenie oraz dalszą edycję wydarzenia. Łączy się z UC05 - UC11
Warunki końcowe: Zapisanie nowego wydarzenia na serwerze aplikacji


Identyfikator: UC02
Nazwa: Edit
Aktor:  Klient
Zdarzenie inicjujące: Poddanie do edycji wybranego wydarzenia
Warunki początkowe: Połączenie z serwerem
 Opis przebiegu interakcji: Aktualizacja danych, a następnie zaakceptowanie zmian, w celu nadpisania wydarzenia. Ściśle łączone z UC5 - UC11
Przebiegi alternatywne: Rezygnacja ze zmiany danego wydarzenia
Warunki końcowe: Zapisanie zaktualizowanych danych wydarzenia na serwerze aplikacji


Identyfikator: UC03
Nazwa: Delete
Aktor:  Klient
Zdarzenie inicjujące: Zainicjowanie zmian wydarzeń 
Warunki początkowe: Nawiązanie połączenia z serwerem. Brak innych operacji wykonywanych w aplikacji
Opis przebiegu interakcji: Po zastosowaniu opisywanej akcji, program wyszukuje wybrane wydarzenia i usuwa je z bazy
Warunki końcowe: Usunięcie z bazy programu wydarzenia


Identyfikator: UC04
Nazwa: Delete all
Aktor:  Klient
Zdarzenie inicjujące: Zainicjowanie zmian wydarzeń 
Warunki początkowe: Nawiązanie połączenia z serwerem. Brak innych operacji wykonywanych w aplikacji
Opis przebiegu interakcji: Po zastosowaniu opisywanej akcji, program potwierdza wybranie akcji wraz z przedstawieniem wizualnym wydarzeń, mających być poddanymi edycji. Po potwierdzeniu akcji usuwa wszystkie zapisane dane z bazy programu na serwerze aplikacji
Warunki końcowe: Usunięcie z bazy programu całej bazy informacji eventu


Identyfikator: UC05
Nazwa: Name
Aktor:  Klient
Zdarzenie inicjujące:  Zainicjowanie nowego wydarzenia 
Warunki początkowe: Konieczność zainicjowania dodania nowego wydarzenia
Opis przebiegu interakcji: Po zainicjowaniu nowego wydarzenia. należy wypełnić okno Name. Jest to nazwa wydarzenia
Warunki końcowe: Przejście do kolejnego kroku lub zapis wydarzenia na serwerze aplikacji


Identyfikator: UC06
Nazwa: Description
Aktor:  Klient
Zdarzenie inicjujące: Zainicjowanie nowego wydarzenia
Warunki początkowe: Konieczność zainicjowania dodania nowego wydarzenia
Opis przebiegu interakcji: Po zainicjowaniu nowego wydarzenia, należy wypełnić okno Description w celu dokładnego opisania wydarzania. Jest to dodatkowe pole tekstowe
Warunki końcowe: Przejście do kolejnego kroku lub zapis wydarzenia na serwerze aplikacji


Identyfikator: UC07
Nazwa: Start date
Aktor:  Klient
Zdarzenie inicjujące: Zainicjowanie nowego wydarzenia
Warunki początkowe: Konieczność zainicjowania dodania nowego wydarzenia
Opis przebiegu interakcji: Po wybraniu opcji należy wybrać datę, a następnie godzinę wydarzenia
Warunki końcowe: Przejście do kolejnego kroku lub zapis wydarzenia na serwerze aplikacji


Identyfikator: UC08
Nazwa: Timezone
Aktor:  Klient
Zdarzenie inicjujące: Zainicjowanie nowego wydarzenia
Warunki początkowe: Konieczność zainicjowania dodania nowego wydarzenia oraz wybranie daty rozpoczęcia wydarzenia
Opis przebiegu interakcji:  Należy wybrać odpowiadającą jednostkę czasu
Warunki końcowe: Przejście do kolejnego kroku lub zapis wydarzenia na serwerze aplikacji


Identyfikator: UC09
Nazwa: End date
Aktor:  Klient
Zdarzenie inicjujące: Zainicjowanie nowego wydarzenia
Warunki początkowe: Konieczność zainicjowania dodania nowego wydarzenia
Opis przebiegu interakcji:  Należy wybrać odpowiadającą jednostkę daty oraz godziny
Warunki końcowe: Przejście do kolejnego kroku lub zapis wydarzenia na serwerze aplikacji


Identyfikator: UC10
Nazwa:  All day event
Aktor:  Klient
Zdarzenie inicjujące: Zainicjowanie nowego wydarzenia oraz podanie daty wydarzenia
Warunki początkowe: Konieczność zainicjowania dodania nowego wydarzenia oraz wybranie daty rozpoczęcia wydarzenia
Opis przebiegu interakcji:  Należy wybrać odpowiadającą wartość true lub false
Warunki końcowe: Przejście do kolejnego kroku lub zapis wydarzenia na serwerze aplikacji


Identyfikator: UC11
Nazwa:  Reminder time
Aktor:  Klient
Zdarzenie inicjujące: Zainicjowanie nowego wydarzenia
Warunki początkowe: Konieczność zainicjowania dodania nowego wydarzenia oraz wybranie daty rozpoczęcia wydarzenia
Opis przebiegu interakcji:  Należy wybrać odpowiadającą jednostkę daty oraz czasu wykonania się zadania
Warunki końcowe: Przejście do kolejnego kroku lub zapis wydarzenia na serwerze aplikacji 


Identyfikator: UC12
Nazwa:  Generator to file
Aktor:  Klient, Serwer
Zdarzenie inicjujące: Zainicjowanie generowanie pliku z wydarzeniami
Warunki początkowe: Konieczność posiadania w kalendarzu minimum jednego wydarzenia
Opis przebiegu interakcji:  Utworzone wydarzenia są odczytywane i dodawane do obiektu. Następnie obiekt przekazywany jest klientowi w postaci stringa zapisanego do pliku o rozszerzeniu .ics
Warunki końcowe: Utworzenie pliku .ics


Identyfikator: UC13
Nazwa:  File to ICalendar
Aktor:  Serwer
Zdarzenie inicjujące: Zainicjowanie odczytu danych z pliku do zmiennej. Wskazanie pliku .ics
Warunki początkowe: Brak
Opis przebiegu interakcji:  Dane z pliku .ics są odczytywane, przetwarzane a następnie zapisywane w bazie
Warunki końcowe: Utworzenie pliku .ics


## Specyfikacja wymagań funkcjonalnych oraz niefunkcjonalnych:

Do najważniejszych spośród funkcjonalnych wymagań należy prawidłowe wysyłanie żądań do bazy danych w celu wyświetlenia wydarzeń w kalendarzu. Aplikacja musi zdać także informację zwrotną o zapisaniu nowego wydarzenia. 
Dodatkowo użytkownik powinien mieć dostęp do dodawania, edytowania bądź usuwania pojedynczych zdarzeń, jak i możliwość usunięcia wszystkich utworzonych przez danego użytkownika eventów, jakie pojawiają się w kalendarzu ICal.
Kolejnymi wymaganiami jest istnienie generatora kopii wydarzeń do pliku oraz wprowadzenia, przy pomocy specjalnej klasy, danych z pliku do kalendarza. 
Spośród wymagań niefunkcjonalnych kalendarza ICal w pierwszej kolejności należy wymienić ograniczenie czasowe evenrtów – nie ma możliwości utworzenia wydarzenia w czasie minionym, co oznacza, iż zaplanować je możemy wyłącznie na dni nadchodzące (w bliższej lub dalszej przyszłości. Istotnym jest również, aby pomimo dużej ilości wpisanych wydarzeń, program wciąż działał poprawnie, aby nie było błędów czy problemów z dodawaniem kolejnych. 
Co więcej, wszelka niezbędna komunikacja pomiędzy użytkownikiem a kalendarzem ICal powinna dać się wyrazić za pomocą podstawowych symboli alfabetu angielskiego.
Dla całego projektu ważnym jest, aby sama aplikacja działała zgodnie z różnymi przeglądarkami – jest to ważny czynnik, bowiem klienci nie korzystają wyłącznie z jednego (np. wyłącznie z Google Chrome), co nałożyło na programistów obowiązek dostosowanie programu do różnych opcji.