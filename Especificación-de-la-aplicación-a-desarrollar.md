La aplicación consiste en un videojuego por turnos, de dos jugadores conformado de un tablero y distintas unidades sobre él. El objetivo del juego es destruir todas las unidades enemigas y gana el jugador que lo consigue primero.
El jugador dispone de distintas entidades para acomodar en el tablero, pero tiene una cantidad limitada de puntos para usar (cada entidad tiene un coste distinto de puntos dependiendo de su nivel).

El objetivo del juego es vencer al ejército enemigo (son entidades preestablecidas en el tablero que no pueden ser modificadas) acomodando las entidades aliadas en el tablero.

## 3.1. Entidades
### Jugador:
            Cada jugador dispone de 20 puntos para gastar en las entidades que quiera.

### Tablero : 
Es el campo donde se posicionan las unidades antes de comenzar la partida. Es cuadrado de 20 casilleros de lado. Estará dividido en 2 sectores. 
- Sector aliado: 
    Es el sector en el cual se pueden acomodar las piezas del jugador actual.
-Sector enemigo:
    Es el sector en el cual se posicionan las piezas del jugador contrincante.

Cada jugador puede acomodar las piezas únicamente en su lado del tablero. 

-Penalización por estar en territorio enemigo: 
Tanto las unidades aliadas como enemigas sufrirán un 5% más de daño si están sobre territorio del otro bando.

### Unidades :

Todas las unidades se pueden desplazar de a un casillero por turno
Se puede mover una entidad por turno.

     
**Soldado de infantería**

- Costo: 1
- Vida: 100
- Daño cuerpo a cuerpo: 10
- Daño a distancia: 0

_Comportamiento_
- Puede atacar a un enemigo a corta distancia.
- Si hay más de 3 Soldados contiguos (en cualquier dirección) se comportan como un Batallón y PUEDEN moverse los 3 al mismo tiempo en el mismo turno. [Esto significa que cada uno de los soldados se va a mover en la dirección solicitada. En caso que uno no pueda moverse al casillero, únicamente ese Soldado se quedará quieto, y los demás si se moverán]

        
**Jinete**

- Costo: 3
Atributos
- Vida: 100
- Daño cuerpo a cuerpo: 5
- Daño a distancia: 15
_Comportamiento_
- Si hay al menos un Soldado de Infantería aliado cerca o no hay ningún enemigo cerca, su arma de ataque es un Arco y Flecha y únicamente puede atacar a enemigos en distancia media..
- Si no hay ningún aliado cercano y hay enemigos cercanos , su arma de ataque es una Espada y únicamente puede atacar a enemigos en distancia corta.


**Curandero**

- Costo: 2
Atributos
- Vida: 75
- Curación: 15
_Comportamiento_
- Puede curar a una unidad Aliada (menos a la Catapulta) en una distancia cercana.


**Catapulta**
- Costo: 5
Atributos
- Vida: 50
- Daño cuerpo a cuerpo: 0
- Daño a distancia: 20
_Comportamiento_
- No puede moverse en toda la partida.
- Ataca en una distancia lejana únicamente. [Puede dañar tanto a Enemigos como Aliados]
- Causa daño a la primera unidad enemiga alcanzada, y a todas las unidades directamente contiguas, y si a su vez la segunda unidad tiene otra unidad contigua, también causa el mismo daño (y así sucesivamente)

## 3.2. Flujo del programa
### Fase inicial (una por cada jugador): 
Cada jugador selecciona su nombre y posiciona en su lado del tablero las entidades que desee y dura hasta que lo anuncia el jugador.
### Fase de juego: 
Cuando ambos jugadores finalizaron su Fase inicial, se inicia ésta fase, la cual dura hasta que alguno de los jugadores gana. Consta de un turno por vez por usuario. El usuario que inicia es seleccionado de manera aleatoria.

## 3.3. Distancias
**Distancia Cercana:** consta de una distancia de 1 a 2 casilleros (en cualquier dirección)
**Distancia Media:** consta de una distancia de 3 a 5 (en cualquier dirección)
**Distancia Lejana:** consta de una distancia de 6 a Infinito (en cualquier dirección)
