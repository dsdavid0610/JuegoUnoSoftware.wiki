## 2. Observer
* ## Problema Concreto Del Proyecto
Durante una partida de UNO, la información como lo es el jugador actual, las cartas de la mesa y la cantidad de cartas de cada participante cambia constantemente. Si cada parte de la interfaz tuviera que actualizarse manualmente podría ocurrir que se observe código repetido y podrían mostrarse datos desactualizados
* ## Descripción Del Patrón
Este patrón nos permite que una clase informe automáticamente a otras cuando ocurra un cambio importante. Asimismo, los elementos interesados reciben una notificación y pueden acualizar la información que muestran sin estar consultando constantemente el estado del juego
* ## Correspondencia Entre Los Roles Del Patrón Y Las Clases Del Proyecto
| Rol del patrón | Clase del proyecto |
| - | - |
| Sujeto | JuegoUno |
| Observer | ObserverJuego |
| Concrete Observer | TableroPanel |
* ## Alternativa
Se pensó en que se pudiera actualizar manualmente cada componente después de cada jugada. Se descartó ya que analizamos y concluimos que generaría dependencia entre la lógica del juego y las interfaces
* ## Ventajas
1. JuegoUno no necesita conocer los detalles interno de TableroPanel
2. Se pueden incorporar nuevos componentes que necesiten recibir información de la partida
3. Permite que el tableto muestre los cambios realizados durante el juego
4. Permite manejar los cambios en la forma de mostrar la información sin tener que modificar directamente la lógica del juego
5. Separa la lógica de la partida de la actualización de la interfaz gráfica
* ## Desventajas
1. Si JuegoUno notifica cada cambio (TODOS), TableroPanel puede actualizase incluso cuando no todos los cambios se necesiten ver 
2. Cuando ocurre un cambio puede verse necesario revisar el sujeto y cada observador para poder encontrar en donde está el error
3. Si un observador deja de utilizarse pero no se elimina, puede que permanezca y genere problemas de ejecución
* ## Relación Con Los Principios SOLID
| Principio | Relación | 
| - | - |
| S | JuegoUno se encarga de la lógica de la partida, mientras que TableroPanel se encagarfa de mostrar los cambios en la interfaz | 
| O | Permite agregar nuevos observadores sin tener que modificar la lógica principal de JuegoUno | 
| L | Cualquier clase que implemente ObservadorJuego puede utilizarse como observador, siempre que respete el comportamiento definido por la interfaz | 
| I | ObservadorJuego debe definir únicamente los métodos necesarios para recibir las notificaicones de los cambios de la partida | 
| D | JuegoUno se comunica con ObservadorJuego, en lugar de depende directamente de componentes gráficos como TableroPanel | 
* ## Conclusiones
