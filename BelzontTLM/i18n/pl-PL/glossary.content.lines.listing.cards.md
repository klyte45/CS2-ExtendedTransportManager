---
key: K45::XTM.vuio[glossary.content.lines.listing.cards]
---
## Tożsamość i wygląd

Kolorowy ukośny pasek pokazuje **identyfikator wyświetlany** trasy. Priorytet ma niepusty akronim; w przeciwnym razie wyświetlany jest wewnętrzny numer trasy. Wybierz identyfikator, aby edytować obie wartości.

![Karta linii z paskiem identyfikacyjnym, tarczą, nazwą, typem, statystyką i paskiem harmonogramu](coui://xtm.k45/UI/images/xtm-line-card-anatomy.jpg)

Mała tarcza poniżej pokazuje ikonę transportu. Jej kształt odpowiada środkowi transportu, trasy towarowe otrzymują odznakę towarową, a usługi tylko dzienne, tylko nocne lub wyłączone — kolorową odznakę stanu.

Wybierz tarczę, aby otworzyć próbnik kolorów. Wybranie koloru tworzy nadpisanie stałego koloru. Gdy trasa ma przypisaną paletę, a karta rozpoznaje stałe nadpisanie, **Przywróć kolor palety** przywraca sterowanie automatycznemu kolorowaniu.

Wybierz nazwę trasy, aby zmienić ją w miejscu. Opuszczenie edytora zatwierdza zmienioną, niepustą nazwę; Escape anuluje edycję.

![Edycja karty z edytorem identyfikatorów, polem nazwy i próbnikiem kolorów](coui://xtm.k45/UI/images/xtm-line-card-editing.jpg)

## Typ i szczegóły

Pod nazwą karta wskazuje zlokalizowany typ linii pasażerskiej lub trasy towarowej. Wybierz **Szczegóły**, aby skupić się na tej trasie i otworzyć panel informacji o zaznaczeniu.

## Długość, popyt i pojazdy

Włączona karta pokazuje długość trasy oraz miesięczne statystyki pasażerów lub ładunku. Wartości pasażerów są formatowane jako liczba z etykietą pasażera trybu. Wartości ładunku są formatowane jako zlokalizowana waga.

Następny wiersz pokazuje liczbę pojazdów na aktywnej trasie i historyczny zakres obłożenia. Zakres to minimalne i maksymalne efektywne obłożenie na przystankach trasy oraz w sześciu czterogodzinnych przedziałach czasu. Przedziały starsze niż wczoraj są ignorowane.

W zakresie używane są wartości procentowe z jednym miejscem po przecinku. Kolor tła odpowiada wartości maksymalnej, dzięki czemu trasy o dużym obłożeniu są łatwiejsze do zauważenia. Nowa trasa lub trasa bez użytecznej historii może wyświetlać **0,0% ~ 0,0%**.

Wyłączone karty nadal pokazują długość trasy, ale ukrywają statystyki pasażerów lub ładunku i zastępują dane pojazdu i obłożenia wartością **Linia wyłączona**.

## Kontrola usług

Pasek na dole zmienia trasę bezpośrednio między Dzień i noc, Tylko dzień, Tylko noc i Wyłączone. Podświetlony przycisk oznacza bieżący stan. Zmiana tych elementów sterujących aktualizuje też filtr stanu usługi obejmujący kartę.
