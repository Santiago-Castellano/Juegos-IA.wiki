# Ta-Te-Ti

## [Solución](https://github.com/Santiago-Castellano/Juegos-IA/blob/master/tateti.py)

### Explicación
En cada ronda se corre un algoritmo de Hill Climbing para obtener la jugada de la IA. 
#### Estado
El estado esta compuesto por una tupla:
* Posición de la jugada, se inicializa de manera aleatoria con las posiciones disponibles en cada ronda.
* Como se encuentra el tablero.

##### Estado inicial
| Posición de la jugada | Tablero |
|-----------------------|---------|
| (x,y) | ((0,0,0),(0,0,0),(0,0,0)) |

El tablero se va actualizando en cada ronda de juego.


#### Acciones
Las acciones son las posiciones donde se puede jugar, es decir, que no están ocupadas.

#### ¿Qué implica aplicar una acción?
Al aplicar una acción se cambia la Posición de la jugada del estado por la de la acción.

#### ¿Qué tan bueno es un estado?
Hago la suma de:
* La cantidad de veces que gana o esta por ganar la IA.
* Menos la cantidad de veces que gana o esta por ganar el jugador.
##### ¿Cómo sabemos cuando alguien va a ganar o gana?
En el tablero se anota un 1 en las posiciones donde juega la IA y un -1 donde juega el Usuario. Entonces haciendo la suma de las combinaciones que dan TaTeTi sabemos que si la suma da 3 o -3 alguien gano y si da 2 o -2 puede ser que alguien gane en la próxima ronda.