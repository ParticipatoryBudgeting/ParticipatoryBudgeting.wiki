Załącznik Nr 1 Szczegółowy opis przedmiotu Umowy

Spis treści
Wysoko poziomowy opis aplikacji	3
Słownik	3
1.	Rodzaje Użytkowników Moduł Logowania	3
2.	Rodzaje użytkowników Moduł Budżetu.	4
Opis przypadków użycia.	4
3.	Anonimowy dostęp	4
4.	Utworzenie Konta.	4
5.	Zalogowanie się do aplikacji	4
6.	Zmiana poziomu uprawnień.	5
7.	Utworzenie Organizacji.	5
8.	Dodanie koordynatora procesu.	5
9.	Utworzenie hierarchii Lokalizacji.	6
10.	Utworzenie Budżetu	7
11.	Tworzenie Harmonogramu.	7
12.	Zaimportowanie Projektów	7
13.	Dodawanie i Edytowanie Projektów.	7
14.	Konfigurowanie Aplikacji	7
Użytkownicy	8
Architektura Rozwiązania	8
15.	Lista Aplikacji	8
1)	Moduł budżetu i Moduł autoryzacji	8
2)	Moduł forum	9
16.	Powiązanie Aplikacji	9
17.	Powiązanie z serwisami zewnętrznymi	9
3)	Facebook	9
4)	Twitter	9
Moduł Budżet Partycypacyjny	9
18.	Informacje udostępniane przez moduł.	9
19.	Model danych	11
5)	Definicje	11
6)	Model relacyjny	12
7)	Lista Atrybutów obiektów.	12
20.	Mapa Strony	15
1)	Lista Widokow	15
2)	Drzewo podstron.	16
3)	Opcje menu i uprawnienia	16
21.	Layouty plików danych .	17
22.	Mapowanie plików danych na model aplikacji.	17
23.	Opis funkcjonolności.	17
24.	Konfiguracja środowiska produkcyjnego.	17
1)	Implementacja i wdrożenie modelu danych.	17
2)	Internacjonalizacja Wersje językowe	17
3)	Wizualizacja danych w postaci tabularycznej.	17
4)	Dodanie autoryzacji oraz personalizacji	18
5)	Dodanie panelu zarządzania uprawnieniami	18
6)	Wizualizacja lokalizacji Projektów na planach miast.	18
7)	Implementacja szczegółowego widoku projektu	18
8)	Implementacja modułu Importu danych z plików płaskich(csv) i excel. Zaimportowanie danych do aplikacji. Integracja z google drive. Import danych z google drive.	18
9)	Dodanie widoku statusu projektu	18
10)	Wizualizacja danych ilościowych budżetu partycypacyjnego.	18
11)	Implementacja szczegółowego widoku i edycji miasta (organizacji)	18
12)	Tworzenie oddzielnych schematów baz danych dla organizacji.	18
13)	Implementacja widoku dodawania lokalizacji.	18
14)	Implementacja Harmonogramu	19
15)	Implementacja widoku nadrzędnego miast	19
16)	Integracja forum	19
17)	Integracja z kontem twitter i Facebook.	20
18)	Utworzenie warstwy restful web services do udostępniania danych.	20
19)	Warstwa Restful webservices	20
Moduł Autoryzacji	21
25.	Model danych	21
20)	Model relacyjny	21
21)	Model szczegółowy	22
Wymagania Nie Funkcjonalne	22
Harmonogram	22


# Wysoko poziomowy opis aplikacji 
„My Community” to projekt aplikacji internetowej dla pracowników administracji publicznej, oraz mieszkańców miast wsi oraz innych małych społeczności. Funkcją tej aplikacji będzie wspieranie współpracy pracowników administracji oraz mieszkańców w celu realizacji wspólnej misji poprawiania warunków życia społeczeństwa. Cel ten będzie zrealizowany poprzez wspieranie procesy „Budżetu Partycypacyjnego” oraz „Inicjatywy lokalnej”
Pierwsza faza projektu opisywana w tym dokumencie polegać będzie na zgromadzeniu informacji publicznych dotyczących kolejnych edycji budżetu partycypacyjnego w różnych miastach oraz stworzenie aplikacji internetowej która pozwoli na przechowywanie, przeglądanie i uzupełnianie tych danych w ustrukturalizowanej i przejrzystej formie. 
Celem projektu jest utworzenie portalu internetowego za pośrednictwem którego użytkownicy będą mogli przeglądać i edytować dane dotyczące budżetu partycypacyjnego. Projekt przewiduje różne zakresy dostępu do danych. Użytkownicy anonimowi będą mogli uzyskać dostęp do wizualizacji danych, zarejestrowane instytucje będą miały dostęp do danych przez api, użytkownicy o większych uprawnieniach będą mieli możliwość modyfikowania i dodawania danych.
W skład aplikacji będą wchodzić trzy moduły.
Moduł Forum
Aplikacja główna wraz z Modułem Autoryzacji

# Słownik
Forum – jest to instancja aplikacji Discourse zainstalowana w ramach rozwiązania
Moduł Budżetu – główny aplikacja rozwiązania pozwalająca na zarządzanie Budżetami Projektami Słownikami Harmonogramami , ankietami.
Moduł Autoryzacji– jest to dostawca usługi logowania oauth2. Zawiera 2 poziomy użytkownika Użytkownik i Administrator. Użytkownicy mogą zakładać konta w aplikacji ale nie mają wpływu na przydzielane im role i uprawnienia do aplikacji. Po zarejestrowaniu w aplikacji zostaje mu przypisana domyślna rola „Zwykły”
Harmonogram (TimeLine) – Jest to Lista Zdarzeń (Event) powiązanych z obiektem Budżet oraz Lokalizacją. Lokalizacja może mieć jeden Harmonogram w ramach Budżetu. Natomiast Budżet może mieć wiele hoarmonogramów każdy przypisany do innej lokalizacji. 

