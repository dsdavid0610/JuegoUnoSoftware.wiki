## 1. Strategy
* ## Problema Concreto Del Proyecto
En el juego Uno participan robots controlados por la computadora. Cada robot puede tomar decisiones diferentes al momento de seleccionar una carta, robar o elegir un color. Si todas estas decisiones estuvieran programadas dentro de una sola clase, sería difícil modiciar su comportamiento o agregar nuevas formas de jugar.
* ## Descripción Del Patrón
El patrón Strategy permite tener diferentes formas de realizar una misma tarea sin necesidad de modificar la lógica principal del programa. Esto hace que cada estrategia se desarrolle por separado y se pueda cambiar dependiendo de lo que se necesite en el juego/partida
* ## Correspondencia Entre Los Roles Del Patrón Y Las Clases Del Proyecto
| Rol del patrón | Clase del proyecto |
| - | - | 
| Strategy | EstrategiaRobot | 
| Concrete Strategy | RobotEstandar y RobotAgresivo | 
| Context | Jugador |
* ## Alternativa
Se definio implementar todas las decisiones de los robots mediantes condicionales (if y else) dentro de una sola clase. Se descartó porque aumentaría el tamaño del código y dificultaría agregar nuevas estrategias sin modificar las existentes

* ## Ventajas
1.	Facilita agregar nuevas estrategias: Permite modificar e implementar nuevos comportamientos para los robots sin tener que midificar toda la lógica del juego
2.	Reduce el uso de condicionales: Evita que al poner if, else, entre otros, se genere un código bastante extenso
3.	Mejora la organización del código: Cada estrategia tiene su propia clase y responsabilidad
4.	Permite cmodificar el comportamiento: Se puede seleccionar otra estrategia para un robot sin modificar las demás clases
5.	Facilita las pruebas: Cada estrategia se puede probar de manera independiente

* ## Desventajas
1.	El sistema debe decidir qué comportamiento utiliza para cada robot
2.	Para entender cómo juega un robot es posible que sea necesario revisar varias clases
3.	Si se desean colocar varias estrategias, puede ser más difícil comprender cómo se relacionan entre sí

* ## Relación Con Los Principios SOLID
| Principio | Relación |
| - | - |
| S | Cada estrategia tiene una responsabilidad específica que es definir cómo debe jugar un robot |
| O | Permite agregar nuevas estrategias como RobotDefensivo sin necesidad de mofidicar las estrategias existentes |
| L | Las diferentes estrategias pueden utilizarse mediante EstrategiaRobot siempre y cuando respeten el comportamiento definido por esa interfaz |
| I | EstrategiaRobot debe implementar únicamente los métodos necesarios para definir el comportamiento de los robots |
| D | Jugador debe depender de EstrategiaRobot y no directamente de RobotEstandar |

