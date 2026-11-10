## Relación con los principios SOLID
| Principio | Relación |
| - | - |
| S | Cada estrategia tiene una responsabilidad específica que es definir cómo debe jugar un robot |
| O | Permite agregar nuevas estrategias como RobotDefensivo sin necesidad de mofidicar las estrategias existentes |
| L | Las diferentes estrategias pueden utilizarse mediante EstrategiaRobot siempre y cuando respeten el comportamiento definido por esa interfaz |
| I | EstrategiaRobot debe implementar únicamente los métodos necesarios para definir el comportamiento de los robots |
| D | Jugador debe depender de EstrategiaRobot y no directamente de RobotEstandar |