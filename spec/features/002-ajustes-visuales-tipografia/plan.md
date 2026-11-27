# Plan · 002 · Ajustes visuales de tipografía y controles

## Enfoque

Cambios solo de CSS y del markup mínimo necesario para aislar los números. No se toca el motor de fases, la semántica de serie ni el comportamiento de los botones.

## CSS

- `.timeout`: `clamp(4.5rem, min(35vw, 18vh), 9rem)`.
- `.activity, .series`: `clamp(1.5rem, min(12vw, 7vh), 3rem)` y `line-height: .65`.
- `.num`: `font-size: 1.18em` para que el número de ejercicio y de serie destaque sin romper la línea.
- `.btn`: `border-radius: .75rem`.
- `.btn svg`: `width/height: 100%`, `max-width/max-height: 3.85rem`.
- `.controls`: `margin-bottom: calc(38.5vh + env(safe-area-inset-bottom))`.

Los `@supports` no hacen falta: se mantienen los valores de fallback en `rem` para navegadores antiguos donde `clamp()`/`min()` no existan.

## Markup

```html
<p class="activity" aria-live="polite">
  <span class="activity-label">Preparaos!</span><span class="activity-num num" hidden></span>
</p>
<p class="series" aria-live="polite">Serie: <span class="series-num num">0</span></p>
```

- En preparación/descanso, `activity-label` lleva el texto y `activity-num` queda `hidden`.
- En ejercicio, `activity-label` es `Ejercicio` y `activity-num` lleva `N/4`.
- `series-num` lleva solo el número; el texto `Serie: ` queda en el `<p>`.

## JS

- Cachear `activity-label`, `activity-num` y `series-num` en `els`.
- Sustituir la escritura de `.activity` por una función `renderActivity(phase)` que actualiza etiqueta y número sin recrear nodos en cada frame.
- `render()` escribe `Serie` (singular) y el número en su span.

## Riesgos y decisiones

- **Saltos de línea:** al aumentar la fuente, el texto `Ejercicio N/4` podría partirse; se comprueba en 320×568 y 360×640.
- **Line-height .65:** reduce el alto de cada línea; los números con `1.18em` podrían acercarse demasiado. Se valida visualmente y se ajusta el `line-height` del `.num` solo si hace falta.
- **Botones más arriba:** el `margin-bottom` de `38.5vh` reduce el hueco inferior; se comprueba que no invadan las etiquetas en pantallas bajas.
- **Accesibilidad:** los números siguen dentro de `aria-live="polite"`; los cambios de fase se anuncian igual.

## Validación

- Playwright: estado inicial, ejercicio, descanso, cambio de serie.
- Layout en 320×568, 360×640, 390×844, 430×932 y escritorio, sin scroll.
- Captura visual a 390×844 para comparar proporciones.
- Comprobar que pausa/continuar y reiniciar fase siguen funcionando.
