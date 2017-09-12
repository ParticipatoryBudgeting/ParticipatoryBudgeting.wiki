# Budżet (PB)
* numer edycji budżetu partycypacyjnego.
* ocena budżetu partycypacyjnego przez obywateli
* lokalizacja
* kto był inicjatorem wprowadzenia 
* kwota przeznaczona 
* dlaczego zdecydowano się na wprowadzenie 
* data Utworzenia
* w jaki sposób mieszkańcy podejmowali decyzję?	
* liczba osób biorących udział
* w jaki sposób przeprowadzano ewaluację projektu	
* rekomendacja wprowadzenia budżetu partycypacyjnego
* Typ Procesu Partycypacyjnego. 
* Data Rozpoczęcia
* Data Zakończenia.


# Organizacja (ORG) 
* podmiot odpowiedzialny za implementację budżetu partycypacyjnego. Organizacja może tworzyć wiele budżetów.
* <String>!Nazwa,
* <String>!prefiks – przedrostek domeny
* <html> !Opis,
* <String>!Adres,
* <String>!Telefon,
* <String>!Email,
* <String>Godziny Pracy,
* <String> Strona Zewnętrzna
* Kierownictwo, Nadanie ról administratora Organizacji
* Koordynatorzy Nadanie ról Operatora Lokalizacji
* <html>!Zakres działania , 
* <html>Odnośniki
* <html>Informacje Dodatkowe
* Data Utworzenia wpisu


# Lokalizacja(LOC)
hierarchiczna struktura odwzorowująca  lokalizacje w  których budżet partycypacyjny może być umiejscowiony.

* Lokalizacja Nadrzędna
* Czy można zgłaszać projekty.
* Czy można dodać organizację
* Obrys Lokalizacji
* Położenie Lokalizacji
* Liczba Ludności 
* Powierzchnia
* Dochody Roczne
* Kod terytorialny
* wydatki ogółem
* wydatki inwestycyjne

# Budżet(BP) 
– umiejscowiony w czasie proces budżetu partycypacyjnego lub inicjatywy lokalnej administrowany przez organizację.
# Harmonogram(TIM,EVT)  
przypisanych do niego. TimeLine jest przypisany do Budżetu partycypacyjnego i do Lokalizacji. Budżet może mieć przypisane wiele obiektów Timeline każda powiązana z inną lokalizacją.

Timeline(TIM)  

Event(EVT) 
* Tytuł Wydarzenia
* Opis Wydarzenia
* Data Wydarzenia

# Ankieta (POLL)
– jest przypisana do budżetu. Budżet może mieć wiele wypełnionych ankiet.
* Jakość zgłoszonych projektów
* Jakość przekazywanej informacji na temat projektów.
* Jakość procesu przebiegu budżetu partycypacyjnego.
* Zgodność z założeniami budżetu partycypacyjnego.
* Ocena budżetu partycypacyjnego przez obywateli
* Jakość zgłoszonych projektów
* Jakość przekazywanej informacji na temat projektów.
* Jakość procesu przebiegu budżetu partycypacyjnego.
* Zgodność z założeniami budżetu partycypacyjnego.
* Ocena budżetu partycypacyjnego przez instytucje pozarządowe.

# Projekt(PRO) 
– to zadania zgłoszone do realizacji przez Projektodawców. Projektodawcami mogą być mieszkańcy miast. Projekt jest następnie poddawany pod głosowanie przez ogół mieszkańców w celu wytypowania najlepszych projektów które zostaną zrealizowane przez miasto.

-------projektodawca, operator, administrator-----------
* Lokalizacja Ulica Rejon Ulic (dodatkowo
* Nazwa projektu
* Klasyfikacja propozycji projektu (tematyka)
* Potencjalni odbiorcy propozycji projektu
* Status Projektu (stan realizacji) (enum)
* (String) Krótki opis
* (text) Długi opis
* Data Utworzenia Rekordu.
* (text) Uzasadnienie
* (geoJson)Obrys Znacznik lub linia reprezentująca lokalizację 
* Szerokość Geograficzna
* Długość Geograficzna
* (Liczba zmiennoprzecinkowa) Koszt realizacji po weryfikacji 
* (Liczba zmiennoprzecinkowa) Koszt utrzymania
* (String) Strona Zewnętrzna
* (String) Strona Facebook.
* (String) Link do filmu na You Tube 
* (String) Email do projektodawcy kopiowany podczas tworzenia projektu z Gui lub importowany z pliku.
* (String) Link do folder ze zdjęciami projektu generowany jako generowany jakou {path_to_assets}/{id}
----- projektodawca-----


-----operator, administrator, import z pliku, projektodawca-----
* (Liczba) nr projektu, 
* (Liczba) liczba głosów w preselekcji, 
* (Liczba) liczba głosów, 
* (String) urząd realizujący, 
* (String) wydział realizujący, 
* (text) uwagi miasta do projektu 
* (text) konsultacje z autorem, 
* (text) uwagi mieszkańców do realizacji. 
-------kolumny automatycznie wyznaczane ---------
* Data Modyfikacji Statusu projektu.
* Boolean isAggregated


# Kategoria Projektu(CAT) 
– jest to pewna potrzeba mieszkańców, która jest zaspokajana przez realizację projektu. Kategorie mogą być tworzone na poziomie aplikacji.

# Grupa Docelowa Projektu(TGT) 
– jest to grupa mieszkańców której potrzeba jest zaspokajana przez realizację projektu.
# Role(ROLE)
–definiuje relację między użytkownikiem a lokalizacją oraz rodzaj tej relacji (Operator, Administrator Organizacji)
# Głosujący (VOTER)
– tabela reprezentująca osoby biorące udział w głosowaniu
# Głos(VOTE) 
– definiuje powiązanie między głosującym a Projektem. Głos może być oddany na więcej niż jeden projekt, głos może mieć swoją wagę która jest reprezentowana przez wartość int.
