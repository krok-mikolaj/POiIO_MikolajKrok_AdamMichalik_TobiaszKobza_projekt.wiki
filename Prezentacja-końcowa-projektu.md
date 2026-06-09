# Ukończenie backend'u do algorytmu flocking'u

## Co zostało dodane od tamtego momentu:
* Klasa **Robot** -> Dodanie metody getVelocity, aby mieć dostęp odczytu do prywatnego pola velocity obiektu klasy Robot (np. do wyświetlania)
* Klasa **Swarm** -> Dodanie pozostałych 2 pozostałych metod algorytmu flocking, metodę flock, update oraz wrapEdges.
```
class Swarm
	{
	private:
		// Swarm
		std::vector<Robot*> swarm;

		// Map size (widht and height)
		float x_map, y_map; 

		// Behavior weights
		float sep_w = 1.5f;
		float align_w = 1.0f;
		float coh_w = 2.0f;

	public:
		Swarm(float x_map, float y_map, unsigned int num_r);
		~Swarm(); // destructor which deletes all members of swarm object
		const std::vector<Robot*>& getSwarm();
		void addRobot(); // adds single Robot to the swarm
		void removeRobot(); // removes single random Robot from the swarm

		// Flocking methods
		Vector2D cohesion(Robot* robot, const std::vector<Robot*>& swarm);
//NEW
		Vector2D seperation(Robot* robot, const std::vector<Robot*>& swarm);
		Vector2D alignment(Robot* robot, const std::vector<Robot*>& swarm);
		void flock(Robot* robot, const std::vector<Robot*>& swarm);
		
		void update();
		void wrapEdges(Robot* robot);
	};
```
* 1 metoda flockingu - cohesion() powoduje grupowanie robotów w roju w lokalne grupy

<img width="217" height="145" alt="image" src="https://github.com/user-attachments/assets/ac9f8f98-de9f-4af3-98d8-a5c53bf1fab2" />

```
Vector2D Swarm::cohesion(Robot* robot, const vector<Robot*>& swarm)
{
	if (swarm.empty()) return Vector2D();

	Vector2D S_pos; // Sum of position of the group of robots
	unsigned int n = 0; // Number of neighboars in perception radius

	for (Robot* bot : swarm)
	{
		if ((robot != bot) && (robot->position.distanceTo(bot->position) < robot->percepR)) // Checks if neighbor is in robot's visual field and if it isn't the same robot
		{
			S_pos = S_pos + bot->position;
			n++;
		}
	}
	if (n == 0) return Vector2D();
	Vector2D avgPos = S_pos * (1.0f / n);
	Vector2D t_Vel = avgPos - robot->position; // Steers robot towards center of mass of local group of neighbors
	t_Vel = t_Vel.normalized() * robot->maxSpeed;
	Vector2D steerF = (t_Vel - robot->velocity) * robot->mass;
	steerF.limit(robot->maxF);
	return steerF;
}
```

* 2 metoda flocking'u - **seperation** - odpowiada za utrzymanie minimalnej odległości od sąsiadów robota, aby nie nastąpiły kolizje.

<img width="217" height="145" alt="image" src="https://github.com/user-attachments/assets/ec8a2418-853a-4ae8-96f2-37fada88533a" />

```
Vector2D Swarm::seperation(Robot* robot, const vector<Robot*>& swarm)
{

	if (swarm.empty()) return Vector2D();

	Vector2D S_pos; // Sum of steering force (respresented as target velocity) from all of the neighbors, dependend from how close they are to robot
	Vector2D Dir; // Direction vector from robot to neighbor
	unsigned int n = 0; // Number of neighbors in perception radius

	for (Robot* bot : swarm)
	{
		float d = robot->position.distanceTo(bot->position); // distance to neighbor

		if ((robot != bot) && (d < robot->percepR))
		{	
			Dir = robot->position - bot->position;
			S_pos = S_pos + Dir.normalized() * (1.0f / d); // Steering force is inverse-proportional to the distance to a neighbor
			n++;
		}
	}

	if (n == 0) return Vector2D();

	Vector2D t_Vel = S_pos * (1.0f / n);
	t_Vel = t_Vel.normalized() * robot->maxSpeed;
	Vector2D steerF = (t_Vel - robot->velocity) * robot->mass;
	steerF.limit(robot->maxF);
	return steerF;
}
```
* 3 metoda flocking'u - **alignment** - odpowiada za zgodny kierunek każdego robota w lokalnym klastrze robotów (dążą do identycznego wektora prędkości).

