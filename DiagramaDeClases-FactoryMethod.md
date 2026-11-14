Diagrama De Clases Patrón Factory Method — Juego Uno

<p align="center">
  <a href="https://github.com/user-attachments/assets/4a0d6d81-2598-4344-b696-b82284f7c1cd">
    Abrir imagen en tamaño original
  </a>
</p>

<a href="https://github.com/user-attachments/assets/4a0d6d81-2598-4344-b696-b82284f7c1cd">
  <img
    src="https://github.com/user-attachments/assets/4a0d6d81-2598-4344-b696-b82284f7c1cd"
    width="100%"
  />
</a>

```mermaid
classDiagram
direction TB

class FabricaCartas {
    <<abstract Creator>>
    +crearCarta(color: String, valor: String) Carta
    +crearGrupo() List
    #coloresNormales() List
}

class FabricaCartasNumericas {
    <<ConcreteCreator>>
    +crearCarta(color: String, valor: String) Carta
    +crearGrupo() List
}

class FabricaCartasEspeciales {
    <<ConcreteCreator>>
    +crearCarta(color: String, valor: String) Carta
    +crearGrupo() List
}

class Carta {
    <<Product>>
    -String color
    -String valor
    +puntos() int
    +esComodin() boolean
    +sePuedeJugarSobre(superior: Carta) boolean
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

class JuegoUno {
    -Mazo mazo
    -List~Jugador~ jugadores
    -List~Carta~ pila
    +iniciarJuego() void
    +nuevaRonda() void
    +jugarCarta(carta: Carta) void
}

class Mazo {
    <<inner class>>
    -List~FabricaCartas~ fabricas
    -List~Carta~ cartas
    +reiniciar() void
    +barajar() void
    +robar() Carta
    +reponer(descartes: List) void
}

FabricaCartasNumericas --|> FabricaCartas
FabricaCartasEspeciales --|> FabricaCartas

FabricaCartas ..> Carta : crea
FabricaCartasNumericas ..> Carta
FabricaCartasEspeciales ..> Carta

Carta --> ColorCarta
Carta --> TipoCarta

JuegoUno *-- Mazo
Mazo o-- FabricaCartas
Mazo o-- Carta
```