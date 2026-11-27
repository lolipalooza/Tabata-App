# MEMORY.md - Tabata App

Memoria del proyecto entre sesiones. Máximo ~50 líneas: resume o elimina lo que ya no aporte.

## Estado actual
- v1 funcional en `src/tabata.html`: un único archivo autocontenido (HTML + CSS + JS inline) que se abre desde el móvil vía `file://`.
- Bucle: preparación 10 s → 4 × (20 s ejercicio + 10 s descanso) → incrementa serie y repite. Series ilimitadas; el usuario decide cuándo parar.
- Pausa/continuar con el mismo botón. No hay reinicio: para volver a 0 series hay que recargar.
- Reloj por `setInterval` de 10 ms contando ticks. Sin sonido, vibración ni persistencia.
- Documentación SDD en `spec/`: constitución completa (`mission`, `tech-stack`, `roadmap`) y aún sin features.

## Decisiones (y por qué)
- Un solo HTML sin build ni dependencias: el uso real es descargarlo al teléfono y abrirlo con doble toque, sin servidor ni instalación.
- Sin red (CDN, fuentes, `fetch`, módulos ES): todo debe funcionar offline y desde `file://`.
- UI compacta de una columna a pantalla completa: el número debe leerse a distancia mientras se entrena.
- Morado en reposo/descanso y rojo en ejercicio: identificar la fase de un vistazo, sin leer el texto.
- Estado solo en memoria: no hay datos que conservar entre sesiones.
- `AGENTS.md` es la guía operativa; este `MEMORY.md` guarda solo el contexto vivo entre sesiones.

## Aprendizajes y errores a evitar
- `setInterval` de 10 ms no es fiable en móvil: al apagar la pantalla o pasar a segundo plano se ralentiza o se pausa, y la cuenta atrás deriva. Para precisión, usar marcas de tiempo (`Date.now()` / `performance.now()`).
- `tabataInterval` quedó como global implícito y `interval` no se reinicia al pausar: desfase de hasta ~1 s al reanudar.
- Faltan `<meta name="viewport">` y `<html lang="es">`.
- El `switch` de 8 fases es repetitivo: si se hacen configurables las duraciones o se añaden fases, pasar a una lista declarativa.
- "Preparaos!" solo se escribe al iniciar con `state == 0`; en las repeticiones la preparación se muestra como "Descanso...".

## Próximos pasos
- Definir con el usuario la primera funcionalidad a expandir (ideas en el backlog de `AGENTS.md`).
- Si se toca el tiempo o las fases, refactorizar primero el motor a marcas de tiempo y verificar el ciclo completo.
