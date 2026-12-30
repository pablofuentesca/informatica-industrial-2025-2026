# ARCHON: Real Madrid vs Atlético

Videojuego de estrategia y combate en C++ y OpenGL, inspirado en el clásico *Archon*. Cada equipo mueve sus piezas por turnos en un tablero de 9x9. Cuando dos piezas rivales coinciden en una casilla, se enfrentan en tiempo real en una arena.

Trabajo en equipo para la asignatura **Informática Industrial** (ETSIDI, Universidad Politécnica de Madrid, curso 2025-2026).

## Qué incluye

- **Dos modos de juego:** 1 vs 1 en el mismo ordenador o jugador contra la IA.
- **Ocho tipos de pieza por equipo**, cada uno con su movimiento, su vida y su forma de atacar.
- **Ciclo de luz y oscuridad:** las casillas claras favorecen al Madrid y las oscuras al Atlético.
- **Arena en tiempo real**, con barreras que bloquean y charcos que frenan.
- **Siete conjuros** que lanza el Entrenador: teletransportar, curar, invertir el ciclo, intercambiar, invocar, revivir y encarcelar.
- **Ranking de victorias** guardado en un fichero.

## Cómo se gana

Gana el equipo que consigue una de estas tres cosas:

- Ocupar los cinco puntos de poder: el centro del tablero y el centro de cada borde.
- Eliminar todas las piezas del rival.
- Dejar al rival con una sola pieza y encarcelada.

## Controles

| Acción | Madrid | Atlético |
|---|---|---|
| Mover en la arena | `W` `A` `S` `D` | Flechas |
| Atacar en la arena | `Espacio` | `Intro` |
| Seleccionar y mover en el tablero | Clic izquierdo | Clic izquierdo |
| Lanzar un conjuro, con el Entrenador seleccionado | `1` a `7` | `1` a `7` |

En el menú, `R` abre las reglas y `C` el ranking. En la arena, `P` pausa el combate.

## Cómo ejecutarlo

Necesitas Windows y Visual Studio 2026 con las herramientas de C++. Las bibliotecas (freeglut y ETSIDI) ya están incluidas.

1. Clona el repositorio.
2. Abre `ARCHON_console.slnx`.
3. Elige la plataforma **x64**, compila y ejecuta.

## Organización del código

| Parte | Clases principales |
|---|---|
| Partida | `Mundo`, `Tablero`, `Casilla`, `Equipo`, `Turno` |
| Piezas | `Jugador`, con `Terrestre`, `Volador` y `Teletransportador`, y una clase por tipo de pieza |
| Combate | `Arena`, `Proyectil`, `Obstaculo` |
| Conjuros | `Conjuro` y una clase por conjuro |
| IA | `IA`, que puntúa los movimientos y conjuros posibles y elige el mejor |
| Pantallas | `Coordinador` y las clases derivadas de `Pantalla` |

El proyecto usa herencia y polimorfismo para las piezas, los conjuros y las pantallas. El dibujo de cada pieza en el tablero está separado de su lógica en `VistaJugador`.

## Autores

- Sergio Díaz Pulido
- Pablo Fuentes Campillo
- Gonzalo Garrido Calvo
- Marco Rosales

Proyecto académico sin relación oficial con los clubes ni con los jugadores representados.
