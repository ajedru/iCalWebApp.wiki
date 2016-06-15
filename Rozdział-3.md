## Notacja UML:

W notacji UML należy uwzględni, będącej prezentacją modelową systemów, możemy wymienić wiele różnych rodzajów diagramów, w tym struktur. Ponieważ diagramy służą do pomocy przy tworzeniu oprogramowania, przez co nie powinno się kreować zbyt dużej ich ludzcy, grupa skupiła się wyłącznie na diagramach klas.
Diagram klas jest statycznym diagramem strukturalnym w UML, przedstawiającym strukturę systemu w modelach obiektowych poprzez ilustrację struktury klas oraz zależności pomiędzy nimi. Używa się go do modelowania statycznych aspektów perspektywy projektowej, z czym wiąże się silnie modelowanie słownictwa systemu, kooperacji albo schematów. Diagram klas pozwala na sformalizowanie specyfikacji danych jak i metod. Może również pełnić rolę graficznego środka, pokazującego szczegóły implementacji klas.
Istotnym jest wskazanie powiązań z technikami programowania zorientowanego obiektowo.
Symbolem klasy w diagramie jest prostokąt, dzielony na trzy główne sekcje poprzez poziome linie:
* Sekcja nazwy klasy,
* Sekcja atrybutów,
* Sekcja operacji.

Laptop
- nazwaFirmowa: string = Asus
- nazwaModelu: string = QWE21
- numer fabryczny: int = 21521
# rozmiar ekranu: int = 24
+ gniazdko: int
+ wlacz()
+ wylacz()
+ czyWlaczony(): bool


Pole nazwy klasy: nazwa_ klasy lista_wart_etyk 
Pole atrybutów: nazwa_atrybutu : typ = wart_początkowa lista_wart_etyk 
Pole metod: nazwa_metody (lista_arg) : typ_wart_zwracanej lista_wart_etykt 
Poziomy dostępu:
Dostępności:
publiczna +
prywatna -
chroniona #
zakres pakietu ~

lista_arg: rodzaj nazwa_arg : typ = wart_początkowa 
Rodzaj definiuje sposób, w jaki metoda korzysta z danego argumentu:
in: metoda może czytać argument, ale nie może go zmieniać,
out: może zmieniać, nie może czytać,
inout: może czytać i zmieniać.

Składniki można zadeklarować jako statyczne, działające na rzecz klasy, nie obiektu, co więcej, posiadają identyczną koncepcję, jak w językach zorientowanych obiektowo, natomiast graficzną reprezentacją jest podkreślenie. 
Krotność w diagramach pozwala na określenie minimalnej i maksymalnej liczby obiektów, jakie można powiązać z daną cechą:
dolna granica..górna granica - przedział od-do
* 1 - dokładnie jeden obiekt
* 0..1 - opcjonalnie jeden obiekt
* 1..* - przynajmniej jeden obiekt
* 1, 3, 5 - konkretne liczby obiektów
* * - dowolna liczba obiektów


Krotność cechy wskazuje na to, jak wiele obiektów można, a ile trzeba w niej zawrzeć. Można ją określać jako ograniczenie dolne oraz górne, lecz oczywiste lub powtarzające się wartości graniczne mogą zostać pominięte, np. zapis 0..* jest skracany do *, natomiast zapis 1..1 do 1. 
W praktyce programowania istotna jest krotność 0, 1 i dowolna, natomiast wartości dyskretne są mniej istotne, jako szczególne przypadki wymienionych trzech. 


Ogólna deklaracja atrybutu wpisanego: 
* [widoczność] nazwa [liczebność] [:typ] [=wartość początkowa]] [właściwość] 
* właściwość changeable - bez ograniczeń,
* addOnly - gdy liczebność jest większa niż jeden, może dodać nowe wartości, jednak raz dodane, nie mogą być zmieniane,
* readOnly, frozen - nie ma możliwości zmiany (jak const w C++),


Ogólna deklaracja operacji:
[widoczność] nazwa [(lista_parametrów)] [: typ_wyniku] [właściwość],
gdzie lista parametrów:
[tryb] nazwa : typ [=wartość_domyślna].


Tryb:
•	in - wejściowy, nie może być modyfikowany,
•	out - wyjściowy, może być modyfikowany,
•	inout - wejściowy, wyjściowy, może być modyfikowany.


Właściwość:
•	leaf - funkcja niepolimorficzna (nie może być nadpisana),
•	isQuerry - funkcja nie zmieniająca obiektu,
•	sequental, guarded, concurent (mają zastosowanie przy operacjach współbieżnych).


Wymienione od najsłabszych:
•	Zależność,
•	Asocjacja,
•	Agregacja częściowa,
•	Agregacja całkowita,
•	Dziedziczenie.

Zależność pomiędzy dwiema klasami informuje, iż jedna z nich, by używać obiektów drugiej klasy, musi posiadać o niej jakieś informacje. Zależność występuje, kiedy zmiana specyfikacji jednej klasy, może powodować konieczność wprowadzania zmiany w innej klasie. Zależności są najczęściej używane do zaprezentowania, iż jedna klasa używa innej jako parametru jakiejś operacji. Obie klasy są zależne od siebie wzajemnie w celu zapewnienia poprawnej pracy.
Zależności są najprostszym, ale i najsłabszym rodzajem relacji łączących klasy. Oznacza to, że zmiana jednej z nich wpływa na drugą, np.
•	<< call >> - operacje w klasie A wywołują operacje w klasie B
•	<< create >> - klasa A tworzy instancje klasy B
•	<< instantiate >> - obiekt A jest instancją klasy B
•	<< use >> - do zaimplementowania klasy A wymagana jest klasa B


Asocjacja reprezentuje czasowe powiązanie pomiędzy obiektami dwóch klas, jednak obiekty powiązane za pomocą asocjacji są od siebie niezależne. Jest używana jako alternatywny, obok atrybutu, a także równorzędny sposób zapisu cech klasy. Asocjacje są silniejszymi relacjami niż zależności wskazującymi, że jeden obiekt jest związany z innym przez pewien okres czasu, jednak czas życia obu obiektów nie jest od siebie zależny: usunięcie jednego nie powoduje usunięcia drugiego.
Klasy asocjacyjne są powiązane z relacją asocjacji i opisują jej właściwości. Mają dostęp do innych obiektów uczestniczących w relacji. Umożliwiają one opisanie nie obiektu, ale samej asocjacji zachodzącej pomiędzy klasami za pomocą atrybutów i operacji.