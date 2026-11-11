## Arquitectura General
La arquitectura del proyecto UNO se organiza separando la lógica del negocio de las interfaces de usuario, es decir, las reglas del juego se mantienen en un núcleo central que se puede utilizar tanto para la consola como para la interfaz gráfica

La arquitectura del proyecto UNO se divide en 3 partes principales:
1. Lógica del negocio (núcleo)
Es la parte principal del sistema donde se encuentran las clases encargadas de controlar el funcionamiento del juego UNO. Aparte de esto, se gestionan las reglas de los jugadores, de los turnos, de las cartas, de las penalizaciones y de las puntuaciones. Asimismo, se aplican los 5 patrones de diseño elegidos (Strategy, Observer, Factory Method, Facade, Builder)

2. Consola (Interfaz):
En esta parte, se permite el poder jugar mediante la terminal utilizando texto y opciones ingresadas por el usuario. Esta interfaz se comunica con el núcleo del sistema para iniciar partidas, mostrar información y ejecutar las acciones del jugador. Además, tiene como responsabilidad recibir las instrucciones del usuario y presentar los resultados sin tener que implementar nuevamente las reglas del juego

3. Interfaz Gráfica
Permite interactuar con el juego mediante ventanas, visuales, botones, cartas, entre otros. Se comunica con el mismo núcleo de la consola pero el cambio es que presenta la información de manera gráfica. Además, tiene como responsabilidad mostrar el estado de la partida y permitir que el usuario realice sus acciones mediante las visuales (botones, cartas, entre otros)