<img width="217" height="145" alt="image" src="https://github.com/user-attachments/assets/f52df64b-ad79-4e0e-bc1a-b22d96bc9723" />

```
Vector2D Swarm::alignment(Robot* robot, const vector<Robot*>& swarm)
{
	if (swarm.empty()) return Vector2D();

	Vector2D S_vel; // Sum of velocities of all neighbors
	unsigned int n = 0; // Number of neighbors in perception radius

	for (Robot* bot : swarm)
	{
		if ((robot != bot) && (robot->position.distanceTo(bot->position) < robot->percepR))
		{
			S_vel = S_vel + bot->velocity;
			n++;
		}
	}

	if (n == 0) return Vector2D();

	Vector2D t_Vel = S_vel * (1.0f / n);
	t_Vel = t_Vel.normalized() * robot->maxSpeed;
	Vector2D steerF = (t_Vel - robot->velocity) * robot->mass;
	steerF.limit(robot->maxF);
	return steerF;
}
```
* Metoda **flock** - odpowiada za obliczenie sumarycznej wirtualnej siły kierującej, biorąc pod uwagę wszystkie 3 metody algorytmu (cohesion, alignment, separtion), a następnie przyłożenie jej do robota.

```
void Swarm::flock(Robot* robot, const vector<Robot*>& swarm)
{
	Vector2D steerF;
	steerF = steerF + cohesion(robot, swarm) * coh_w;
	steerF = steerF + seperation(robot, swarm) * sep_w;
	steerF = steerF + alignment(robot, swarm) * align_w;
	
	robot->applyForce(steerF);
}
```
* Metoda **update** - odpowiada za aktywację metody flock, dla każdego robota w roju, przy jednoczesnej aktualizacji jego wektora pozycji i prędkości.

```
void Swarm::update()
{
	for (Robot* robot : swarm) // Calculates steering force and new acceleration for each robot in exacts frame of time
	{
		flock(robot, swarm);
	}

	for (Robot* robot : swarm) // Corrects velocity and position regarding to steering force from flocking algorithm
	{
		robot->velocity = robot->velocity + robot->acceleration;
		robot->velocity.limit(robot->maxSpeed);
		robot->position = robot->position + robot->velocity;
		robot->acceleration = Vector2D();
		wrapEdges(robot);
	}
}
```
* Metoda **wrapEdges** - ogranicza poruszanie się robota do współrzędnych wynikających z wielkości mapy.

```
void Swarm::wrapEdges(Robot* robot)
{
	if(robot->position.x > x_map) robot->position.x = 0;
	if(robot->position.x < 0) robot->position.x = x_map;
	if(robot->position.y > y_map) robot->position.y = 0;
	if(robot->position.y < 0) robot->position.y = y_map;
}
```

## Testy poprawności działania zaimplementowanego algorytmu flockingu _flocking_Test.cpp_

```
#include <iostream>

#include "Swarm.h"

using namespace std;

int main()
{
	Swarm Roj(500, 500, 10);
	int i = 0;
	int j = 1;
	Vector2D P, V, S_P;

	while (i <= 200)
	{
		Roj.update();
		cout << "Tick #" << i << endl;
		i++;

		for (Robot* bot : Roj.getSwarm())
		{
			P = bot->getPosition();
			V = bot->getVelocity();
			S_P = S_P + P; 
			cout << "Robot " << j << " | Position [ " << P.x << ", " << P.y << " ] | Velocity [ " << V.x << ", " << V.y << " ]\n";
			j++;
		}
		S_P = S_P * (1.0f/j);
		cout << "AvgPosition [ " << S_P.x << ", " << S_P.y << " ]\n";
		j = 1;
		cout << endl << endl;
	}

	return 0;
}
```
***
### Wyniki testów:

**Parametry ogólne, dla każdej symulacji**

Map = 500x500

percepR = 150

iterations = 200

number of robots in swarm = 10

***

### Cohesion test:

**Behavior weights**

float sep_w = 0.0f;

float align_w = 0.0f;

float coh_w = 2.0f;

