## 4. Facade
* ## Problema Concreto Del Proyecto
El proyecto en general necesita guardar información de las partidas terminadas, asi mismo, consultarlas. Al realizar directamente todas las operaciones de lectura, cálculo y escritura dese la interfaz gráfica haría que esta tuviera muchas responsabilidad y haría que dependiera del almacenamiento
* ## Descripción Del Patrón
Este patrón proporciona una interfaz sencilla para utilizar un conjunto de operaciones que puedan ser más complejas. Nos permite manejar el historial de partidas sin que otras partes del programa conozcan el archivo CSV
* ## Correspondencia Entre Los Roles Del Patrón Y Las Clases Del Proyecto
| Rol del patrón | Clase del proyecto |
| - | - |
| Facade | HistorialFacade |
| Subsistema | Files, path y StandardCharsets (Java) |
| Cliente | VentanaUno |
* ## Alternativa
Inicialmente se consideró realizar las operaciones de lectura y de escrituro desde VentanaUno. Se descartó porque se mezclarían las responsabilidades de la interfaz gráfica con las del almacenamiento de la información
* ## Ventajas
1. Permite que VentanaUno gestione el historial de partidas mediante HistorialFacade sin la necesidad de utilizar todas las operaciones de archivos
2. Evita que la interfaz gráfica dependa directamente de los detalles de lectura y escritura
3. Separa las operaciones del historial de las responsabilidades de la interfaz gráfica
4. Si cambia la forma de guardar o consultar el historial, se pueden realizar modificaciones principalmente en HistorialFacade
5. Reúne en una sola clase las operaciones relacionadas con la gestión del historial
* ## Desventajas
1. Si se agregan demasiadas operaciones, HistorialFacade puede terminar con las responsabilidades separadas
2. Al simplificar las operaciones, algunos detalles de los errores del subsistema pueden quedar menos visibles para el cliente
3. Únicamente facilita su utilización ya que las operaciones internas de lectura, escritura y manejo de archivos siguen existiendo
* ## Relación Con Los Principios SOLID
| Principio | Relación | 
| - | - |
| S | HistorialFacade se encarga de centralizar las operaciones del historial, mientras que VentanaUno mantiene la responsabilidad de gestionar la interfaz gráfica | 
| O | Permite ampliar las operaciones disponibles mediante el facade sin modificar directamente el código de VentanaUno | 
| L | No necesita Sustitución de Liskov ya que no se requiere herencia ni sustitución de clases | 
| I | No necesita Segregación de Interfaces ya que el facade busca simplificar, más no separar  | 
| D | Ayuda a simplificar las clases utilizadas en VentanaUno para gestionar archivos | 
* ## Conclusiones