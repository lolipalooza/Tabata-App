# Tabata App

Cronómetro compacto para entrenamientos tipo tábata, de uso personal. Es un único archivo HTML autocontenido (CSS y JS inline) que se abre directamente en el navegador del móvil o del escritorio, sin servidor ni instalación. El usuario descarga el archivo al teléfono y lo ejecuta desde ahí.

El bucle de entrenamiento es: preparación de 10 s → 20 s ejercicio 1/4 → 10 s descanso → 20 s ejercicio 2/4 → 10 s descanso → 20 s ejercicio 3/4 → 10 s descanso → 20 s ejercicio 4/4 → 10 s descanso → preparación de la siguiente ronda. La serie se muestra en 0 durante la preparación inicial, pasa a 1 al empezar el primer ejercicio 1/4 y se incrementa al empezar el ejercicio 1/4 de cada nueva ronda. El usuario decide cuándo parar; no hay límite de series. Al abrir la app solo se ve el botón **Iniciar tabata**; una vez dentro, las flechas `<` y `>` junto a la etiqueta permiten retroceder o adelantar de fase, reiniciando el contador de la fase destino.

## Stack
- Lenguaje: HTML + CSS + JavaScript vanilla (sin TypeScript)
- Framework / runtime: ninguno — no hay build, ni dependencias, ni framework, ni red
- Base de datos: no aplica — el estado vive en variables globales en memoria (no hay persistencia)
- Tests: no hay suite; la validación es manual, abriendo la app en el navegador y comprobando un ciclo completo, pausa/continuar, reiniciar la fase actual, el contador de series y que suenan las señales y vibra el móvil

