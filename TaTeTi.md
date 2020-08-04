# Ta-Te-Ti

## [Solución](https://github.com/Santiago-Castellano/Juegos-IA/blob/master/tateti.py)

### Explicación
En cada ronda se corre un algoritmo de Hill Climbing para obtener la mejor jugada que se puede hacer. 
#### Estado
El estado esta compuesto por una tupla:
* Posición donde se va a jugar.
* Como se encuentra el tablero.


#### Acciones
Las acciones son las posiciones donde se puede jugar, es decir, que no están ocupadas.

#### ¿Qué tan bueno es un estado?
Hago la suma de:
* La cantidad de veces que gana o esta por ganar la IA.
* Menos la cantidad de veces que gana o esta por ganar el jugador.
##### ¿Cómo sabemos cuando alguien va a ganar o gana?
En el tablero se anota un 1 en las posiciones donde juega la IA y un -1 donde juega el Usuario.