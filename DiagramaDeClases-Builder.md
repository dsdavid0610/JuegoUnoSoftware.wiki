Diagrama De Clases Patrón Builder — Juego Uno

<p align="center">
  <a href="https://github.com/user-attachments/assets/df810c6b-9ba2-4bbc-aabd-07f1942a09b6">
    Abrir imagen en tamaño original
  </a>
</p>

<a href="https://github.com/user-attachments/assets/df810c6b-9ba2-4bbc-aabd-07f1942a09b6">
  <img
    src="https://github.com/user-attachments/assets/df810c6b-9ba2-4bbc-aabd-07f1942a09b6"
    width="100%"
  />
</a>

```mermaid
classDiagram
direction TB

class JuegoFacade {
    <<Client / Director>>
    -JuegoUno juego
    -Path archivoHistorial
    +iniciarPartida(nombre: String, robots: int) void
    +jugarCarta(carta: Carta) void
    +nuevaRonda() void
    +guardarHistorial() void
}

class PartidaBuilder {
    <<Builder>>
    -String nombreHumano
    -int cantidadRobots
    -List~FabricaCartas~ fabricas
    +MIN_ROBOTS: int
    +MAX_ROBOTS: int
    +conJugadorHumano(nombre: String) PartidaBuilder
    +conRobots(cantidad: int) PartidaBuilder
    +conFabricas(fabricas: List) PartidaBuilder
    +build() JuegoUno
}

class JuegoUno {
    <<Product>>
    -Mazo mazo
    -List~Jugador~ jugadores
    -List~Carta~ pila
    -List~ObservadorJuego~ observadores
    +agregarObservador(obs: ObservadorJuego) void
    +iniciarJuego() void
    +nuevaRonda() void
    +jugarCarta(carta: Carta) void
    +robarCarta() Carta
    +esJugadaValida(jugador: Jugador, carta: Carta) boolean
}

class Jugador {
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

class RobotEstandar {
    -Random azar
    +elegirCarta(juego: JuegoUno, jugador: Jugador) Optional
    #prioridad(carta: Carta) int
    +elegirColor(jugador: Jugador) String
}

class RobotAgresivo {
    #prioridad(carta: Carta) int
}

class EstrategiaRobot {
    <<interface>>
    +elegirCarta(juego: JuegoUno, jugador: Jugador) Optional
    +elegirColor(jugador: Jugador) String
}

class FabricaCartas {
    <<abstract>>
    +crearCarta(color: String, valor: String) Carta
    +crearGrupo() List
}

class FabricaCartasNumericas {
    +crearCarta(color: String, valor: String) Carta
    +crearGrupo() List
}

class FabricaCartasEspeciales {
    +crearCarta(color: String, valor: String) Carta
    +crearGrupo() List
}

class Carta {
    -String color
    -String valor
    +puntos() int
    +esComodin() boolean
    +sePuedeJugarSobre(superior: Carta) boolean
}

JuegoFacade ..> PartidaBuilder : configura
PartidaBuilder ..> JuegoUno : construye
PartidaBuilder ..> Jugador : crea jugadores
PartidaBuilder ..> RobotEstandar : asigna estrategia
PartidaBuilder ..> RobotAgresivo : asigna estrategia
PartidaBuilder o-- FabricaCartas : utiliza

JuegoUno o-- Jugador
Jugador --> EstrategiaRobot
RobotEstandar ..|> EstrategiaRobot
RobotAgresivo --|> RobotEstandar

FabricaCartasNumericas --|> FabricaCartas
FabricaCartasEspeciales --|> FabricaCartas
FabricaCartas ..> Carta
JuegoUno o-- Carta
```