# Podstawowe klasy programu
## Stworzenie klasy robota
* obliczane przy pomocy klasy Vector2D prędkość, położenie i przyspieszenie,
* sterowanie siłą sterowania, prędkością,
* ustawianie prędkości, pozycji i przyspieszenia.

## Stworzenie klasy Vector2D
* ułatwia obliczenia związane z pozycją, predkością i przyspieszeniem,
* zawiera funkcje do liczenia długości wektora, ich dodawania, mnożenia itp.

## Stworzenie klasy Swarm
* obsługa konkretnych funkcji potrzebnych do sterowania robotami w określony dla mechaniki roju sposób,

## Stworzenie metody cohesion() do algorytmu flockingu
* Metoda powodująca grupowanie robotów w roju w lokalne grupy
* Jedna z trzech metod potrzebna do prawidłowego funkcjonowania algorytmu flockingu


***

# Podstawowe GUI
## GUI

<img width="759" height="312" alt="image" src="https://github.com/user-attachments/assets/2b9ef04d-9e28-46cd-807f-84158d5cdec3" />

* Dodanie paska menu
* Dodanie reprezentacji graficznej robota

## Timer
<img width="688" height="266" alt="image" src="https://github.com/user-attachments/assets/9648a378-7dfa-4492-93a0-7d0db3a9b063" />

## Konflikt wektora w CLI

W Robot.cpp <br> std::vector<Robot*>* robots_pnt = nullptr;

W MainWin.h <br> robots_pnt = new std::vector<Robot*>();