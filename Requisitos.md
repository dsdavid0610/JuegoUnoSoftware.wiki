## Requisitos Funcionales
| Código | Descripción | 
| - | - | 
| RF 01 | El sistema debe permitir ingresar el nombre del jugador y seleccionar la cantidad de robost para comenzar una partida | 
| RF 02 | El sistema debe preparar un mazo y repartir siete cartas a cada participante al comenzar la partida|
| RF 03 | El sistema debe mostrar las cartas que tiene el jugador en su mano y la carta que está sobre la mesa | 
| RF 04 | El sistema debe comprobar si una carta se puede jugar teniendo en cuenta el color o el número de la carta en la mesa, así como las reglas de los comodines, si la carta que pone no es valida, le aparece un mensaje de "Error" | 
| RF 05 | El sistema debe aplicar los efectos de las cartas especiales, como Salta, Reserva, +2, +4 y Cambio de color, respetando las reglas implementadas para las penalizaciones acumuladas | 
| RF 06 | El sistema debe permitir robar cartas cuando sea necesario y controlar los turnos, indicando qué participante debe jugar en cada momento|
| RF 07 | El sistema debe permitir anunciar UNO mediante un botón cuando al jugador le quede una sola carta. Si no lo hace a tiempo, el sistema le aplica una penalización de dos cartas| 
| RF 08 | El sistema debe permitir que los robots pueden elegir las cartas que van a jugar y los colores que van a utilizar (Estrategia) | 
| RF 09 | El sistema debe determinar quién ganó al finalizar una ronda, calcular los puntos correspondientes y acumularlos hasta que un participante alcance o supere los 250 puntos | 
| RF 10 | El sistema debe notificar los "problemas" que se puedan presentar durante la partida para mantener actualizada la información mostrada en la interfaz gráfica| 

## Requisitos No Funcionales
| Código | Descripción | 
| - | - | 
| RNF 01 | El sistema debe contar con una interfaz gráfica sencilla e intuitiva que permita al jugador comprender fácilmente las opciones y el desarrollo de la partida _RNF - Usabilidad_ |
| RNF 02 | El sistema debe ejecutar las acciones del juego, como repartir cartas, validar jugadar, cambiar turnos en un tiempo máximo de 2 segundos  _RNF - Rendimiento_ |
| RNF 03 | El sistema debe garantizar que las reglas del juego, los turnos, las penalizaciones y los puntajes se apliquen correctamente durante toda la partida _RNF - Fiabilidad_ |
| RNF 04 | El código debe mantener el código organizado mediante paquetes y clases para facilitar modificaciones y mejoras futuras _RNF - Mantenibilidad_|
| RNF 05 | El sistema debe utilizar patrones de diseño que permitan incorporar nuevas funcionalidades y participantes sin requerir modificaciones significativas en la estructura existente del programa _RNF - Escabilidad_ |