## Rodzaje Użytkowników Moduł Logowania
Użytkownik – Po zarejestrowaniu zostaje domyślnie przypisana Rola „Zwykły” dająca podstawowy dostęp do Forum i Modułu Budżetu.
Administrator – Administrator ma uprawnienia do przydzielania ról do aplikacji.
## Rodzaje użytkowników Moduł Budżetu.
Przewidziane są  5 rodzaje użytkowników aplikacji. Kolejne role posiadają wszystkie uprawnienia roli poprzedniej.
Anonimowy – jest to użytkownik który łączy się z aplikacją bez konieczności utworzenia konta z aplikacją. Użytkownik taki może przeglądać dane aplikacji ale nie może modyfikować ich. 
Zwykły – Użytkownik może logować się i dodawać wpisy do forum. Użytkownik ma także uprawnienia do wypełniania ankiet i dokonywania oceny poszczególnych etapów (Event) budżetu.
Jeżeli użytkownik posiada konto Twitter lub Facebook i jego konto jest powiązane z jedną z tych aplikacji może używać social buttons do udostępniania informacji o projektach na swojej ścianie.
Projektodawca – Użytkownik może dodawać i edytować swoje projekty.
Operator – operator jest powiązany z lokalizacją i ma prawa do edycji tej Lokalizacji i powiązanych z nią projektów. Operator może Tworzyć Harmonogram powiązany z lokalizacją
Administrator Procesu – Jest właścicielem Organizacji oraz powiązanej z nią Hierarchii Lokalizacji. Administrator Procesu tworzy i Konfiguruje informacje na temat organizacji, tworzy i zarządza Hierarchią Lokalizacji, Przypisuje Operatorów do Lokalizacji, Tworzy Harmonogramy.
Administrator Aplikacji – osoba odpowiedzialna za konfigurację aplikacji. Ma uprawnienia do zmieniania end pointów, Konfigurowania emaila aplikacji, konfiguracji połączeń do baz danych, dodawanie wersji językowych.
Wszystkie powyższe role są zarządzane z poziomu Modułu Logowania.

# Użytkownicy
# Architektura Rozwiązania
## Lista Aplikacji
### Moduł budżetu i Moduł autoryzacji

# Funkcjonalności związane z autoryzacją.
Przeznaczeniem modułu autoryzacji jest zapewnienie jednolitej autoryzacji wszystkich aplikacji wchodzących w skład rozwiązania. Aplikacja ta będzie umożliwiała rejestrację z wykorzystaniem konta Facebook i twitter a następnie będzie udostępniała usługę autoryzacji innym aplikacjom wchodzącym w skład rozwiązania w oparciu o standard OAuth2 http://oauth.net/2/
Aplikacja powinna zapewniać możliwość:
* Zarządzenie kontami użytkowników dodawanie i edytowanie (crud)
* Crud Dodawanie Edytowanie Usuwanie ról
* Dodawanie nowych aplikacji które mogą być autoryzowane.
* Warstwa web services za pomocą której można zarządzać wszystkimi operacjami.
* Warstwa widoków za pomocą której można zarządzać wszystkimi operacjami.
* Możliwość autoryzacji w serwisach Twitter i Facebook.
* Możliwość wprowadzania zabezpieczeń aplikacji i ograniczenia dostępności do stron na podstawie dostępnych ról
1. Ilość ról powinna być nie ograniczona edytowalna z poziomu interfejsu użytkownika.
1. Dostęp do poszczególnych podstron powinien być edytowalny z poziomu interfejsu użytkownika
1. Przypisanie użytkowników do ról powinno być edytowalne z poziomu interfejsu użytkownika.
Zadaniem modułu autoryzacji jest umożliwienie tworzenia użytkowników rejestrowania aplikacji i przypisywania uprawnień do aplikacji na podstawie ról.
Użytkownik – zarejestrowany w aplikacji użytkownik który może autoryzować się za pośrednictwem serwisu.
Aplikacja – obiekt reprezentujący zewnętrzną aplikację która może autoryzować uzytkownikow za pośrednictwem serwisu.
Rola – Lista nazw ról przypisanych do aplikacji.
Uprawnienie – definiuje relację pomiędzy Użytkownikiem a Aplikacją przypisując użytkownikowi pewną rolę z listy dostępnych Roli dla aplikacji. Uprawnienie Łączy w sobie Aplikację Rolę i użytkownika. Nie może być dwóch takich samych kombinacji Aplikacja Użytkownik Rola. To znaczy że użytkownik nie może mieć przypisanej tej samej roli do aplikacji więcej niż jeden raz. Natomiast użytkownik może mieć przypisane do aplikacji więcej niż jedna rola.
Moduł logowania może rejestrować i autoryzować użytkowników za pomocą Facebook, Twitter

### # Moduł forum
Jest to implementacja forum w oparciu o Aplikację Discourse. Do aplikacji można zalogować się poprzez Moduł Autoryzacji.

