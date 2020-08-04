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
* La cantidad de veces que gana la IA o esta por ganar.
* Menos la cantidad de veces que ganar o esta por ganar el jugador.