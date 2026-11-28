# Tabata App

Un cronómetro mínimo para entrenar tábata. Es **un único archivo HTML** que se abre en el navegador: sin cuenta, sin instalación, sin servidor y sin conexión. Todo cabe en `src/tabata.html`.

La aplicación está inspirada en este tipo de rutinas:

- https://www.youtube.com/watch?v=XYrH2al7cXo
- https://www.youtube.com/watch?v=SxwGIJNaiKI

## Qué hace

El entrenamiento consiste en una preparación de 10 segundos seguida de cuatro rondas de 20 segundos de ejercicio y 10 segundos de descanso. Al terminar, vuelve a la preparación y empieza la siguiente serie, sin límite:

```
Preparaos! 10 s
  Ejercicio 1/4 20 s → Descanso 10 s
  Ejercicio 2/4 20 s → Descanso 10 s
  Ejercicio 3/4 20 s → Descanso 10 s
  Ejercicio 4/4 20 s → Descanso 10 s
  (vuelta a Preparaos!)
```

La pantalla muestra el número grande de la cuenta atrás, la fase actual y la serie. El fondo es morado en preparación y descanso, y rojo durante el ejercicio, para saber de un vistazo en qué momento estás.

<p align="center">
  <img src="spec/img1.png" width="300" alt="Fase de ejercicio: fondo rojo, cuenta atrás de 18 segundos, etiqueta Ejercicio 1/4 y Serie 2">
  <img src="spec/img2.png" width="300" alt="Fase de descanso: fondo morado, cuenta atrás de 10 segundos, etiqueta Descanso y Serie 2">
</p>

## Cómo usarlo

1. Descarga la [última release (html)](https://github.com/lolipalooza/Tabata-App/releases/tag/v1.0) al teléfono u ordenador.
2. Ábrelo con el navegador (doble toque o doble clic). Funciona desde `file://`.
3. Pulsa **Iniciar tabata**.

Dentro del entrenamiento:

- **Pausar / Continuar** — detiene o reanuda el cronómetro. La cuenta atrás no se reinicia al continuar.
- **Reiniciar fase** (icono circular) — devuelve la cuenta atrás de la fase actual a su duración completa, sin cambiar de fase ni de serie.
- **Flechas `<` y `>`** — junto a la etiqueta permiten retroceder o adelantar una fase del ciclo. La fase de destino empieza con su contador lleno y la serie se ajusta como si hubieras llegado de forma natural.

En la preparación inicial la serie vale `0`; pasa a `1` al empezar el primer ejercicio `1/4` y solo aumenta al comenzar el ejercicio `1/4` de una nueva ronda. La primera flecha de retroceso está oculta hasta que empieza el primer ejercicio.

## Señales

El sonido se genera en el navegador con Web Audio API, sin ficheros de audio:

- **Preparaos!** — triple tono ascendente.
- **Ejercicio** — campana aguda y dos pulsos de vibración.
- **Descanso** — campana más grave y una vibración larga.
- **Últimos 3 segundos** de cualquier fase — un pip corto por segundo.

El volumen es fijo y se regula desde el sistema. En iPhone ten en cuenta que el audio respeta el interruptor de silencio y que la vibración (`navigator.vibrate`) no existe en iOS. Con la app en segundo plano o la pantalla apagada no hay avisos, aunque al volver el cronómetro recupera el tiempo real transcurrido.

## Lo que no hace

- No guarda nada: al recargar se vuelve a la portada y la serie a `0`.
- No permite configurar duraciones ni número de ejercicios (están fijos en el código).
- No es una PWA ni se instala: el archivo es la app.

## Para quien sienta curiosidad

Todo el proyecto está en `src/tabata.html`: marcado, estilos y lógica, sin dependencias ni build. El reloj se basa en marcas de tiempo (`Date.now()`) y `requestAnimationFrame`, no en acumular ticks, para no desviarse con el tiempo.

Si quieres entender o modificar el proyecto:

- `AGENTS.md` — guía operativa, arquitectura y convenciones.
- `spec/` — documentación de las features y las reglas estables del proyecto.
- `MEMORY.md` — estado y decisiones de las últimas sesiones de trabajo.
