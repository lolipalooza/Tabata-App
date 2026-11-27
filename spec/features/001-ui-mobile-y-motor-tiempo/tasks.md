# Tareas · 001 · Rediseño mobile y motor de tiempo preciso

## Documentación

- [x] Escribir `spec.md` con requisitos y criterios de aceptación.
- [x] Escribir `plan.md` con el enfoque técnico.
- [x] Actualizar `spec/constitution/tech-stack.md` con el nuevo modelo y estilo.
- [x] Mover la feature a "Hecho" en `spec/constitution/roadmap.md`.
- [x] Actualizar `spec/README.md`, `AGENTS.md` y `MEMORY.md`.

## Implementación

- [x] Añadir `<meta name="viewport">` y `<html lang="es">`.
- [x] Sustituir el `switch` por la lista declarativa `PHASES`.
- [x] Implementar el motor por marcas de tiempo con `requestAnimationFrame`.
- [x] Implementar pausa/continuar sin perder el tiempo restante.
- [x] Implementar reinicio de la fase actual (sin cambiar de fase ni de serie).
- [x] Nueva semántica de serie: empieza en 1 y solo incrementa al entrar en ejercicio 1/4 de una nueva ronda.
- [x] Refrescar la etiqueta de preparación en todas las rondas.
- [x] Rediseñar el layout responsive (número, fase, serie, dos botones).
- [x] Añadir iconos SVG de play/pausa y reiniciar con `aria-label`.
- [x] Actualizar `theme-color` según la fase.

## Validación

- [x] Estado inicial correcto (10, Preparaos!, Series: 0, morado, play).
- [x] Preparación → ejercicio 1/4 con fondo rojo y textos correctos.
- [x] Ronda completa y paso a `Series: 2` al empezar el ejercicio 1/4 de la segunda ronda.
- [x] Pausa/continuar en preparación, ejercicio y descanso.
- [x] Reiniciar la fase desde preparación, ejercicio y descanso manteniendo fase y serie, tanto en marcha como en pausa.
- [x] Sin scroll en 390×844 y 360×640; proporciones similares a `spec/features/001-ui-mobile-y-motor-tiempo/screenX.png`.
- [x] Usable en escritorio.
- [x] Funciona desde `file://` sin red.
