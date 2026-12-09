# Zarpitas

Adivina cuántos dedos saca el gato con sus zarpitas… y deja que él adivine tu número. Sin anuncios. Se instala como app (PWA) y funciona sin conexión.

Juega en: https://acejudo.github.io/adivina-pwa/

## Cómo se juega

Juegas contra el gato por rondas alternas; gana quien llegue antes a 5 puntos (3 o 7 en Ajustes).

- **Adivinas tú**: el gato saca de 0 a 5 dedos en cada zarpita. Di el total (0–10) en 3 intentos; tras cada fallo te dice «más» o «menos».
- **Adivina el gato**: eliges un número del 1 al 10 y el gato lo intenta en 3 intentos, enseñándolo con los dedos. Contéstale «más», «menos» o «¡sí!»; si le mientes, se da cuenta.
- Acertar a la primera vale 2 puntos; si no, 1.
- En Ajustes eliges la dificultad del gato: **Despistado** (se le olvidan tus pistas), **Normal** o **Listo** (busca con cabeza y aprende qué números sueles elegir). También hay vibración en Android.

## Instalar en el móvil

- **iPhone / iPad**: abre la página en Safari → Compartir → Añadir a pantalla de inicio.
- **Android**: abre la página en Chrome → ⋮ → Instalar app.

## Detalles

- La partida y las estadísticas se guardan en el navegador. No hay anuncios, analítica ni peticiones a terceros.
- Fuente: [Baloo 2](https://github.com/EkType/Baloo2), bajo licencia SIL Open Font License 1.1 (ver `OFL-Baloo2.txt`).

## Actualizar

Antes de cada publicación ejecuta `node herramientas/preparar-publicacion.mjs`: recalcula la Content-Security-Policy (que autoriza el script y el CSS de `index.html` por hash) y sube la versión de `CACHE` en `sw.js` para que los móviles descarguen la nueva versión. Mientras desarrollas, tras cambiar el script o el CSS basta con `node herramientas/actualizar-csp.mjs`.