```
Tick #200
Robot 1 | Position [ 334.51, 221.363 ] | Velocity [ -1.17676, -1.10632 ]
Robot 2 | Position [ 274.329, 168.366 ] | Velocity [ 0.622971, 0.386687 ]
Robot 3 | Position [ 277.951, 175.117 ] | Velocity [ 1.00428, 0.533045 ]
Robot 4 | Position [ 290.821, 184.285 ] | Velocity [ -0.307277, -0.109294 ]
Robot 5 | Position [ 274.314, 168.761 ] | Velocity [ 0.633108, 0.374598 ]
Robot 6 | Position [ 274.962, 170.333 ] | Velocity [ 0.716121, 0.416516 ]
Robot 7 | Position [ 338.796, 219.692 ] | Velocity [ -0.415391, -0.512891 ]
Robot 8 | Position [ 276.765, 173.8 ] | Velocity [ 0.913253, 0.481605 ]
Robot 9 | Position [ 338.67, 220.39 ] | Velocity [ -0.488985, -0.568748 ]
Robot 10 | Position [ 275.819, 171.413 ] | Velocity [ 0.795786, 0.480047 ]
AvgPosition [ 295.671, 187.348 ]
```

2 klastry:
Roboty 1, 7 i 9 w okolicach [334-338,219-221]
Reszta [274-290,168-184]

***

### Alignment test:

Cohesion test:

**Behavior weights**

float sep_w = 0.0f;

float align_w = 1.0f;

float coh_w = 0.0f;

```
Tick #200
Robot 1 | Position [ 471.683, 306.108 ] | Velocity [ 2.39831, 1.80225 ]
Robot 2 | Position [ 139.103, 352.385 ] | Velocity [ 2.39832, 1.80224 ]
Robot 3 | Position [ 43.1697, 192.677 ] | Velocity [ 2.39832, 1.80224 ]
Robot 4 | Position [ 57.5596, 297.359 ] | Velocity [ 2.39832, 1.80224 ]
Robot 5 | Position [ 386.382, 207.336 ] | Velocity [ 2.39831, 1.80225 ]
Robot 6 | Position [ 93.5344, 269.097 ] | Velocity [ 2.39832, 1.80224 ]
Robot 7 | Position [ 40.7714, 203.3 ] | Velocity [ 2.39832, 1.80224 ]
Robot 8 | Position [ 71.9495, 214.99 ] | Velocity [ 2.39832, 1.80224 ]
Robot 9 | Position [ 146.298, 407.324 ] | Velocity [ 2.39832, 1.80224 ]
Robot 10 | Position [ 119.916, 361.38 ] | Velocity [ 2.39832, 1.80224 ]
AvgPosition [ 156.797, 281.015 ]
```

Alignment działa wzorcowo. Wszystkie roboty podążają w tym samym kierunku.

***

### Separtion:

**Behavior weights**

float sep_w = 1.5f;

float align_w = 0.0f;

float coh_w = 0.0f;

```
Tick #200
Robot 1 | Position [ 159.058, 479.945 ] | Velocity [ -1.36629, -0.544885 ]
Robot 2 | Position [ 297.951, 423.871 ] | Velocity [ -0.777808, 0.743784 ]
Robot 3 | Position [ 375.328, 260.306 ] | Velocity [ 0.624636, -1.85489 ]
Robot 4 | Position [ 485.948, 11.4627 ] | Velocity [ 1.96826, 0.0751062 ]
Robot 5 | Position [ 332.11, 11.9621 ] | Velocity [ -2.83985, -0.226685 ]
Robot 6 | Position [ 234.109, 120.175 ] | Velocity [ -0.181496, 0.793762 ]
Robot 7 | Position [ 19.0569, 155.653 ] | Velocity [ 0.296234, 0.843235 ]
Robot 8 | Position [ 0.86205, 475.11 ] | Velocity [ -0.325614, -0.9644 ]
Robot 9 | Position [ 42.6198, 344.444 ] | Velocity [ 1.32242, -1.62844 ]
Robot 10 | Position [ 8.71591, 220.994 ] | Velocity [ 0.159198, 1.40611 ]
AvgPosition [ 195.587, 250.406 ]
```

Żaden z robotów na siebie nie nachodzi.

***

### Flocking razem:

**Behavior weights**

float sep_w = 1.5f;

float align_w = 1.0f;

float coh_w = 2.0f;

