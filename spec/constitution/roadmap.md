# Roadmap

_Orden y estado de las features. Cada feature implementada apunta a su carpeta en `features/`._

## Hecho ✅

1. **v1 inicial (pre-SDD)** — cronómetro 10 s preparación / 4 × (20 s ejercicio + 10 s descanso), series ilimitadas y pausa/continuar. Sin carpeta de feature: se construyó antes de adoptar SDD.
2. **001 · Rediseño mobile y motor de tiempo preciso** — UI responsive según `spec/features/001-ui-mobile-y-motor-tiempo/screenX.png`, motor por marcas de tiempo (`Date.now()`), serie 1-based, botón para reiniciar la fase actual y corrección de la deuda de la v1.
3. **002 · Ajustes visuales de tipografía y controles** — cuenta atrás más grande (`35vw`), etiquetas a `12vw` con `line-height: .65`, texto `Serie`, números destacados en `span.num`, iconos más grandes, botones redondeados y subidos.
4. **003 · La serie empieza en 0 hasta el primer ejercicio** — `Serie: 0` durante la preparación inicial, `Serie: 1` al entrar en el ejercicio 1/4; `started` separa "iniciar" de "continuar".
5. **004 · Pantalla de inicio y navegación entre fases** — portada con un único botón `Iniciar tabata`, bordes de 3 px y flechas `<`/`>` junto a la etiqueta para retroceder/adelantar fases reiniciando el contador y ajustando la serie.
6. **005 · Avisos sonoros y vibración** — señales sintetizadas con Web Audio API (pips 3-2-1, campana aguda en ejercicio, campana grave en descanso, triple ascendente en preparación) y vibración en los cambios de fase y en cada pulsación de botón.

## Siguiente 🔜

_Sin feature definida. Próximo paso: elegir la siguiente expansión del backlog y escribir su `spec.md`._

## Backlog / ideas 💡

_Sin comprometer ni ordenar del todo. Todas deben respetar `mission.md` y `tech-stack.md`._

- **Duraciones configurables** — preparación, trabajo, descanso y número de ejercicios/series.
- **Cuenta atrás hablada o sonidos alternativos** — voces ("descansa", "últimos 3 segundos") y perfiles de sonido elegibles, siempre sintetizados o incrustados (nada de red).
- **Presets y persistencia** — guardar configuraciones en `localStorage`, degradando si no está disponible.
- **Mantener pantalla encendida** — Wake Lock API con fallback.
- **Historial simple** — sesiones completadas (fecha, series, duración).

> Cada feature nueva se crea como `features/NNN-nombre-feature/` con `spec.md`, `plan.md` y `tasks.md` antes de tocar código.
