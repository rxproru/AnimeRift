# CLAUDE.md — Anime Rift

Guía para Claude (y para las personas) que trabajan en este repo. Dos personas colaboran, cada una con su propio Claude: sigue las **reglas de equipo** en todas las tareas.

## Qué es

**Anime Rift · Pixel Arena** es un juego de lucha de plataformas en 2D al estilo *platform fighter*, con pixel art dibujado por código. Es un *fan game* con 69 luchadores de 17 series de anime y manga. Toda la interfaz y los textos del juego están en español.

Modos: **Contra bots** (6 dificultades), **Uno contra uno** local (dos jugadores en un teclado), **Práctica**, **Historia** (3 capítulos y 9 encuentros, con rutas, mejoras y jefes) y **Online** (sala privada para dos, por código).

## Stack

- **Un solo archivo**: `index.html`, con el HTML, el CSS y todo el JavaScript dentro. No usa build, bundler, `package.json` ni dependencias que instalar.
- JavaScript vanilla con `'use strict'` y dibujo en `<canvas>` 2D (1200×680), sin imágenes: todo se pinta con rectángulos.
- Sonido sintetizado con Web Audio.
- Online: **PeerJS 1.5.5** (licencia MIT) va incrustado dentro de `index.html`. Usa WebRTC con el servidor de señalización público de PeerJS y STUN de Google y Cloudflare. El anfitrión simula la partida y el invitado envía sus botones y dibuja el estado que recibe.
- Guardado en `localStorage`, con estas claves: `anime-rift-controls-v1` (teclas), `anime-rift-story-v2` (campaña) y `anime-rift-touch` (controles táctiles).

## Ejecutar y probar

- **Jugar**: abre `index.html` en Chrome, Edge o Firefox (doble clic). Funciona sin servidor.
- **Enlace de invitación online** (`?sala=CODIGO`): solo funciona si el juego se sirve por http(s). Para probarlo en local, levanta un servidor estático (`python -m http.server 8000` o `npx serve`) y abre `http://localhost:8000`.
- **Probar el online**: abre dos pestañas o dos navegadores; en uno pulsa *Crear sala* y en el otro *Unirse* con el código. Necesita Internet.
- **Tests**: no hay tests automáticos. Prueba a mano en el navegador cada cambio:
  1. Abre la consola de desarrollador (F12) y comprueba que no aparece ningún error al cargar ni al jugar.
  2. Juega al menos un combate en el modo que hayas tocado.
  3. Si cambias un personaje, elígelo en **Práctica** y prueba sus tres especiales (→, ↑, ↓) y su ulti o poder (botón *CARGAR ULTI / PODER*).
  4. Si tocas el online, el guardado o los controles, sigue además los pasos de su sección en «Trampas conocidas».

## Mapa de `index.html`

El archivo tiene varios bloques `<script>` que se ejecutan **en orden**, y los bloques posteriores amplían o sustituyen funciones de los anteriores. Busca por nombre de función: los números de línea cambian con cada edición.

| Bloque (búscalo por) | Contenido |
|---|---|
| `<style>` (3 bloques) | Todo el CSS: base, móvil/táctil y pantalla online. |
| `<section id="home">`, `select`, `battle`, `online`, `<dialog>` | Pantallas y diálogos de la interfaz. |
| `expandedRoster`, `rosterEntry(...)` | 51 luchadores añadidos: datos, `drawExpandedFighter` y `drawExpandedArt` (dibujo de los efectos). |
| `identityGuide`, `identityCast` | Kit propio de cada luchador añadido: lógica de sus especiales, marcas y estado (`sig(f)`), y la IA del bot en `identityBotChoice`. |
| `animeModels`, `drawAnimeModel` | Sprites detallados («modelos») de los personajes. |
| `const powers=` | «Poderes» de los personajes que no tienen ulti: `activatePower`, `tickPower` y `powerDamage`. |
| `const ultimates=` | Ultis (personajes marcados con ✦). |
| `chapterInfo`, `newStory`, `storyEnding` | Modo historia: campaña, rutas (`routeRules`), mejoras y guardado. |
| `const characters =` | Los 18 luchadores base, `combatProfiles`, `difficultySettings`, controles por defecto y la carga de teclas guardadas. |
| `botInput`, `performAttack`, `castSpecial`, `damage`, `updateFighter`, `update` | Núcleo del combate: IA, ataques, especiales, daño, física y bucle de lógica. |
| `drawGame`, `drawHud`, `drawEffect` | Dibujo de la arena, el HUD y los efectos. |
| `renderBindings`, `keydown`, `frame` | Reasignación de teclas, entrada de teclado y bucle principal (`requestAnimationFrame`). |
| `/* PeerJS 1.5.5` | Librería de terceros minificada. **No se edita a mano.** |
| `NET_VERSION`, `netCreatePeer`, `netReceive`, `onlineFrame` | Modo online: salas, protocolo de mensajes, pausas, reconexión y sincronización. |
| `padSettings`, `fitArena` | Controles táctiles (joystick y botones), ajuste a la pantalla y botón Atrás en Android. |

