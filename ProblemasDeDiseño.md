## Problemas De Diseño

| Problema | Ejemplo en el juego | Consecuencia | 
| - | - | - |
| Creación de cartas | Crear cada tipo de carta directamente dentro de la lógica del juego | Código repetido y dificultad para agregar nuevos tipos de cartas |
| Construcción de partidas | Crear jugadores, mazos y configuraciones mediante constructores extensos | Objetos difíciles de congifurar y mantener |
| Acceso a la lógica | Permitir que la consola y la interfaz gráfica accedan directamente a muchas clases internas del juego | Acoplamiento entre interfaces y la lógica del juego | 
| Comportamiento de robots | Tener todas las decisiones de los robots dentro de una misma clase | Dificultad para modificar sus estrategias y/o incorporar nuevas estrategias | 
| Actualización de interfaces | Actualizar manualmente la información de la partida después de cada jugada | Información desactualizada y código repetido |