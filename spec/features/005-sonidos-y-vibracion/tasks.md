# Tareas · 005 · Avisos sonoros y vibración

## Documentación

- [x] Escribir `spec.md` con requisitos, tabla de señales y criterios de aceptación.
- [x] Escribir `plan.md` con el enfoque técnico (Web Audio + `navigator.vibrate`).
- [x] Crear la carpeta `spec/features/005-sonidos-y-vibracion/`.
- [x] Actualizar `spec/constitution/tech-stack.md` con sonido y vibración.
- [x] Mover la feature a "Hecho" en `spec/constitution/roadmap.md` y limpiar el backlog.
- [x] Actualizar `AGENTS.md` y `MEMORY.md`.

## Implementación

- [x] Añadir el bloque de sonido: `audio()`, `bell()`, `playPip()`, `announce()`.
- [x] Añadir `haptic()` con comprobación de `navigator.vibrate` y patrones por fase.
- [x] Campana aguda al entrar en `Ejercicio N/4` y campana grave (−33 %) al entrar en `Descanso`.
- [x] Triple ascendente al entrar en `Preparaos!`, incluido el primer arranque.
- [x] Pips 3-2-1 en los últimos 3 segundos de cualquier fase, sin repetir segundo.
- [x] Anunciar la fase destino al navegar con `<`/`>` (sonido de la fase + tick corto).
- [x] Tick de 20 ms en pausa/continuar, reiniciar fase y flechas.
- [x] Anunciar una sola vez por frame para evitar ráfagas al recuperar tiempo de segundo plano.
- [x] Reajustar `lastSecond` en `start()`, `resume()`, `restartPhase()` y `navigate()` para no repetir pips.

## Validación

- [x] Sintaxis correcta y sin excepciones en consola (Chrome headless con instrumentación de `AudioContext` y `navigator.vibrate`).
- [x] Arranque: triple ascendente (827, 1047, 1319 Hz) y vibración `[50,40,50,40,50]`.
- [x] Preparación de 10 s: pips solo en los segundos `3`, `2` y `1`.
- [x] `Ejercicio 1/4`: campana aguda (1047 Hz) y vibración `[70,50,70]`.
- [x] `Descanso`: campana grave (701 Hz) y vibración `140`.
- [x] Tras `Ejercicio 4/4`: triple ascendente al entrar en `Preparaos!`.
- [x] Pausa: no suenan pips; al continuar no se repite el segundo en curso.
- [x] Reiniciar fase: solo tick de 20 ms, contador lleno, sin campana.
- [x] Flechas: sonido de la fase destino y tick de 20 ms.
- [x] Sin `AudioContext` ni `navigator.vibrate`: la app sigue funcionando sin errores.
- [ ] Escucha real en teléfono: distinguir campana aguda/grave y comprobar volumen.
- [ ] iPhone: comportamiento con el interruptor de silencio activo (documentar, no arreglar).
