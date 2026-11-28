# Tech stack y convenciones

_Referencia técnica que ningún plan de feature debe contradecir._

## Tecnologías

- **Lenguaje:** HTML + CSS + JavaScript vanilla. Sin TypeScript.
- **Framework / runtime:** ninguno. Sin build, sin dependencias, sin bundler.
- **Base de datos:** no aplica. Estado en memoria; sin persistencia (solo si una feature lo justifica, con `localStorage` y degradación).
- **Tests:** no hay suite automatizada. Validación manual en navegador de escritorio y móvil: ciclo completo, pausa/continuar, reiniciar la fase actual, incremento de serie y ausencia de scroll.
- **Despliegue:** `src/tabata.html` se copia/descarga al dispositivo y se abre con `file://`.

## Archivos / módulos clave

- `src/tabata.html` — la app completa: markup, estilos en `<style>` y lógica en `<script>` inline.
- `AGENTS.md` — guía operativa para el agente.
- `MEMORY.md` — contexto vivo entre sesiones.
- `spec/` — esta documentación SDD.
- `spec_template/` — plantilla genérica de referencia; no se edita.
- `spec/features/001-ui-mobile-y-motor-tiempo/screenX.png` — captura de referencia del diseño mobile; no forma parte de la app.

## Comandos

- Abrir `src/tabata.html` en el navegador (doble clic o `file:///…`) — uso real.
- `python3 -m http.server 8765` — opcional para servir `src/`; la app no debe necesitarlo.
- _(sin lint, sin build, sin tests)_ — revisión manual.

## Modelo de datos / dominio

Estado global en `src/tabata.html`:

- `PHASES` — lista declarativa de las 8 fases del bucle (`{ type, duration, exercise?, label? }`).
- `phaseIndex` — índice de la fase actual en `PHASES`.
- `series` — serie actual (1-based). Vale `0` antes de iniciar y durante la preparación inicial; pasa a `1` al entrar en el primer ejercicio 1/4.
- `started` — `true` desde que se pulsa iniciar; distingue "sin iniciar" de "pausado", ya que durante la preparación la serie sigue en `0`.
- `running` — si el cronómetro está corriendo.
- `remainingMs` — milisegundos restantes de la fase actual.
- `phaseEndsAt` — marca de tiempo absoluta (epoch ms) en la que termina la fase.
- `rafId` — id del `requestAnimationFrame` en curso.
- `lastSecond` — último segundo pintado de la fase; sirve para lanzar los pips 3-2-1 una sola vez por segundo.
- `audioCtx` — `AudioContext` perezoso (se crea en el primer gesto); `null` si el navegador no lo soporta.

Bucle: 10 s preparación → 4 × (20 s ejercicio + 10 s descanso) → preparación de la siguiente ronda. Las duraciones y etiquetas viven en `PHASES`; cualquier cambio debe reflejarse también en `AGENTS.md`.

Portada: `#main` arranca con la clase `is-landing`, que oculta `.timer` y `.controls` y muestra solo el botón `Iniciar tabata`. `start()` quita la clase y arranca la preparación; no hay vuelta a la portada sin recargar.

Navegación: las flechas `<` y `>` de `.activity` llaman a `navigate(-1)` / `navigate(1)`. La función recorre el ciclo de 8 fases con módulo, deja `remainingMs` en la duración completa de la fase destino y, si el reloj corre, reajusta `phaseEndsAt`. La serie sube al avanzar a la fase 1 (nueva ronda) y baja al retroceder desde ella; el resto de saltos no la modifican.

Sonido y vibración: todo se sintetiza en el navegador con Web Audio API (`OscillatorNode` + `GainNode`), sin ficheros ni red.

- `audio()` — crea el `AudioContext` (`window.AudioContext || window.webkitAudioContext`) de forma perezosa, reanuda si está suspendido y devuelve `null` si no existe. Se invoca siempre dentro de un gesto o con el contexto ya desbloqueado.
- `bell(freq, delay, amp)` — campana de tres parciales seno (`freq * [1, 2, 2.76]`, amplitudes `[1, .38, .22]` normalizadas) con ataque de 4 ms y caída exponencial; `amp` es el pico.
- `playPip()` — seno a 1568 Hz, ~100 ms, para la cuenta atrás.
- `announce(phase, withHaptic)` — señal de la fase: `exercise` → campana 1046,5 Hz; `rest` → campana 701 Hz (−33 %); `prep` → triple 827 / 1046 / 1319 Hz con 160 ms entre golpes. Con `withHaptic` añade el patrón de vibración.
- `haptic(pattern)` — `navigator.vibrate` con comprobación previa; no-op en iOS.
- Patrones: `prep [50,40,50,40,50]`, `exercise [70,50,70]`, `rest 140`, `HAPTIC_TAP 20` para cualquier botón.

Disparo: `tick()` anuncia la fase nueva una sola vez por frame (así una vuelta de segundo plano no genera ráfaga) y lanza un pip cuando el segundo pintado baja a `3`, `2` o `1`. `start()` anuncia la preparación dentro del gesto que desbloquea el audio; `navigate()` anuncia la fase destino y añade el tick de botón.

Invariantes:

