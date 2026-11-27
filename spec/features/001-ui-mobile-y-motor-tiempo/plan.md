# Plan · 001 · Rediseño mobile y motor de tiempo preciso

## Enfoque

Reescribir `src/tabata.html` manteniendo un único archivo autocontenido. La lógica pasa de un `switch` con contador de ticks a una lista declarativa de fases y un motor basado en marcas de tiempo (`Date.now()`) con `requestAnimationFrame`. La UI pasa de un layout `table-cell` a un flex column con proporciones en `vh`/`vw` y `clamp()`, inspirado en `spec/features/001-ui-mobile-y-motor-tiempo/screenX.png`.

> Nota: los valores de la sección **UI** se ajustaron en la feature **002** (tamaños, `Serie`, `span.num`, iconos, botones redondeados y `margin-bottom`). La feature **003** cambió la semántica de la serie (`0` en la preparación inicial, `1` al empezar el primer ejercicio) y sustituyó `firstRound` por `started`.

## Modelo de fases

```js
var PHASES = [
  { type: 'prep',     duration: 10, label: 'Preparaos!' },
  { type: 'exercise', duration: 20, exercise: 1 },
  { type: 'rest',     duration: 10, label: 'Descanso' },
  { type: 'exercise', duration: 20, exercise: 2 },
  { type: 'rest',     duration: 10, label: 'Descanso' },
  { type: 'exercise', duration: 20, exercise: 3 },
  { type: 'rest',     duration: 10, label: 'Descanso' },
  { type: 'exercise', duration: 20, exercise: 4 }
];
```

`phaseIndex` recorre la lista en bucle. La etiqueta se deriva del tipo: `Ejercicio N/4` o el `label` de la fase. El color se deriva de `type === 'exercise'`.

## Motor de tiempo

Variables:

- `phaseIndex`, `series`, `firstRound`, `running`.
- `remainingMs` — tiempo restante de la fase actual.
- `phaseEndsAt` — marca de tiempo absoluta (epoch ms) en la que termina la fase.
- `rafId` — id de `requestAnimationFrame`.

Comportamiento:

- `start()`: `series = 1`, `firstRound = true`, fase 0, `phaseEndsAt = now() + 10000`.
- `tick()`: usa `now()` (`Date.now()`); mientras `now >= phaseEndsAt`, avanza de fase y suma la duración de la nueva fase a `phaseEndsAt` (arrastra el exceso). Después calcula `remainingMs` y pinta.
- `pause()`: guarda `remainingMs = phaseEndsAt - now()` y cancela el frame.
- `resume()`: `phaseEndsAt = now() + remainingMs` y relanza.
- `restartPhase()`: fija `remainingMs` a la duración completa de la fase actual; si está corriendo, `phaseEndsAt = now() + remainingMs`. No toca `phaseIndex`, `series`, `firstRound` ni `running`, y no cancela el frame: solo reinicia el contador de la fase.
- La serie incrementa al **entrar** en la fase 1 (ejercicio 1/4) si no es la primera ronda; nunca al entrar en la preparación ni el descanso.

## UI

- `#main`: flex column, `min-height: 100dvh`, padding superior con `env(safe-area-inset-top)`.
- `.timer`: número + fase + serie, centrados.
- `.timeout`: `clamp(4.5rem, min(26vw, 18vh), 9rem)`, `tabular-nums`.
- `.activity` y `.series`: `clamp(1.5rem, min(9.5vw, 7vh), 3rem)`.
- `.controls`: dos botones al 50% con `gap: 6vw`, `margin-top: auto` y `margin-bottom: 28.5vh` para que los botones queden al ~60-71% de la altura, `max-width: 34rem`.
- Botones: borde blanco 2 px, fondo transparente, iconos SVG inline (play/pausa y reiniciar), `touch-action: manipulation`.
- Clases de estado: `is-exercise` en `<body>` para el fondo rojo; `is-running` para alternar el icono play/pausa.
- `meta[name="theme-color"]` se actualiza entre morado y rojo.

## Archivos

- `src/tabata.html` — implementación completa.
- `spec/features/001-ui-mobile-y-motor-tiempo/{spec,plan,tasks}.md` — documentación de la feature.
- `spec/constitution/{tech-stack,roadmap}.md`, `spec/README.md`, `AGENTS.md`, `MEMORY.md` — sincronización de documentación.

## Riesgos y decisiones

- **Saltos largos en segundo plano:** el bucle `while` puede avanzar varias fases de golpe. Es el comportamiento correcto para un cronómetro; se acepta que una pausa muy larga con la pantalla apagada pueda "saltarse" fases.
- **Reloj del sistema:** `Date.now()` puede saltar si el usuario cambia la hora; se acepta a cambio de recuperar el tiempo real tras la suspensión del dispositivo.
- **Sin avisos si la pantalla está apagada:** fuera de alcance (sonido/vibración/wake lock).
- **Series:** se interpreta "arranca en 1" como serie actual de la ronda, no como series completadas. Se muestra 1 durante la preparación inicial.
- **Botones solo con icono:** se añaden `aria-label` y `title`; el texto visible de la captura no incluye etiquetas.
- **Alcance del botón de reinicio:** se interpreta como "reiniciar la fase actual", no como "reiniciar el entrenamiento". Volver a `Series: 0` exige recargar la página, que en `file://` es inmediato y no requiere red.

## Validación

- Abrir el archivo en escritorio y en viewport móvil (Playwright o DevTools) a 390×844 y 360×640.
- Recorrer una ronda completa acelerando el reloj o esperando; comprobar textos, colores y series.
- Pausar/continuar en preparación, ejercicio y descanso.
- Reiniciar la fase en preparación, ejercicio y descanso, comprobando que no cambian fase ni serie y que se respeta el estado corriendo/pausa.
- Comprobar que no hay scroll ni desbordes.
