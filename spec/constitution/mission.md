# Misión

_Referencia para decidir si una feature "encaja" o no._

## Qué construimos

Un cronómetro compacto para entrenamientos tipo tábata, de uso personal. Es un archivo HTML autocontenido que se descarga al teléfono y se abre en el navegador: sin cuentas, sin servidor, sin instalación y sin conexión. Resuelve entrenar con una app propia, simple y legible a distancia, sin depender de apps de terceros.

Piezas principales:

1. **Cronómetro** — cuenta atrás grande con fases de preparación, ejercicio y descanso.
2. **Secuencia tábata** — preparación de 10 s, 4 × (20 s de ejercicio + 10 s de descanso), incremento de serie y repetición. Series ilimitadas.
3. **Control** — un botón principal para iniciar, pausar y continuar, más un botón para reiniciar la fase actual (sin cambiar de fase ni de serie). El usuario decide cuándo parar.

## Para quién

- **Usuario principal:** el autor, que entrena tábata en casa o en el gimnasio y quiere su propia app.
- **Usuario secundario:** cualquiera que busque un cronómetro tábata simple y offline (posible, pero no prioritario).
- **Interesado:** el agente que mantiene el código, que necesita contexto estable para no desviarse.

## Principios

- **Cero fricción** — abrir un archivo y entrenar. Sin registro, permisos, red ni instalación.
- **Legibilidad a distancia** — número enorme y color de fondo por fase: se entiende de un vistazo, sin leer.
- **Simplicidad deliberada** — una sola pantalla, sin menús ni configuración que estorbe durante el ejercicio.
- **Portabilidad real** — funciona en móvil y escritorio desde `file://`; el archivo es el producto.
- **Precisión cuando importa** — un cronómetro debe medir bien; no se sacrifica exactitud por comodidad de implementación.

## Qué NO es

- No es una app social, un plan de entrenamiento guiado ni un tracker de progreso con cuentas.
- No es un producto SaaS, ni una PWA, ni nada que exija instalación o servidor.
- No es una app de gimnasio con biblioteca de ejercicios, vídeos o rutinas.
- No es una app nativa multiplataforma.
