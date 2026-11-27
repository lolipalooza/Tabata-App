# 004 · Pantalla de inicio y navegación entre fases

## Contexto

La app abre directamente en el cronómetro parado (`10`, `Preparaos!`, `Serie: 0`, play y reiniciar), de modo que el primer contacto con la pantalla muestra controles que todavía no sirven. Además, una vez dentro del ciclo solo se puede esperar o reiniciar la fase actual: si el usuario se equivoca de fase o quiere repetir un ejercicio anterior, no tiene forma de moverse sin recargar la página.

Esta feature introduce una portada mínima con un único botón de inicio y añade navegación manual entre fases con flechas a los lados de la etiqueta de actividad.

## Objetivo

1. Al abrir la app, mostrar solo un botón cuadrado, centrado y con esquinas redondeadas que dice **Iniciar tabata**; el cronómetro y sus controles aparecen únicamente después de pulsarlo, ya en marcha.
2. Permitir retroceder y adelantar fases con flechas `<` y `>` junto a la etiqueta de actividad, reiniciando el contador de la fase destino.
3. Unificar el grosor de borde de los botones a **3 px**.

## Alcance

**Incluye:**

- Portada (`is-landing`): solo el botón **Iniciar tabata**, centrado y cuadrado. Nada más visible.
- Al pulsar **Iniciar tabata**: desaparece la portada y se muestra el cronómetro en preparación (10 s), `Serie: 0`, corriendo, con pausa y reiniciar.
- Botón de inicio con borde blanco de 3 px, esquinas redondeadas y área táctil amplia.
- Flechas `<` y `>` en las tres fases (Preparaos!, Ejercicio y Descanso), a los lados de la etiqueta, solo con icono (sin caja ni borde) y zona táctil cómoda.
- Retroceder/adelantar dentro del ciclo infinito de 8 fases, reiniciando el contador de la fase destino a su duración completa.
- Actualización coherente de la serie al cruzar el inicio de ronda.
- Borde de 3 px en pausa/continuar, reiniciar fase e iniciar tabata.

**No incluye:**

- Reinicio completo del entrenamiento desde la UI (sigue siendo recargar la página).
- Cambios de duraciones, número de ejercicios, paleta o textos existentes.
- Sonido, vibración, persistencia, Wake Lock o configuración.
- Saltar directamente de una ronda a otra sin pasar por las fases intermedias.

## Requisitos funcionales

1. **Portada:** al cargar la app se ve únicamente un botón cuadrado centrado con el texto `Iniciar tabata`. No se ven cuenta atrás, etiqueta de fase, serie, pausa ni reiniciar.
2. **Inicio:** pulsar `Iniciar tabata` muestra el cronómetro con `10`, `Preparaos!`, `Serie: 0`, fondo morado, botón de pausa y botón de reiniciar fase; la cuenta atrás corre desde el primer instante.
3. **Bordes:** los botones de iniciar, pausa/continuar y reiniciar fase tienen `border: 3px solid #fff`.
4. **Flechas:** en `Preparaos!`, `Ejercicio N/4` y `Descanso` aparecen `<` a la izquierda y `>` a la derecha de la etiqueta, centradas con ella. Son solo icono, sin caja visible.
5. **Retroceder:** cada pulsación de `<` lleva a la fase anterior del ciclo y deja su contador en la duración completa.
6. **Adelantar:** cada pulsación de `>` lleva a la fase siguiente del ciclo y deja su contador en la duración completa.
7. **Sin botón de retroceso en el arranque:** en la preparación inicial con `Serie: 0` la flecha `<` está oculta e inactiva; `>` sigue disponible.
8. **Serie al navegar:** la serie se comporta como si se hubiera llegado a esa fase cronológicamente:
   - `>` desde `Preparaos!` entra en `Ejercicio 1/4` y sube la serie en 1.
   - `<` desde `Ejercicio 1/4` vuelve a `Preparaos!` y baja la serie en 1 (nunca por debajo de 0).
   - `<` desde `Preparaos!` (serie N ≥ 1) va al `Ejercicio 4/4` de la serie N.
   - `>` desde `Ejercicio 4/4` (serie N) va a `Preparaos!` y mantiene la serie N.
   - El resto de saltos no cambian la serie.
9. **Estado del reloj:** navegar respeta pausa/corrida. Si corría, el contador de la fase destino arranca de nuevo y sigue corriendo; si estaba en pausa, queda en pausa con el contador completo.
10. **Render coherente:** al navegar cambian fondo (morado/rojo), texto de actividad, número de ejercicio, serie y color de tema como en un cambio natural de fase.
11. **Sin regresiones:** pausa/continuar, reiniciar la fase actual, recuperación de tiempo real y ausencia de scroll siguen funcionando.

### Tabla de navegación

| Fase actual | `<` retrocede a | `>` adelanta a |
|---|---|---|
| Preparaos! (serie 0) | — (sin botón) | Ejercicio 1/4 · serie 1 |
| Preparaos! (serie N ≥ 1) | Ejercicio 4/4 · serie N | Ejercicio 1/4 · serie N+1 |
| Ejercicio 1/4 · serie N | Preparaos! · serie N-1 | Descanso · serie N |
| Descanso | Ejercicio precedente · serie N | Ejercicio siguiente · serie N |
| Ejercicio 2/4, 3/4, 4/4 · serie N | Descanso previo · serie N | Descanso siguiente · serie N (desde 4/4: Preparaos! · serie N) |

En todas las filas, la fase destino empieza con su duración completa.

## Criterios de aceptación

- [x] Al abrir `src/tabata.html` solo se ve el botón cuadrado `Iniciar tabata`, centrado.
- [x] Pulsarlo muestra el cronómetro corriendo en `Preparaos!`, `Serie: 0`, con pausa y reiniciar.
- [x] Los tres botones principales tienen borde de 3 px.
- [x] Las flechas aparecen en Preparaos!, Ejercicio y Descanso, sin caja, y son cómodas de tocar.
- [x] En la preparación inicial no hay flecha de retroceso.
- [x] `<` desde `Ejercicio 2/4` lleva a `Descanso` con 10 s; `>` desde ese descanso vuelve a `Ejercicio 2/4` con 20 s.
- [x] `<` desde `Preparaos!` (serie 2) lleva a `Ejercicio 4/4` con `Serie: 2`.
- [x] `>` desde `Ejercicio 4/4` (serie 2) lleva a `Preparaos!` con `Serie: 2`; `>` de nuevo entra en `Ejercicio 1/4` con `Serie: 3`.
- [x] Navegar en pausa deja la fase destino en pausa con el contador completo; navegar corriendo la deja corriendo.
- [x] Pausa/continuar y reiniciar fase no cambian de comportamiento.
- [x] En 390×844 y 360×640 no hay scroll; la portada y las flechas quedan centradas.
- [x] Sigue funcionando desde `file://`, sin red ni dependencias.
