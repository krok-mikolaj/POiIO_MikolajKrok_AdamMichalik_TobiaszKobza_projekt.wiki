# Inteligencja zbiorowa i zachowania rojowe w systemach rozproszonych

#### Autorzy projektu:
* Mikołaj Krok
* Adam Michalik
* Tobiasz Kobza

## Czym jest rój robotów?

Robotyka rojowa to podejście do koordynacji wielu robotów, które opiera się na wykorzystaniu dużej liczby bardzo prostych jednostek fizycznych. Inspiracją dla tego modelu jest **natura** – w szczególności zachowania mrówek, pszczół czy ptaków, które mimo braku centralnego dowodzenia, potrafią wykonywać niezwykle złożone zadania.

W systemie rozproszonym rój robotów definiujemy jako sieć autonomicznych agentów, którzy podejmują decyzje lokalnie, co prowadzi do pojawienia się **zachowań emergentnych** w skali globalnej.

---

## Filary zachowań rojowych

Zachowanie roju opiera się na trzech głównych zasadach:

1.  **Decentralizacja (Brak lidera):** Żaden robot nie posiada pełnej wiedzy o systemie. Każda jednostka sterowana jest własnym algorytmem.
2.  **Interakcje lokalne:** Roboty komunikują się tylko z bezpośrednimi sąsiadami lub reagują na zmiany w środowisku (stygmergia).
3.  **Prostota jednostek:** Indywidualne roboty są zazwyczaj tanie i mają ograniczoną moc obliczeniową, ale ich siła tkwi w liczebności.

## Sposoby komunikacji

- **Komunikacja bezpośrednia**, na przykład za pomocą sygnałów radiowych, podczerwieni czy nawet fizycznego dotyku. Roboty wymieniają się w ten sposób podstawowymi informacjami, np. o swoim położeniu czy napotkanej przeszkodzie.

- **Komunikacja pośrednia(stygmergia)** to metoda podpatrzona u mrówek, które zostawiają za sobą ślady chemiczne (feromony), informując inne osobniki o drodze do pożywienia. Roboty mogą w podobny sposób modyfikować swoje otoczenie – zostawiając znaczniki, zmieniając temperaturę czy emitując światło – aby przekazać informację reszcie grupy bez potrzeby bezpośredniego kontaktu. Dzięki temu rój może efektywnie koordynować swoje działania na dużym obszarze, nawet jeśli poszczególne jednostki mają ograniczony zasięg komunikacji.

---

## Dlaczego systemy rozproszone?

Traktowanie roju jako systemu rozproszonego niesie ze sobą konkretne korzyści inżynieryjne:

* **Skalowalność:** System działa tak samo efektywnie z 10, jak i z 1000 robotów. Dodanie nowych jednostek nie wymaga zmiany algorytmu.
* **Odporność na awarie (Fault Tolerance):** Ponieważ nie ma centralnego punktu sterowania (single point of failure), uszkodzenie jednego lub kilku robotów nie przerywa misji całego roju.
* **Elastyczność:** Rój potrafi dynamicznie dostosować swoją strukturę do kształtu terenu lub zmieniających się warunków otoczenia.

---

## Przykładowe Algorytmy i Zachowania

W ramach systemów rozproszonych roboty realizują takie zadania jak:

* **Agregacja:** Gromadzenie się wszystkich jednostek w jednym miejscu.
* **Formowanie struktur:** Tworzenie ścieżek (jak na załączonych przez Ciebie wcześniej obrazkach) lub figur geometrycznych.
* **Eksploracja i przeszukiwanie:** Efektywne pokrycie obszaru w misjach ratunkowych (SAR).
* **Transport kolektywny:** Wspólne przenoszenie obiektów zbyt ciężkich dla pojedynczego agenta.

---

## Technologie i Narzędzia
* **Języki:** C++, Python, Lua
* **Symulatory:** ARGoS, Webots, Gazebo
* **Frameworki:** ROS 2 (Robot Operating System), MAVLink

---
*„The whole is greater than the sum of its parts.” – Aristoteles*