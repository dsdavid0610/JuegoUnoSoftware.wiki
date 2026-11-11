## 5. Builder
* ## Problema Concreto Del Proyecto
Al iniciar una partida de UNO es necesario configurar datos como el nombre del jugador, la cantidad de robots y los puntos necesarios para ganar. Al momento de realizar estos datos con un constructor, solo tendremos una confusión para entender los paramétros 
* ## Descripción Del Patrón
Este patrón permite construir un objeto paso a paso configurando sus características antes de crearlo. Esto con el fin de organizar los datos, validar la configuración y establecer los valores predeterminados antes de iniciar una partida
* ## Correspondencia Entre Los Roles Del Patrón Y Las Clases Del Proyecto
| Rol del patrón | Clase del proyecto |
| - | - |
| Builder | ConfiguracionPartida.Builder |
| Producto | ConfiguracionPartida |
| Cliente | VentanaUno |
* ## Alternativa
Se consideró utilizar un constructor que recibiera todos los datos de configuración al mismo tiempo. Se descartó ya que al hacer esto solo lograriamos que algunos valores solo tengan y/o puedan utilizar configuraciones predeterminadas
* ## Ventajas
1. Permite establecer diferentes valores como el nombre del jugador, la cantidad de robots y los puntos necesarios para ganar
2. Permite establecer los valores paso a paso y controlar mejor la configuración final
3. Se pueden establecer condiciones para evitar configuraciones incorrectas antes de construir el objeto
4. Los métodos permiten identificar fácilmente qué valor se está configurando
5. Se pueden crear partidas con diferentes características según lo que decida el usuario 
* ## Desventajas
1. Se necesita implementar una clase Builder y sus métodos de configuración
2. Si una clase tiene pocos atributos, utilizar Builder puede agregar problemas de manera significativa
3. Es necesario definir los métodos para configurar y construir el objeto
* ## Relación Con Los Principios SOLID
| Principio | Relación | 
| - | - |
| S |  | 
| O |  | 
| L |  | 
| I |  | 
| D |  | 
* ## Conclusiones