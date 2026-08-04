

# Reloj de Fibonacci

Un reloj de Fibonacci creado para el Lenovo Smart Clock como participación en el Flutter Clock Challenge.

## Descripción general

El reloj de Fibonacci utiliza los primeros cinco (5) números de la secuencia de Fibonacci: 1, 1, 2, 3 y 5 para representar la hora.
Puede leer más sobre la [secuencia de Fibonacci en Wikipedia](https://en.wikipedia.org/wiki/Fibonacci_number)


## Cómo leer la hora
Para saber la hora, necesitarás hacer algunas matemáticas :)

- La pantalla del reloj está compuesta por 5 cuadrados, los cuales están dimensionados en relación con los primeros 5 números de Fibonacci.
- El reloj utiliza 4 colores: rojo, verde, azul y blanco, para representar la hora en los cuadrados. (P.D. La aplicación usa un degradado lineal para generar un tono de cada color con fines estéticos.)
- El reloj utiliza el formato de 12 horas.
- Las horas se muestran usando rojo y/o azul. Los minutos se muestran usando verde y/o azul. Esto significa que el azul se usa para mostrar tanto las horas como los minutos en un cuadrado. ¡Los cuadrados blancos se ignoran entonces!
- Para leer el número de horas, suma los valores correspondientes de todos los cuadrados rojos y azules (P.D.: El reloj también podría mostrar solo rojo o solo azul dependiendo de la hora).
- Para leer el número de minutos, suma los valores correspondientes de todos los cuadrados verdes y azules. (P.D.: El reloj también podría mostrar solo verde o solo azul dependiendo de la hora). Luego, multiplica la suma de esos valores por 5 para obtener el valor real de los minutos.
- BONUS: La información del clima se muestra en el cuadrado más grande (El cuadrado de valor: 5).

|   |   |   |
|---|---|---|
| ![Four Twenty 04:20](https://res.cloudinary.com/mentos/flutter-clock/4-20_sunny.png) 4:20 | ![Two Fifty-Five 02:55](https://res.cloudinary.com/mentos/flutter-clock/2-55_sunny.png) 2:55 | ![Three O' clock 03:00](https://res.cloudinary.com/mentos/flutter-clock/3-00_sunny.png) 3:00 |
|   |   |   |

NOTA: El reloj utiliza un formato de 12 horas cuyos minutos se muestran en incrementos de 5 minutos. Esto significa que las 3:15 y las 3:20 son horas visualizables, pero en un momento intermedio como 3:16, 3:17, 3:18, 3:19, el reloj permanecerá en 3:15.

## Autor

Ogundiran Al-Ameen

## Licencia

Bajo [licencia MIT](/fibonacci_clock/LICENSE).

## Créditos

- Tipografía Montserrat de Google Fonts (licencia OFL)
- Iconos Streamline de [Streamlineicons.com](https://app.streamlineicons.com/streamline-regular)

Este reloj está inspirado en Philippe Chrétien, quien creó [un reloj de Fibonacci de hardware de código abierto con Arduino en 2015](https://www.kickstarter.com/projects/basbrun/fibonacci-clock-an-open-source-clock-for-nerds-wit)

## Primeros pasos

Para obtener ayuda con los primeros pasos en Flutter, consulta la
[documentación en línea](https://flutter.dev/docs)
