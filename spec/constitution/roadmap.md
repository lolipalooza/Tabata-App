# Roadmap

_Orden y estado de las features. Cada feature implementada apunta a su carpeta en `features/`._

## Hecho ✅

1. **v1 inicial (pre-SDD)** — cronómetro 10 s preparación / 4 × (20 s ejercicio + 10 s descanso), series ilimitadas y pausa/continuar. Sin carpeta de feature: se construyó antes de adoptar SDD.
2. **001 · Rediseño mobile y motor de tiempo preciso** — UI responsive según `screenX.png`, motor por marcas de tiempo (`Date.now()`), serie 1-based, botón para reiniciar la fase actual y corrección de la deuda de la v1.

## Siguiente 🔜

_Sin feature definida. Próximo paso: elegir la siguiente expansión y escribir su `spec.md`._

## Backlog / ideas 💡

_Sin comprometer ni ordenar del todo. Todas deben respetar `mission.md` y `tech-stack.md`._

- **Duraciones configurables** — preparación, trabajo, descanso y número de ejercicios/series.
- **Avisos sonoros y vibración** — señal en cada cambio de fase y cuenta atrás 3-2-1.
- **Saltar fase** — pasar al siguiente ejercicio/descanso sin esperar.
- **Presets y persistencia** — guardar configuraciones en `localStorage`, degradando si no está disponible.
- **Mantener pantalla encendida** — Wake Lock API con fallback.
- **Historial simple** — sesiones completadas (fecha, series, duración).

> Cada feature nueva se crea como `features/NNN-nombre-feature/` con `spec.md`, `plan.md` y `tasks.md` antes de tocar código.