## Convenciones de código

- Sigue el **estilo del bloque que estés editando**. La mayor parte del código es compacta: funciones en una línea, nombres cortos (`f` para el luchador, `t` para el objetivo, `e` para un efecto, `dt` para el tiempo del fotograma) y `;` entre sentencias. Algunos bloques (el núcleo y el online) usan un formato más espaciado. Mantén el que encuentres.
- `$('id')` equivale a `document.getElementById`.
- Textos del juego y comentarios **en español**. Comentarios cortos, de una línea, que expliquen el porqué.
- Las funciones que se sustituyen se guardan primero en una constante (`const offlineStart = startMatch;`) y luego se reasignan (`startMatch = function…`). Para cambiar el comportamiento offline, edita la función original.
- Datos de cada personaje: `special` (nombres de los 3 especiales → ↑ ↓) y `tips` (descripciones). El rol y la distancia preferida de la IA están en `combatProfiles`.

## Trampas conocidas

- **Los ids de personaje son estables.** Un personaje es su posición en `characters`, y la campaña guardada, el online y varios `switch(f.id)` dependen de ese número. Añade personajes siempre **al final**; nunca reordenes ni borres.
- **El online necesita el mismo archivo en los dos lados.** Si cambias el protocolo (los mensajes `net*`) o la simulación de forma que el invitado deba tener la misma versión, sube `NET_VERSION`. Así, una versión antigua recibe el aviso «versiones distintas» en lugar de desincronizarse. Prueba con dos pestañas.
- **Guardado**: si cambias la forma de los datos guardados, sube el sufijo de la clave (`-v2` → `-v3`) o mantén la validación (`validCampaign`), para que las partidas antiguas no rompan el juego. Comprueba que una campaña guardada sigue cargando.
- **Controles**: si añades una acción, añádela a `defaultControls`, `actionLabels`, `netActions` y a la validación de teclas guardadas, que exige 20 teclas únicas. Prueba a reasignar una tecla en el diálogo *Controles*.
- **Recuento de luchadores**: el número «69 luchadores · 17 universos» aparece escrito a mano en el HTML y en comentarios. Actualízalo si cambia.
- **Tamaño**: `index.html` pesa unos 470 KB. Lee y edita por secciones (busca el bloque con la tabla de arriba) en lugar de cargarlo entero.

## Reglas de equipo

1. **Nunca hagas commit directo en `main`.** Todo cambio llega a `main` mediante un pull request.
2. **Una rama por tarea**, creada desde un `main` actualizado (`git switch main && git pull && git switch -c tipo/descripcion-corta`). Nombres de ejemplo: `fix/escudo-roto`, `feat/personaje-nuevo`, `docs/readme`.
3. **Cambios pequeños**: un PR resuelve una sola cosa. Si aparece otra, anótala y hazla en otra rama.
4. **Cada PR lleva una descripción** con **qué cambia** y **cómo probarlo** (pasos concretos en el navegador). La otra persona lo revisa antes de fusionarlo.
5. **Toca solo las líneas que tu tarea necesita.** No reformatees, reordenes ni «limpies» código ajeno: complica la revisión y provoca conflictos con el trabajo de la otra persona.
6. **Actualiza este `CLAUDE.md`** en el mismo PR si cambias la estructura: un bloque nuevo, una clave de guardado, un modo o un archivo nuevo.
7. Antes de empezar, `git pull` en `main`. Si tu rama tiene conflictos, actualízala con `main` y resuélvelos en tu rama.