## # Powiązanie Aplikacji
Moduł autoryzacji jest wykorzystywany do autoryzowania Dwóch pozostałych modułów Forum i Budżetu zgodnie ze specyfikacją oauth2.
Moduł Budżetu udostępnia kanał feed rss. Każde utworzenie Projektu z poziomu interfejsu użytkownika powoduje wygenerowanie nowego wpisu w kanale rss. Wpis zawiera Nazwę projektu Krótki opis projektu, Oraz adres url projektu. Kanał feed może być czytany przez czytniki kanałó rss. Kanał rss jest wykorzystywany także przez Forum. Forum na podstawie wpisów w kanale rss będzie tworzyć oddzielne wątki dla każdego wpisu z kanału rss. Wątki te będą następnie osadzone w widoku szczegółowym projektu przez wykorzystanie wbudowanej funkcjonalności Discourse.
Każdy projekt utworzony z poziomu interfejsu użytkownika posiada podpięty wątek na forum Discourse poprzez wykorzystnie wbudowanej funkcjonalności Discourse.
W aplikacji autoryzacji można w szybki sposób zarejestrować i zautoryzować za pomocą Facebook.
Powiązanie z serwisami zewnętrznymi
Widoki projektów mają przypisane przyciski do głosowania popularnych serwisów spółecznościowych Facebook, Twitter.
Dodatkowo moduł autoryzacji może rejestrować i autoryzować użytkowników na podstawie konta Facebook, Twitter.
* Facebook
* Twitter
# Moduł Budżet Partycypacyjny
Moduł budżetu stanowi główny moduł aplikacji. Elementami modelu tego modułu jest
Informacje udostępniane przez moduł.
Informacje na temat projektów zgłoszonych w ramach budżetu partycypacyjnego.
1. rok, 
1. nr projektu, 
1. nazwa projektu, 
1. autor, 
1. nr PESEL autora, 
1. rejon, 
1. koordynaty geograficzne, 
1. tematyka (w razie czego służę listą z dwustopniowym podziałem na 49 kategorii), 
1. koszty wg autora, 
1. uwagi mieszkańców, 
1. liczba głosów w preselekcji, 
1. dopuszczenie do weryfikacji, 
1. stan weryfikacji, 
1. uwagi miasta, 
1. konsultacje z autorem,
1. koszty po weryfikacji, 
1. czy wycofano, 
1. liczba głosów, 
1. do realizacji, 
1. urząd realizujący, 
1. wydział realizujący,
1. stan realizacji, 
1. data zakończenia realizacji, 
1. uwagi mieszkańców do realizacji. 

Inne informacje na temat budżetu partycypacyjnego oraz Lokalizacji w której budżet odbywa się.
1. Liczba Kart do głosowania
*  Karty interaktywne
*  Karty papierowe
*  Data
*  Lokalizacja
1. Liczba osób głosujących w budżecie partycypacyjnym
1. W podziale na miasta dzielnice i rejony 
*  Wiek
*  Płeć
1.  Liczba mieszkańców dzielnic
1. Projekty jakościowo
1. Lokalizacja
1. Krótki opis projektu
1. Nazwa projektu
1. Klasyfikacja propozycji projektu
1. Potencjalni odbiorcy propozycji projektu
1. Projekty ilościowo Liczba projektów, Koszt wdrożenia projektów, Koszt utrzymania projektów
1. W podziale na miasta dzielnice i rejony
1. W podziale na termin zgłoszenia data, Faza zgłoszenia projektu
1. Liczba projektów zgłoszonych odrzuconych zakwalifikowanych wygranych.
1. Budżet partycypacyjny.
1. Liczba osób biorących udział
1. W podziale na miasta
1. Czas
1. Numer edycji budżetu partycypacyjnego.
1. Całkowity budżet przeznaczony na ten cel
1. Ocena budżetu partycypacyjnego przez obywateli
1. Jakość zgłoszonych projektów
1. Jakość przekazywanej informacji na temat projektów.
1. Jakość procesu przebiegu budżetu partycypacyjnego.
1. Zgodność z założeniami budżetu partycypacyjnego.
1. Ocena budżetu partycypacyjnego przez instytucje pozarządowe.
1. Harmonogram budżetu partycypacyjnego.
1. Następujące po sobie kolejne wydarzenia. Preferowane wykorzystanie modułu Alfresco Activity.

Informacja na temat Gminy miasta. Ocena Budżetu partycypacyjnego.
* NAZWA GMINY	
* KTO BYŁ INICJATOREM WPROWADZENIA BUDŻETU PARTYCYPAYCJNEGO	
* KWOTA PRZEZNACZONA NA BUDŻET PARTYCYPACYJNY (% BUDŻETU)	
* DLACZEGO ZDECYDOWANO SIĘ NA WPROWADZENIE BUDŻETU PARTYCYPACYJNEGO?	
* Z JAKIM WYPRZEDZENIEM ZACZĘTO PRZYGOTOWYWAĆ BUDŻET PARTYCYPACYJNY?	
* W JAKI SPOSÓB MIESZKAŃCY PODEJMOWALI DECYZJĘ?	
* ILE OSÓB WZIĘŁO UDZIAŁ W PROJEKCIE?	
* JAKIE PROJEKTY WYBRALI MIESZKAŃCY W RAMACH BUDŻETU PARTYCYPACYJENGO?
* W JAKI SPOSÓB PRZEPROWADZANO EWALUACJĘ PROJEKTU? WYPOWIEDŹ PREZYDENTA/ REKOMENDACJA WPROWADZENIA BUDŻETU PARTYCYPACYJENGO


