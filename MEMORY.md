# MEMORY.md - Tabata App

Memoria del proyecto entre sesiones. Máximo ~50 líneas: resume o elimina lo que ya no aporte.

## Estado actual
- v1.5 en `src/tabata.html`: un único archivo autocontenido (HTML + CSS + JS inline) que se abre desde el móvil vía `file://`.
- Portada: `#main.is-landing` muestra solo un botón rectangular y centrado "Iniciar tabata" (borde 3 px); al pulsarlo aparece el cronómetro ya corriendo en la preparación.
- Dentro del ciclo, flechas `<`/`>` a los lados de la etiqueta en Preparaos!, Ejercicio y Descanso: mueven una fase, reinician el contador destino y ajustan la serie. En la preparación inicial no hay flecha de retroceso.
- **Sonido sintetizado con Web Audio API** (vía A de la demo, aprobada por el usuario): pips 3-2-1 en los últimos 3 s de cualquier fase, campana aguda en ejercicio, campana grave (−33 %) en descanso y triple ascendente al entrar en preparación (también en el primer arranque).
- **Vibración** (`navigator.vibrate`): preparación `[50,40,50,40,50]`, ejercicio `[70,50,70]`, descanso `140` ms y tick de `20` ms en pausa/continuar, reiniciar y flechas. No existe en iOS (no-op).
- Volumen fijo, sin control ni mute en la app: lo regula el sistema.
- Bucle: preparación 10 s → 4 × (20 s ejercicio + 10 s descanso) → preparación de la siguiente ronda. Series ilimitadas.
- `series` 1-based: `0` durante la preparación inicial, `1` al empezar el primer ejercicio 1/4 y solo incrementa al empezar el ejercicio 1/4 de una nueva ronda.
- Motor por `Date.now()` + `requestAnimationFrame`; pausa/continuar, reiniciar la fase actual y navegar funcionan sin recargar.
- Documentación SDD en `spec/`; features `001`–`005` implementadas.

## Decisiones (y por qué)
- Un solo HTML sin build ni dependencias: el uso real es descargarlo al teléfono y abrirlo con doble toque.
- Sin red (CDN, fuentes, `fetch`, módulos ES): todo debe funcionar offline y desde `file://`.
- Sonido **sintetizado**, no ficheros ni base64: la demo comparó ambas vías y el usuario eligió la síntesis (0 KB, sin ficheros, mismo patrón). `demo.html` queda en `.gitignore`, fuera del repo.
- Señal por **entrada en fase** (no por salida): preparación = triple (fin de ronda), ejercicio = campana aguda, descanso = campana grave. Las flechas usan el mismo criterio, así lo que se oye coincide con lo que se ve.
- Pips 3-2-1 en **todas** las fases (decisión del usuario), no solo en preparación/descanso.
- `announce()` se llama una sola vez por frame dentro de `tick()`: al volver de segundo plano no suena una ráfaga de campanas.
- Las flechas solo dan el tick de 20 ms, no el patrón de la fase, porque los patrones de `vibrate` se pisan entre sí.
- La vibración confirma cada pulsación (pausa, reiniciar, flechas): el usuario quería saber si el toque se registró sin mirar.
- `AudioContext` perezoso y creado en el gesto de "Iniciar tabata": es la única forma fiable de desbloquear audio en iOS.
- Morado en reposo/descanso y rojo en ejercicio: identificar la fase de un vistazo.
- `Date.now()` como fuente de verdad (incluye el tiempo con la pantalla apagada/suspendida) y estado solo en memoria.

## Aprendizajes y errores a evitar
- No basar el reloj en `setInterval` + ticks: deriva. Usar marcas de tiempo y un `while` que arrastre el exceso al recuperar el tiempo.
- `requestAnimationFrame` se detiene en segundo plano; al volver, recalcular desde `phaseEndsAt`, no sumar frames. Consecuencia: sin avisos con la app oculta.
- `toggle()` no debe decidir iniciar/continuar con `series === 0` (durante la preparación vale 0 aunque esté corriendo): usar `started`.
- En `navigate(delta)`, subir la serie exige `delta > 0 && nextIndex === 1`, y bajarla `delta < 0 && phaseIndex === 1`.
- `navigator.vibrate` reemplaza el patrón en curso: no encadenar dos llamadas seguidas para "sumar" vibraciones.
- Web Audio respeta el interruptor de silencio del iPhone: si no suena allí, es eso, no un bug.
- iOS no soporta `navigator.vibrate`: comprobar existencia y no asumir vibración.
- Chrome headless en Windows no respeta `--window-size` (viewport real 500×693): validar con CDP `Emulation.setDeviceMetricsOverride`.
- Para probar sonido/vibración sin oír: instrumentar `AudioContext.prototype.createOscillator` y `navigator.vibrate` con `Page.addScriptToEvaluateOnNewDocument` (requiere `Page.enable`).

## Próximos pasos
- Escuchar en un teléfono real: confirmar que la campana aguda y la grave se distinguen bien y que el volumen no satura.
- Probar en iPhone con el interruptor de silencio activo y documentar el comportamiento esperado.
- Elegir la siguiente feature del backlog (`spec/constitution/roadmap.md`): duraciones configurables o persistencia.
- Si se añaden fases, actualizar `PHASES` y las tablas de `AGENTS.md`/`tech-stack.md`; navegación y señales ya recorren el ciclo con `PHASES.length` y `phase.type`.
