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
- `screenX.png` — captura de referencia del diseño mobile; no forma parte de la app.

## Comandos

- Abrir `src/tabata.html` en el navegador (doble clic o `file:///…`) — uso real.
- `python3 -m http.server 8765` — opcional para servir `src/`; la app no debe necesitarlo.
- _(sin lint, sin build, sin tests)_ — revisión manual.

## Modelo de datos / dominio

Estado global en `src/tabata.html`:

- `PHASES` — lista declarativa de las 8 fases del bucle (`{ type, duration, exercise?, label? }`).
- `phaseIndex` — índice de la fase actual en `PHASES`.
- `series` — serie actual (1-based). Vale `0` antes de iniciar.
- `firstRound` — `true` hasta entrar por primera vez en el ejercicio 1/4.
- `running` — si el cronómetro está corriendo.
- `remainingMs` — milisegundos restantes de la fase actual.
- `phaseEndsAt` — marca de tiempo absoluta (epoch ms) en la que termina la fase.
- `rafId` — id del `requestAnimationFrame` en curso.

Bucle: 10 s preparación → 4 × (20 s ejercicio + 10 s descanso) → preparación de la siguiente ronda. Las duraciones y etiquetas viven en `PHASES`; cualquier cambio debe reflejarse también en `AGENTS.md`.

Invariantes:

- `series` empieza en `1` al pulsar iniciar y solo incrementa al **entrar** en el ejercicio 1/4 de una nueva ronda; nunca durante la preparación ni el descanso.
- Pausar no reinicia `phaseIndex`, `remainingMs` ni `series`.
- La cuenta atrás nunca se pinta en negativo: se muestra `Math.ceil(remainingMs / 1000)`.
- El reloj se calcula con `Date.now()`, no con ticks acumulados; si el navegador se retrasa, el bucle `while` avanza las fases necesarias para recuperar el tiempo real.
- Reiniciar la fase devuelve `remainingMs` a la duración completa de la fase actual sin cambiar `phaseIndex`, `series`, `firstRound` ni `running`; si corre, reajusta `phaseEndsAt`. No existe reinicio completo del entrenamiento sin recargar la página.

## Convenciones

- Texto visible en español.
- JS clásico sin módulos: `var` y funciones declaradas; nada de `type="module"` (falla en `file://`).
- Variables y funciones en `camelCase`; clases e ids en `kebab-case` (`btn-toggle`, `is-exercise`).
- Clases de estado en `<body>`: `is-exercise` (fondo rojo) e `is-running` (icono de pausa).
- Una sola pantalla; evitar menús y estados ocultos.
- Cachear referencias al DOM en `els` y no reescribir texto/atributos si no cambian (`setText`/`setAttr`).
- Comentarios en español, solo donde no baste el código.
- Antes de un cambio no trivial, proponer plan y esperar OK.

## Estilo visual

- Fondo morado `#9a42b1` en reposo/descanso/preparación; rojo `#d4186f` durante el ejercicio (`body.is-exercise`), con transición de 500 ms.
- Texto blanco; cuenta atrás `clamp(4.5rem, min(26vw, 18vh), 9rem)` y etiquetas `clamp(1.5rem, min(9.5vw, 7vh), 3rem)`.
- Layout flex column a `100dvh`, sin scroll: número, fase y serie arriba; dos botones a ~60-71% de la altura (`margin-top: auto` + `margin-bottom: 28.5vh`).
- Botones cuadrados con borde blanco de 2 px, iconos SVG inline (play/pausa y reiniciar) y área táctil cómoda.
- Respetar `env(safe-area-inset-*)` en móviles con notch.

## Límites duros

- **Nada de dependencias, build, framework, bundler ni backend.** El valor del proyecto es que es un archivo vanilla que se abre solo.
- **Nada de red:** sin CDN, fuentes remotas, `fetch()` de datos, módulos ES ni service workers.
- **Debe funcionar offline desde `file://`** en Android, iOS y escritorio.
- **No cambiar paleta, estructura ni textos sin pedirlo.**
- **No volver a basar el reloj en ticks de `setInterval`**: la fuente de verdad es `Date.now()` y el tiempo restante se deriva de ella.
- **No romper la semántica de serie**: 1-based, arranca en 1 y solo incrementa al empezar el ejercicio 1/4 de una nueva ronda.
- **El botón de reiniciar solo reinicia la fase actual**: no cambia de fase ni de serie; para volver a `Series: 0` se recarga la página.
- Si se añade persistencia, debe degradar con elegancia cuando `localStorage` no esté disponible.
- Si el archivo se separa en varios, deben ser archivos locales con rutas relativas que sigan funcionando en `file://`.