# Model danych
## Definicje
Organizacja (ORG) – podmiot odpowiedzialny za implementację budżetu partycypacyjnego. Organizacja może tworzyć wiele budżetów.
Lokalizacja(LOC) – hierarchiczna struktura odwzorowująca  lokalizacje w  których budżet partycypacyjny może być umiejscowiony.
Budżet(BP) – umiejscowiony w czasie proces budżetu partycypacyjnego lub inicjatywy lokalnej administrowany przez organizację.
Harmonogram(TIM,EVT) – składa się z obiektu Timeline(TIM) i obiektów Event(EVT) przypisanych do niego. TimeLine jest przypisany do Budżetu partycypacyjnego i do Lokalizacji. Budżet może mieć przypisane wiele obiektów Timeline każda powiązana z inną lokalizacją.
Ankieta – jest przypisana do budżetu. Budżet może mieć wiele wypełnionych ankiet.
Projekt(PRO) – to zadania zgłoszone do realizacji przez Projektodawców. Projektodawcami mogą być mieszkańcy miast. Projekt jest następnie poddawany pod głosowanie przez ogół mieszkańców w celu wytypowania najlepszych projektów które zostaną zrealizowane przez miasto.
Kategoria Projektu(CAT) – jest to pewna potrzeba mieszkańców, która jest zaspokajana przez realizację projektu. Kategorie mogą być tworzone na poziomie aplikacji.
Grupa Docelowa Projektu(TGT) – jest to grupa mieszkańców której potrzeba jest zaspokajana przez realizację projektu.
Powyższe dwa słowniki przypisane są do Organizacji i powinny być dostępne do edycji i dodawania nowych wpisów na poziomie organizacji.
Status Projektu(zaimplementowany jako typ wyliczeniowy w obiekcie Project) – projekt w trakcie trwania budżetu przechodzi przez różne fazy cyklu życia projektu. Przykładowe wartości to Zgłoszony, Zarejestrowany, Zweryfikowany Pozytywnie, Zweryfikowany Negatywnie, Zakwalifikowany do realizacji, Odrzucony, Zrealizowany. Statusy Projektów są takie same dla wszystkich lokalizacji i organizacji.
Użytkownik (USR)– to osoba która wykonuje operacje w aplikacji wymagające logowania. Istnieje kilka dostępnych ról wykorzystywanych w aplikacji. Jeżeli Użytkownik ma rolę Administrator Procesu to jest przypisany do Lokalizacji która jest Korzeniem organizacji i ma wgląd we wszystkie dane organizacji. Jeżeli użytkownik ma rolę Operator to jest przypisany do jednej lub kilku lokalizacji w obrębie organizacji. Jeżeli użytkownik ma rolę Zwykły to nie jest przypisany do żadnej lokalizacji.
Role(ROLE)–definiuje relację między użytkownikiem a lokalizacją oraz rodzaj tej relacji (Operator, Administrator Organizacji)
Głosujący (VOTER)– tabela reprezentująca osoby biorące udział w głosowaniu
Głos(VOTE) – definiuje powiązanie między głosującym a Projektem. Głos może być oddany na więcej niż jeden projekt, głos może mieć swoją wagę która jest reprezentowana przez wartość int.

# Model relacyjny


## Lista Atrybutów obiektów.
Poniższa tabela zawiera wyłączenie atrybuty obiektów. Klucze obce wynikające z modelu relacyjnego powinny zostać dodane oddzielnie. Każda tabela powinna zawierać kolumny techniczne ()Data Utworzenia rekordu, ()Data Modyfikacji rekordu i jeżeli to możliwe login użytkownika który jako ostatni dokonał modyfikacji.
Event
(EVT)


Tytuł Wydarzenia
Opis Wydarzenia
Data Wydarzenia
TimeTable
(TIM)
Id
BudgetId
LoctionId



Poll
(POLL)


Jakość zgłoszonych projektów
Jakość przekazywanej informacji na temat projektów.
Jakość procesu przebiegu budżetu partycypacyjnego.
Zgodność z założeniami budżetu partycypacyjnego.
Ocena budżetu partycypacyjnego przez obywateli
Jakość zgłoszonych projektów
Jakość przekazywanej informacji na temat projektów.
Jakość procesu przebiegu budżetu partycypacyjnego.
Zgodność z założeniami budżetu partycypacyjnego.
Ocena budżetu partycypacyjnego przez instytucje pozarządowe.


Budget
(BP)






creationDate




type
startDate
endDate
numer edycji budżetu partycypacyjnego.
ocena budżetu partycypacyjnego przez obywateli
lokalizacja
kto był inicjatorem wprowadzenia 
kwota przeznaczona 
dlaczego zdecydowano się na wprowadzenie 
data Utworzenia
w jaki sposób mieszkańcy podejmowali decyzję?	
liczba osób biorących udział
w jaki sposób przeprowadzano ewaluację projektu	
rekomendacja wprowadzenia budżetu partycypacyjnego
Typ Procesu Partycypacyjnego. 
Data Rozpoczęcia
Data Zakończenia.
Organization
(ORG)


<String>!Nazwa,
<String>!prefiks – przedrostek domeny
<html> !Opis,
<String>!Adres,
<String>!Telefon,
<String>!Email,
<String>Godziny Pracy,
<String> Strona Zewnętrzna
Kierownictwo, Nadanie ról administratora Organizacji
Koordynatorzy Nadanie ról Operatora Lokalizacji
<html>!Zakres działania , 
<html>Odnośniki
<html>Informacje Dodatkowe
Data Utworzenia wpisu
Project
(PRO)

location <String>
name <String>
classification<Classification>
targetGroup <Group>
status <>
shortDescription <String>
longDescription< >
creationDate <Date>
justification < >
contour <String>
longitude
latitude
implementationCost
upkeepYearlyCost
externalWebsite
externalFacebook
externalMovie
externalEmail

imagesPath





projectNumber
preselectionVotesNo
selectionVotesNo
office
department
officialComment
authorComment
residentsComment