```
Tick #200
Robot 1 | Position [ 411.219, 393.774 ] | Velocity [ -0.986435, -0.565022 ]
Robot 2 | Position [ 16.377, 38.5576 ] | Velocity [ 0.907278, -0.54108 ]
Robot 3 | Position [ 7.46483, 91.9407 ] | Velocity [ 2.00432, 0.0614608 ]
Robot 4 | Position [ 4.79987, 119.034 ] | Velocity [ 0.916292, -1.04506 ]
Robot 5 | Position [ 5.26005, 98.0165 ] | Velocity [ 1.39269, -0.0641506 ]
Robot 6 | Position [ 486.217, 95.2521 ] | Velocity [ 2.42385, -0.896999 ]
Robot 7 | Position [ 46.9961, 115.31 ] | Velocity [ 0.677171, -0.696491 ]
Robot 8 | Position [ 7.84848, 86.5512 ] | Velocity [ 2.02024, -0.407652 ]
Robot 9 | Position [ 9.11918, 81.1844 ] | Velocity [ 1.85502, -0.649945 ]
Robot 10 | Position [ 495.114, 80.8238 ] | Velocity [ 0.867943, -0.270486 ]
AvgPosition [ 148.922, 120.095 ]
```

2 klastry:

Roboty 3, 4, 5, 7, 8, 9 w okolicach [7-47, 81-119]
Roboty 6 i 10 w okolicach [486-495, 80-95]
Outliery: Roboty 1,2

***

## Dodanie przeszkód i celu

```
Vector2D Swarm::obstacleAvoidance(Robot* robot, const std::vector<Obstacle>& obs)
{
	if (obs.empty()) return Vector2D();
	Vector2D sumForce;
	bool hit = false;
	for (const Obstacle& o : obs)
	{
		float d = robot->position.distanceTo(o.position);
		float detectionRange = o.radius + robot->percepR * 0.5f;
		if (d < detectionRange)
		{
			float surfaceDist = std::max(d - o.radius, 0.1f);
			Vector2D away = (robot->position - o.position).normalized();
			sumForce = sumForce + away * (detectionRange / surfaceDist) * robot->maxSpeed;
			hit = true;
		}
	}
	if (!hit) return Vector2D();
	Vector2D desired = sumForce.normalized() * robot->maxSpeed;
	Vector2D steerF = (desired - robot->velocity) * robot->mass;
	steerF.limit(robot->maxF);
	return steerF;
}

Vector2D Swarm::seekTarget(Robot* robot, const Vector2D& target)
{
	Vector2D toTarget = target - robot->position;
	float d = toTarget.mag();
	if (d < 1.0f) return Vector2D();
	float speed = (d < slowRadius) ? robot->maxSpeed * (d / slowRadius) : robot->maxSpeed;
	Vector2D desired = toTarget.normalized() * speed;
	Vector2D steerF = (desired - robot->velocity) * robot->mass;
	steerF.limit(robot->maxF);
	return steerF;
}
```

# Sposób wyświetlania robotów
 
## Problem z PictureBox
 
Intuicyjnym rozwiązaniem było przypisanie każdemu robotowi osobnej kontrolki PictureBox. Podejście odrzuciliśmy z trzech powodów:
 
- Color::Transparent w WinForms nie jest prawdziwą przezroczystością, tło jednej kontrolki przykrywało sąsiedniego robota
- Obrót wymagał tworzenia nowego obiektu Bitmap co klatkę dla każdego robota, setki alokacji pamięci na sekundę

## Zastosowane rozwiązanie: Panel
 
Wszystkie roboty rysowane są na jednym obiekcie Panel w zdarzeniu Paint:
 
```
GraphicsState^ state = g->Save();
g->TranslateTransform(px, py);     // przesuń do pozycji robota
g->RotateTransform(angle);         // obróć układ współrzędnych
g->DrawImage(originalRobotImg, -hw, -hh);
g->Restore(state);
```
 
Oryginalna grafika wczytywana jest raz przy starcie i używana wielokrotnie.
 
## Przezroczystość

# Notka marketingowa
 
Grafika zapisana w formacie respektuje kanał alfa podczas DrawImage, więc nakładające się roboty wyświetlają się bez wzajemnego przesłanianiem się tłami.
 
Nasz program pozwala symulować zachowania rojowe z wykorzystaniem dwóch różnych algorytmów:

* **flockingu** (ławica), który imituje zachowanie stadne zwierząt, zbierając je w jedną lub kilka większych grup, które poruszają się, jednocześnie stale zachowując od siebie odpowiednie odległości.

* **pattern forming** (tworzenie formacji), pozwala ustawiać roboty w kilku odgórnie przypisanych kształtach, tj. okrąg czy siatka hex. 

Choć nasz program pozwala jedynie na **symulację** zachowań rojowych, stanowi świetną podstawę do **testów** różnych rozwiązań, które mogą się przydać w hardwareowym wykorzystaniu zachowań roju, np. prawdziwych robotów.
