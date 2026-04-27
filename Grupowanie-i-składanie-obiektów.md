## Grupowanie i składanie obiektów (object clustering and assembling)

**Grupowanie i składanie obiektów** to zachowanie kolektywne w robotyce rojowej, w którym roboty przemieszczają i organizują obiekty rozproszone w środowisku. Celem jest ich skupienie w jednym miejscu.

Wyróżnia się dwa główne typy:
- **grupowanie (clustering)** – obiekty są zgromadzone blisko siebie, ale nie są fizycznie połączone,
- **składanie (assembling)** – obiekty są ze sobą fizycznie połączone, tworząc strukturę.

Zachowania te stanowią podstawę procesów konstrukcyjnych realizowanych przez roje robotów.

<img width="1343" height="585" alt="image" src="https://github.com/user-attachments/assets/cebda960-48aa-4e3c-ad70-34cad42d8d06" />

### Inspiracja biologiczna
Zachowania te są inspirowane działaniami owadów społecznych:
- mrówki grupują larwy (brood clustering),
- termity budują złożone struktury z materiałów takich jak błoto.

Owady wykorzystują przy tym gradienty środowiskowe, np. feromonowe lub temperaturowe.

### Podejścia projektowe
Najczęściej stosowane podejście:
- **Probabilistyczne automaty stanów (PFSM)** – roboty poruszają się losowo i reagują na napotkane obiekty lub istniejące struktury.

Cechy charakterystyczne:
- działania są zazwyczaj **sekwencyjne lub quasi-sekwencyjne**, aby uniknąć kolizji i interferencji,
- roboty koordynują się lokalnie (np. komunikacją), aby zapobiec jednoczesnemu odkładaniu obiektów w tym samym miejscu,
- często stosuje się mechanizmy **samopozycjonowania elementów** (np. magnesy), ułatwiające tworzenie stabilnych struktur.

### Mechanizmy działania
Typowy schemat:
1. Robot porusza się losowo w środowisku,
2. Po znalezieniu obiektu – podnosi go,
3. Następnie przemieszcza się i decyduje o jego odłożeniu na podstawie lokalnych warunków (np. liczby sąsiednich obiektów),
4. Proces powtarza się, prowadząc do powstawania struktur.

### Przykładowe realizacje
- **Proste grupowanie obiektów** – roboty tworzą skupiska na podstawie lokalnej gęstości obiektów.
- **Struktury przypominające ściany** – obiekty są układane w określonych obszarach środowiska wyznaczonych np. przez sygnały zewnętrzne.
- **Budowa ścian 2D** – roboty układają elementy według prostych reguł i kontrolują dostęp do miejsca budowy.
- **Tworzenie dowolnych struktur (2D/3D)** – roboty korzystają ze wspólnego planu (np. siatki), lokalizują się względem już ułożonych elementów i decydują o kolejnych krokach konstrukcji.

### Znaczenie
Grupowanie i składanie obiektów umożliwia rojom robotów realizację złożonych zadań konstrukcyjnych w sposób zdecentralizowany, skalowalny i odporny na błędy jednostek.