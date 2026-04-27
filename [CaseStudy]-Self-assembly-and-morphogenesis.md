## Samołączenie i morfogeneza (self-assembly and morphogenesis)

**Samołączenie (self-assembly)** to proces, w którym roboty fizycznie łączą się ze sobą w jedną większą strukturę. 

**Morfogeneza** to z kolei proces kierujący rojem tak, aby z tych połączonych jednostek uformować konkretny, pożądany kształt. Rój może dynamicznie zmieniać swoją morfologię w zależności od zadania – np. ustawiając się w długą linię, aby przejść przez wąski most, lub tworząc zwartą bryłę (blob), aby zwiększyć stabilność podczas poruszania się po trudnym, nierównym terenie.

### Inspiracja biologiczna
Zjawiska te są bezpośrednio inspirowane naturą:
- **Kolonie mrówek** potrafią łączyć swoje ciała, tworząc żywe konstrukcje: mosty, tratwy, mury obronne czy obozowiska (biwaki).
- **Biologia rozwoju** (m.in. wczesne prace Alana Turinga) bada, w jaki sposób pojedyncze komórki samoorganizują się, by ostatecznie uformować złożone tkanki i narządy.

### Podejścia projektowe
W robotyce rojowej to zagadnienie dzieli się na dwa główne wyzwania: jak uformować pożądaną strukturę oraz jak nią później sterować. Najczęściej stosowane metody to:
- **Probabilistyczne automaty stanów (PFSM)** – połączone z systemami lokalnej komunikacji, pozwalające robotom na koordynację procesu łączenia.
- **Sztuczna ewolucja i sieci neuronowe** – algorytmy, które pozwalają systemowi wyuczyć się np. sterowania nową morfologią lub decydowania w czasie rzeczywistym o tym, kto ma pełnić w strukturze rolę chwytającego, a kto ma zostać chwycony.

### Mechanizmy działania
Łączenie się robotów wymaga precyzyjnej koordynacji i analizy otoczenia:
- **Sygnalizacja dokowania** – roboty używają np. wskaźników LED, aby komunikować innym jednostkom dokładne punkty, w których mogą się przyłączyć. Zmiana pozycji tych punktów pozwala budować różne kształty (np. gwiazdy, okręgi).
- **Ocena środowiska** – każdy robot potrafi mierzyć parametry otoczenia (np. stromość zbocza). Gdy teren staje się zbyt trudny i przekracza określoną wartość progową, roboty automatycznie inicjują procedurę samołączenia.
- **Podejście heterogeniczne** – systemy mogą wykorzystywać podział na różne typy maszyn (np. robot latający rozpoznaje z powietrza rodzaj zadania i instruuje roboty naziemne, w jaki kształt powinny się połączyć).

<img width="1714" height="767" alt="image" src="https://github.com/user-attachments/assets/8bffd2e3-d9b2-408f-b8ea-7bbac0dd157f" />

### Warianty realizacji
- Tworzenie struktur płaskich (2D) i zaawansowanych struktur przestrzennych (3D).
- Łączenie w celu wspólnego pokonywania przeszkód fizycznych (np. przekraczanie przepaści/rowów zbyt szerokich dla pojedynczego robota).
- Współpraca siłowa, znacznie zwiększająca prędkość i zasięg podczas transportu bardzo ciężkich obiektów.
- Współdzielenie zasobów – w najbardziej zaawansowanych projektach fizycznie połączone roboty potrafią wymieniać między sobą energię oraz moc obliczeniową.

### Podsumowanie
Samołączenie i morfogeneza pozwalają małym, stosunkowo prostym robotom na drastyczne zwiększenie swoich fizycznych możliwości, stabilności i zdolności motorycznych. Umożliwia to całemu rojowi realizację zadań i pokonywanie przeszkód, które leżą całkowicie poza zasięgiem pojedynczej jednostki.

Zastosowania:

pokonywanie trudnego terenu,
transport ciężkich obiektów,
tworzenie struktur 3D.

Kluczowa idea:
Roboty zmieniają swoją „morfologię”, by lepiej rozwiązać problem.