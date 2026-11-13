Diagrama De Casos De Uso — Juego Uno

```mermaid
usecase-beta
    direction LR
    actor J("Jugador")

    systemBoundary UNO["Sistema Juego Uno"]
        A("Iniciar partida")
        B("Configurar nombre")
        C("Seleccionar robots")
        D("Jugar carta")
        E("Robar carta")
        F("Elegir color")
        G("Decir UNO")
        H("Consultar historial")
        I("Consultar resultados")
        K("Iniciar nueva ronda")
        L("Volver al menú")
        M("Ejecutar turno del robot")
        N("Guardar historial")
    end

    J -- A
    J -- D
    J -- E
    J -- F
    J -- G
    J -- H
    J -- I
    J -- K
    J -- L

    A ..> : include B
    A ..> : include C
    F ..> : extend D
    M -- "turno automático" --> D
    I -- "fin de partida" --> N
```

[**Abrir imagen en tamaño original**](```mermaid
usecase-beta
    direction LR
    actor J("Jugador")

    systemBoundary UNO["Sistema Juego Uno"]
        A("Iniciar partida")
        B("Configurar nombre")
        C("Seleccionar robots")
        D("Jugar carta")
        E("Robar carta")
        F("Elegir color")
        G("Decir UNO")
        H("Consultar historial")
        I("Consultar resultados")
        K("Iniciar nueva ronda")
        L("Volver al menú")
        M("Ejecutar turno del robot")
        N("Guardar historial")
    end

    J -- A
    J -- D
    J -- E
    J -- F
    J -- G
    J -- H
    J -- I
    J -- K
    J -- L

    A ..> : include B
    A ..> : include C
    F ..> : extend D
    M -- "turno automático" --> D
    I -- "fin de partida" --> N
```)