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
1.
2. 
3.
* ## Relación Con Los Principios SOLID