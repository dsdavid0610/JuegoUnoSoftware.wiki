## Diagramas De Secuencia 

* ## Diagrama de secuencia - Strategy


<p>
  <a href=<img width="7450" height="7145" alt="Robot Card Strategy Flow-2026-11-12-172648" src="https://github.com/user-attachments/assets/a4a1971f-d257-4b68-afcf-f4b69492b043" 
">
    Abrir diagrama en tamaño original
  </a>
</p>


```mermaid
sequenceDiagram
    autonumber
    actor T as Temporizador
    participant V as VentanaUno
    participant J as JuegoUno
    participant R as Jugador (Robot)
    participant E as EstrategiaRobot
    participant RE as RobotEstandar
    participant RA as RobotAgresivo

    T->>V: jugarTurnoRobot()
    V->>J: hayGanador()
    J-->>V: false

    V->>J: getJugadorActual()
    J-->>V: robot

    V->>J: getJugadores()
    J-->>V: lista de jugadores

    alt Posición del robot % 2 == 0
        V->>RA: new RobotAgresivo()
        Note over V,RA: Se selecciona la estrategia agresiva
        V->>RA: elegirCarta(juego, robot)
    else Posición del robot % 2 != 0
        Note over V,RE: Se utiliza la estrategia estándar
        V->>RE: elegirCarta(juego, robot)
    end

    opt La estrategia consulta la mano
        RE->>R: obtenerMano()
        R-->>RE: lista de cartas
        RA->>R: obtenerMano()
        R-->>RA: lista de cartas
    end

    Note over RE,RA: La estrategia evalúa las cartas jugables

    alt Existe una carta seleccionada
        RE-->>V: Optional con Carta
        RA-->>V: Optional con Carta
        V->>J: jugarCarta(carta)
        J->>J: Validar jugada y aplicar efecto

        opt Hay color pendiente
            V->>RE: elegirColor(robot)
            RE-->>V: color elegido
            V->>J: cambiarColor(color)
        end

        opt Hay UNO pendiente para el robot
            V->>J: decirUno()
        end

    else No existe una carta seleccionada
        RE-->>V: Optional.empty()
        RA-->>V: Optional.empty()
        V->>J: robarCarta()
    end

    V->>V: despuesDeJugada()
```

# Diagrama de secuencia - Observer

```mermaid
sequenceDiagram
    autonumber
    actor U as Jugador
    participant T as TableroPanel
    participant V as VentanaUno
    participant J as JuegoUno

    Note over T,J: Suscripción al iniciar la interfaz

    T->>J: suscribir(this)
    J->>J: Agregar observador a la lista

    Note over U,J: El jugador selecciona una carta

    U->>T: Seleccionar carta
    T->>T: alHacerClic(x, y)
    T->>T: esTurnoHumano()

    T->>V: jugar(carta)

    V->>J: hayGanador()
    J-->>V: Estado de la partida

    V->>T: esTurnoHumano()
    T->>J: getJugadorActual()
    J-->>T: Jugador actual
    T-->>V: true

    V->>J: jugarCarta(carta)
    J->>J: validarJugada()
    J->>J: Aplicar efecto de la carta

    Note over J,T: Se ejecuta el patrón Observer

    J->>J: notificar()
    loop Por cada observador suscrito
        J->>T: actualizarJuego()
        T->>T: actualizar()
        T->>T: obtenerMano()
        T->>J: getCartaSuperior()
        J-->>T: Carta superior
        T->>T: repaint()
    end

    J-->>V: Finaliza jugarCarta(carta)

    V->>T: mostrarToast(mensaje, error)
    V->>V: despuesDeJugada()
```

