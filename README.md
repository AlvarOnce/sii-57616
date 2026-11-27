# Sistemas Informáticos Industriales

Repositorio de las prácticas de la asignatura Sistemas Informáticos
Industriales (ETSIDI, UPM).

**Autor:** Álvaro Pérez Ruano - 57616

## Proyecto

Juego de tenis para dos jugadores en C++ con OpenGL y GLUT.

- Jugador izquierdo: teclas `w` (arriba) y `s` (abajo).
- Jugador derecho: teclas `o` (arriba) y `l` (abajo).

## Compilación

    cd workspace
    mkdir build && cd build
    cmake ..
    make

Se generan los ejecutables `servidor`, `cliente`, `logger` y `bot`
(hasta la práctica 3 el juego era un único ejecutable, `tenis`).

## Práctica 1: Entorno de desarrollo en Linux

- Desarrollo del juego de tenis en C++ con OpenGL y GLUT.
- Compilación del proyecto con CMake.

## Práctica 2: Comunicación mediante FIFO

- Nuevo programa `logger` que recibe del juego, a través de una tubería con nombre (FIFO), cada punto marcado: jugador y puntos totales.
- El logger crea, abre en lectura y destruye la FIFO; el tenis la abre en escritura y envía un mensaje en cada punto.
- La partida termina cuando un jugador alcanza 3 puntos; al cerrarse el tenis, el logger también termina.
- La tecla ESC cierra el juego.

**Ejecución** (desde `workspace/build`, en dos terminales y en este orden):
1. `./logger`
2. `./tenis`

## Práctica 3: Comunicación mediante ficheros proyectados en memoria

- Nuevo programa `bot` que controla de forma automática la raqueta del jugador 1.
- El tenis crea un fichero (`/tmp/datosBot.txt`) del tamaño de `DatosMemCompartida` y lo proyecta en memoria con `mmap`; el bot abre ese mismo fichero y lo proyecta también, de modo que ambos procesos comparten la misma región de memoria.
- En cada ciclo del temporizador, el tenis escribe en la región compartida la posición de la esfera y de la raqueta 1; el bot (cada 25 ms) compara la coordenada Y del centro de la raqueta con la de la esfera y escribe la acción a realizar (1 arriba, 0 nada, -1 abajo), que el tenis aplica a la raqueta 1.
- Con el bot activo, el jugador 1 deja de ser controlado con el teclado.

**Ejecución** (desde `workspace/build`, en tres terminales y en este orden):
1. `./logger`
2. `./tenis`
3. `./bot`

## Práctica 4: Concurrencia

- El programa `tenis` se separa en dos: `servidor` y `cliente` (`MundoServidor` / `MundoCliente`).
- El **servidor** lleva toda la lógica del juego (movimiento, rebotes, puntos y fin de partida) y se comunica con el `logger`. El **cliente** dibuja el juego, recoge las teclas y se comunica con el `bot`. Ambas ventanas (tituladas "Servidor" y "Cliente") muestran lo mismo.
- Comunicación mediante dos FIFO:
  - `/tmp/FIFO_COORDENADAS` (servidor → cliente): en cada ciclo del temporizador el servidor envía, como texto (`sprintf`), las coordenadas de la esfera y de las dos raquetas y las puntuaciones; el cliente las lee (`read`) y las interpreta con `sscanf`.
  - `/tmp/FIFO_TECLAS` (cliente → servidor): el cliente envía cada tecla pulsada (incluidas las del bot).
- El servidor recibe las teclas en un **hilo** (`pthread`) que ejecuta `RecibeComandosJugador()`, de modo que la lectura bloqueante de la FIFO no detiene el juego.
- Cada programa cierra sus descriptores en su destructor; la FIFO de coordenadas la borra el servidor (`unlink`) y la de teclas el cliente.
- Si el servidor termina (un jugador llega a 3 puntos), el cliente se cierra; si el cliente se cierra, el servidor ignora `SIGPIPE` y el hilo termina.
- La tecla ESC cierra el programa en el que se pulsa.

**Ejecución** (desde `workspace/build`, en cuatro terminales y en este orden):
1. `./logger`
2. `./servidor`
3. `./cliente`
4. `./bot`

El bot se lanza el último porque el fichero `/tmp/datosBot.txt` lo crea el cliente.
