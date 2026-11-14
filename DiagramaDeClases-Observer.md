Diagrama De Clases Patrón Observer — Juego Uno

<p align="center">
  <a href="https://github.com/user-attachments/assets/8d5627ec-2bb6-4f4a-9028-e22f5def1c66">
    Abrir imagen en tamaño original
  </a>
</p>

<a href="https://github.com/user-attachments/assets/8d5627ec-2bb6-4f4a-9028-e22f5def1c66">
  <img
    src="https://github.com/user-attachments/assets/8d5627ec-2bb6-4f4a-9028-e22f5def1c66"
    width="100%"
  />
</a>


```mermaid
classDiagram
direction TB

class JuegoUno {
    <<Subject>>
    -Mazo mazo
    -List~Jugador~ jugadores
    -List~Carta~ pila
    -List~ObservadorJuego~ observadores
    +agregarObservador(obs: ObservadorJuego) void
    +quitarObservador(obs: ObservadorJuego) void
    -notificar(evento: String) void
    +iniciarJuego() void
    +nuevaRonda() void
    +jugarCarta(carta: Carta) void
    +robarCarta() Carta
    +cambiarColor(color: String) void
    +decirUno() void
    +esJugadaValida(jugador: Jugador, carta: Carta) boolean
}

class ObservadorJuego {
    <<interface Observer>>
    +actualizar(evento: String) void
}

class VentanaUno {
    <<ConcreteObserver>>
    -JuegoFacade juego
    -MenuPanel menu
    -TableroPanel tablero
    -ResultadoPanel resultado
    +VentanaUno()
    +actualizar(evento: String) void
    +iniciar(nombre: String, robots: int) void
    +jugar(carta: Carta) void
    +robar() void
    +decirUno() void
    +volverMenu() void
    +mostrarTablero() void
    +mostrarResultado() void
}

class JuegoFacade {
    -JuegoUno juego
    -Path archivoHistorial
    +agregarObservador(obs: ObservadorJuego) void
    +iniciarPartida(nombre: String, robots: int) void
    +jugarCarta(carta: Carta) void
    +robarCarta() Carta
    +guardarHistorial() void
    +textoHistorial() String
}

class TableroPanel {
    -JPanel panelJugadores
    -JPanel panelMano
    -JPanel panelCentro
    -JLabel etiquetaTurno
    -JLabel etiquetaEstado
    -List~Carta~ cartasJugador
    +TableroPanel()
    +actualizarTablero() void
    +mostrarJugadores() void
    +mostrarMano() void
    +mostrarCartaSuperior(carta: Carta) void
    +mostrarTurno(nombre: String) void
    +mostrarMensaje(mensaje: String) void
    +limpiarTablero() void
}

JuegoUno o-- "0..*" ObservadorJuego : mantiene
VentanaUno ..|> ObservadorJuego
JuegoFacade --> JuegoUno
JuegoFacade ..> ObservadorJuego : registra
VentanaUno --> TableroPanel : actualiza
```