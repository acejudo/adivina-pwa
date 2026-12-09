# Zarpitas: contexto del proyecto

Juego de adivinar contra un gato: unas rondas adivinas cuántos dedos saca con sus dos zarpitas y otras él adivina tu número del 1 al 10. Proyecto personal **sin anuncios, sin dependencias y sin paso de compilación**. Se publica en GitHub Pages y se instala como PWA.

## Principios (no romperlos)

- **Simple**: HTML + CSS + JS plano en un único `index.html`. Sin frameworks, sin npm, sin bundler.
- **Táctil primero**: móvil, vertical, una sola pantalla sin scroll, áreas táctiles de 44 px.
- **Funciona solo**: `index.html` funciona aunque se abra sin el resto de archivos. El resto sirve para la PWA y la fuente.
- **Sin anuncios, analítica ni peticiones a terceros.**
- Textos de la interfaz en **español**.
- Sin niveles: el azar usa `Math.random` (no hace falta semilla).

## Reglas del juego

- Rondas impares, modo `a` (adivinas tú): el gato saca 0–5 dedos en cada pata (total 0–10; la suma sale triangular, el 5 es lo más probable). 3 intentos con pista «más»/«menos». Aciertas: punto para ti; fallas los 3: punto para el gato.
- Rondas pares, modo `b` (adivina el gato): eliges 1–10. El gato tiene 3 intentos, enseña su número con los dedos (`splitN` lo reparte entre las patas) y contestas «Menos» / «¡Sí!» / «Más». Si la respuesta no es la verdad, el gato protesta («¡Tramposo!») y no cuenta.
- Acertar a la primera vale 2 puntos (en ambos modos). Gana la partida quien llega a `goal` (3/5/7, por defecto 5).
- **Dificultad del gato** (`opts.level`, Ajustes; solo afecta a cómo adivina en el modo `b`). Aciertos por ronda medidos simulando el `catGuess` real (un jugador que va por la mitad acierta ~67 %):
  - 0 Despistado (~42 %): al azar dentro del rango y, tras la primera pista, una de cada cuatro veces dice un número ya descartado; al contestarle se da cuenta («¡Ay, que ya me lo dijiste!»).
  - 1 Normal (~65 %, por defecto): mitad del rango; el 40 % de las veces se desvía 1–2.
  - 2 Listo (70 %; ~84 % contra alguien que repite números tras ~20 rondas): programación dinámica sobre intervalos que maximiza la probabilidad de acertar en los intentos que quedan, con pesos `1 + picks[n]` (veces que el jugador eligió n). Empates al azar.
- **Vibración** (`opts.vib`, `vib()`): pistas en el modo `a` (15 ms), punto tuyo (30-50-30), punto del gato (90), trampa (5×40), partida ganada/perdida. Solo tras un toque real (`navigator.userActivation`), y la fila de Ajustes se oculta sin `navigator.vibrate` (iPhone/iPad).

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Todo el juego: CSP, estilos, marcado y lógica. Al final del script registra el service worker. |
| `sw.js` | Service worker: caché para jugar sin conexión. Constante `CACHE` con la versión. |
| `manifest.webmanifest` | Manifiesto PWA. |
| `icon.svg`, `icon-192.png`, `icon-512.png` | Iconos (gato con dos zarpitas). Los PNG se generan desde el SVG con `scripts/iconos.mjs` de la skill. |
| `baloo2-latin.woff2`, `OFL-Baloo2.txt` | Fuente Baloo 2 alojada y su licencia. |
| `herramientas/actualizar-csp.mjs` | Recalcula la CSP de `index.html`. |
| `herramientas/preparar-publicacion.mjs` | Antes de publicar: LF, CSP, `FILES` y subida de `CACHE` si hace falta. |
| `.gitattributes`, `.gitignore` | LF obligatorio (hashes de la CSP) y archivos locales ignorados. |

**Antes de publicar: `node herramientas/preparar-publicacion.mjs`** (sube `CACHE` en `sw.js` solo si hace falta; no editarla a mano). Si se añade un archivo, inclúyelo en `FILES`. La instalación usa `cache: 'reload'`; no quitarlo. Al activarse borra solo las cachés con su prefijo `zarpitas-`: el almacén de cachés lo comparten todos los juegos de `usuario.github.io`.

