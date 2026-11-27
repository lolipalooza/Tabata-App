# spec/ — Spec Driven Development

> Documentación del proyecto para trabajar con **Spec Driven Development (SDD)**: primero se escribe la spec, luego el plan, luego las tareas, y solo entonces se toca el código.

Este proyecto es pequeño y vive en un único HTML, pero el flujo SDD evita improvisar: cada funcionalidad nueva queda definida (qué y por qué), planificada (cómo) y desglosada (tareas) antes de implementarse.

## Estructura

```
spec/
├── constitution/            ← reglas estables del proyecto (cambian poco)
│   ├── mission.md           ← qué construimos y para quién
│   ├── tech-stack.md        ← tecnologías, convenciones y límites duros
│   └── roadmap.md           ← orden y estado de las features
└── features/                ← una carpeta por feature (aún no hay ninguna)
    └── NNN-nombre-feature/
        ├── spec.md          ← qué hace + criterios de aceptación
        ├── plan.md          ← cómo se implementa
        └── tasks.md         ← checklist de tareas
```

Estado actual: la constitución está completa y **todavía no hay features**. La carpeta `features/` se crea con la primera.

`spec_template/` en la raíz es la plantilla genérica de referencia: **no se edita**; sirve para copiar la estructura cuando haga falta.

## Flujo para una feature nueva

1. Crear `spec/features/NNN-nombre-feature/` con el siguiente número libre (`001`, `002`, …).
2. Escribir `spec.md`: qué hace, por qué y criterios de aceptación medibles.
3. Escribir `plan.md`: enfoque técnico y decisiones, respetando `constitution/tech-stack.md`.
4. Desglosar en `tasks.md` y marcar el progreso.
5. Implementar y validar: abrir `src/tabata.html` en escritorio y móvil, comprobar el ciclo completo, pausa/continuar y el contador de series (no hay tests automatizados).
6. Actualizar `constitution/roadmap.md`: mover la feature a "Hecho ✅" y, si aplica, actualizar `AGENTS.md` y `MEMORY.md`.

## Reglas

- **La constitución manda.** Si una feature choca con `mission.md` o `tech-stack.md` (p. ej. pide un build, una dependencia o un backend), se replantea la feature, no la constitución.
- **Una feature a la vez.** No se empieza la siguiente hasta cerrar (o descartar explícitamente) la actual.
- **La spec va antes que el código.** Los cambios triviales (typos, ajustes de texto) no necesitan feature; los cambios de comportamiento sí.
- **Los criterios de aceptación deben poder comprobarse a mano**, porque la validación es manual.
