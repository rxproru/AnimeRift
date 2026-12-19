# Anime Rift · Pixel Arena

Juego de lucha de plataformas en 2D con pixel art, inspirado en los *platform fighters*. Es un **fan game**: 69 luchadores de 17 universos de anime y manga se enfrentan en una arena. Cada uno tiene tres ataques especiales propios y una ulti o un poder. Gana quien deja al rival sin vidas, ya sea agotando su salud o tirándolo fuera del escenario.

**Modos de juego**

- **Contra bots**: un jugador contra la IA, con 6 niveles de dificultad (de Principiante a Leyenda).
- **Uno contra uno**: dos jugadores en el mismo teclado.
- **Práctica**: entrenamiento libre, sin perder vidas.
- **Historia**: 3 capítulos y 9 encuentros, con rutas, mejoras y jefes. El progreso se guarda solo.
- **Online (beta)**: dos ordenadores o móviles, en una sala privada con código.

## Cómo jugar

No hace falta instalar nada.

1. Descarga el juego: en esta página de GitHub pulsa el botón verde **Code → Download ZIP** y descomprímelo. También puedes descargar solo el archivo `index.html`.
2. Haz **doble clic en `index.html`**. Se abrirá en tu navegador (Chrome, Edge o Firefox).
3. Elige un modo y un luchador, y pulsa **¡A LUCHAR!**

### Controles por defecto

| Acción | Jugador 1 | Jugador 2 |
|---|---|---|
| Moverse | A / D | ← / → |
| Arriba / abajo | W / S | ↑ / ↓ |
| Saltar (dos veces: doble salto) | Espacio | Intro |
| Dash | E | O |
| Ataque | F | K |
| Especial | G | L |
| Escudo | H | Ñ |
| Ulti / poder | R | P |
| Pausa | Esc | Esc |

Puedes cambiar las teclas en el botón **CONTROLES** del juego. Mantén arriba o abajo al atacar para cambiar el golpe. En el móvil aparecen controles táctiles (juega en horizontal).

### Jugar online con un amigo

Los dos necesitáis Internet y **el mismo archivo** del juego. Uno pulsa **Online → Crear sala** y le pasa el código de 6 caracteres al otro, que lo escribe en **Únete a tu amigo**. Algunas redes, sobre todo los datos móviles, bloquean la conexión directa: si no conecta, probad desde la misma Wi-Fi.

## Cómo colaborar

Somos dos personas trabajando en el mismo juego, cada una con Claude. Para no pisarnos el trabajo, **nadie cambia `main` directamente**. Cada cambio sigue siempre el mismo camino:

**rama → pull request → revisión → merge**

Las reglas completas para el código están en [`CLAUDE.md`](CLAUDE.md), que Claude lee automáticamente.

### Preparación (solo la primera vez)

1. Instala [Git](https://git-scm.com/downloads) y [GitHub CLI](https://cli.github.com/). En Windows:
   ```powershell
   winget install --id Git.Git -e
   winget install --id GitHub.cli -e
   ```
2. Inicia sesión en GitHub (abre el navegador para que confirmes):
   ```powershell
   gh auth login
   ```
3. Descarga el repositorio en tu ordenador:
   ```powershell
   gh repo clone rxproru/AnimeRift
   cd AnimeRift
   ```
   Para que tu amigo pueda subir cambios, el dueño del repo tiene que invitarle en GitHub: **Settings → Collaborators → Add people**.

### Cada vez que empieces una tarea

Puedes pedírselo a Claude con tus palabras («crea una rama para arreglar el escudo», «abre un PR con esto»), o hacerlo tú con estos comandos:

1. **Actualiza tu copia** con lo último que haya en `main`:
   ```powershell
   git switch main
   git pull
   ```
2. **Crea una rama** para tu tarea. Una rama es tu copia de trabajo aparte, y su nombre describe la tarea:
   ```powershell
   git switch -c fix/escudo-roto
   ```
3. **Haz tus cambios** y pruébalos abriendo `index.html` en el navegador.
4. **Guarda los cambios** (commit) y **súbelos** (push):
   ```powershell
   git add .
   git commit -m "Arregla el escudo que no se recargaba"
   git push -u origin fix/escudo-roto
   ```
5. **Abre un pull request (PR)**, que es la petición para meter tu rama en `main`:
   ```powershell
   gh pr create
   ```
   En la descripción explica **qué cambia** y **cómo probarlo** (por ejemplo: «elige a Goku en Práctica y usa el especial hacia abajo»).
6. **Revisión**: la otra persona abre el PR en GitHub, prueba el cambio y deja comentarios o lo aprueba. Si hay que corregir algo, sigue en la misma rama: haz commit y push de nuevo, y el PR se actualiza solo.
7. **Merge**: cuando esté aprobado, pulsa **Merge pull request** en GitHub, o ejecuta `gh pr merge`. Después vuelve al paso 1 para la siguiente tarea.

### Consejos

- **Una rama por tarea, cambios pequeños.** Es más fácil revisar diez líneas que mil.
- **Avisa a la otra persona** de en qué parte del juego estás trabajando, para no editar lo mismo a la vez.
- Si GitHub dice que hay **conflictos**, es que los dos habéis cambiado las mismas líneas. Pídele a Claude: «actualiza mi rama con main y resuelve los conflictos».
- **No cambies el formato** del código que no estás tocando: así el PR muestra solo tu cambio de verdad.

## Aviso

Proyecto de fans sin ánimo de lucro. Los personajes y nombres pertenecen a sus respectivos autores. El pixel art del juego es original. Incluye [PeerJS](https://peerjs.com) (licencia MIT) para el modo online.
