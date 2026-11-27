# Tech stack y convenciones

_Referencia técnica que ningún plan de feature debe contradecir._

## Tecnologías

- **Lenguaje:** HTML + CSS + JavaScript vanilla. Sin TypeScript.
- **Framework / runtime:** ninguno. Sin build, sin dependencias, sin bundler.
- **Base de datos:** no aplica. Estado en memoria; sin persistencia (solo si una feature lo justifica, con `localStorage` y degradación).
- **Tests:** no hay suite automatizada. Validación manual en navegador de escritorio y móvil: ciclo completo, pausa/continuar, incremento de serie.
- **Despliegue:** `src/tabata.html` se copia/descarga al dispositivo y se abre con `file://`.

## Archivos / módulos clave

- `src/tabata.html` — la app completa: markup, estilos en `<style>` y lógica en `<script>` inline.
- `AGENTS.md` — guía operativa para el agente.
- `MEMORY.md` — contexto vivo entre sesiones.
- `spec/` — esta documentación SDD.
- `spec_template/` — plantilla genérica de referencia; no se edita.

## Comandos

- Abrir `src/tabata.html` en el navegador (doble clic o `file:///…`) — uso real.
- `python3 -m http.server 8765` — opcional para servir `src/`; la app no debe necesitarlo.
- _(sin lint, sin build, sin tests)_ — revisión manual.

## Modelo de datos / dominio

Estado global en `src/tabata.html`:

- `state` — fase actual del bucle (`0`–`7`).
- `counter` — segundos restantes de la fase.
- `series` — series completadas.
- `onTabata` — si el cronómetro está corriendo.
- `interval` — contador de ticks de 10 ms.
- `tabataInterval` — id del `setInterval`.

Bucle: 10 s preparación → 4 × (20 s ejercicio + 10 s descanso) → `series++` → repetir. Las duraciones y los textos de cada fase viven en el `switch` de `startTabata()`; cualquier cambio debe reflejarse también en `AGENTS.md`.

Invariantes:

- Pausar no reinicia `counter`, `state` ni `series`.
- `series` solo incrementa al cerrar la cuarta fase de ejercicio y su descanso.
- La cuenta atrás nunca se pinta en negativo.
- El reloj debe reflejar tiempo real, no ticks acumulados (ver "Límites duros").

## Convenciones

- Texto visible en español.
- JS clásico sin módulos: `var` y funciones declaradas; nada de `type="module"` (falla en `file://`).
- Variables y funciones en `camelCase`; clases e ids en `kebab-case` (`btn-main`).
- Una sola pantalla; evitar menús y estados ocultos.
- Cachear referencias al DOM en vez de repetir `querySelector` en bucles calientes.
- Comentarios en español, solo donde no baste el código.
- Antes de un cambio no trivial, proponer plan y esperar OK.

## Estilo visual

- Fondo morado `#9a42b1` en reposo/descanso/preparación; rojo `#d4186f` durante el ejercicio (`body.active`), con transición de 500 ms.
- Texto blanco, `sans-serif`; cuenta atrás a `4.5rem`, actividad en cursiva a `1.4rem`.
- Layout de una columna centrada a pantalla completa (`100vh`/`100vw`), sin scroll.
- Botones con borde blanco de 2 px y área táctil cómoda.

## Límites duros

- **Nada de dependencias, build, framework, bundler ni backend.** El valor del proyecto es que es un archivo vanilla que se abre solo.
- **Nada de red:** sin CDN, fuentes remotas, `fetch()` de datos, módulos ES ni service workers.
- **Debe funcionar offline desde `file://`** en Android, iOS y escritorio.
- **No cambiar paleta, layout ni textos sin pedirlo.**
- **No arreglar el motor de tiempo a medias:** si se toca, migrar completo a marcas de tiempo y verificar el ciclo entero.
- Si se añade persistencia, debe degradar con elegancia cuando `localStorage` no esté disponible.
- Si el archivo se separa en varios, deben ser archivos locales con rutas relativas que sigan funcionando en `file://`.