## Seguridad: Content-Security-Policy por hash

- **Después de cualquier cambio en el `<script>` o el `<style>`: `node herramientas/actualizar-csp.mjs`** (y `--comprobar` antes de un commit). Si no, el juego sale en blanco.
- Solo un `<script>` y un `<style>` en línea. Nada de `onclick=`, `style="…"` ni HTML como texto: `createElement`/`createElementNS`, `textContent` y `el.style` / `style.setProperty`.
- Saltos de línea LF siempre.
- Lo que se carga de `localStorage` (`zarpitas-v1`) se valida en `check()`, incluida la coherencia entre fase y datos, y se reconstruye.
- Todo lo que cambie `S` empieza con `if(busy)return;` (`lock()` además atenúa los controles).
- Live Server: su recarga automática queda bloqueada por la CSP; recargar a mano.

## Estructura de `index.html`

- **Marcado**: cabecera (título, estadísticas, botones ayuda / nueva partida / ajustes), marcador `#score`, bocadillo `#say`, gato `#cat` (SVG fijo: cuerpo sentado en forma de pera con pecho blanco, patitas traseras y rabo que se mueve; patas `#pawL`/`#pawR` rellenadas por `buildPaws()`), línea `#info` con los intentos, controles `#ctl`, tarjetas `#win`, `#help`, `#set`.
- **reglas**: funciones puras (`hintOf`, `narrow`, `splitN`, `catGuess`, `newRound`, `award`, `catTurn`).
- **estado y guardado**: `S` = `{round, score, goal, mode, phase, split, secret, lo, hi, show, tries[{g,h}], res, seen, picks[11], opts{sound,vib,level,target}, stats{won,lost,streak,best}}`. «Borrar estadísticas» también vacía `picks`. Fases: `aGuess`, `bPick`, `bAnswer` (último intento con `h:2`, pendiente de respuesta), `end`, `over`. Se guarda el estado final *antes* de cada animación, así al recargar se pinta coherente.
- **dibujo**: `render()` (marcador, info, controles según fase) y `fit()`.
- **patitas**: 5 dedos en abanico por pata; `.fg.up` los estira, sin `.up` quedan como bultito. `ORDER` decide el orden: desde el dedo exterior de cada pata hacia dentro (con 1 dedo nunca sale solo el del centro). `animPaws(l,r)` los saca uno a uno con `sndFinger`; `shake()` agita las patas.
- **gato**: `say(cara, frase, ms)`: el bocadillo es el diálogo de la partida y se queda hasta el siguiente; `sayTmp` para frases pasajeras (maullido al tocarlo, despertar) que luego devuelven el diálogo. Se duerme a los 40 s.
- **partida**: `guessA`, `pickB`, `catAsk`, `answerB`, `roundOver`, `startRound`, `next`; nueva partida con doble toque.
- **sonido**: Web Audio sintetizado (blip por número, pop por dedo que sube de tono, pistas que suben/bajan, maullido, arpegio de victoria, tres notas que bajan si gana el gato).

## Probar

- Local: Live Server o abrir `index.html`. El service worker solo se registra en https.
- Tamaño móvil (~390×800) y el caso más apretado: 360×640 en la fase `bAnswer` (tres botones grandes) y con estadísticas largas en la cabecera.

## Despliegue

Repositorio `adivina-pwa` en GitHub, Pages desde `main` en la raíz: `https://acejudo.github.io/adivina-pwa/`.

## Decisiones tomadas

- El gato rival hace de mascota: está en el centro y no en la cabecera, sin interruptor «Mascota» (es el juego).
- Cuerpo del gato: se compararon cuatro (bolita, sentado, gordito, esbelto con collar) y se eligió «sentado».
- Sin deshacer (no tiene sentido en un juego de adivinar). «Nueva partida» pide doble toque si hay progreso.
- La respuesta del jugador en el modo `b` se comprueba contra su número: no se puede mentir.
- Cambiar «Puntos para ganar» se aplica ya si la partida no ha empezado; si no, en la siguiente.

## Ideas pendientes

- Que el gato tenga «manías» (tiende a repetir totales) para que el jugador pueda descubrirlas.