- `series` se mantiene en `0` durante la preparación inicial y pasa a `1` al **entrar** en el ejercicio 1/4 de la primera ronda; después solo incrementa al entrar en el ejercicio 1/4 de una nueva ronda, nunca durante la preparación ni el descanso.
- Pausar no reinicia `phaseIndex`, `remainingMs` ni `series`.
- La cuenta atrás nunca se pinta en negativo: se muestra `Math.ceil(remainingMs / 1000)`.
- El reloj se calcula con `Date.now()`, no con ticks acumulados; si el navegador se retrasa, el bucle `while` avanza las fases necesarias para recuperar el tiempo real.
- Reiniciar la fase devuelve `remainingMs` a la duración completa de la fase actual sin cambiar `phaseIndex`, `series`, `started` ni `running`; si corre, reajusta `phaseEndsAt`. No existe reinicio completo del entrenamiento sin recargar la página.
- Navegar respeta `running`: si corría sigue corriendo con el contador destino lleno; si estaba en pausa sigue en pausa. En la preparación inicial (`phaseIndex === 0 && series === 0`) no hay retroceso.
- La flecha `<` está oculta y deshabilitada solo en la preparación inicial; `>` está siempre disponible dentro del ciclo.
- Las señales suenan en **cada entrada** en fase, venga del reloj o de las flechas; nunca al pausar, reiniciar ni reanudar (solo el tick de 20 ms de los botones).
- Los pips 3-2-1 solo suenan con el reloj corriendo y como mucho una vez por segundo pintado; pausar y continuar no los repite.
- El volumen de la app es fijo (no hay control ni mute); el usuario lo regula con el sistema.
- El audio nunca se pide a la red: no hay ficheros, base64 ni `fetch()`. Si un navegador no soporta Web Audio o `navigator.vibrate`, la app sigue funcionando sin errores.

## Convenciones

- Texto visible en español.
- JS clásico sin módulos: `var` y funciones declaradas; nada de `type="module"` (falla en `file://`).
- Variables y funciones en `camelCase`; clases e ids en `kebab-case` (`btn-toggle`, `is-exercise`).
- Clases de estado en `<body>`: `is-exercise` (fondo rojo) e `is-running` (icono de pausa). Clase de estado en `#main`: `is-landing` (portada con el botón de inicio).
- Botones de navegación `nav-prev` / `nav-next` dentro de `.activity`, con el texto en `.activity-text`.
- Una sola pantalla; evitar menús y estados ocultos.
- Cachear referencias al DOM en `els` y no reescribir texto/atributos si no cambian (`setText`/`setAttr`).
- Los números destacados de ejercicio/serie se actualizan en sus propios `span` (`.activity-num`, `.series-num`), sin recrear nodos en cada frame.
- Comentarios en español, solo donde no baste el código.
- Antes de un cambio no trivial, proponer plan y esperar OK.

## Estilo visual

- Fondo morado `#9a42b1` en reposo/descanso/preparación; rojo `#d4186f` durante el ejercicio (`body.is-exercise`), con transición de 500 ms.
- Texto blanco; cuenta atrás `clamp(4.5rem, min(35vw, 18vh), 9rem)` y etiquetas `clamp(1.5rem, min(12vw, 7vh), 3rem)` con `line-height: .65`.
- El número del ejercicio (`N/4`) y el de la serie van en `span.num` con `font-size: 1.18em`; el texto visible de la serie es `Serie: M`.
- Layout flex column a `100dvh`, sin scroll: número, fase y serie arriba; dos botones más arriba que en la v1 (`margin-top: auto` + `margin-bottom: calc(28.5vh + env(safe-area-inset-bottom))`).
- Portada: `#main.is-landing` centra un único botón rectangular (`width: min(52vw, 22vh)`, `height: min(52vw, 10vh)`) con `border-radius: 1rem`, borde blanco de 3 px y el texto `Iniciar tabata`; el cronómetro y los controles quedan ocultos.
- Botones con borde blanco de **3 px**, esquinas redondeadas (`border-radius: .75rem`), iconos SVG inline que ocupan el 100% del botón con máximo `3.85rem` y área táctil cómoda.
- Flechas de navegación: chevrons SVG blancos sin caja ni fondo, con zona táctil de `2.75rem` (≈44 px) y un icono de ~55 % del botón; la flecha izquierda se oculta con `visibility: hidden` en la preparación inicial para no desplazar la etiqueta.
- Respetar `env(safe-area-inset-*)` en móviles con notch.

## Límites duros

- **Nada de dependencias, build, framework, bundler ni backend.** El valor del proyecto es que es un archivo vanilla que se abre solo.
- **Nada de red:** sin CDN, fuentes remotas, `fetch()` de datos, módulos ES ni service workers.
- **Debe funcionar offline desde `file://`** en Android, iOS y escritorio.
- **No cambiar paleta, estructura ni textos sin pedirlo.**
- **No volver a basar el reloj en ticks de `setInterval`**: la fuente de verdad es `Date.now()` y el tiempo restante se deriva de ella.
- **No romper la semántica de serie**: 1-based, se muestra `0` hasta el primer ejercicio, pasa a `1` al empezar el ejercicio 1/4 de la primera ronda y solo incrementa al empezar el ejercicio 1/4 de una nueva ronda.
- **El botón de reiniciar solo reinicia la fase actual**: no cambia de fase ni de serie; para volver al estado de "sin iniciar" se recarga la página.
- **La portada no muestra el cronómetro** ni los controles: solo el botón `Iniciar tabata`. Las flechas de navegación no existen fuera de las pantallas de fase.
- Si se añade persistencia, debe degradar con elegancia cuando `localStorage` no esté disponible.
- Si el archivo se separa en varios, deben ser archivos locales con rutas relativas que sigan funcionando en `file://`.
