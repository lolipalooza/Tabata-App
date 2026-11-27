# MEMORY.md - Tabata App

Memoria del proyecto entre sesiones. Máximo ~50 líneas: resume o elimina lo que ya no aporte.

## Estado actual
- v1.1 en `src/tabata.html`: un único archivo autocontenido (HTML + CSS + JS inline) que se abre desde el móvil vía `file://`.
- UI rediseñada según `screenX.png`: número grande, fase, serie y dos botones (play/pausa y reiniciar). Responsive en portrait y usable en escritorio.
- Bucle: preparación 10 s → 4 × (20 s ejercicio + 10 s descanso) → preparación de la siguiente ronda. Series ilimitadas.
- `series` es la serie actual (1-based): empieza en 1 al iniciar y solo incrementa al empezar el ejercicio 1/4 de una nueva ronda.
- Motor por `Date.now()` + `requestAnimationFrame`, con recuperación del tiempo real tras segundo plano. Pausa/continuar y reiniciar la fase actual funcionan sin recargar.
- Documentación SDD en `spec/`; feature `001-ui-mobile-y-motor-tiempo` implementada.

## Decisiones (y por qué)
- Un solo HTML sin build ni dependencias: el uso real es descargarlo al teléfono y abrirlo con doble toque, sin servidor ni instalación.
- Sin red (CDN, fuentes, `fetch`, módulos ES): todo debe funcionar offline y desde `file://`.
- Estructura de la captura: número arriba y botones al ~60-71% de la altura, con `margin-top: auto` + `margin-bottom: 28.5vh`; así se mantiene la proporción en móvil.
- Dos botones solo con icono (SVG inline) y `aria-label`: la captura no lleva texto y se gana área táctil.
- El botón de reload reinicia **solo la fase actual** (contador completo), sin cambiar fase ni serie: es lo que se espera al corregir un descanso o repetir un ejercicio, no al empezar de cero. Para reiniciar el entrenamiento completo se recarga la página.
- Morado en reposo/descanso y rojo en ejercicio: identificar la fase de un vistazo.
- `Date.now()` como fuente de verdad (en vez de ticks o `performance.now()`): incluye el tiempo con la pantalla apagada/suspendida.
- Estado solo en memoria: no hay datos que conservar entre sesiones.

## Aprendizajes y errores a evitar
- No basar el reloj en `setInterval` + contador de ticks: deriva y se ralentiza en móvil. Usar marcas de tiempo y un `while` que arrastre el exceso al recuperar el tiempo.
- `requestAnimationFrame` se detiene en segundo plano; al volver, el primer frame debe recalcular desde `phaseEndsAt`, no sumar frames.
- La serie no debe incrementar al cerrar la ronda ni en la preparación: solo al entrar en el ejercicio 1/4 de una ronda nueva (`firstRound`).
- Reiniciar fase no debe tocar `phaseIndex`, `series`, `firstRound` ni `running`: solo `remainingMs` (y `phaseEndsAt` si corre). Si se pausa, el frame ya está cancelado y no hay que relanzarlo.
- Para mantener las proporciones, posicionar los controles por altura (`margin-bottom` en `vh`), no por un `margin-top` fijo que dependa del contenido.
- Cachear referencias del DOM y usar `setText`/`setAttr` para no reescribir en cada frame.
- `Date.now()` puede saltar si el usuario cambia el reloj del sistema; se acepta a cambio de recuperar el tiempo tras suspensión.

## Próximos pasos
- Elegir la siguiente feature del backlog (`spec/constitution/roadmap.md`): avisos sonoros/vibración o duraciones configurables.
- Probar en un teléfono real y confirmar proporciones y áreas táctiles.
- Si se añaden fases o ajustes, actualizar `PHASES` y la tabla de `AGENTS.md`/`tech-stack.md`.
