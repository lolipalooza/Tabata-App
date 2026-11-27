# Y Aquí Seguimos

Web estática en español (yaquiseguimos.dev) que documenta con humor las predicciones fallidas de líderes tech sobre la desaparición de los programadores por la IA. Muestra un contador en vivo de días desde el lanzamiento de ChatGPT (30/11/2022) y un timeline de citas con veredicto por predicción. Para curiosos del sector y para reírse de las profecías apocalípticas con datos reales. Autor: MoureDev (https://moure.dev).

## Stack
- Lenguaje: HTML + CSS + JavaScript vanilla (sin TypeScript)
- Framework / runtime: ninguno — no hay build, ni dependencias, ni framework
- Base de datos: no aplica — todo el contenido vive en el array `MILESTONES` de `script.js`
- Tests: no hay suite de tests; la validación es `node --check script.js` + revisión visual en el navegador

## Comandos
- `python3 -m http.server 8765` — arranca el servidor en local (→ http://localhost:8765)
- `node --check script.js` — valida la sintaxis del JS tras editarlo
- _(sin lint configurado)_ — revisión manual de estilo siguiendo las convenciones de abajo
- _(sin build)_ — el sitio se sirve tal cual; el despliegue son los archivos estáticos

## Estructura del proyecto
- `index.html` — hero/contador, sección de datos reales ("Mientras tanto, en la realidad") y footer. La estructura fija de la página
- `script.js` — el array `MILESTONES` con todo el contenido del timeline, el render (`renderMilestones()`) dentro de `#timeline-list`) y los contadores en vivo
- `styles.css` — tema oscuro estilo terminal con variables CSS en `:root`
- `spec/` — documentación para Spec Driven Development: `constitution/` (misión, tech-stack, roadmap) y `features/NNN-nombre/` (spec, plan, tasks)
- `AGENTS.md` — este archivo: guía operativa del proyecto

## Arquitectura

Todo el contenido vive en el array `MILESTONES` de `script.js`; `index.html` solo tiene el hero/contador, la sección de datos reales ("Mientras tanto, en la realidad") y el footer. El timeline se renderiza en JS (`renderMilestones()`) dentro de `#timeline-list` — el render NO ordena, usa el orden del array.

Campos de cada hito y su mecánica:

- `date` (ISO o `"today"`): ordena el timeline y calcula el "hace N días" de cada tarjeta. Mantener el array en orden cronológico — el render no ordena.
- `deadline` (opcional): activa el veredicto dinámico. Si la fecha no ha vencido, el `{days}` del label del veredicto se sustituye por los días restantes; si ya venció, el veredicto se convierte automáticamente en "PLAZO VENCIDO ❌" con tipo `failed`. Por eso las predicciones con plazo no necesitan mantenimiento manual al expirar.
- `verdict.type`: `ok` (verde), `pending` (ámbar, cuenta atrás), `failed` (rojo).
- `doom`: solo cambia el color del punto del timeline (rojo = profecía apocalíptica).
- `quoteNote: "neutral"`: borde ámbar en la cita (citas de contexto/parafraseadas) en vez del rojo por defecto (citas literales de la predicción).
- `source`: URL del medio/fuente original; renderiza el enlace "fuente ↗".

Contadores: el principal (hero) cuenta desde `CHATGPT_LAUNCH` y se actualiza cada segundo; los de las tarjetas se calculan al cargar.

## Convenciones
- Mantén el array `MILESTONES` en orden cronológico: el render NO ordena, usa el orden del array.
- Cada hito usa los campos de la sección Arquitectura (`date`, `deadline`, `verdict.type`, `doom`, `quoteNote`, `source`). Respeta su mecánica.
- Todo el texto visible va en español. Tono irónico, datos rigurosos.
- Todas las citas deben ser reales y verificadas con búsqueda web antes de añadirse, con su fuente enlazada en `source`.
- Las citas se muestran traducidas al español; precisión sobre dramatismo (incluye matices como "puede que" si el original los tiene).
- Las paráfrasis sin autor concreto se marcan con `quoteNote: "neutral"`.

## Estilo visual
Tema oscuro estilo terminal definido con variables CSS en `:root` (`styles.css`): acento verde `--accent`, rojo `--danger` para profecías, ámbar `--warning` para pendientes. Tipografías: JetBrains Mono (clase `.mono`) e Inter. El timeline alterna tarjetas a ambos lados de la línea central en desktop y colapsa a una columna bajo 760px.

## No hagas
- No añadas dependencias, build ni framework: el valor del proyecto es que son 3 archivos vanilla sin tooling.
- No añadas una cita sin verificarla antes con búsqueda web y enlazar su `source` real. Nada inventado.
- No subas `.DS_Store` ni la carpeta `.claude/` (ya están en `.gitignore`).
- No reordenes el render: si cambias el orden visual, reordena el array `MILESTONES`, no el código de render.

## Flujo de trabajo
- Trabajamos con **Spec Driven Development**: la spec va antes que el código. Para una feature nueva, primero `spec.md` → `plan.md` → `tasks.md` en `spec/features/NNN-nombre/`, y solo entonces se implementa (ver "Documentación").
- Antes de una tarea no trivial, propón un plan y espera mi OK.
- Una tarea a la vez; al terminar, dime qué cambiaste para que lo revise.
- Si añades hitos, comprueba si la sección "Mientras tanto, en la realidad" de `index.html` sigue actualizada (cifras de BLS, GitHub Octoverse, % de código generado por IA).
- Si no estás seguro al 80%, pregunta. No inventes.

## Documentación
La documentación para hacer **Spec Driven Development (SDD)** vive en `spec/`. Empieza por `spec/README.md`, que explica la estructura y el flujo completo. En resumen:

## Documentación
La documentación para hacer **Spec Driven Development (SDD)** vive en `spec/`. Empieza por `spec/README.md`, que explica la estructura y el flujo completo. En resumen:

- `spec/constitution/` — las reglas estables del proyecto. **Léelas antes de tocar nada:**
  - `mission.md` — qué construimos y para quién.
  - `tech-stack.md` — tecnologías, modelo de datos de los hitos (`MILESTONES`), convenciones y límites duros.
  - `roadmap.md` — orden de las features (hechas, siguiente, backlog).
- `spec/features/NNN-nombre/` — una carpeta por feature, cada una con `spec.md` (qué hace + criterios de aceptación), `plan.md` (cómo se implementa) y `tasks.md` (checklist).

Cómo usarla:
1. **Antes de implementar**, lee la `constitution/` y la `spec.md` de la feature afectada para no contradecirlas.
2. **Para una feature nueva**, crea `spec/features/NNN-nombre/` (siguiente número libre) y escribe `spec.md` → `plan.md` → `tasks.md` antes de escribir código.
3. **Al terminar**, marca las tareas en `tasks.md` y mueve la feature a "Hecho" en `roadmap.md`.
4. La constitución manda: si una feature choca con `mission.md` o `tech-stack.md` (p. ej. pide un build o una dependencia), se replantea la feature, no la constitución.

- https://moure.dev — autor del proyecto.