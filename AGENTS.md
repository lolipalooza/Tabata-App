# Tabata App

Cronómetro compacto para entrenamientos tipo tábata, de uso personal. Es un único archivo HTML autocontenido (CSS y JS inline) que se abre directamente en el navegador del móvil o del escritorio, sin servidor ni instalación. El usuario descarga el archivo al teléfono y lo ejecuta desde ahí.

El bucle de entrenamiento es: preparación de 10 s → 20 s ejercicio 1/4 → 10 s descanso → 20 s ejercicio 2/4 → 10 s descanso → 20 s ejercicio 3/4 → 10 s descanso → 20 s ejercicio 4/4 → 10 s descanso → se incrementa el contador de series y se repite. El usuario decide cuándo parar; no hay límite de series.

## Stack
- Lenguaje: HTML + CSS + JavaScript vanilla (sin TypeScript)
- Framework / runtime: ninguno — no hay build, ni dependencias, ni framework, ni red
- Base de datos: no aplica — el estado vive en variables globales en memoria (no hay persistencia)
- Tests: no hay suite; la validación es manual, abriendo la app en el navegador y comprobando un ciclo completo, pausa/continuar y el contador de series

## Comandos
- Abrir `src/tabata.html` en el navegador (doble clic o `file:///.../src/tabata.html`) — es la forma real de uso
- `python3 -m http.server 8765` — opcional, solo para servir `src/` en local (→ http://localhost:8765/src/tabata.html). La app **no debe necesitar** esto
- _(sin lint, sin build, sin tests)_ — revisión manual

## Estructura del proyecto
- `src/tabata.html` — la app completa: markup, estilos en `<style>` y lógica en `<script>` inline
- `AGENTS.md` — este archivo: guía operativa del proyecto
- `MEMORY.md` — memoria del proyecto entre sesiones (estado, decisiones, aprendizajes, próximos pasos)
- `spec/` — documentación SDD: `constitution/` (misión, tech-stack, roadmap) y, cuando existan, `features/NNN-nombre/`
- `spec_template/` — plantilla genérica de SDD usada como referencia; no se edita
- `prompt.md` — brief original del proyecto (contexto y objetivos)

## Arquitectura

Todo ocurre en `src/tabata.html`. El DOM es mínimo: `#main` contiene `.timeout` (el número grande de la cuenta atrás), `.activity` (texto del estado), `.series` (series completadas) y `.btn-main` (Iniciar/Pausar).

La lógica es una máquina de estados con estas variables globales:

- `state` — fase actual del bucle (0–7)
- `counter` — segundos restantes de la fase
- `series` — series completadas
- `onTabata` — si el cronómetro está corriendo
- `interval` — contador de ticks de 10 ms (solo para decidir cuándo restar un segundo)
- `tabataInterval` — id del `setInterval` (asignado como global implícito)

Tabla de fases:

| `state` | Fase | Duración | Texto en `.activity` | Color del fondo |
|---|---|---|---|---|
| 0 | Preparación | 10 s | "Preparaos!" | morado (normal) |
| 1 | Ejercicio 1/4 | 20 s | "En proceso: ejercicio 1" | rojo (`body.active`) |
| 2 | Descanso | 10 s | "Descanso..." | morado |
| 3 | Ejercicio 2/4 | 20 s | "En proceso: ejercicio 2" | rojo |
| 4 | Descanso | 10 s | "Descanso..." | morado |
| 5 | Ejercicio 3/4 | 20 s | "En proceso: ejercicio 3" | rojo |
| 6 | Descanso | 10 s | "Descanso..." | morado |
| 7 | Ejercicio 4/4 | 20 s | "En proceso: ejercicio 4" | rojo |

Al terminar la fase 7: vuelve a descanso (10 s), incrementa `series`, actualiza `.series` y pasa a `state = 0` para repetir el bucle.

Mecánica del reloj: `setInterval(startTabata, 10)` y `counter` se decrementa cuando `interval++ % 100 == 0` (cada 100 ticks ≈ 1 s). `startTabata()` hace el `switch` de fase, actualiza los textos/clases y pinta `timeout.innerText = counter`.

Pausa/continuar es el mismo botón: alterna `onTabata`; al pausar hace `clearInterval` y al continuar vuelve a crear el intervalo. **Pausar no reinicia** `counter`, `state` ni `series`.

## Comportamientos actuales que conviene conocer

- El texto "Preparaos!" solo se escribe al pulsar Iniciar con `state == 0`. En las repeticiones del bucle la preparación de 10 s se muestra con el texto heredado ("Descanso...").
- `.series` se actualiza al iniciar y al cerrar cada serie (fase 7), no en cada fase.
- El "descanso" tras el ejercicio 4/4 y la "preparación" del siguiente bucle son dos cuentas de 10 s consecutivas, separadas solo por el incremento de serie.
- No hay botón de reinicio: para volver a `series = 0` hay que recargar la página.
- No hay avisos sonoros ni vibración.

## Deuda técnica conocida (relevante antes de expandir)

- **Precisión del reloj**: contar ticks de 10 ms con `setInterval` deriva y, sobre todo, los navegadores móviles lo ralentizan (o lo pausan) al apagar pantalla o mandar la app a segundo plano; la cuenta atrás se vuelve inexacta. Para un cronómetro de entrenamiento lo correcto es calcular el tiempo con marcas de tiempo (`Date.now()` / `performance.now()`) y pintar en cada frame.
- `tabataInterval` no está declarada con `var` (global implícito).
- `interval` no se reinicia al pausar/continuar: el primer tick tras reanudar puede adelantar o retrasar hasta ~1 s la resta de un segundo.
- Falta `<meta name="viewport">` (el móvil puede renderizar la página con zoom out) y `<html lang="es">`.
- La máquina de estados es un `switch` repetitivo (8 casos casi idénticos). Si se añaden fases o se hacen configurables las duraciones, conviene pasar a una lista de fases declarativa.
- Sin `localStorage` ni persistencia: los ajustes/estado se pierden al recargar.

## Convenciones
- Todo el texto visible va en español.
- La app debe seguir siendo **un archivo HTML autocontenido** que funcione abierto desde `file://` en Android/iOS y en escritorio. Sin servidor, sin instalación.
- CSS y JS inline en el mismo archivo (o, si en el futuro se separan, archivos locales referenciados relativamente que sigan funcionando en `file://`).
- Nada de red: sin CDN, sin fuentes externas, sin `fetch()`, sin `type="module"` (los módulos fallan en `file://` por CORS).
- Mantén la UI compacta: una sola columna centrada, sin scroll, número de cuenta atrás grande y botones táctiles cómodos.
- Al tocar la lógica del tiempo o de las fases, actualiza la tabla de la sección Arquitectura y prueba el ciclo completo (4 ejercicios + descansos + incremento de serie) y pausa/continuar.

## Estilo visual
- Fondo morado `#9a42b1` en reposo/descanso/preparación; clase `.active` en `<body>` lo cambia a rojo `#d4186f !important` durante el ejercicio, con transición de 500 ms.
- Texto blanco, `font-family: sans-serif`, layout `table-cell` centrado vertical y horizontalmente a `100vh`/`100vw`.
- Cuenta atrás a `4.5rem`; actividad en cursiva a `1.4rem`; botón con borde blanco de 2 px y esquinas redondeadas.
- La clase `.active` también se aplica al botón en el CSS; tenerlo en cuenta si se añaden más elementos.

## No hagas
- No añadas dependencias, build, framework, bundler ni backend: el valor del proyecto es que es un archivo vanilla que se abre solo.
- No introduzcas nada que exija servidor, conexión o instalación (CDN, fuentes remotas, service worker, `fetch()` de datos, módulos ES).
- No conviertas la app en multi-página ni en PWA con manifest si eso compromete el uso directo desde `file://`.
- No cambies la paleta, el layout compacto ni los textos sin pedirlo.
- No "arregles" la máquina de estados a medias: si tocas el motor del tiempo, hazlo completo (marcas de tiempo) y verifica el ciclo entero.
- No inventes funcionalidades ni supuestos sobre el uso; si no está claro, pregunta.

## Flujo de trabajo
- Trabajamos con **Spec Driven Development**: la spec va antes que el código. Para una feature nueva, primero `spec.md` → `plan.md` → `tasks.md` en `spec/features/NNN-nombre/`, y solo entonces se implementa (ver "Documentación").
- Una tarea a la vez. Antes de un cambio no trivial (refactor del motor, nuevas fases, persistencia) propón un plan breve y espera mi OK.
- Al terminar, dime qué cambiaste y cómo probarlo (abrir `src/tabata.html`, iniciar, comprobar fases, pausar/continuar y ver el incremento de serie).
- Si no estás seguro al 80%, pregunta antes de implementar.

## Documentación
La documentación para hacer **Spec Driven Development (SDD)** vive en `spec/`. Empieza por `spec/README.md`, que explica la estructura y el flujo completo. En resumen:

- `spec/constitution/` — las reglas estables del proyecto. **Léelas antes de tocar nada:**
  - `mission.md` — qué construimos, para quién y qué no es.
  - `tech-stack.md` — tecnologías, modelo de estado, convenciones, estilo visual y límites duros.
  - `roadmap.md` — features hechas, siguiente y backlog de ideas.
- `spec/features/NNN-nombre/` — una carpeta por feature (aún no hay ninguna), con `spec.md` (qué hace + criterios de aceptación), `plan.md` (cómo se implementa) y `tasks.md` (checklist).

Cómo usarla:
1. **Antes de implementar**, lee `spec/constitution/` y la `spec.md` de la feature afectada para no contradecirlas.
2. **Para una feature nueva**, crea `spec/features/NNN-nombre/` (siguiente número libre) y escribe `spec.md` → `plan.md` → `tasks.md` antes de escribir código.
3. **Al terminar**, marca las tareas en `tasks.md` y mueve la feature a "Hecho" en `roadmap.md`.
4. La constitución manda: si una feature choca con `mission.md` o `tech-stack.md` (p. ej. pide un build o una dependencia), se replantea la feature, no la constitución.

## Backlog de ideas (no comprometido)
Ideas para expandir funcionalidades, aún sin decidir ni priorizar:
- Duraciones configurables (preparación, trabajo, descanso, número de ejercicios y series).
- Avisos por sonido y/o vibración en cada cambio de fase y cuenta atrás de 3-2-1.
- Botón de reinicio y de saltar fase.
- Presets guardados y persistencia en `localStorage`.
- Mantener la pantalla encendida durante el entrenamiento (Wake Lock API) con fallback.
- Historial simple de entrenamientos.
