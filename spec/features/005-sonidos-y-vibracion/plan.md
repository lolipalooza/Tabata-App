# Plan · 005 · Avisos sonoros y vibración

## Enfoque

Todo sigue en `src/tabata.html`. No se añaden ficheros, ni audio incrustado, ni dependencias: el sonido se sintetiza con la **Web Audio API** (`OscillatorNode` + `GainNode`) en el momento de usarlo, y la vibración usa `navigator.vibrate` cuando existe.

Se añade un bloque de sonido/vibración junto al motor y tres puntos de integración:

1. `tick()` detecta el cambio de fase y el paso de segundo para lanzar campanas y pips.
2. `start()` desbloquea el audio en el gesto del usuario y anuncia la preparación.
3. Los `click` de los botones vibran con un tick corto; `navigate()` anuncia la fase destino.

## Sonido (Web Audio)

- `audio()` — crea el `AudioContext` de forma perezosa (`window.AudioContext || window.webkitAudioContext`), lo reanuda si está `suspended` y devuelve `null` si el navegador no lo soporta. Cualquier llamada posterior usa la misma instancia.
- `bell(freq, delay, amp)` — campana de tres parciales con caída exponencial:
  - osciladores seno en `freq * [1, 2, 2.76]` con amplitudes relativas `[1, .38, .22]` normalizadas al total, para que `amp` sea el pico real;
  - ataque lineal de 4 ms y `setTargetAtTime` con constante `0.22 / (1 + ratio * .5)` s (los parciales agudos caen antes);
  - `osc.stop` a los 1,4 s para liberar nodos.
- `playPip()` — seno a `1568` Hz, ataque de 4 ms y constante de caída `0.028` s: un clic corto y seco.
- `announce(phase, withHaptic)` — traduce la fase a señal:
  - `exercise` → `bell(1046.5)`;
  - `rest` → `bell(1046.5 * .67)` (un 33 % más grave, la misma campana);
  - `prep` → tres `bell` a `1046.5 * .79`, `1046.5` y `1046.5 * 1.26` con retardos `0`, `160` y `320` ms (arpegio ascendente).
  - `withHaptic` añade el patrón de vibración de la fase.

Frecuencias y amplitudes quedan como constantes al principio del bloque (`BELL_FREQ`, `REST_RATIO`, `PIP_FREQ`, `BELL`), para poder ajustar el timbre sin tocar la lógica.

## Vibración

- `haptic(pattern)` — `navigator.vibrate(pattern)` envuelto en `try` y con comprobación de existencia; en iOS o navegadores sin soporte es un no-op.
- Patrones: ejercicio `[70, 50, 70]`, descanso `140`, preparación `[50, 40, 50, 40, 50]`, botones `20`.
- Los cambios de fase disparan **un solo** `vibrate` (los patrones se reemplazan entre sí, no se suman).
- Las flechas usan solo el tick de `20` ms y no el patrón de la fase, para que el gesto se sienta inmediato y no tape la señal larga.

## Integración en el motor

- Nueva variable `lastSecond` con el último segundo pintado de la fase.
- `tick()`:
  1. `while (current >= phaseEndsAt)` avanza fases como hasta ahora, marcando `changed`.
  2. Tras el bucle, si `changed` → `announce(PHASES[phaseIndex], true)` **una sola vez** y `lastSecond = ceil(remainingMs / 1000)`. Así una vuelta de segundo plano con varias fases saltadas no genera ráfaga.
  3. Si el segundo pintado baja (`seconds < lastSecond`), actualiza `lastSecond` y lanza `playPip()` solo si el nuevo segundo es `3`, `2` o `1`.
- `start()` — fija `lastSecond` a la duración de la preparación, quita la portada y llama a `announce(PHASES[0], true)`, que crea el `AudioContext` dentro del gesto del botón.
- `resume()` — reajusta `lastSecond` al segundo en curso para no repetir un pip al continuar.
- `restartPhase()` — reajusta `lastSecond` a la duración completa y no suena campana (solo el tick del botón).
- `navigate(delta)` — tras fijar la fase destino llama a `announce(PHASES[phaseIndex], false)` y `haptic(20)`.
- Listeners de `click` de `.btn-toggle` y `.btn-restart`: `haptic(20)` antes de la acción. Flechas: el tick va dentro de `navigate()`.
- El botón `Iniciar tabata` no añade tick propio: la señal de preparación (triple + vibración) ya confirma el arranque.

## Decisiones y riesgos

- **Vía A aprobada por el usuario**: síntesis al vuelo, 0 KB de audio. El `demo.html` de la comparación queda fuera del repo (`.gitignore`) y no forma parte de la app.
- **Sin control de volumen**, tal como pidió el usuario: amplitudes fijas (campana `0.34`, pips `0.28`) que no saturan aunque los golpes del triple se solapen; el volumen final lo pone el sistema.
- **Audio bloqueado en iOS hasta un gesto**: el `AudioContext` solo se crea/reanuda dentro de `start()`, que es un `click` real. Las señales posteriores (rAF) reutilizan ese contexto.
- **iPhone con interruptor de silencio**: Web Audio respeta ese interruptor; no hay forma limpia de evitarlo desde una web. Se documenta como limitación conocida, no se intenta sortear.
- **`navigator.vibrate` no existe en iOS**: comprobación previa y no-op; el sonido sigue funcionando.
- **Segundo plano**: `requestAnimationFrame` se detiene, así que no hay avisos con la app oculta. No se añade `setInterval` (rompería la regla del motor basado en `Date.now()`).
- **Pips en fase de 10 s**: con `ceil` los segundos pintados bajan 10→9→…→1; los pips salen exactamente en `3`, `2` y `1` visibles.
- **Campanas solapadas al navegar rápido**: aceptable; cada `announce` programa sus propios nodos y el navegador los mezcla.
- **Riesgo de fugas de nodos**: cada oscilador se detiene con `stop()` a los ~1,4 s y queda recolectable; no se guardan referencias.

## Validación

- Abrir `src/tabata.html` desde `file://` en escritorio y en un teléfono real.
- Escuchar el ciclo completo: triple en el arranque y al cerrar ronda, pips 3-2-1 en las tres fases, campana aguda en los cuatro ejercicios y grave en los tres descansos.
- Comprobar que los pips suenan también al final del ejercicio (no solo en preparación y descanso).
- Pausar en el segundo `2` y continuar: no debe repetirse el pip ni saltar uno inmediato.
- Reiniciar fase: vibra, no suena, deja el contador lleno.
- Recorrer con `<`/`>` en marcha y en pausa: sonido de la fase destino y tick corto.
- Dejar la pestaña en segundo plano 30 s y volver: como máximo una campana, sin ráfaga.
- Comprobar en iPhone: sin errores y sin vibración; con silencio activado, sin sonido.
- Verificar que no hay peticiones de red ni ficheros nuevos y que el HTML sigue funcionando solo.
