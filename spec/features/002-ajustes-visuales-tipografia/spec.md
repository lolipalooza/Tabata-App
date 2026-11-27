# 002 · Ajustes visuales de tipografía y controles

## Contexto

La feature 001 dejó la estructura mobile y el motor de tiempo. Con la app ya en uso, el número de la cuenta atrás y las etiquetas se ven pequeños en proporción a la captura de referencia, los números de ejercicio/serie no destacan dentro de su etiqueta y los botones quedan demasiado abajo con iconos pequeños y esquinas rectas.

## Objetivo

Aumentar la presencia visual del cronómetro y de los datos de fase, reducir la separación entre las líneas de actividad y serie, singularizar el texto "Serie" y dar más protagonismo a los iconos y a los botones, sin cambiar la paleta, la estructura general ni la lógica.

## Alcance

**Incluye:**

- `.timeout`: `font-size: clamp(4.5rem, min(35vw, 18vh), 9rem)`.
- `.activity, .series`: `font-size: clamp(1.5rem, min(12vw, 7vh), 3rem)` y `line-height: .65`.
- Texto visible "Series" → "Serie" (queda `Serie: 2`).
- Aislar el número del ejercicio (`3/4`) y el de la serie (`2`) en un `<span class="num">` con tamaño ligeramente mayor.
- `.btn svg`: `width: 100%`, `height: 100%`, `max-width: 3.85rem`, `max-height: 3.85rem`.
- `.controls`: `margin-bottom: calc(38.5vh + env(safe-area-inset-bottom))` para subir los botones.
- Botones con bordes redondeados.

**No incluye:**

- Cambios de lógica, fases, serie, pausa o reinicio de fase.
- Cambios de paleta, textos distintos de "Serie" o nueva estructura de pantalla.
- Sonido, persistencia, Wake Lock o configuración.

## Requisitos funcionales

1. **Cuenta atrás:** el número usa `clamp(4.5rem, min(35vw, 18vh), 9rem)` y sigue siendo legible sin scroll en portrait.
2. **Etiquetas:** actividad y serie usan `clamp(1.5rem, min(12vw, 7vh), 3rem)` con `line-height: .65`.
3. **Serie:** el texto visible es `Serie: M` (singular), manteniendo la semántica 1-based.
4. **Números destacados:** `Ejercicio N/4` y `Serie: M` envuelven solo el número (`N/4`, `M`) en un `span.num` con `font-size` relativo mayor.
5. **Iconos:** ocupan el 100% del botón con máximo `3.85rem` por lado.
6. **Controles:** los botones suben a `38.5vh` desde abajo (más safe area) y mantienen área táctil cómoda.
7. **Bordes:** los botones tienen esquinas redondeadas coherentes con el resto de la UI.
8. **Sin regresiones:** pausa/continuar, reiniciar fase, incremento de serie y cambio de color siguen igual.

## Criterios de aceptación

- [x] En 390×844 y 360×640 no hay scroll y el número grande se ve más prominente que antes.
- [x] Actividad y serie aparecen más juntas y con la nueva talla.
- [x] Se lee `Serie: 1`, `Serie: 2`, etc., nunca `Series:`.
- [x] El `3/4` de `Ejercicio 3/4` y el número de la serie son visibles más grandes que su etiqueta.
- [x] Los iconos llenan el botón hasta el máximo de `3.85rem` y los botones tienen bordes redondeados.
- [x] Los botones quedan por encima de la posición anterior y siguen sin solaparse con el texto.
- [x] Pausa/continuar y reiniciar fase mantienen el comportamiento de la feature 001.
- [x] Sin peticiones de red, sin dependencias y funcionando desde `file://`.