statusModificationDate
isAggregated
-------projektodawca, operator, administrator-----------
Lokalizacja Ulica Rejon Ulic (dodatkowo
Nazwa projektu
Klasyfikacja propozycji projektu (tematyka)
Potencjalni odbiorcy propozycji projektu
Status Projektu (stan realizacji) (enum)
(String) Krótki opis
(text) Długi opis
Data Utworzenia Rekordu.
(text) Uzasadnienie
(geoJson)Obrys Znacznik lub linia reprezentująca lokalizację 
Szerokość Geograficzna
Długość Geograficzna
(Liczba zmiennoprzecinkowa) Koszt realizacji po weryfikacji 
(Liczba zmiennoprzecinkowa) Koszt utrzymania
(String) Strona Zewnętrzna
(String) Strona Facebook.
(String) Link do filmu na You Tube 
(String) Email do projektodawcy kopiowany podczas tworzenia projektu z Gui lub importowany z pliku.
(String) Link do folder ze zdjęciami projektu generowany jako generowany jakou {path_to_assets}/{id}
----- projektodawca-----


-----operator, administrator, import z pliku, projektodawca-----
(Liczba) nr projektu, 
(Liczba) liczba głosów w preselekcji, 
(Liczba) liczba głosów, 
(String) urząd realizujący, 
(String) wydział realizujący, 
(text) uwagi miasta do projektu 
(text) konsultacje z autorem, 
(text) uwagi mieszkańców do realizacji. 
-------kolumny automatycznie wyznaczane ---------
Data Modyfikacji Statusu projektu.
Boolean isAggregated


Location
(LOC)

acceptProject
acceptOrganization
Lokalizacja Nadrzędna
Czy można zgłaszać projekty.
Czy można dodać organizację
Obrys Lokalizacji
Położenie Lokalizacji
Liczba Ludności 
Powierzchnia
Dochody Roczne
Kod terytorialny
wydatki ogółem
wydatki inwestycyjne
Role
(ROLE)




TargetGroup
(TGT)


Identyfikator
Wartość
Category
(CAT)


Identyfikator
Wartość
Vote
(VOTE)





isAggregated
Status głosu (1-ważny, 0-nieważny)
Typ głosu (papierowy, elektroniczny)
Czy głos został podpisany (1-prawda,0-fałsz)
Waga głosu 
Data Oddania głosu
Czy jest zagregowany?
Voter
(VOTER)
ID
PESEL
VALID_PESEL
FOREIGNER
EMAIL
PHONENO
FIRSTNAME
LASTNAME
STREET
HOUSENO
FLATNO
POSTCODE
CITY
PARENTNAME
PARENTADDRESS
PARENTCHILDNAME
PARENTCHILDADDRESS
CREATED
IP
BIRTHDATE
AGE
SEX
Identyfikator Głosującego
Pesel
Walidator Pesel (1-prawda, 0-fałsz)
Czy obcokrajowiec (1-prawda, 0-falsz)
Email
Numer telefonu
Imię
Nazwisko
Ulica
Numer domu
Numer mieszkania
Kod pocztowy
Miejscowość
Imię i Nazwisko opiekuna (jeżeli  nieletni)	
Adres opiekuna (jeżeli głosujący to nieletni)
Imię i Nazwisko dziecka
Adres dziecka
Data utworzenia wpisu
Adres IP wpisu
Data urodzenia
Wiek
Płeć
User
(USR)
Name
Surname
Email
Role
authorId


Imie
Nazwisko
Adres Email
Role w aplikacji. 
(String) nr PESEL autora



Mapa Strony
Lista Widokow
<Widok_Nadrzędny_Miast>


<Tworzenie_Organizacji>


<Widok_Organizacji>


<Kategorie_Projektów>


<Grupy_Docelowe>


<Edycja_Lokalizacji>


<Harmonogram_Edycja>


<Harmonogram>


<Mapa_full>
Strona  prezentująca lokalizacje projektów.

Hierarchia Lokalizacji – Strona prezentująca informację na temat bieżącej lokalizacji, oraz mapę wraz z obrysem bieżącej lokalizacji oraz obrysem lokalizacji podrzędnych. Strona może być do nawigowania pomiędzy lokalizacjami w drzewie lokalizacji. Do lokalizacji podrzędnej można przejść wybierająć pozycję z listy lokalizacji wyświetlanej z lewej strony mapy lub obrys lokalizacji na mapie. Do lokalizacji nadrzędnej można powrócić klikając lokalizację nadrzędną wyświetlaną jako pierwsza pozycja w liście lokalizcji wyświetlanej po lewej stronie lub klikając nazwę lokalizacji nadrzędnej w breadcrumb wyświetlanego pod mapą. Jeżeli do aktualnie wyświetlanej lokalizacji mogą być przypisane projekty, na mapie prezentowane są znaczniki reprezentujące lokalizacje projektów w aktualnie wybranym roku.


<Mapa_Descripion>


<Tworzenie_Projektu>


<Szczegółowy Widok Projektu>


<Projekt Dane Tabularyczne>


<Projekt Tabela Przestawna>


<Import Danych (krok 1)>


<Import Danych (krok 2)>


<Widok Budżetu_Tworzenie>


<Widok Budżetu>


<User_Account>


<User_Account_Edycja>


<Login Page>


<Create Account>


<Recover username>


<Recover password>


<Reset password>


<Widok Statusu Projektu>



# Drzewo podstron.

Opcje menu i uprawnienia
Menu jest widoczne w nagłówku każdej ze stron.
Menu ma tą samą strukturę dla każdej strony może natomiast różnić się w zależności od aktualnie wyświetlanej lokalizacji i lub roli zalogowanego użytkownika.
Kolejność oraz zakres wyświetlanych opcji menu w zależności od roli definiuje poniższa tabela.




## Widoczność opcji menu dla roli.


Nazwa
Widok docelowy
Anonimowy
Projekto dawca
Operator
Administrator
Atrybuty Lokalizacji
Zarządzaj organizacją
<Widok_Organizacja>
N
N
N
Y


Kategorie Projektów
<Kategorie_Projektów>
N
N
N
Y


Grupy Docelowe
<Grupy_Docelowe>
N
N
N
Y


Edytuj Lokalizację
<Edycja_Lokalizacji>
N
N
Y
przypisany do lokalizacji
Y
lokalizacje w obrębie organizacji


Import Danych
<Import Danych (krok 1)>
N
N
Y
przypisany do lokalizacji


Y
lokalizacje w obrębie organizacji


Podsumowanie Budżetu
<Widok_Budżetu>
Y
Y
Y
Y


Harmonogram
<Harmonogram>
Y
Y
Y
Y


Lista Projektów
<Projekt Dane Tabularyczne>
Y
Y
Y
Y


Tabela Przestawna
<Projekt Tabela Przestawna>
Y
Y
Y
Y


Projekty na Mapie
<Mapa_full>
Y
Y
Y
Y


Dodaj Projekt
<Tworzenie_Projektu>
N
Y
Y
Y
Accept
Project = true


Dodaj Organizację
<Tworzenie_ Organizacji>
N
N
N
Y
Accept
Organization = true
Moje Konto
<User_Account>
N
Y
Y
Y


Powyższa tabela definiuje także uprawnienia do Widoków.

Layouty plików danych .
Nie ma zdefiniowanego jednego pliku danych. Pliki mogą różnić się między sobą zarówno ilością jaki i kolejnością kolumn.
Wszystkie pliki csv powinny być plikami tekstowymi. Kolejne kolumny w plikach są rozdzielone znakiem {|}
Kolejne wiersze powinny być rozdzielone znakiem nowej linii format windows {\r\n}
Mapowanie plików danych na model aplikacji.
Pliki będą mapowane do obiektów danych przez zdefiniowania mapowania miedzy kolumną a atrybutem obiektu z poziomu interfejsu użytkownika. Brakujące wartości są uzupełniane wartością null. Wartości niepoprawne (niezgodne z formatem danych) będą zastępowane wartością null.
Konfiguracja środowiska produkcyjnego. 
 

# Opis funkcjonolności.
Formularze
Oprogramowanie udostępnia różne formularze do edytowania danych aplikacji. Formularze mogą zawierać pala do edycji różnych typów danych. Aplikacja zawiera komponenty jQuery które wzbogacają pola formularza o możliwość edycji konkretnych typów. Tabela poniżej zawiera mapowanie typów danych na wtyczkę służącą do edycji danego typu danych.
Typ danych w bazie
Typ Danych
Typ Formularza
Nazwa Wtyczki
źródło
String
String
Input type=”text”




Text
Text
Textarea




Text
Html
Textarea
ckeditor
http://ckeditor.com/demo
Date
Date
Input type=”text”
Date Picker
http://jqueryui.com/datepicker/
Text /xml
KML
Textarea
Map Editor
http://geojson.io/
Text
geoJson
Textarea
Map Editor
http://geojson.io/
String
Color
Input type=”Text”
Color Picker
https://github.com/Belelros/jQuery-ColorPicker
String
Label
Input type=”text”
Icon Picker
http://victor-valencia.github.io/bootstrap-iconpicker/
Object
Budget
Select
Drop Down
{type} {dateFrom} {dateTo}
Object
Project
Select
Drop Down
{name}


Category
Select
checkbox
{name}


TargetGroup
select
checkbox
{name}


Szablon Dla widoków i kontekst aplikacji. <Template_Organizacja> <Template_Organizacja_Lokalizacja_Budżet>



Internacjonalizacja Wersje językowe
Internacjonalizacja. Oprogramowanie powinno obsługiwać język Polski Angielski i Hiszpanski z możliwością łatwego przełączania języków oraz z możliwością dodawania nowych języków.
Sposób wykonywania powyższych czynności zostanie opisany w dokumentacji.

# Wizualizacja danych w postaci tabularycznej.
<Projekt Dane Tabularyczne>
Dodanie autoryzacji oraz personalizacji  
Tworzenie Konta, Autoryzacja, Rejestracja , Logowanie , reset hasła.
<User_Account><User_Account_edycja><Login Page><Create Account><Recover Username><Recover Password><Reset Password>
Dodanie panelu zarządzania uprawnieniami
<Hostapp>
Wizualizacja lokalizacji Projektów na planach miast.
<Mapa_full><Mapa_description>
Wizualizacja lokalizacji Projektów na planach miast.

# Implementacja szczegółowego widoku projektu
<Szczegolowy Widok Projektu>
Implementacja modułu Importu danych z plików płaskich(csv) i excel. Zaimportowanie danych do aplikacji. Integracja z google drive. Import danych z google drive.
<Import Danych (krok 1)><Import Danych (krok 2)> 
(wzorowany na imporcie danych w MailChimp)
Zapewnienie mechanizmu importowania plików excel oraz flat files z poziomu interfejsu użytkownika z możliwością mapowania kolumn z pliku do poszczególnych pól obiektów.
Integracja z google drive. Import danych z google drive.
Implementacja modułu Importu danych z plików płaskich i excel. Zaimportowanie danych do aplikacji.
(jak w Mail Chimp)

Dodanie widoku statusu projektu
<Widok Statusu Projektu>
Widok prezentujący informacje na temat projektu w prostej formie.

Wizualizacja danych ilościowych budżetu partycypacyjnego.
<Widok Budzetu_Tworzenie><Widok Budzetu><Projekt Tabela Przestawna>
Wizualizacja danych ilościowych budżetu partycypacyjnego

Implementacja szczegółowego widoku i edycji miasta (organizacji)
<Tworzenie_Organizacji><Widok_Organizacja><Kategorie_Projektow> <Grupy_Docelowe>
Tworzenie oddzielnych schematów baz danych dla organizacji.

Implementacja widoku dodawania lokalizacji.
<Edycja Lokalizacji>
Imortowanie publicznego api udostępniającego obrysy.
Obrysy gminy powiatu i województwa:
http://api.mojepanstwo.pl/dane/gminy/1/geojson
http://api.mojepanstwo.pl/dane/powiaty/1/geojson
http://api.mojepanstwo.pl/dane/wojewodztwa/1/geojson

Informacje na temat gminy powiatu i województwa pod adresem:
http://api.mojepanstwo.pl/dane/gminy/1
http://api.mojepanstwo.pl/dane/powiaty/1
http://api.mojepanstwo.pl/dane/wojewodztwa/1

Implementacja Harmonogramu
<Harmonogram><Harmonogram_edycja>
Implementacja widoku nadrzędnego miast
<Strona_Główna>
Strona główna aplikacji jest napisana w statycznym html i javascript. Celem strony jest dostarczenie informacji o projekcie. Na stronie umieszczony jest kod który łączy się z główną aplikacją i wyświetla aktualne zagregowane informacje na temat aplikacji.
Sumaryczna liczba zarejestrowanych organizacji.
Sumaryczna liczba zarejestrowanych Budżetów partycypacyjnych.
Sumaryczna liczba projektów zgłoszonych w aplikacji.
Strona prezentuje także mapę z zaznaczonymi Lokalizacjami zarejestrowanych lokalizacji. Po kliknięciu myszką w jedną z lokalizacji użytkownik zostanie przeniesiony do adresu tej organizacji.
{organizacja}.budzet-partycypacyjny.pl

Integracja forum 
<Szczegolowy Widok Projektu>
Integracja z forum polegająca na zapewnienie mechanizmu automatycznego tworzenia wątku na forum Discourse dla każdego utworzonego projektu i udostępnianie tego wątku na szczegółowym widoku projektu. 
Dodanie autoryzacji oraz personalizacji
Integracja z kontem twitter i Facebook.
Logowanie
Udostępnianie projektu na tablicy
Możliwość oddania głosu na projekt poprzez polubienie go na facebooku.
Importowanie twittów na stronę.
Dodanie widoku statusu projektu

•	Autoryzacja forum poprzez główną aplikację.
•	Tworzenie automatyczne wątku do każdego nowo utworzonego projektu.
•	Osadzenie utworzonego projektu w widoku projektu.
Integracja z kontem twitter i Facebook.
 <Szczegółowy Widok Projektu>
•	Autoryzacja kontem Facebook , Twitter
•	Udostępnianie projektu na Facebook, twitter przyciski społecznościowe.


Utworzenie warstwy restful web services do udostępniania danych i eksport danych


Restful web services json
Import web service
Eksport csv
Import csv
TimeTable
(TIM)
Event
(EVT)
N
N
Y 
N
Poll
(POLL)
N
N
Y
Y
Budget
(BP,TGT,CAT)
Y (r)
Y(google drive)
Y
Y
Organization
(ORG)
Y (r)
Y (google drive)
Y
Y
Project
(PRO)
Y (r)
Y(google drive)
Y
Y
Location
(LOC)
Y (r)
Y (epanstwo, google drive)
Y
Y
Role
(ROLE)
Y (crud)
Y
Y
Y
TargetGroup
(TGT)
N
N
N
N
Category
(CAT)
N
N
N
N
Vote
(VOTE)
N
N
Y
Y
Voter
(VOTER)
N
N
Y
Y
User
(USR)
Y (crud)
Y
Y
Y
(crud) –create read update delete
(r) -read
Warstwa Restful webservices
Oferent zobowiązany będzie zapewnić dostęp do danych zgromadzonych w usłudze lub aplikacji w sposób umożliwiający ich ponowne wykorzystywanie, w tym do odczytu maszynowego.
W celu udostępniania danych utworzona zostanie warstwa restful webservices do udostępniania danych.

Budget
Endpoint: {organization_prefix}.budzet-partycypacyjny.pl/data/{year}/budget
Lista wszystkich przeprowadzonych budżetów dla danej organizacji w danym roku w formacie json.

Endpoint: {organization_prefix}.budzet-partycypacyjny.pl/data/{year}/budget/{id}
Informacje na temat budżetu partycypacyjnego o podanym id dla wybranej organizacji w danym roku.

Project
Endpoint : {organization_prefix}.budzet-partycypacyjny.pl/data/{year}/budget/{id}/project
Lista wszystkich projektów zgłoszonych w ramach wybranego budżetu partycypacyjnego

Endpoint : {organization_prefix}.budzet-partycypacyjny.pl/data/{year}/budget/{id}/project/{number}
Informacje na temat wybranego projektu.

Poll
Endpoint : {organization_prefix}.budzet-partycypacyjny.pl/data/{year}/budget/{id}/poll
Lista wszystkich ankiet zgłoszonych w ramach wybranego budżetu partycypacyjnego

Endpoint : {organization_prefix}.budzet-partycypacyjny.pl/data/{year}/budget/{id}/poll/{id}
Informacje na temat wybranej ankiety.

Organization 
Endpoint:{organization_prefix}.budzet-partycypacyjny.pl/data/organization/all
Lista wszystkich organizacji wraz z współrzędnymi organizacji rozumianymi jako współrzędne głównej lokalizacji. 
Nazwa organizacji
url organizacji
współrzędne organizacji
Liczba zarejestrowanych budżetów

Endpoint:{organization_prefix}.budzet-partycypacyjny.pl/data/organization/warszawa
Informacje na temat wybranej lokalizacji.

Location
Endpoint:  budzet-partycypacyjny.pl/data/location/{id}
Informacje na temat wybranej lokalizacji

Makiety interfejsów użytkownika.
 
Makiety interfejsów użytkownika zostały przygotowane w programie Pencil



 
            
Ankiety
Aplikacja umożliwi tworzenia ankiet które będą mogły być później prezentowane użytkownikom docelowym w systemie. Ankiety powinny udostępniać możliwość tworzenia pytań i odpowiedzi w formie pól wyboru checkbox list a także suwaków. 
Aplikacja powinna umożliwić gromadzenie odpowiedzi z ankiet.

Moduł Autoryzacji
Celem modułu autoryzacji jest zapewnienie logowania Single Sign On do aplikacji współpracujących z systemem (forum Discourse) oraz do aplikacji głównej.
Moduł będzie udostępniał api programistyczne w postaci zestawu web serwisów do zarządzania użytkownikami i rolami w aplikacji.
Moduł będzie udostępniał graficzny interfejs użytkownika do edycji ról.
Moduł zostanie zaimplementowany w oparciu o projekt https://github.com/doorkeeper-gem/doorkeeper 
Wymagania Nie Funkcjonalne
Jeżeli do stworzenia oprogramowania zostaną wykorzystane komponenty, do których prawa autorskie przysługują osobom trzecim oferent zobowiązany będzie udostępnić te komponenty na otwartej licencji zezwalającej na korzystanie z oprogramowania lub wskazać miejsce, w którym komponenty te są dostępne na otwartej licencji. Informacje o licencjach zostaną zachowane w kodzie źródłowym usługi lub aplikacji.
Musi istnieć możliwość udostępnienia oprogramowania na licencji open source
Zostaną przygotowane restful web services zwracające informacje w formacie json do każdego obiektu stworzonego w ramach zadania.
Konieczne jest zapewnienie dostępności dla osób niepełnosprawnych materiałów i technologii używanych w ramach realizacji zadania publicznego, zgodnie z wymaganiami WCAG 2.0 na poziomie AA.
Preferowaną technologią dostępu do danych geolokacyjnych są mapy google.
Update zakresu danych wyświetlanych w widokach zrealizowany zostanie w technologii ajax z wykorzystanie angular i backbone  i jquery w szczególności :
gdy nastąpi zmiana kontekstu aplikacji na przykład przez zmianę aktywnego budżetu lub aktywnej lokalizacji dane związane z aktualną lokalizacją i aktualnym budżetem zostaną przeładowane dynamicznie z wykorzystaniem ajax bez przeładowania strony.
gdy nastąpi zmiana aktywnej lokalizacji w widoku <Edycja_Lokalizacji> poprzez wybranie lokalizacji z tabeli Lokalizacje obrys lokalizacji wyświetlany w mapie w nagłówku oraz lista przypisanych Koordynatorów lokalizacji zostanie przeładowana z wykorzystaniem technologii ajax bez przeładowania strony.
Harmonogram
Poszczególne działania w zakresie realizowanego zadania publicznego14)
Data
Konfiguracja środowiska produkcyjnego. 


