# Tareas · 004 · Pantalla de inicio y navegación entre fases

## Documentación

- [x] Escribir `spec.md` con requisitos, tabla de navegación y criterios de aceptación.
- [x] Escribir `plan.md` con el enfoque técnico.
- [x] Actualizar `spec/constitution/tech-stack.md` con portada y navegación.
- [x] Mover la feature a "Hecho" en `spec/constitution/roadmap.md`.
- [x] Actualizar `AGENTS.md` y `MEMORY.md`.

## Implementación

- [x] Añadir `is-landing` a `#main` y el botón `Iniciar tabata`.
- [x] Ocultar cronómetro y controles en la portada; mostrarlos y arrancar al pulsar iniciar.
- [x] Subir el borde de `.btn` a 3 px.
- [x] Añadir las flechas `<` y `>` en `.activity` con su CSS (icono, 44 px de zona táctil, sin caja).
- [x] Implementar `navigate(delta)` con módulo, reinicio del contador y ajuste de serie.
- [x] Ocultar/deshabilitar `<` en la preparación inicial con `Serie: 0`.
- [x] Actualizar `render()` para la flecha izquierda.

## Validación

- [x] Portada: solo el botón cuadrado centrado; sin cronómetro ni controles.
- [x] Iniciar: preparación de 10 s, `Serie: 0`, corriendo, pausa y reiniciar.
- [x] `>` desde preparación inicial → `Ejercicio 1/4`, serie 1.
- [x] `<` desde `Ejercicio 1/4` → preparación, serie 0 y flecha `<` oculta.
- [x] `<` desde preparación (serie 2) → `Ejercicio 4/4`, serie 2.
- [x] `>` desde `Ejercicio 4/4` → preparación serie 2; `>` → `Ejercicio 1/4` serie 3.
- [x] Navegación en pausa y en marcha conserva el estado; contador destino completo.
- [x] Pausa/continuar y reiniciar fase sin regresiones.
- [x] 390×844 y 360×640 sin scroll; funciona desde `file://`.
