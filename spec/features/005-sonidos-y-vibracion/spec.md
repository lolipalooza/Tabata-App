# 005 · Avisos sonoros y vibración

## Contexto

La app es completamente muda: para saber cuándo cambia la fase hay que mirar la pantalla, y los toques en pausa o reiniciar no tienen ninguna confirmación física. En un entrenamiento real eso significa levantar la vista del suelo y, en el caso de los botones, repetir la pulsación por no saber si se registró.

Antes de esta feature se comparó, con una demo aparte (`demo.html`, fuera del repo), una vía sintetizada con Web Audio API y otra con un WAV incrustado en base64. El usuario aprobó la **vía sintetizada**: mismo patrón de señales, 0 KB de audio, sin ficheros y sin red.

## Objetivo

1. Añadir señales sonoras sintetizadas al vuelo (sin ficheros) en cada cambio de fase y en la cuenta atrás 3-2-1.
2. Añadir vibración en los cambios de fase y en cada pulsación de botón, para confirmar el toque sin mirar.
3. Todo al máximo y sin controles: no hay volumen ni mute en la app; el usuario regula con el volumen del sistema.

## Alcance

**Incluye:**

- **Pips de cuenta atrás**: un pip corto por segundo en los **últimos 3 segundos de cualquier fase** (preparación, ejercicio y descanso), al pasar a 3, a 2 y a 1.
- **Campana aguda** al entrar en `Ejercicio N/4`.
- **Campana grave** (la misma campana un 33 % más grave) al entrar en `Descanso`.
- **Triple ascendente** al entrar en `Preparaos!`, incluido el primer arranque al pulsar `Iniciar tabata` y el cierre de cada ronda.
- Las señales suenan tanto por el paso natural de fase como al entrar en una fase con las flechas `<`/`>`.
- Vibración al entrar en ejercicio (doble pulso), descanso (pulso largo) y preparación (tres pulsos), y un tick muy corto en pausa/continuar, reiniciar fase y flechas.
- Audio sintetizado con Web Audio API: ni ficheros ni base64, ni peticiones de red.
- Degradación silenciosa si el navegador no tiene Web Audio o vibración (iOS no soporta `navigator.vibrate`).

**No incluye:**

- Control de volumen, botón de silencio o ajustes dentro de la app.
- Ficheros de audio, sonidos descargados ni voces ("descansa", "últimos 3 segundos").
- Sonidos distintos por número de ejercicio (los cuatro ejercicios suenan igual).
- Avisos con la app en segundo plano o la pantalla apagada.
- Persistencia del estado o de preferencias.
- Cambios en el reloj, en las duraciones, en la paleta o en los textos.

## Requisitos funcionales

1. **Cuenta atrás:** en los últimos 3 segundos de cualquier fase suena un pip corto (≈1568 Hz, ~100 ms) al mostrarse `3`, `2` y `1`. Nunca antes de tiempo y nunca dos pips en el mismo segundo.
2. **Ejercicio:** al entrar en `Ejercicio N/4` suena una campana aguda (fundamental 1046,5 Hz) con caída corta.
3. **Descanso:** al entrar en `Descanso` suena la misma campana con la fundamental un 33 % más grave (≈701 Hz), lo que la hace claramente distinguible sin mirar.
4. **Preparación / fin de ronda:** al entrar en `Preparaos!` suena un triple ascendente (≈827, 1046 y 1319 Hz, con ~160 ms entre golpes).
5. **Primer arranque:** pulsar `Iniciar tabata` entra en preparación y suena el triple ascendente.
6. **Navegación:** entrar en una fase con `<` o `>` reproduce la señal de esa fase, con el mismo criterio que un cambio natural.
7. **Vibración de fase:** ejercicio `[70, 50, 70]` ms; descanso `140` ms; preparación `[50, 40, 50, 40, 50]` ms.
8. **Vibración de botones:** pausa/continuar, reiniciar fase y flechas `<`/`>` vibran `20` ms en cada pulsación. Las flechas solo dan el tick corto, sin el patrón de la fase.
9. **Audio tras gesto:** el `AudioContext` se crea o se reanuda en la primera pulsación (`Iniciar tabata`), nunca antes; así iOS no bloquea el audio.
10. **Pausa:** mientras el cronómetro está pausado no suenan pips; al continuar no se repite el pip del segundo en curso ni salta uno inmediato.
11. **Vuelta de segundo plano:** si el reloj recupera varias fases de golpe, no se dispara una ráfaga de sonidos; como máximo suena la señal de la fase final.
12. **Degradación:** sin Web Audio o sin `navigator.vibrate` la app funciona igual, sin errores ni avisos visibles.
13. **Sin regresiones:** portada, serie, pausa/continuar, reiniciar fase, flechas, colores y ausencia de scroll se mantienen intactos.

### Tabla de señales

| Momento | Sonido | Vibración |
|---|---|---|
| Últimos 3 s de cada fase (`3`, `2`, `1`) | pip 1568 Hz, ~100 ms | — |
| Entrada en `Ejercicio N/4` | campana 1046,5 Hz | `[70, 50, 70]` ms |
| Entrada en `Descanso` | campana 701 Hz (−33 %) | `140` ms |
| Entrada en `Preparaos!` (incluido el arranque) | triple 827 → 1046 → 1319 Hz | `[50, 40, 50, 40, 50]` ms |
| Pausa/continuar y reiniciar fase | — | `20` ms |
| Flechas `<` / `>` | señal de la fase destino | `20` ms |

## Criterios de aceptación

- [ ] Al pulsar `Iniciar tabata` suena el triple ascendente y vibra en tres pulsos.
- [ ] Durante la preparación de 10 s, los pips suenan solo en `3`, `2` y `1`.
- [ ] Al entrar en `Ejercicio 1/4` suena la campana aguda y el teléfono vibra dos veces.
- [ ] Al entrar en `Descanso` suena la campana grave (más grave que la del ejercicio) y vibra una vez, más largo.
- [ ] Al volver a `Preparaos!` tras `Ejercicio 4/4` suena el triple ascendente.
- [ ] Pausar y continuar vibra al tocar y no repite pips acumulados.
- [ ] Reiniciar fase vibra y deja el contador lleno sin sonido de campana.
- [ ] `<` y `>` vibran con un tick corto y suenan la señal de la fase destino.
- [ ] Con el cronómetro en pausa no suenan pips; navegar en pausa sí da su señal.
- [ ] Al volver de segundo plano no hay ráfaga de campanas.
- [ ] En iPhone (sin `navigator.vibrate`) todo suena igual y no hay errores; con el interruptor de silencio activo no suena nada (limitación del navegador).
- [ ] Sigue siendo un único HTML que funciona desde `file://`, sin red, y sin ficheros de audio.
- [ ] 390×844 y 360×640 siguen sin scroll y la UI no cambia.
