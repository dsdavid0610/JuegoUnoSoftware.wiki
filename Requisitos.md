## Requisitos Funcionales
| Código | Descripción | 
| - | - | 
| RF 01 | El sistema permite ingresar el nombre del jugador para comenzar una partida contra tres robots controlados por la computadora| 
| RF 02 | Al comenzara la partida, el sistema prepara un mazo y reparte siete cartas a cada participante |
| RF 03 | El jugador puede ver las cartas que tiene en su mano y la carta que está sobre la mesa para saber cuáles puede jugar| 
| RF 04 | El sistema comprueba si una carta se puede jugar teniendo en cuenta el color o el número de la carta en la mesa, así como las reglas de los comodines, si la carta que pone no es valida, le aparece un mensaje de "error" | 
| RF 05 | El sistema aplica los efectos de las cartas especiales, como Salta, Reserva, +2, +4 y Cambio de color, respetando las reglas implementadas para las penalizaciones acumuladas | 
| RF 06 | El sistema permite robar cartas cuando sea necesario y controla los turnos, indicando qué participante debe jugar en cada momento|
| RF 07 | Cuando al jugador le quede una sola carta debe anunciar haciéndole click en ¡UNO!. Si no lo hace a tiempo, el sistema le aplica una penalización de dos cartas| 
| RF 08 | Los tres robots pueden elegir las cartas que van a jugar y los colores que van a utilizar | 
| RF 09 | Al finalizar una ronda, el sistema determina quién ganó, calcula los puntos correspondientes y acumula el puntaje hasta que un participante alcance o supere los 250 puntos | 
| RF 10 | El sistema permite guardar y consultar la información de los jugadores y las partidas mediante DAO, y utiliza DTO para cambiar datos entre la lógica del juego y la interfaz gráfica| 

## Requisitos No Funcionales
| Código | Descripción | 
| - | - | 
| RNF 01 | El sistema debe contar con una interfaz gráfica sencilla e intuitiva que permita al jugador comprender fácilmente las opciones y el desarrollo de la partida _RNF - Usabilidad_ |
| RNF 02 | El sistema debe ejecutar las acciones del juego, como repartir cartas, validar jugadar, cambiar turnos en un tiempo máximo de 2 segundos  _RNF - Rendimiento_ |
| RNF 03 | El sistema debe garantizar que las reglas del juego, los turnos, las penalizaciones y los puntajes se apliquen correctamente durante toda la partida _RNF - Fiabilidad |
| RNF 04 | El código debe estar organizado mediante una estructura de paquetes y utilizar los patrones DTO y DAO, facilitando futuras modificaciones y mejoras _RNF - Mantenibilidad_ |
| RNF 05 | El sistema debe implementar patrones de diseño que permitan incorporar nuevas funcionalidades y participantes sin requerir modificaciones significativas en la estructura existente del programa _RNF - Escabilidad_ |