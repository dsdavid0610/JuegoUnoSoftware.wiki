## 3. Factory Method
* ## Problema Concreto Del Proyecto
Se necesita crear diferentes tipos de cartas (numéricas, comodines). Si la creación de cada carta se realizara directamente dentro de la lógica principal del juego, podría tener demasiadas responsabilidades y sería más díficil modificar la forma en que se crean las cartas
* ## Descripción Del Patrón
Este patrón permite separar la creación de objetos de la parte del programa que los utiliza. Además, este patrón se encarga de crear los diferentes tipos de cartas, evitandonos problemas de construcción directamente en la lógica principal del programa
* ## Correspondencia Entre Los Roles Del Patrón Y Las Clases Del Proyecto
| Rol del patrón | Clase del proyecto |
| - | - |
| Producto | Carta |
| Creador | Creador |
| Creador Concreto | CreadorNumerica, CreadorAccion, CreadoComodin |
* ## Alternativa
Se pensó en crear todas las cartas directamente utilizando carta (Constructor) dentro de JuegoUno. Se descartó ya que afectaría en la creación de objetos con las reglas y con las operaciones de la partida, es decir, haría que el código fuera menos organizado

* ## Ventajas
1. Permite quue la creación de cartas se realice desde FabricaCartas
2. Se tiene la opción de incorporar nuevos creadores para otros tipos de cartas sin modificar ni afectar la lógica de creación
3. Separa la lógica de creación de cartas de la lógica principal de la partida
4. Diferentes partes del proyecto pueden utilizar el mismo mecanismo para obtener cartas
5. Si cambia la forma de crear una carta, esta se puede modificar sin afectar el resto del juego
* ## Desventajas
1. Cada tipo de creación puede necesitar un creador concreto adicional
2. Si existen pocos tipos de objetos y su creación es sencilla, el patrón puede ser inncesario
3. Si se desea incorporar una nueva familia de cartas para ejecutar en el juego, puede que sea necesario crear nuevas clases
* ## Relación Con Los Principios SOLID
| Principio | Relación | 
| - | - |
| S | La creación de cartas está separada de la lógica que controla el desarrollo de la partida | 
| O | Permite incorporar nuevos tipos de creadores de cartas sin modificar directamente los creadores existentes | 
| L | Los diferentes creadores concretos deben poder utilizarse mediante la abstracción Creador | 
| I | La abstracción del creador debe contener únicamente los métodos necesarios para realizar la creación de cartas | 
| D | Las partes del sistema que necesitan crear cartas pueden depender de la abstracción del creador y no de las clases concretas que construyen cada tipo de carta | 
* ## Conclusiones