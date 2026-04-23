## Formowanie łańcucha (chain formation)

**Formowanie łańcucha** to zachowanie kolektywne w robotyce rojowej, w którym roboty autonomicznie ustawiają się tak, aby utworzyć strukturę łączącą dwa wybrane punkty w środowisku. Powstały łańcuch może być wykorzystywany jako ścieżka nawigacyjna lub system monitoringu.
<img width="1331" height="671" alt="image" src="https://github.com/user-attachments/assets/55490208-9bea-486c-9dfa-cf23ae19dbf7" />

### Inspiracja biologiczna
Zachowanie to jest inspirowane koloniami mrówek, które tworzą żywe łańcuchy łączące gniazdo z obszarami żerowania, umożliwiając efektywną eksplorację i transport zasobów.

### Podejścia projektowe
Najczęściej stosowane metody realizacji:
- **Probabilistyczne automaty stanów (PFSM)** – roboty przełączają się między stanami na podstawie lokalnych informacji i probabilistycznych reguł.
- **Podejście oparte na fizyce wirtualnej** – roboty oddziałują poprzez wirtualne siły, utrzymując określone odległości.
- **Sztuczna ewolucja** – zachowania są automatycznie generowane i optymalizowane (np. z użyciem algorytmów ewolucyjnych).

### Mechanizmy działania
W wielu implementacjach roboty przyjmują dynamiczne role:
- **eksplorator** – poszukuje celu lub innych robotów,
- **element łańcucha** – po znalezieniu odpowiedniego miejsca zatrzymuje się i staje się częścią struktury.

Role mogą się zmieniać w czasie w zależności od lokalnych warunków (np. braku sąsiadów).

### Warianty realizacji
- Łańcuchy statyczne i dynamiczne (z ruchomymi robotami),
- Struktury zależne od geometrii środowiska (np. korytarze),
- Systemy wykorzystujące komunikację lokalną (np. sygnały świetlne LED).

### Podsumowanie
Formowanie łańcucha jest skalowalnym i odpornym mechanizmem organizacji roju, umożliwiającym realizację zadań wymagających połączenia odległych punktów bez centralnego sterowania.