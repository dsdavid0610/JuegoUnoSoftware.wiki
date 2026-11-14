Diagrama De Clases General – Juego Uno

<p align="center">
  <a href="https://github.com/user-attachments/assets/91dd17d7-c357-4e94-bd85-cb282385406f">
    Abrir imagen en tamaño original
  </a>
</p>

<a href="https://github.com/user-attachments/assets/91dd17d7-c357-4e94-bd85-cb282385406f">
  <img
    src="https://github.com/user-attachments/assets/91dd17d7-c357-4e94-bd85-cb282385406f"
    width="100%"
  />
</a>

```mermaid
classDiagram
direction TB

class VentanaUno {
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

class DibujoCartas {
    -Carta carta
    -int ancho
    -int alto
    -boolean seleccionada
    +DibujoCartas(carta: Carta)
    +paintComponent(g: Graphics) void
    +dibujarCarta(g: Graphics) void
    +dibujarColor(g: Graphics) void
    +dibujarValor(g: Graphics) void
    +setSeleccionada(valor: boolean) void
}

class JuegoFacade {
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

class PartidaBuilder {
    -String nombreHumano
    -int cantidadRobots
    -List~FabricaCartas~ fabricas
    +conJugadorHumano(nombre: String) PartidaBuilder
    +conRobots(cantidad: int) PartidaBuilder
    +conFabricas(fabricas: List) PartidaBuilder
    +build() JuegoUno
}

class JuegoUno {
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
    +esJugadaValida(jugador: Jugador, carta: Carta) boolean
    +robarCarta() Carta
    +cambiarColor(color: String) void
    +decirUno() void
}

class Mazo {
    -List~FabricaCartas~ fabricas
    -List~Carta~ cartas
    +reiniciar() void
    +barajar() void
    +robar() Carta
    +reponer(descartes: List) void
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

class RobotEstandar {
    -Random azar
    +elegirCarta(juego: JuegoUno, jugador: Jugador) Optional
    #prioridad(carta: Carta) int
    +elegirColor(jugador: Jugador) String
}

class RobotAgresivo {
    #prioridad(carta: Carta) int
}

class ObservadorJuego {
    <<interface>>
    +actualizar(evento: String) void
}

class FabricaCartas {
    <<abstract>>
    +crearCarta(color: String, valor: String) Carta
    +crearGrupo() List
    #coloresNormales() List
}

class FabricaCartasNumericas {
    +crearCarta(color: String, valor: String) Carta
    +crearGrupo() List
}

class FabricaCartasEspeciales {
    +crearCarta(color: String, valor: String) Carta
    +crearGrupo() List
}

class ColorCarta {
    <<enumeration>>
    ROJO
    AZUL
    VERDE
    AMARILLO
    NEGRO
}

class TipoCarta {
    <<enumeration>>
    NUMERICA
    SALTO
    REVERSA
    MAS_DOS
    COMODIN
    MAS_CUATRO
}

VentanaUno --> MenuPanel
VentanaUno --> TableroPanel
VentanaUno --> ResultadoPanel
VentanaUno --> JuegoFacade
VentanaUno ..|> ObservadorJuego

TableroPanel --> DibujoCartas
JuegoFacade --> JuegoUno
JuegoFacade ..> PartidaBuilder
JuegoFacade ..> ResultadoTurnoRobot
PartidaBuilder ..> JuegoUno

JuegoUno *-- Mazo
JuegoUno o-- Jugador
JuegoUno o-- Carta
JuegoUno --> ObservadorJuego

Jugador o-- Carta
Jugador --> EstrategiaRobot
RobotEstandar ..|> EstrategiaRobot
RobotAgresivo --|> RobotEstandar

Mazo o-- FabricaCartas
FabricaCartasNumericas --|> FabricaCartas
FabricaCartasEspeciales --|> FabricaCartas

Carta --> ColorCarta
Carta --> TipoCarta
```