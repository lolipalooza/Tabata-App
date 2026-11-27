# 003 · La serie empieza en 0 hasta el primer ejercicio

## Contexto

Las features 001 y 002 dejaron la serie como un contador 1-based que se ponía en `1` al pulsar play, de modo que durante los 10 s de preparación inicial ya se veía `Serie: 1`. En uso real eso confunde: la preparación todavía no es parte de ninguna serie, y el número debería aparecer justo cuando arranca el primer ejercicio de 20 s.

## Objetivo

Que la serie se mantenga en `0` durante la preparación inicial y pase a `1` al empezar el ejercicio 1/4, sin cambiar el resto de la semántica: sigue siendo 1-based y solo incrementa al entrar en el ejercicio 1/4 de cada nueva ronda.

## Alcance

**Incluye:**

- Mantener `Serie: 0` durante la preparación inicial, tanto en marcha como en pausa.
- Poner `Serie: 1` al entrar en el ejercicio 1/4 de la primera ronda.
- Distinguir "entrenamiento sin iniciar" de "entrenamiento pausado" con un indicador explícito (`started`), en lugar de usar `series === 0`.
- Mantener la lógica del botón: play antes de iniciar; pausa mientras corre; continuar tras una pausa, incluso si la pausa ocurre en la preparación con `Serie: 0`.

**No incluye:**

- Cambios en duraciones, fases, paleta, tipografía ni estructura visual.
- Cambios en el botón de reiniciar fase.
- Reinicio completo del entrenamiento sin recargar la página.
- Persistencia, sonido, vibración o Wake Lock.

## Requisitos funcionales

1. **Estado inicial:** al abrir la app se ve `10`, `Preparaos!`, `Serie: 0` e icono de play.
2. **Inicio:** al pulsar play la preparación corre de 10 a 1 manteniendo `Serie: 0`; el botón muestra pausa.
3. **Primer ejercicio:** al entrar en `Ejercicio 1/4` la serie pasa a `1` y el fondo a rojo.
4. **Resto del bucle:** la serie no cambia en descansos ni preparaciones; al entrar en el `Ejercicio 1/4` de la segunda ronda pasa a `2`, y así sucesivamente.
5. **Pausa en preparación:** si se pausa con `Serie: 0`, el botón muestra "Continuar" y al continuar no se reinicia la preparación ni se adelanta la serie.
6. **Sin regresiones:** pausa/continuar en cualquier fase y reiniciar la fase actual siguen funcionando igual.

## Criterios de aceptación

- [x] Al pulsar play, la preparación muestra `10 → 1` con `Serie: 0` en todo momento.
- [x] Justo al aparecer `Ejercicio 1/4` se lee `Serie: 1`.
- [x] Tras completar una ronda, la preparación de la segunda sigue mostrando `Serie: 1` y el `Ejercicio 1/4` de esa ronda muestra `Serie: 2`.
- [x] Pausar durante la preparación inicial deja `Serie: 0` y el botón en "Continuar"; al continuar, la cuenta atrás sigue donde estaba.
- [x] Reiniciar la fase actual durante la preparación inicial deja `Serie: 0` y 10 s, sin iniciar el entrenamiento por sí solo.
- [x] Sigue funcionando desde `file://`, sin red ni dependencias.
