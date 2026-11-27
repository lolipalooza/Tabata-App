# MEMORY.md - Tabata App

Memoria del proyecto entre sesiones. Máximo ~50 líneas: resume o elimina lo que ya no aporte.

## Estado actual
- v1.4 en `src/tabata.html`: un único archivo autocontenido (HTML + CSS + JS inline) que se abre desde el móvil vía `file://`.
- Portada: `#main.is-landing` muestra solo un botón rectangular y centrado "Iniciar tabata" (borde 3 px; `width: min(52vw, 22vh)`, `height: min(52vw, 10vh)`); al pulsarlo aparece el cronómetro ya corriendo en la preparación.
- Dentro del ciclo, flechas `<`/`>` a los lados de la etiqueta en Preparaos!, Ejercicio y Descanso: mueven una fase, reinician el contador destino y ajustan la serie. En la preparación inicial no hay flecha de retroceso.
- Botones de iniciar, pausa/continuar y reiniciar fase con borde blanco de 3 px. Iconos y flechas SVG inline.
- UI/tipografía de la v1.2: cuenta atrás `35vw`, etiquetas `12vw` con `line-height: .65`, `Serie: M`, números en `span.num` un 18% mayores e iconos a `3.85rem` máximo.
- Bucle: preparación 10 s → 4 × (20 s ejercicio + 10 s descanso) → preparación de la siguiente ronda. Series ilimitadas.
- `series` 1-based: `0` durante la preparación inicial, `1` al empezar el primer ejercicio 1/4 y solo incrementa al empezar el ejercicio 1/4 de una nueva ronda.
- Motor por `Date.now()` + `requestAnimationFrame`; pausa/continuar, reiniciar la fase actual y navegar funcionan sin recargar.
- Documentación SDD en `spec/`; features `001`–`004` implementadas.

## Decisiones (y por qué)
- Un solo HTML sin build ni dependencias: el uso real es descargarlo al teléfono y abrirlo con doble toque.
- Sin red (CDN, fuentes, `fetch`, módulos ES): todo debe funcionar offline y desde `file://`.
- Portada por clase CSS `is-landing` en `#main` (no otra página ni `hidden`): oculta `.timer`/`.controls` y centra el botón. No se vuelve a ella sin recargar.
- Flechas solo icono, sin caja (confirmado con el usuario), para que se lea como `< Preparaos! >`; zona táctil de ~44 px.
- La flecha `<` se oculta con `visibility: hidden` + `disabled`, no con `display: none`, para que la etiqueta no se desplace 22 px.
- Navegar deja el contador de la fase destino lleno y respeta pausa/corrida. La serie solo cambia al cruzar la fase 1 (entrar hacia delante o salir hacia atrás).
- El botón de reload reinicia **solo la fase actual** (contador completo), sin cambiar fase ni serie.
- Números de ejercicio y serie en `span.num` para darles más tamaño sin duplicar el DOM.
- Morado en reposo/descanso y rojo en ejercicio: identificar la fase de un vistazo.
- `Date.now()` como fuente de verdad (incluye el tiempo con la pantalla apagada/suspendida) y estado solo en memoria.

## Aprendizajes y errores a evitar
- No basar el reloj en `setInterval` + ticks: deriva. Usar marcas de tiempo y un `while` que arrastre el exceso al recuperar el tiempo.
- `requestAnimationFrame` se detiene en segundo plano; al volver, recalcular desde `phaseEndsAt`, no sumar frames.
- `toggle()` no debe decidir iniciar/continuar con `series === 0` (durante la preparación vale 0 aunque esté corriendo): usar `started`.
- En `navigate(delta)`, subir la serie exige `delta > 0 && nextIndex === 1`, y bajarla `delta < 0 && phaseIndex === 1`. Usar solo `nextIndex === 1` subiría la serie al retroceder de un descanso al ejercicio 1/4.
- Al ocultar `.activity-num` en preparación/descanso, vaciar también su texto para que no arrastre el último `N/4`.
- Cachear referencias del DOM y usar `setText`/`setAttr` para no reescribir en cada frame.
- Chrome headless en Windows no respeta `--window-size` (viewport real 500×693): validar con CDP `Emulation.setDeviceMetricsOverride` para 390×844 y 360×640.

## Próximos pasos
- Probar en un teléfono real y confirmar proporciones, flechas y áreas táctiles.
- Elegir la siguiente feature del backlog (`spec/constitution/roadmap.md`): avisos sonoros/vibración o duraciones configurables.
- Si se añaden fases, actualizar `PHASES` y las tablas de `AGENTS.md`/`tech-stack.md`; el módulo de navegación ya recorre el ciclo con `PHASES.length`.