## Comandos
- Abrir `src/tabata.html` en el navegador (doble clic o `file:///.../src/tabata.html`) — es la forma real de uso
- `python3 -m http.server 8765` — opcional, solo para servir `src/` en local (→ http://localhost:8765/src/tabata.html). La app **no debe necesitar** esto
- _(sin lint, sin build, sin tests)_ — revisión manual

## Estructura del proyecto
- `src/tabata.html` — la app completa: markup, estilos en `<style>` y lógica en `<script>` inline
- `README.md` — presentación de la app para quien tenga curiosidad: qué hace, cómo se usa y sus límites
- `AGENTS.md` — este archivo: guía operativa del proyecto
- `MEMORY.md` — memoria del proyecto entre sesiones (estado, decisiones, aprendizajes, próximos pasos)
- `spec/` — documentación SDD: `constitution/` (misión, tech-stack, roadmap) y `features/001-ui-mobile-y-motor-tiempo/`, `features/002-ajustes-visuales-tipografia/`, `features/003-serie-inicia-en-0/`, `features/004-inicio-y-navegacion-de-fases/`, `features/005-sonidos-y-vibracion/`
- `spec_template/` — plantilla genérica de SDD usada como referencia; no se edita
- `prompt.md` — brief original del proyecto (contexto y objetivos)

## Arquitectura

Todo ocurre en `src/tabata.html`. El DOM es mínimo: `#main` arranca con la clase `is-landing` y contiene `.timer` (`.timeout`, `.activity` con `.nav-prev`, `.activity-text` —`.activity-label`/`.activity-num`— y `.nav-next`, y `.series` con `.series-num`), `.controls` (`.btn-toggle`, `.btn-restart`) y `.btn-start`.

La lógica es un motor de fases con estas variables:

- `PHASES` — lista declarativa de las 8 fases: `{ type, duration, exercise?, label? }`
- `phaseIndex` — índice de la fase actual en `PHASES`
- `series` — serie actual (1-based); `0` antes de iniciar y durante la preparación inicial
- `started` — `true` desde que se pulsa iniciar; distingue "sin iniciar" de "pausado" aunque la serie siga en `0`
- `running` — si el cronómetro está corriendo
- `remainingMs` — milisegundos restantes de la fase actual
- `phaseEndsAt` — epoch ms en la que termina la fase
- `rafId` — id del `requestAnimationFrame` en curso

**Portada:** `#main.is-landing` oculta `.timer` y `.controls` y muestra solo el botón cuadrado `.btn-start` con el texto "Iniciar tabata". Al pulsarlo, `start()` quita la clase y arranca la preparación; no hay vuelta a la portada sin recargar la página.

Tabla de fases:

| `phaseIndex` | Fase | Duración | Texto en `.activity` | Fondo | Señal |
|---|---|---|---|---|---|
| 0 | Preparación | 10 s | "Preparaos!" | morado | triple ascendente |
| 1 | Ejercicio 1/4 | 20 s | "Ejercicio 1/4" | rojo (`is-exercise`) | campana aguda |
| 2 | Descanso | 10 s | "Descanso" | morado | campana grave |
| 3 | Ejercicio 2/4 | 20 s | "Ejercicio 2/4" | rojo | campana aguda |
| 4 | Descanso | 10 s | "Descanso" | morado | campana grave |
| 5 | Ejercicio 3/4 | 20 s | "Ejercicio 3/4" | rojo | campana aguda |
| 6 | Descanso | 10 s | "Descanso" | morado | campana grave |
| 7 | Ejercicio 4/4 | 20 s | "Ejercicio 4/4" | rojo | campana aguda |

Al terminar la fase 7 vuelve a la fase 0 (preparación) y el bucle se repite.

**Serie:** `start()` pone `series = 0` y `started = true`. Al entrar en la fase 1 (ejercicio 1/4) se hace `series++`: la primera ronda pasa de `0` a `1` y las siguientes de `N` a `N+1`. Por eso la serie vale `0` durante la preparación inicial y no cambia durante el resto de preparaciones ni descansos; la segunda ronda muestra `Serie: 2` al empezar su ejercicio 1/4. Al navegar con las flechas, la serie se ajusta igual que si se hubiera llegado cronológicamente: sube al avanzar a la fase 1 y baja al retroceder desde ella.

**Botón:** `toggle()` usa `running`, y cuando no corre distingue `started` (continuar) de no iniciado (iniciar). No usa `series === 0`, porque durante la preparación inicial la serie vale `0` aunque el entrenamiento esté en marcha o pausado. El arranque inicial se hace desde el botón de la portada, que llama a `start()`; ese botón no vuelve a mostrarse tras iniciar.

**Reloj:** `Date.now()` es la fuente de verdad. `phaseEndsAt` marca el fin de la fase y `remainingMs = phaseEndsAt - now()`. `tick()` corre en `requestAnimationFrame`; si `now >= phaseEndsAt`, avanza fases en un `while` arrastrando el exceso, de modo que al volver de segundo plano recupera el tiempo real. Se pinta `Math.ceil(remainingMs / 1000)`.

**Pausa/continuar:** el mismo botón alterna `running`; al pausar guarda `remainingMs` y cancela el frame; al continuar fija `phaseEndsAt = now() + remainingMs`.

**Reiniciar fase:** `restartPhase()` devuelve `remainingMs` a la duración completa de `PHASES[phaseIndex]` y, si está corriendo, fija `phaseEndsAt = now() + remainingMs`. No modifica `phaseIndex`, `series`, `started` ni `running`: si estaba en pausa sigue en pausa; si corría, sigue corriendo. No hay reinicio completo del entrenamiento: para volver al estado de "sin iniciar" hay que recargar la página. Pausar/reiniciar fase no recargan la página.

**Navegar:** `navigate(delta)` calcula la fase destino con módulo sobre las 8 fases, deja `remainingMs` en la duración completa de la fase destino y, si corre, reajusta `phaseEndsAt = now() + remainingMs`. La serie sube al avanzar a la fase 1 y baja al retroceder desde la fase 1; el resto de saltos la mantienen. En la preparación inicial (`phaseIndex === 0 && series === 0`) la flecha `<` está oculta y deshabilitada; `>` sigue disponible. Navegar en pausa mantiene la pausa con el contador lleno; navegar corriendo sigue corriendo.

**Sonido y vibración:** todo se sintetiza en el navegador con Web Audio API (`OscillatorNode` + `GainNode`); no hay ficheros ni red.

- `audio()` — crea el `AudioContext` (`window.AudioContext || window.webkitAudioContext`) de forma perezosa, lo reanuda si está suspendido y devuelve `null` si no existe. El primer gesto útil es el botón "Iniciar tabata", que desbloquea el audio en iOS.
- `bell(freq, delay, amp)` — campana de tres senos en `freq * [1, 2, 2.76]` con amplitudes relativas `[1, .38, .22]`, ataque de 4 ms y caída exponencial; `amp` es el pico real.
- `playPip()` — seno a 1568 Hz de ~100 ms para la cuenta atrás.
- `announce(phase, withHaptic)` — señal de la fase: ejercicio → campana 1046,5 Hz; descanso → campana 701 Hz (un 33 % más grave); preparación → triple 827 / 1046 / 1319 Hz con 160 ms entre golpes. Con `withHaptic` añade el patrón de vibración de la fase.
- `haptic(pattern)` — `navigator.vibrate` con comprobación previa; no-op donde no existe (iOS).
- Patrones: preparación `[50,40,50,40,50]`, ejercicio `[70,50,70]`, descanso `140`, botones (`HAPTIC_TAP`) `20`.

Disparo: `tick()` anuncia la fase nueva **una sola vez por frame** (así una vuelta de segundo plano no genera ráfaga) y lanza un pip cuando el segundo pintado baja a `3`, `2` o `1` (`lastSecond` evita repetirlo). `start()` anuncia la preparación dentro del gesto; `navigate()` anuncia la fase destino y añade el tick de botón. `pause()`, `resume()` y `restartPhase()` no emiten campana: solo el tick de 20 ms de los botones.

## Comportamientos actuales que conviene conocer

- Antes de iniciar: solo el botón cuadrado "Iniciar tabata" centrado; no se ve el cronómetro, ni la serie, ni los controles.
- Al iniciar: `Serie: 0` durante los 10 s de preparación; al entrar en el ejercicio 1/4 pasa a `Serie: 1`.
- Las flechas `<` y `>` aparecen junto a la etiqueta en Preparaos!, Ejercicio y Descanso; reinician el contador de la fase destino. En la preparación inicial no hay flecha de retroceso.
- `<` desde la preparación de la serie 2 lleva al `Ejercicio 4/4` de la serie 2; `>` desde ese ejercicio vuelve a la preparación manteniendo la serie, y `>` otra vez entra en el `Ejercicio 1/4` de la serie 3.
- La serie solo incrementa al entrar en el ejercicio 1/4 de una ronda nueva; durante el descanso y la preparación previa sigue mostrando la serie anterior.
- Si se pausa durante la preparación inicial, el botón muestra "Continuar" y la serie sigue en `0`; continuar no reinicia la cuenta atrás.
- El botón de reiniciar fase deja la cuenta atrás en la duración completa de la fase actual sin cambiar de fase ni de serie; respeta si el cronómetro estaba corriendo o en pausa.
- Sonido: triple ascendente al entrar en Preparaos! (también al pulsar "Iniciar tabata"), campana aguda en los cuatro ejercicios, campana grave en los tres descansos y un pip corto en los segundos `3`, `2` y `1` de **cualquier** fase.
- Vibración: dos pulsos al empezar el ejercicio, uno largo al empezar el descanso, tres cortos al entrar en preparación y un tick de 20 ms en pausa/continuar, reiniciar y flechas.
- No hay sonido ni vibración en la pausa (salvo el tick del botón), ni con la app en segundo plano o la pantalla apagada.
- No hay persistencia.
- Si el navegador está en segundo plano mucho tiempo, al volver pueden haberse "saltado" fases (el reloj recupera el tiempo real); no hay aviso de ello.

## Deuda técnica conocida (relevante antes de expandir)

- Sin persistencia: ajustes/estado se pierden al recargar.
- Sin reinicio completo del entrenamiento: para volver a `Serie: 0` hay que recargar la página; el botón de reinicio solo afecta a la fase actual y la portada no se recupera sin recargar.
- Sonido no garantizado en iPhone: Web Audio respeta el interruptor de silencio, así que con el móvil en silencio no suena nada; `navigator.vibrate` no existe en iOS, así que allí no hay vibración.
- Sin avisos con la app en segundo plano o la pantalla apagada: `requestAnimationFrame` se detiene y no se añade `setInterval` para no romper el motor de tiempo.
- Amplitud de sonido fija (sin control de volumen ni mute): se ajusta editando `BELL`/`amp` en el código y el usuario regula con el sistema.
- Duraciones y número de ejercicios fijos en `PHASES`; no configurables.
- Sin Wake Lock ni control de pantalla encendida.
- `Date.now()` puede saltar si cambia el reloj del sistema; es el precio de recuperar el tiempo real tras suspensión.

## Convenciones
- Todo el texto visible va en español.
- La app debe seguir siendo **un archivo HTML autocontenido** que funcione abierto desde `file://` en Android/iOS y en escritorio. Sin servidor, sin instalación.
- CSS y JS inline en el mismo archivo (o, si en el futuro se separan, archivos locales referenciados relativamente que sigan funcionando en `file://`).
- Nada de red: sin CDN, sin fuentes externas, sin `fetch()`, sin `type="module"` (los módulos fallan en `file://` por CORS).
- Mantén la UI compacta: una sola pantalla, sin scroll, número grande y botones táctiles cómodos.
- Mantén la semántica de serie: 1-based, `0` durante la preparación inicial, pasa a `1` al empezar el primer ejercicio 1/4 y solo incrementa al empezar el ejercicio 1/4 de una nueva ronda.
- No vuelvas a basar el reloj en ticks de `setInterval`; usa `Date.now()` y deriva el tiempo restante.
- Al tocar la lógica del tiempo o de las fases, actualiza la tabla de la sección Arquitectura y prueba el ciclo completo (4 ejercicios + descansos + incremento de serie), pausa/continuar, reiniciar la fase actual y las flechas de navegación en ambos sentidos.
- El sonido se sintetiza con Web Audio API: nada de ficheros de audio, base64 ni `Audio` con URL. Toda llamada a `navigator.vibrate` va detrás de `haptic()`, que comprueba soporte.
- Ajusta el timbre en `BELL`, `BELL_FREQ`, `REST_RATIO` y `PIP_FREQ`, no repartas números mágicos por la lógica.

## Estilo visual
- Fondo morado `#9a42b1` en reposo/descanso/preparación; clase `is-exercise` en `<body>` lo cambia a rojo `#d4186f` durante el ejercicio, con transición de 500 ms.
- Texto blanco; cuenta atrás `clamp(4.5rem, min(35vw, 18vh), 9rem)` y etiquetas `clamp(1.5rem, min(12vw, 7vh), 3rem)` con `line-height: .65`.
- El número del ejercicio (`N/4`) y el de la serie van en `span.num` con `font-size: 1.18em`, para que destaquen sobre la etiqueta sin cambiar el texto.
- Layout flex column a `100dvh`: `.timer` arriba (número, fase, serie) y `.controls` más arriba que en la v1 (`margin-top: auto` + `margin-bottom: calc(28.5vh + env(safe-area-inset-bottom))`), sin scroll.
- Portada: `#main.is-landing` centra un único botón rectangular (`width: min(52vw, 22vh)`, `height: min(52vw, 10vh)`) con `border-radius: 1rem`, borde blanco de 3 px y el texto "Iniciar tabata"; no se ve nada más.
- Botones de pausa y reiniciar con borde blanco de **3 px**, esquinas redondeadas (`border-radius: .75rem`) e iconos SVG inline que ocupan el 100% del botón con máximo `3.85rem`; `aria-label`/`title` cambian entre Iniciar, Pausar y Continuar, y el de reinicio dice "Reiniciar fase".
- Flechas de navegación `.nav-prev`/`.nav-next`: chevrons SVG blancos sin caja ni fondo, zona táctil de `2.75rem` (≈44 px) e icono del ~55 % del botón; la flecha izquierda se oculta con `visibility: hidden` (y `disabled`) en la preparación inicial para no desplazar la etiqueta.
- Respetar `env(safe-area-inset-*)` en móviles con notch.

## No hagas
- No añadas dependencias, build, framework, bundler ni backend: el valor del proyecto es que es un archivo vanilla que se abre solo.
- No introduzcas nada que exija servidor, conexión o instalación (CDN, fuentes remotas, service worker, `fetch()` de datos, módulos ES).
- No conviertas la app en multi-página ni en PWA con manifest si eso compromete el uso directo desde `file://`.
- No cambies la paleta, la estructura ni los textos sin pedirlo.
- No vuelvas a basar el reloj en ticks de `setInterval` ni en contadores acumulados: usa `Date.now()` y recupera el tiempo real.
- No rompas la semántica de serie (1-based, incremento solo al empezar el ejercicio 1/4 de una nueva ronda).
- No conviertas el botón de reiniciar en un reinicio del entrenamiento completo: solo reinicia el contador de la fase actual y no cambia fase ni serie.
- No muestres el cronómetro, la serie ni los controles en la portada: antes de iniciar solo existe el botón "Iniciar tabata".
- No cambies la semántica de las flechas: `<`/`>` mueven una fase del ciclo y reinician su contador; no saltan rondas completas ni alteran duraciones.
- No añadas ficheros de audio, sonidos descargados, CDN de audio ni `<audio>`: el sonido es síntesis con Web Audio API, dentro del mismo HTML.
- No añadas control de volumen ni botón de silencio sin pedirlo: el volumen es fijo y lo regula el sistema.
- No dispares sonidos o vibraciones desde `setInterval` ni desde el reloj de pared: van enganchados a `tick()` y a los eventos de `click`.
- No inventes funcionalidades ni supuestos sobre el uso; si no está claro, pregunta.

## Flujo de trabajo
- Trabajamos con **Spec Driven Development**: la spec va antes que el código. Para una feature nueva, primero `spec.md` → `plan.md` → `tasks.md` en `spec/features/NNN-nombre/`, y solo entonces se implementa (ver "Documentación").
- Una tarea a la vez. Antes de un cambio no trivial (nuevas fases, persistencia, motor) propón un plan breve y espera mi OK.
- Al terminar, dime qué cambiaste y cómo probarlo: abrir `src/tabata.html`, iniciar, comprobar preparación/ejercicio/descanso, pausar/continuar, reiniciar la fase actual, ver el incremento de serie y escuchar/sentir las señales (pips, campanas y vibración); revisar 390×844 y 360×640.
- Si no estás seguro al 80%, pregunta antes de implementar.

## Documentación
La documentación para hacer **Spec Driven Development (SDD)** vive en `spec/`. Empieza por `spec/README.md`, que explica la estructura y el flujo completo. En resumen:

- `spec/constitution/` — las reglas estables del proyecto. **Léelas antes de tocar nada:**
  - `mission.md` — qué construimos, para quién y qué no es.
  - `tech-stack.md` — tecnologías, modelo de estado, convenciones, estilo visual y límites duros.
  - `roadmap.md` — features hechas, siguiente y backlog de ideas.
- `spec/features/NNN-nombre/` — una carpeta por feature; ahora existen `001-ui-mobile-y-motor-tiempo/`, `002-ajustes-visuales-tipografia/`, `003-serie-inicia-en-0/`, `004-inicio-y-navegacion-de-fases/` y `005-sonidos-y-vibracion/`, con `spec.md` (qué hace + criterios de aceptación), `plan.md` (cómo se implementa) y `tasks.md` (checklist).

Cómo usarla:
1. **Antes de implementar**, lee `spec/constitution/` y la `spec.md` de la feature afectada para no contradecirlas.
2. **Para una feature nueva**, crea `spec/features/NNN-nombre/` (siguiente número libre) y escribe `spec.md` → `plan.md` → `tasks.md` antes de escribir código.
3. **Al terminar**, marca las tareas en `tasks.md` y mueve la feature a "Hecho" en `roadmap.md`.
4. La constitución manda: si una feature choca con `mission.md` o `tech-stack.md` (p. ej. pide un build o una dependencia), se replantea la feature, no la constitución.

## Backlog de ideas (no comprometido)
Ideas para expandir funcionalidades, aún sin decidir ni priorizar:
- Duraciones configurables (preparación, trabajo, descanso, número de ejercicios y series).
- Cuenta atrás hablada o perfiles de sonido alternativos (voces, campanas más suaves), siempre sintetizados en el navegador.
- Presets guardados y persistencia en `localStorage`.
- Mantener la pantalla encendida durante el entrenamiento (Wake Lock API) con fallback.
- Historial simple de entrenamientos.
