Diagrama De Clases Patrón Strategy — Juego Uno
## Diagrama de Diseño Conceptual

<p align="center">
  <a href="https://github.com/user-attachments/assets/d659dad6-1091-4968-97f6-39a49519a813">
    Abrir imagen en tamaño original
  </a>
</p>

<a href="https://github.com/user-attachments/assets/d659dad6-1091-4968-97f6-39a49519a813">
  <img
    src="https://github.com/user-attachments/assets/d659dad6-1091-4968-97f6-39a49519a813"
    width="100%"
  />
</a>


```mermaid
classDiagram
direction TB

class Jugador {
    <<Context>>
    -String nombre
    -List~Carta~ mano
    -EstrategiaRobot estrategia
    -int puntos
    +Jugador(nombre: String)
    +esRobot() boolean
    +getEstrategia() EstrategiaRobot
    +agregarCarta(carta: Carta) void
    +eliminarCarta(carta: Carta) void
    +calcularPuntosMano() int
}

class EstrategiaRobot {
    <<interface Strategy>>
    +elegirCarta(juego: JuegoUno, jugador: Jugador) Optional
    +elegirColor(jugador: Jugador) String
}

class RobotEstandar {
    <<ConcreteStrategy>>
    -Random azar
    +elegirCarta(juego: JuegoUno, jugador: Jugador) Optional
    #prioridad(carta: Carta) int
    +elegirColor(jugador: Jugador) String
}

class RobotAgresivo {
    <<ConcreteStrategy>>
    #prioridad(carta: Carta) int
}

class JuegoUno {
    -Mazo mazo
    -List~Jugador~ jugadores
    -List~Carta~ pila
    +esJugadaValida(jugador: Jugador, carta: Carta) boolean
    +getCartaSuperior() Carta
    +getJugadorActual() Jugador
}

class Carta {
    -String color
    -String valor
    +puntos() int
    +esComodin() boolean
    +sePuedeJugarSobre(superior: Carta) boolean
}

class JuegoFacade {
    -JuegoUno juego
    +jugarTurnoRobot() ResultadoTurnoRobot
}

Jugador --> EstrategiaRobot : utiliza
RobotEstandar ..|> EstrategiaRobot
RobotAgresivo --|> RobotEstandar
RobotEstandar ..> JuegoUno : consulta reglas
RobotEstandar ..> Carta : evalúa cartas
JuegoFacade --> JuegoUno
JuegoUno o-- Carta
```