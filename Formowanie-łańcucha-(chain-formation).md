## Formowanie łańcucha (chain formation)

**Formowanie łańcucha** to zachowanie kolektywne w robotyce rojowej, w którym roboty autonomicznie ustawiają się tak, aby utworzyć strukturę łączącą dwa wybrane punkty w środowisku. Powstały łańcuch może być wykorzystywany jako ścieżka nawigacyjna lub system monitoringu.
<img width="1332" height="679" alt="image" src="https://github.com/user-attachments/assets/c7efdaee-0b04-4efd-a59c-d980aef97f31" />

### Inspiracja biologiczna
Zachowanie to jest inspirowane koloniami mrówek, które tworzą żywe łańcuchy łączące gniazdo z obszarami żerowania, umożliwiając efektywną eksplorację i transport zasobów.

### Podejścia projektowe
Najczęściej stosowane metody realizacji:
- **Probabilistyczne automaty stanów (PFSM)** – roboty przełączają się między stanami na podstawie lokalnych informacji i probabilistycznych reguł.
- **Podejście oparte na fizyce wirtualnej** – roboty oddziałują poprzez wirtualne siły, utrzymując określone odległości.
- **Sztuczna ewolucja** – zachowania są automatycznie generowane i optymalizowane (np. z użyciem algorytmów ewolucyjnych).
<img width="1255" height="646" alt="image" src="https://github.com/user-attachments/assets/fb201448-4dae-4d5e-963c-d5b18f7433e8" />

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