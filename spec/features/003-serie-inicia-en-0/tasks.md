# Tareas · 003 · La serie empieza en 0 hasta el primer ejercicio

## Documentación

- [x] Escribir `spec.md` con requisitos y criterios de aceptación.
- [x] Escribir `plan.md` con el enfoque técnico.
- [x] Actualizar `spec/constitution/tech-stack.md` con la nueva semántica.
- [x] Mover la feature a "Hecho" en `spec/constitution/roadmap.md`.
- [x] Actualizar `AGENTS.md` y `MEMORY.md`.

## Implementación

- [x] Sustituir `firstRound` por `started`.
- [x] `start()` deja `series = 0` hasta el primer ejercicio.
- [x] `enterPhase()` incrementa la serie solo al entrar en la fase 1.
- [x] `toggle()` distingue iniciar de continuar con `started`.
- [x] La etiqueta del botón usa `started` en lugar de `series`.

## Validación

- [x] Preparación inicial con `Serie: 0` de 10 s a 1 s.
- [x] `Serie: 1` al entrar en `Ejercicio 1/4`.
- [x] Segunda ronda: preparación con `Serie: 1`, ejercicio 1/4 con `Serie: 2`.
- [x] Pausa/continuar en preparación mantiene `Serie: 0` y el tiempo restante.
- [x] Pausa/continuar en ejercicio y reiniciar fase sin regresiones.
- [x] Sin cambios visuales en 390×844 y 360×640; funciona desde `file://`.
