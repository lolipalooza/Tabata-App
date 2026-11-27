Vamos a inicializar un AGENTS.md para el proyecto actual que consiste en lo siguiente:

un archivo html con css, y js, que tiene la funcionalidad de app cronómetro compacto para ejercicios tipo tábata para uso personal. Yo puedo descargar estos archivos a mi teléfono y desde allí ejecutarlos para tener mi propia app compacta para hacer mis ejercicios.

Ya tenemos una primera versión funcional que consta de un único archivo html, que puedo abrir desde mi teléfono.

Los ejercicios tipo tábata que puedo hacer con mi app actual consisten en el siguiente bucle:
- un contador inicial countdown de preparación de 10 seg.
- 20 seg para el ejercicio 1/4
- 10 seg descanso
- 20 seg ejercicio 2/4
- 10 seg descanso
- 20 seg ejercicio 3/4
- 10 seg descanso
- 20 seg ejercicio 4/4
- el contador de series se incrementa y se repite el bucle.

En todo momento puedo aplicar pause/continuar.

La app actual permite hacer cuantas series desee, y queda de parte del usuario decidir cuando parar.

Deseo expandir funcionalidades, pero primero inicializaremos el agent para que el agente sepa que tiene entre manos. Es importante que la aplicación se mantenga como archivos que que se puedan correr desde un index.html que pueda abrir desde un navegador, y no más. Para poderlo abrir desde browser desktop/mobile.