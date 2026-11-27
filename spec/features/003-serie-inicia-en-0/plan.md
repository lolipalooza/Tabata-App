# Plan · 003 · La serie empieza en 0 hasta el primer ejercicio

## Enfoque

Cambio mínimo en el estado y en dos condiciones del motor. No se toca el markup ni el CSS.

## Estado

- Se elimina `firstRound`, que solo servía para no incrementar la serie en la primera entrada al ejercicio 1/4.
- Se añade `started` (`false` por defecto), que indica si el entrenamiento se ha iniciado alguna vez desde que se cargó la página.

## Lógica

- `start()`: `series = 0`, `started = true`, `phaseIndex = 0`, `remainingMs = 10000`, `phaseEndsAt = now() + remainingMs`.
- `enterPhase(nextIndex)`: incrementa `series` solo cuando `nextIndex === 1`.
  - Primera ronda: `0 → 1`.
  - Rondas siguientes: `N → N+1`.
- `toggle()`: `running` → pausa; `!started` → `start()`; resto → `resume()`.
  - Ya no se usa `series === 0`, porque durante la preparación la serie vale 0 aunque el entrenamiento esté en marcha o pausado.
- `render()`: la etiqueta del botón es "Pausar" si corre, "Iniciar" si no se ha iniciado y "Continuar" en cualquier otro caso.

## Riesgos y decisiones

- **Serie 0 mientras corre la preparación:** es el comportamiento pedido; el texto `Serie: 0` no debe interpretarse como "sin iniciar" en la lógica, de ahí `started`.
- **Pausa en la preparación inicial:** con `started` el botón continúa en lugar de reiniciar; es la regresión más fácil de introducir y se prueba explícitamente.
- **Reiniciar fase:** no toca `started` ni `series`, así que reiniciar la preparación inicial mantiene `Serie: 0` y el botón en play.
- **Segundo plano:** si el reloj se salta fases, `enterPhase` puede incrementar la serie más de una vez solo si cruza varios `phaseIndex === 1`; comportamiento heredado y aceptado.

## Validación

- Abrir `src/tabata.html` desde `file://`.
- Iniciar y comprobar `Serie: 0` durante los 10 s de preparación y `Serie: 1` al entrar en `Ejercicio 1/4`.
- Pausar/continuar en preparación y en ejercicio; reiniciar fase en preparación, ejercicio y descanso.
- Completar una ronda y verificar que la segunda preparación mantiene `Serie: 1` y su `Ejercicio 1/4` muestra `Serie: 2`.
- Revisar 390×844 y 360×640 sin cambios visuales.