Implementacja i wdrożenie modelu danych. 
Wizualizacja danych w postaci tabularycznej.
<Projekt Dane Tabularyczne>


Dodanie autoryzacji oraz personalizacji  
Tworzenie Konta, Autoryzacja, Rejestracja , Logowanie , reset hasła.
<User_Account><User_Account_edycja><Login Page><Create Account><Recover Username><Recover Password><Reset Password>


Dodanie panelu zarządzania uprawnieniami
<Hostapp>


Wizualizacja lokalizacji Projektów na planach miast.
<Mapa_full><Mapa_description>


Implementacja szczegółowego widoku projektu
<Szczegolowy Widok Projektu>


Implementacja modułu Importu danych z plików płaskich(csv) i excel. Zaimportowanie danych do aplikacji.
Integracja z google drive. Import danych z google drive.
<Import Danych (krok 1)><Import Danych (krok 2)> 
(wzorowany na imporcie danych w MailChimp)


Dodanie widoku statusu projektu
<Widok Statusu Projektu>


Utworzenie warstwy restful web services do udostępniania danych.


Wizualizacja danych ilościowych budżetu partycypacyjnego.
<Widok Budzetu_Tworzenie><Widok Budzetu><Projekt Tabela Przestawna>


Implementacja szczegółowego widoku i edycji miasta (organizacji)
<Tworzenie_Organizacji><Widok_Organizacja><Kategorie_Projektow> <Grupy_Docelowe>


Implementacja widoku dodawania lokalizacji.
<Edycja Lokalizacji>


Implementacja Harmonogramu
<Harmonogram><Harmonogram_edycja>


Implementacja widoku nadrzędnego miast
<Strona_Główna>


Integracja forum <Szczegolowy Widok Projektu>
Autoryzacja forum poprzez główną aplikację.
Tworzenie automatyczne wątku do każdego nowo utworzonego projektu.
Osadzenie utworzonego projektu w widoku projektu.



Integracja z kontem twitter i Facebook. <Szczegółowy Widok Projektu>
Autoryzacja kontem Facebook , Twitter
Udostępnianie projektu na Facebook, twitter przyciski społecznościowe.



Uzupełnienie Dokumentacji Technicznej


Testy UAT.
Uruchomienie Testów automatycznych.
Testy użytkownika.






