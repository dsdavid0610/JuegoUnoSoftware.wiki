Diagrama De Clases Patrón Facade — Juego Uno

<p align="center">
  <a href="https://github.com/user-attachments/assets/beee0c1d-b3ae-4686-b4e8-8e105e788104">
    Abrir imagen en tamaño original
  </a>
</p>

<a href="https://github.com/user-attachments/assets/beee0c1d-b3ae-4686-b4e8-8e105e788104">
  <img
    src="https://github.com/user-attachments/assets/beee0c1d-b3ae-4686-b4e8-8e105e788104"
    width="100%"
  />
</a>


```mermaid
classDiagram
direction TB

class VentanaUno {
    <<Client>>
    -JuegoFacade juego
    -MenuPanel menu
    -TableroPanel tablero
    -ResultadoPanel resultado
    -JFrame ventana
    +VentanaUno()
    +iniciar(nombre: String, robots: int) void
    +jugar(carta: Carta) void
    +robar() void
    +decirUno() void
    +botonFin() void
    +volverMenu() void
    +actualizar(evento: String) void
    +mostrarMenu() void
    +mostrarTablero() void
    +mostrarResultado() void
}

class MenuPanel {
    -JTextField campoNombre
    -JComboBox cantidadRobots
    -JButton botonIniciar
    -JLabel titulo
    +MenuPanel()
    +crearComponentes() void
    +obtenerNombre() String
    +obtenerCantidadRobots() int
    +mostrarError(mensaje: String) void
    +limpiarCampos() void
}

class TableroPanel {
    -JPanel panelJugadores
    -JPanel panelMano
    -JPanel panelCentro
    -JLabel etiquetaTurno
    -JLabel etiquetaEstado
    -JButton botonRobar
    -JButton botonUno
    -JButton botonFinalizar
    -List~Carta~ cartasJugador
    +TableroPanel()
    +actualizarTablero() void
    +mostrarJugadores() void
    +mostrarMano() void
    +mostrarCartaSuperior(carta: Carta) void
    +mostrarTurno(nombre: String) void
    +mostrarMensaje(mensaje: String) void
    +habilitarBotones() void
    +deshabilitarBotones() void
    +limpiarTablero() void
}

class ResultadoPanel {
    -JLabel etiquetaGanador
    -JLabel etiquetaPuntos
    -JTextArea areaResultados
    -JButton botonNuevaRonda
    -JButton botonMenu
    +ResultadoPanel()
    +mostrarGanador(nombre: String) void
    +mostrarPuntajes() void
    +mostrarResultados(texto: String) void
    +limpiarResultados() void
}

class JuegoFacade {
    <<Facade>>
    -JuegoUno juego
    -Path archivoHistorial
    +iniciarPartida(nombre: String, robots: int) void
    +jugarCarta(carta: Carta) void
    +cambiarColor(color: String) void
    +robarCarta() Carta
    +decirUno() void
    +nuevaRonda() void
    +jugarTurnoRobot() ResultadoTurnoRobot
    +guardarHistorial() void
    +textoHistorial() String
}

class ResultadoTurnoRobot {
    <<record>>
    +boolean jugoCarta
}

class JuegoUno {
    -Mazo mazo
    -List~Jugador~ jugadores
    -List~Carta~ pila
    -List~ObservadorJuego~ observadores
    +iniciarJuego() void
    +nuevaRonda() void
    +jugarCarta(carta: Carta) void
    +esJugadaValida(jugador: Jugador, carta: Carta) boolean
    +robarCarta() Carta
    +cambiarColor(color: String) void
    +decirUno() void
    +agregarObservador(obs: ObservadorJuego) void
    +quitarObservador(obs: ObservadorJuego) void
}

class PartidaBuilder {
    <<Builder>>
    -String nombreHumano
    -int cantidadRobots
    -List~FabricaCartas~ fabricas
    +conJugadorHumano(nombre: String) PartidaBuilder
    +conRobots(cantidad: int) PartidaBuilder
    +conFabricas(fabricas: List) PartidaBuilder
    +build() JuegoUno
}

class Jugador {
    -String nombre
    -List~Carta~ mano
    -EstrategiaRobot estrategia
    -int puntos
    +esRobot() boolean
    +getEstrategia() EstrategiaRobot
    +agregarCarta(carta: Carta) void
    +eliminarCarta(carta: Carta) void
    +calcularPuntosMano() int
}

class Carta {
    -String color
    -String valor
    +puntos() int
    +esComodin() boolean
    +sePuedeJugarSobre(superior: Carta) boolean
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

VentanaUno --> JuegoFacade
MenuPanel ..> VentanaUno
TableroPanel ..> VentanaUno
ResultadoPanel ..> VentanaUno

JuegoFacade --> JuegoUno
JuegoFacade ..> PartidaBuilder
JuegoFacade ..> ResultadoTurnoRobot

JuegoUno o-- Jugador
JuegoUno o-- Carta
Jugador --> EstrategiaRobot
JuegoUno o-- FabricaCartas
```