## Problemas De Diseño

| Problema | Ejemplo en el juego | Consecuencia | 
| - | - | - |
| Creación de cartas | Crear cada tipo de carta directamente dentro de la lógica del juego | Código repetido y difícil de ampliar |
| Construcción de partidas | Crear jugadores, mazos y configuraciones mediante constructores extensos | Objetos difíciles de congifurar y mantener |
| Acceso a la lógica | Consola accediendo directamente a muchas clases internas | Acoplamiento entre interfaces y lógica del juego | 
| Comportamiento de robots | Tener todas las decisiones de los robots dentro de una misma clase | Dificultad para modificar sus estrategias | 
| Actualización de interfaces | Actualizar manualmente la información después de cada jugada | Información desactualizada y código repetido |