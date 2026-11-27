# Plan · 004 · Pantalla de inicio y navegación entre fases

## Enfoque

Todo sigue en `src/tabata.html`. Se añade un estado de portada controlado por una clase en `#main`, dos botones de navegación dentro de `.activity` y una función `navigate(delta)` que mueve `phaseIndex` por el ciclo de 8 fases manteniendo la coherencia de `series`.

## Markup

- `#main` arranca con la clase `is-landing`.
- `.activity` pasa a contener: `<button class="nav nav-prev">` (chevron izquierdo), el grupo `.activity-text` (`.activity-label` + `.activity-num`) y `<button class="nav nav-next">` (chevron derecho). Los dos botones son SVG inline, `type="button"`, con `aria-label`/`title` y sin borde visible.
- Se añade al final de `#main` el botón `.btn.btn-start` con el texto `Iniciar tabata`.

## CSS

- `.btn`: `border: 3px solid var(--fg)` (antes 2 px).
- `.nav`: `inline-flex`, 44 px (≈`2.75rem`) de lado, sin fondo ni borde, `color: var(--fg)`, `touch-action: manipulation`; el SVG ocupa ~55 % del botón. Estado `.nav.is-hidden` con `visibility: hidden` y `pointer-events: none` para que la etiqueta no se desplace cuando falta la flecha izquierda.
- `.activity`: `display: flex`, `align-items: center`, `justify-content: center` y separación pequeña entre flechas y texto. `.activity-text` con `white-space: nowrap`.
- `.btn-start`: oculto por defecto; cuadrado con `width` y `height` iguales (`min(52vw, 22vh)`), `border-radius: 1rem`, texto centrado y tamaño `clamp(1.05rem, 4.6vw, 1.5rem)`. Se muestra con `#main.is-landing .btn-start`.
- `#main.is-landing`: `justify-content: center`, `padding: 0`; oculta `.timer` y `.controls` con `display: none`.
- Respetar `prefers-reduced-motion` en el `:active` de `.nav`.

## Estado y lógica

- `start()` añade `els.main.classList.remove('is-landing')` (y mantiene el reset de `series`, `started`, `phaseIndex`, `remainingMs`, `phaseEndsAt`, `running`). Se invoca desde el nuevo botón y sigue siendo la única forma de iniciar.
- `toggle()` no cambia: en la portada no hay botón de pausa visible, así que `started` sigue distinguiendo pausa de arranque.
- `navigate(delta)`:
  1. Calcula el índice destino con módulo sobre `PHASES.length` (8), de modo que el ciclo es infinito en ambos sentidos.
  2. Ajusta la serie: `delta > 0 && destino === 1` → `series++`; `delta < 0 && origen === 1` → `series = Math.max(0, series - 1)`. El resto de saltos no la tocan.
  3. Fija `phaseIndex`, pone `remainingMs` a la duración completa de la fase destino y, si `running`, reajusta `phaseEndsAt = now() + remainingMs`.
  4. Llama a `render()`.
- `render()` decide si la flecha izquierda está disponible con `!(phaseIndex === 0 && series === 0)`; la oculta con `.is-hidden` y `disabled`, manteniendo el hueco para no descentrar la etiqueta. No hace falta comprobar el reloj: la flecha funciona igual en pausa.
- Las flechas escuchan `click` y llaman a `navigate(-1)` / `navigate(1)`.
- El botón `Iniciar tabata` escucha `click` y llama a `start()`.

## Decisiones y riesgos

- **Serie derivada del salto:** incrementar al entrar en la fase 1 solo si se avanza, y decrementar solo si se sale de la fase 1 hacia atrás, reproduce exactamente la semántica actual (1-based, 0 en la preparación inicial, subida al empezar ronda). Navegar dentro de una misma ronda no la altera.
- **Contador de la fase destino completo:** pedido explícito ("el contador se reinicia"); no se conserva el tiempo restante de una visita anterior.
- **Flechas sin caja:** decisión confirmada; el borde de 3 px se aplica a los botones principales. La zona táctil de las flechas se mantiene en ~44 px aunque el icono sea menor.
- **Hueco de la flecha oculta:** usar `visibility` en vez de `display: none` evita que el texto salte 22 px al llegar a la preparación inicial; el botón queda `disabled` y fuera del foco.
- **Portada sin reinicio:** una vez iniciado no se vuelve a la portada; el estado de "sin iniciar" sigue requiriendo recargar, como hasta ahora.
- **Riesgo de doble rAF:** `start()` solo puede ejecutarse una vez porque el botón desaparece; se mantiene la guarda implícita.
- **Segundo plano:** el `while` de `tick()` sigue arrastrando fases y llamando a `enterPhase`, que incrementa la serie al cruzar cada fase 1; no se toca.

## Validación

- Abrir `src/tabata.html` desde `file://`.
- Comprobar la portada (solo botón cuadrado) e iniciar: `10`, `Preparaos!`, `Serie: 0`, pausa y reiniciar.
- Recorrer con `<`/`>` todas las fases de una ronda y comprobar duración, texto, color y serie:
  - `>` desde preparación inicial → `Ejercicio 1/4`, serie 1.
  - `<` desde `Ejercicio 1/4` → preparación, serie 0 (flecha `<` oculta).
  - `<` desde preparación de la serie 2 → `Ejercicio 4/4`, serie 2.
  - `>` desde `Ejercicio 4/4` → preparación, serie 2; `>` → `Ejercicio 1/4`, serie 3.
- Navegar en pausa y en marcha; comprobar que el estado se conserva y que el contador destino empieza lleno.
- Repasar pausa/continuar, reiniciar fase y 390×844 / 360×640 sin scroll.
- Comprobar que no hay peticiones de red ni dependencias.
