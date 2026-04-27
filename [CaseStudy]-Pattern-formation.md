## Tworzenie formacji (pattern formation)

**Tworzenie formacji** to zachowanie kolektywne w robotyce rojowej, w którym roboty rozmieszczają się w środowisku w regularny, powtarzalny sposób. Poprzez utrzymywanie między sobą ściśle określonych odległości, rój tworzy zorganizowane układy geometryczne, które mogą być wykorzystywane np. do równomiernego monitorowania lub pokrycia danego obszaru.

### Inspiracja biologiczna i fizyczna
Zachowanie to czerpie inspirację zarówno z biologii (np. przestrzenne rozmieszczenie kolonii bakterii czy powstawanie wzorów na futrach zwierząt), jak i z fizyki (np. procesy powstawania kryształów czy regularny rozkład cząsteczek).

### Podejścia projektowe
Zdecydowanie najczęściej stosowaną metodą realizacji w tym przypadku jest:
- **Podejście oparte na fizyce wirtualnej** – roboty nie mają centralnego planu, lecz oddziałują na siebie tak, jakby działały między nimi wirtualne siły (np. niewidzialne sprężyny). 

### Mechanizmy działania
Proces formowania opiera się na ciągłym balansowaniu wirtualnych sił przez każdego robota:
- **Siła przyciągania** – sprawia, że roboty dążą do zbliżenia się do sąsiadów, zapobiegając rozproszeniu roju.
- **Siła odpychania** – zapobiega kolizjom i wymusza zachowanie minimalnego dystansu.
Gdy siły te się zrównoważą, rój samoistnie "zastyga" w pożądanym, stabilnym układzie.

<img width="1401" height="636" alt="image" src="https://github.com/user-attachments/assets/71ad2608-89a5-4633-91a3-639a589f95be" />

### Warianty realizacji
- Formowanie różnych struktur geometrycznych (np. siatki heksagonalne lub kwadratowe) poprzez modyfikację progów przyciągania i odpychania,
- Układy oparte na różnym stopniu komunikacji (reagowanie tylko na najbliższych sąsiadów lub na określoną ich liczbę),
- Bardziej złożone wzorce wymagające od robotów dostępu do globalnych informacji (np. wspólnego azymutu za pomocą kompasu).

### Podsumowanie
Tworzenie formacji pozwala rojowi na oddolne budowanie stabilnych i regularnych struktur przestrzennych, co jest kluczowe w zadaniach wymagających zorganizowanego i precyzyjnego rozmieszczenia wielu jednostek.