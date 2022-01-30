Projekt „Co zjeść?” składa się z następujących plików:
*	main.cpp – główny plik .cpp zawierający funkcję main(), w której wywołana jest funkcja początkowa programu, czyli menu(). W pliku tym załączony jest również plik nagłówkowy functions.hpp. 
*	functions.hpp – plik nagłówkowy zawierający deklaracje funkcji wykorzystywanych w programie,klasy recipes oraz biblioteki iostream, fstream i vector. Na początku pliku dołączone są również wszelkie biblioteki potrzebne do działania programu.

Opis bibliotek użytych w projekcie zawarty jest poniżej:
| Nazwa biblioteki  | Opis biblioteki | Co zostało użyte w programie? |
| ------------- | ------------- | ------------- |
| iostream  | Standardowa biblioteka wyjścia i wejścia.  |Strumienie wejścia i wyjścia: cout, cin, i powiązane z nimi funkcje (przykładowo czyszczące strumienie).  |
| fstream  | Biblioteka pozwalająca na odczyt plików i zapis do nich.  | Zmienne fstream oraz ofstream, otwieranie plików oraz zapis do nich a także zamykanie plików.  |
| regex  |Biblioteka służąca do obsługi wyrażeń regularnych, za pomocą których możliwe jest walidowanie łańcuchów znakowych. |Zmienna regex, do której wpisane zostało wyrażenie regularne, zmienna smatch, która jest niezbędna do funkcji regex_match, której celem jest stwierdzenie czy dany łańcuch znakowy spełnia warunki wyrażenia regularnego.|
				
*	recipesBase.txt – plik tekstowy pełniący funkcję bazy. Zapisane są w nim: nazwa potrawy, składniki potrzebne do wykonania jej oraz przepis. Każdy kolejny „rekord” jest w kolejnej linii. Schemat każdej linii prezentuje się następująco:

```	name='nazwaPotrawy' ingredients=[skladnik1,skladnik2] recipe='przepis’ ```

*	functions.cpp – plik zawierający definicje wszystkich funkcji wykorzystywanych w programie. Krótki opis wszystkich funkcji jest w tabeli poniżej. 

| Nazwa funkcji  | Opis funkcji |
| ------------- | ------------- |
| fstream openFile(string file)  | Otwiera plik o podanej w argumencie nazwie o typie string. W ścieżce pliku wykonywalnego sprawdza istnienie pliku, a jeżeli nie potrafi go odnaleźć, proponuje utworzenie nowego pliku. Jeżeli użytkownik nie wyrazi chęci utworzenia go, program zostaje zakończony. Z kolei, jeżeli plik jest poprawnie otwarty lub utworzony, funkcja ta zwraca zmienną typu fstream.  |
| vector<string> separateBy(string str, char by, bool deleteSpaces)  | Rozdziela podany łańcuch tekstowy, który jest podzielony określonym znakiem. Trzeci argument określa, czy w danym tekście usuwamy spacje czy zamierzamy je pozostawić. Zwraca ona wektor, w którym zawarte są podzielone fragmenty (zmienne typu string). |
| vector<recipes> analyseRecipeFile(fstream &file)  | Analizuje plik z przepisami i porządkuje powiązane z nimi informacje do obiektów klasy recipes. Obiekty te zawierają nazwę, składniki oraz przepis. Przewiduje ona możliwość pustego pliku i w takiej sytuacji zwraca pusty wektor. W innym przypadku analizuje plik i linijka po linijce tworzy obiekt, które następnie zapisuje w wektorze. Zwraca ona wektor z kolejnymi obiektami klasy recipes.  |
|void addRecipe()  | Pozwala ona dodawać użytkownikowi własne przepisy. Pyta użytkownika kolejno o nazwę przepisu, składniki oraz przepis, które następnie zapisuje w odpowiedni sposób w pliku z przepisami. |
| void deleteRecipe()  | Pozwala ona usuwać użytkownikowi przepisy. Wyświetla listę zawierającą nazwy przepisów i pyta się użytkownika, który chce usunąć. Następnie szuka posiłku o danej nazwie i jeżeli go odnajdzie – usuwa go, w przeciwnym przypadku zgłasza komunikat „Nie znaleziono takiej potrawy”. Funkcja ta działa na zasadzie tworzenia nowego pliku, w którym zapisane są wszystkie linie z pliku pierwotnego, poza tą zawierającą usuwany przepis. Pierwotny plik jest usuwany, a następnie zmieniana jest nazwa nowego pliku na „recipesBase.txt”. |
| vector <string> searchIngredients()  | Tworzy listę składników, które są używane w przepisach. Zwraca wektor zawierający zmienne typu string z kolejnymi składnikami.  |
| vector <string> chooseIngredients(vector <string> Ingredients)  | Pyta użytkownika o numery składników, które ten posiada u siebie w domu. Następnie za pomocą wyrażeń regularnych sprawdza poprawność podanego przez użytkownika ciągu znaków. Gdy wejście jest poprawne funkcja zwraca wektor zawierający zmienne string, w których zapisane są wybrane składniki, natomiast w przypadku odwrotnym program wraca do menu głównego.  |
| vector <recipes> searchRecipes(vector <string> chosenIngredients)  | Szuka przepisów, które są możliwe do zrobienia z podanych przez użytkownika składników. Jeżeli nie znajdzie żadnego – wyświetla komunikat z taką informacją, natomiast w innym przypadku wypisuje możliwe posiłki i pyta się użytkownika, czy chciałby zobaczyć sposób wykonania któregoś z nich. W przypadku niepoprawnego wejścia program wraca do menu głównego, natomiast, gdy jest poprawne – wyświetla przepis i zwraca wektor z obiektami zawierającymi możliwe przepisy.  |
| bool isNumber(const string& str)  | Sprawdza, czy dany string zawiera liczbę całkowitą.  |
| void show()  | Wypisuje wszystkie przepisy wpisane do bazy.  |
| void searchingRecipes()  | Zbiera funkcje służące do wygenerowania możliwych posiłków z podanych składników. Zawiera funkcje: searchIngredients, chooseIngredients, searchRecipes. |
| void menu()  | Wyświetla menu i pozwala użytkownikowi wybrać dane działanie.  |
| void showBottomMenu()  | Wyświetla „małe menu”, które pozwala użytkownikowi podjąć decyzję czy chce wrócić do menu głównego, czy zakończyć program.  |
	
Na początku pliku functions.cpp użyta jest instrukcja using namespace std, która określa używaną w pliku przestrzeń nazw oraz dołączony jest plik nagłówkowy functions.hpp. Wprowadzona jest również globalna zmienna typu bool o nazwie endProgram, której celem jest determinowanie dalszego działania programu lub jego zatrzymania. 
