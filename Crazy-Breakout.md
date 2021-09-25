Descripción del juego

Breakout es un videojuego desarrollado por Steve Wozniak en el año 1976 y consiste en una barra ubicada en la parte inferior de la pantalla, la cual es controlada por el jugador (la puede mover de izquierda a derecha) intentando no dejar que un balón de color blanco salga por la parte inferior de la pantalla. Cuando el balón hace contacto con una barra, el balón es rebotado en diferente ángulo y velocidad. La idea es que la bola haga contacto y destruya los bloques que se encuentran en la parte superior de la pantalla. Conforme se destruyen más bloques se suman más puntos. El color del bloque determina la puntuación que se obtiene.

Descripción de algoritmos utilizados

Para la raqueta se crearon los métodos(movIzq, movDer, disparo, reducirRaqueta y aumentarRaqueta) y variables(ancho, largo, nuevoAncho y velocidad) necesarios para su funcionamiento, a continuación explicaremos cómo funciona cada uno de ellos:
-Tanto movDer y movIzq funcionan para mover la raqueta hacia la izquierda o derecha según desee el jugador.
-El método disparo es un tipo de indicador para que cuando se presiona la tecla espacio, se escriba un mensaje en consola("disparo") que significa que la bola comenzó a moverse.
-Los métodos reducirRaqueta y aumentarRaqueta, realizan su respectivo proceso para reducir o aumentar el tamaño de la raqueta.
-Las variables ancho y largo son de tipo int, las cuales indican las medidas iniciales de la raqueta y nuevoAncho es utilizada para poder reducir o aumentar el tamaño de la raqueta.
-La variable velocidad proporciona la velocidad que tendrá la raqueta. 


*[Jira](https://spaceinvaderstec.atlassian.net/jira/software/projects/BREAK/boards/4)
*[Diagrama de clases](https://lucid.app/lucidchart/ef749fe1-a87b-436e-b738-aa5054fde3f7/edit?beaconFlowId=E4B6D4BF7E0F898A&page=0_0#)
