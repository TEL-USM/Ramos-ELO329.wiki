# Funciones Lambda
Las expresiones lambda son una característica de Java que permite escribir funciones de una manera más compacta y expresiva. Una expresión lambda es una función anónima que se puede usar para simplificar la implementación de interfaces que tienen un único método abstracto.

Las expresiones lambda se componen de dos partes: una lista de argumentos separados por comas y una expresión que se evalúa y devuelve un valor. La sintaxis general de una expresión lambda es la siguiente:

```java
(argumentos) -> expresión
// Por ejemplo, la siguiente expresión lambda toma dos números y devuelve su suma:
(int a, int b) -> a + b
```

Las expresiones lambda son útiles en situaciones en las que se requiere una implementación rápida de una interfaz funcional, como en el caso de procesamiento de colecciones y filtrado de datos.

```java
List<Integer> numeros = Arrays.asList(1, 2, 3, 4, 5);

// Utilizando expresiones lambda
numeros.forEach((numero) -> System.out.println(numero));
```