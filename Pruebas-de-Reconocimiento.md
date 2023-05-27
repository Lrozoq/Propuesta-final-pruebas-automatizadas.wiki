# Herramientas utilizadas

## Monkey-cypress

Esta herramienta nos permite generar eventos aleatorios sobre la interfaz grafica como: Clicks, seleccionar, presionar teclas, combinación de pruebas aleatorias y scrolls

### Ventajas

-	Las pruebas son rápidas y fáciles de planear, diseñar y ejecutar 
-	Las pruebas son económicas.
-	Las pruebas pueden llegar a encontrar errores raros, en en el caso de estas pruebas no se reportó ningún bug, pero es importante resaltar que estas pruebas al trabajar sin un sesgo pueden llegar a detectar errores inusuales.


### Desventajas

-	Al carecer de una heurística y oráculo de prueba definido los eventos aleatorios llevaron siempre a un estado de bloqueo donde la aplicación no tuvo la capacidad de resolver
-	La cantidad de eventos generados fue muy alta pero no fue proporcional al número de bug encontrados
-	En los videos adjuntados se evidencia que al no tener una heurística u oráculo la herramienta pierde mucho tiempo en pruebas sin sentido
-	A pesar de la cantidad de pruebas realizadas y al scope de las pruebas definido el cual es amplio la cobertura de la aplicación fue muy bajo debido al estancamiento de la herramienta en ciertos puntos
