# Rejestrator prędkości wózka wyrzutni BSP

Urządzenie rejestruje prędkość wózka poprzez 4 czujniki hallotronowe  umieszczone na dwu rolkach napędzających wózek. Mierzony jest czas obrotu rolki, a znając jej obwód, można obliczyć prędkość.
Prędkości rolek, pokonana droga i obliczone przyspieszenie liniowe są podawane na prosty filtr uśredniający ostatni pomiar z poprzednią wartością. Zrezygnowano z filtra Kalmana ze względu na 
zbyt duży strumień danych, któregi filtr nie jest w stanie obrobć na bieżąco. O ile nie ma problemu z kolejkowaniem aktualizacji, to predykcja powinna być wykonywana na bieżąco a kolejka sprawia 
że dane są obrabiane z opóźnieniem, co powoduje istotne zaburzenie funkcjonowania modelu.

## Prezentacja pomiarów
Urządzenie zapisuje na kartę SD dane pomiarów w postaci tekstowej, gdzie kolejne dane rozdzielone są spacją oraz znakiem tabulacji. Tak sformatowany tekst daje się zaimportować do arkusza kalkulacyjnego 
poleceniem "Dane" -> "Z pliku tekstowego /CSV". Te same dane są też wysyłane telemetrią przez UART z podłączonym do niego modułem bluetooth.

### Moduł bluetooth
Aby zarejestrować dane, wystarczy zbliżyć się z laptopem lub telefonem, wykryć urządzenie bluetooth nazywające się "WS-150-3I". Kod parowania urządzenia to "1234". Po sparowaniu na laptopie powinien pojawić się kolejny port szeregowy COM. 
Trzeba uruchomić dowolny terminal, podłączyć się do portu pracującego z prędkością 115200 bps. Po upływie czasu timeoutu wynoszącego 5 sekund od wykrycia ruchu wózka rozpoczyna się wysyłanie danych na terminal.
Jeżeli do rejestracji używany telefonu, należy zainstalować aplikację typu "bluetooth terminal". Po sparowaniu można uruchomić terminal i włączyć w nim logowanie do pliku. 
Dla aplikacji "Serial Bluetooth Terminal" dostępnej na Google play: https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal&hl=pl
 pliki logu można znaleźć w folderze android/Android/data/de.kai_mirich.serial_bluetooth_terminal. Foldr ten jest dostępny po podłączeniu telefonu kablem USB do komputera i wybraniu 
trybu pracy "Przesyłanie plików przez USB".
Ze względu na to, że niektóre terminale dosyć wolno obrabiają dane i wygenerowanie dużego strumienia danych zapychało bufory powodując gubienie danych, wprowadzono opóźnienie w ich wysyłce, 
tak, aby terminal dał radę odebrać i wyswietlić dane. Ponieważ proces trwa kilkanaście sekund, więc aby go zwizualizować, wprowadzono 1-pikselowy pasek postępu na samym dole wyświetlacza. 
Do czasu, gdy pasek dojdzie do końca ekranu, urządzenie nie przyjmuje nowych danych.

### Karta SD
Ten sam ciąg znaków jest również zapisywany na kartę SD, jeżeli jest włożona w gniazdo na płytce rejestratora. Zapisywane jest 1000 ostatnich pomiarów w kolejnych plikach z rozszerzeniem csv.
Pliki mają w nazwie kolejne numery. Jeżeli pula numerów się wyczerpie, to starsze dane będą nadpisywane. Urządzenie nie zna daty ani czasu, więc nazwa pliku jest jedynym identyfikatorem pozwalającym odróżnić kolejne pomiary. 
Oprócz plików z danymi urządzenie zakłada jeszcze plik "IndeksPomiaru.txt" gdzie zapisywany jest indeks nazwy kolejnego pliku. Gdy na karcie znajdzie się już 1000 pomiarów, to sprawdzenie ostatniego indeksu pozwala 
sprawdzić który pomiar był wykonywany ostatnio. Najlepiej jednak jest okresowo wyczyścić kartę przenosząc wszystkie pliki na komputer.

## Interpretacja danych pomiarowych
Obie metody pozyskiwania danych pomiarowych prezentują zestaw danych pozyskany od pierwszego zarejestrowanego impulsu do ostatniego, po którym przez czas timeoutu wynoszący 5 sekund nie pojawiły się nowe dane. 
Taki zestaw posiada nagłówek oraz zestaw danych w kolumnach. Kolejność danych jest następująca:
- Nr - indeks kolejnego zarejestrowanego impulsu
- timer[us] - bieący czas przechwycony z timera pracującego z częstotliwością 1 MHz
- IDcz - identyfikator czujnika skłądajacy sie z 3 znaków: T/P - tył lub przód, A/B -czujnik A lub B, O/N - zbocze opadające lub narastajace.  	 
- Kier1, Kier2 - kierunek obrotu rolki tylnej i przedniej 
- Czas1, Czas2, Czas3, Czas4 - czasy obliczone między kolejnymi zdarzeniami do celów debugowania algorytmu
- Mag1, Mag2, Mag3, Mag4 - indeksy magnesów dla wszystkich czujników potrzebne do metody obliczania prędkości osobno dla każdego magnesu. Potrzebne do celów debugowania
- Alg1, Alg2, Alg3, Alg4 - indeksy algorytmów używanych do obliczenia czasu między impulsami w zależności od bieżącej sytuacji. Potrzebne do celów debugowania
- L1[m], L2[m], L3[m], L4[m] - droga wózka widziana przez każdy czujnik
- vi1[m/s], vi2[m/s], vi3[m/s], vi4[m/s] - prędkości obliczone na podstawie zarejestrowanych czasów i stałej określającej obwód rolki według metody liczenia indywidualnie dla każdego magnesu 
- vw1[m/s], vw2[m/s], vw3[m/s], vw4[m/s] - prędkości obliczone na podstawie zarejestrowanych czasów i stałej określającej obwód rolki według metody liczenia dla wszystkich kolejnych magnesów
- ai1[m/s^2], ai2[m/s^2], ai3[m/s^2], ai3[m/s^2] - przyspieszenia widziane przez każdy z czujników dla metody liczenia indywidualnie dla każdego magnesu
- aw1[m/s^2], aw2[m/s^2], aw3[m/s^2], aw3[m/s^2] - przyspieszenia widziane przez każdy z czujników dla metody liczenia wszystkich kolejnych magnesów  
- LR1[m], LR2[m] - uśredniona droga wózka widziana przez rolkę 1 i rolkę 2 
- vR1[m/s], vR2[m/s] - uśredniona prędkość wózka widziana przez rolkę 1 i rolkę 2 
- aR1[m/s^2], aR1[m/s^2] - uśrednione przyspieszenie wózka widziane przez rolkę 1 i rolkę 2

Dane pomiarowe są rozdzielone znakiem tabulacji i spacją. Liczby są w notacji polskiej z przecinkiem dziesiętnym. W przypadku pracy z anglojęzycznym oprogramowaniem należy zamienić je na kropkę. 
