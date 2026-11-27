# Tareas · 002 · Ajustes visuales de tipografía y controles

## Documentación

- [x] Escribir `spec.md` con requisitos y criterios de aceptación.
- [x] Escribir `plan.md` con el enfoque técnico.
- [x] Actualizar `AGENTS.md`, `MEMORY.md`, `spec/README.md` y la constitución.
- [x] Añadir la feature al roadmap.

## Implementación

- [x] Ajustar `font-size` de `.timeout` a `35vw`.
- [x] Ajustar `font-size` de `.activity, .series` a `12vw` y `line-height: .65`.
- [x] Cambiar el texto visible "Series" por "Serie".
- [x] Aislar el número de ejercicio y de serie en `span.num` con tamaño relativo mayor.
- [x] Ajustar `.btn svg` a `100%` con máximo `3.85rem`.
- [x] Subir los controles con `margin-bottom: calc(38.5vh + env(safe-area-inset-bottom))`.
- [x] Redondear los bordes de los botones.

## Validación

- [x] Estado inicial, ejercicio y descanso con los nuevos textos y tamaños.
- [x] Sin scroll en 320×568, 360×640, 390×844 y 430×932.
- [x] Los botones no se solapan con las etiquetas.
- [x] Pausa/continuar y reiniciar fase siguen funcionando.
- [x] Funciona desde `file://` sin red ni dependencias.
