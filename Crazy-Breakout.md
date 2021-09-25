Descripción del juego

Breakout es un videojuego desarrollado por Steve Wozniak en el año 1976 y consiste en una barra ubicada en la parte inferior de la pantalla, la cual es controlada por el jugador (la puede mover de izquierda a derecha) intentando no dejar que un balón de color blanco salga por la parte inferior de la pantalla. Cuando el balón hace contacto con una barra, el balón es rebotado en diferente ángulo y velocidad. La idea es que la bola haga contacto y destruya los bloques que se encuentran en la parte superior de la pantalla. Conforme se destruyen más bloques se suman más puntos. El color del bloque determina la puntuación que se obtiene.

Descripción de algoritmos utilizados

Para la raqueta se crearon los métodos(movIzq, movDer, disparo, reducirRaqueta y aumentarRaqueta) y variables(ancho, largo, nuevoAncho y velocidad) necesarios para su funcionamiento, a continuación explicaremos cómo funciona cada uno de ellos:
-Tanto movDer y movIzq funcionan para mover la raqueta hacia la izquierda o derecha según desee el jugador.
-El método disparo es un tipo de indicador para que cuando se presiona la tecla espacio, se escriba un mensaje en consola("disparo") que significa que la bola comenzó a moverse.
-Los métodos reducirRaqueta y aumentarRaqueta, realizan su respectivo proceso para reducir o aumentar el tamaño de la raqueta.
-Las variables ancho y largo son de tipo int, las cuales indican las medidas iniciales de la raqueta y nuevoAncho es utilizada para poder reducir o aumentar el tamaño de la raqueta.
-La variable velocidad proporciona la velocidad que tendrá la raqueta. 

Para la bola:
-El método setLanzamiento retorna un booleano que se almacena en la variable "lanzada", ambas funcionan para indicar cuando la bola es diparada de la raqueta.
-segurRaqueta es un método que se encarga que la bola se mantenga junto a la raqueta cuando esta se mueve o cuando la bola se pierde, esta reaparece en la posición donde se encuentra la raqueta.
-El método movimiento, nos ayuda a determinar el movimiento de la bola y detectar la colisión con la raqueta.
-Las variables velocidadX y velocidadY, como su nombre lo indica, determinan la velocidad que tendrá la bola en el juego y la variable golpe nos retorna un true o false dependiendo si la bola colisiona con algún objeto.

Para los bloques: 
En la clase juego se realiza la creacion de los bloques, por medio de una funcion random (con numeros del 1 al 5) se eligen los bloques comunes, triples, dobles, profundos y sorpresa. La colision de los bloques se realizó en el metodo movimiento de la bola, anteriormente mencionado. 
Para la clasificacion de los bloques se utilizo un metodo llamado Clasificion, el cual dependiento el numero random anteriormente dicho, se clasifica respectivamente a sus bloques. 
Se utilizaron listas para almacenar las posiciones de cada bloque y asi identificarlos cuando la bola colisiona con cada uno, y se utilizo un iterador para recorrer dichas listas, ademas, se hizo uso del puntero para acceder al elemento de las listas y asi poder utilizar las posiciones almacenadas en ellas


*[Jira](https://spaceinvaderstec.atlassian.net/jira/software/projects/BREAK/boards/4)
*[Diagrama de clases](https://lucid.app/lucidchart/ef749fe1-a87b-436e-b738-aa5054fde3f7/edit?beaconFlowId=E4B6D4BF7E0F898A&page=0_0#)
