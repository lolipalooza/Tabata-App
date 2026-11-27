# 001 · Rediseño mobile y motor de tiempo preciso

## Contexto

La v1 funciona, pero su interfaz es una columna centrada pensada para escritorio y su reloj cuenta ticks de `setInterval` de 10 ms. En móvil la pantalla se ve pequeña, el texto de la fase es largo y el cronómetro deriva cuando el navegador ralentiza el intervalo (pantalla apagada o app en segundo plano). Además, la serie se incrementa al cerrar la ronda y no al empezar el ejercicio 1/4.

## Objetivo

Adaptar la interfaz a la estructura y proporciones de `spec/features/001-ui-mobile-y-motor-tiempo/screenX.png` para móvil portrait, manteniendo los colores actuales, y sustituir el motor de tiempo por uno basado en marcas de tiempo. Corregir de paso los errores anotados en `MEMORY.md`.

> Nota: la feature **002** ajustó después los tamaños tipográficos, cambió el texto `Series` por `Serie` y añadió `span.num` para los números. La feature **003** cambió la semántica de la serie: se muestra `0` durante la preparación inicial y pasa a `1` al empezar el primer ejercicio 1/4. Esta spec describe el estado con el que se cerró 001.

## Alcance

**Incluye:**

- Nueva estructura visual: cuenta atrás grande, fase, serie y dos botones (iniciar/pausar y reiniciar).
- Layout responsive para móvil portrait, con proporciones y tamaños de fuente inspirados en `spec/features/001-ui-mobile-y-motor-tiempo/screenX.png`; debe seguir funcionando en escritorio.
- Texto de ejercicio `Ejercicio N/4` y texto de serie `Series: M`.
- La serie empieza en 1 al iniciar el entrenamiento y solo incrementa al empezar el ejercicio 1/4 de una nueva ronda, nunca durante la espera inicial.
- Motor de tiempo por marcas de tiempo (`Date.now()`) con `requestAnimationFrame`, que corrige el tiempo real al volver del segundo plano.
- Lista declarativa de fases en lugar del `switch`.
- Botón de reinicio de la fase actual (no reinicia el entrenamiento completo).
- `<meta name="viewport">` y `<html lang="es">`.
- El texto de preparación se refresca en todas las rondas.

**No incluye:**

- Sonido, vibración o cuenta atrás 3-2-1.
- Duraciones configurables, presets o persistencia.
- Wake Lock, historial o estadísticas.
- Cambios de paleta: se mantienen morado y rojo actuales.

## Requisitos funcionales

1. **Estado inicial:** al abrir la app se ve `10`, `Preparaos!`, `Series: 0`, fondo morado y el botón de reproducir.
2. **Inicio:** al pulsar reproducir empieza la preparación de 10 s y `Series: 1`; el botón pasa a pausa.
3. **Ejercicio:** durante el ejercicio se ve `Ejercicio N/4` y `Series: M`, fondo rojo y la cuenta atrás.
4. **Descanso:** se ve `Descanso` y `Series: M`, fondo morado.
5. **Serie:** en la primera ronda la serie vale 1 desde el inicio; al empezar el ejercicio 1/4 de la segunda ronda pasa a 2, y así sucesivamente. No incrementa durante la preparación ni el descanso.
6. **Pausa/continuar:** pausa congela la cuenta atrás y el estado; continuar reanuda desde el mismo valor.
7. **Reiniciar fase:** devuelve la cuenta atrás de la fase actual a su duración completa (10 s en preparación/descanso, 20 s en ejercicio) sin cambiar de fase ni de serie. Si el cronómetro está corriendo, sigue corriendo desde el inicio de esa fase; si está en pausa, queda en pausa mostrando la duración completa. No reinicia el entrenamiento completo: para volver a `Series: 0` hay que recargar la página.
8. **Precisión:** el tiempo mostrado se calcula con marcas de tiempo; tras volver de segundo plano debe reflejar el tiempo real transcurrido, no los ticks ejecutados.
9. **Responsive:** en portrait de 360×640 a 430×932 no hay scroll, los elementos mantienen las proporciones de la captura y los botones son cómodos al tacto. En escritorio se mantiene una columna centrada.
10. **Accesibilidad:** botones reales, con `aria-label`/`title` que cambian entre Iniciar, Pausar y Continuar; iconos con `aria-hidden`.

## Criterios de aceptación

- [x] Abrir `src/tabata.html` muestra `10`, `Preparaos!`, `Series: 0`, fondo morado, icono de play.
- [x] Pulsar play muestra `10` → `1`, `Series: 1`, y al terminar la preparación `Ejercicio 1/4`, fondo rojo.
- [x] Completar una ronda: tras el descanso del ejercicio 4/4, la preparación sigue mostrando `Series: 1`; al empezar `Ejercicio 1/4` de la segunda ronda muestra `Series: 2`.
- [x] Pausar congela el número; continuar sigue desde el mismo segundo y la misma fase.
- [x] Pulsar reiniciar fase devuelve el contador de la fase actual a su duración completa sin cambiar de fase ni de serie, y respeta el estado corriendo/pausa.
- [x] Reiniciar fase durante el descanso deja `Descanso` con 10 s y la misma serie; durante el ejercicio 2/4 de la serie 4 deja `Ejercicio 2/4`, `Series: 4` y 20 s.
- [x] El texto de fase es correcto en cada ronda (incluida la preparación).
- [x] Con la pestaña en segundo plano unos segundos, al volver el tiempo ha avanzado de acuerdo con el tiempo real.
- [x] En 390×844 y 360×640 no aparece scroll y la jerarquía visual coincide con `spec/features/001-ui-mobile-y-motor-tiempo/screenX.png`.
- [x] En escritorio la app sigue siendo usable y centrada.
- [x] Sin peticiones de red, sin dependencias y funcionando desde `file://`.
