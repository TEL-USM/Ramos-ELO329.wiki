# Tipos de datos, control de flujo y entrada y salida básica
En esta sección se cubrirá una introducción a Java y sus conceptos básicos.

## Variables
Una variable es un contenedor para un valor. En Java, una variable tiene un tipo de dato y un nombre.

## Tipos de datos
Java tiene varios tipos de datos, incluyendo:

* ``int``: representa un número entero
* ``double``: representa un número de punto flotante
* ``boolean``: representa un valor booleano (verdadero o falso)
* ``char``: representa un carácter
* ``String``: representa una cadena de caracteres
* ``float``: representa un número de punto flotante de precisión simple
* ``long``: representa un número entero largo
* ``byte``: representa un número entero de 8 bits
* ``short``: representa un número entero corto

## Declaración de variables
Las variables en Java se pueden declarar utilizando la sintaxis tipo nombre;. Por ejemplo:
```java
int edad;
String nombre;
```
## Inicialización de variables
Las variables en Java se pueden inicializar utilizando la sintaxis ``tipo nombre = valor;``. Por ejemplo:
```java
int edad = 25;
String nombre = "Juan";
```
## Operadores
Los operadores se utilizan para realizar operaciones sobre variables y valores.

### Operadores Aritméticos
Los operadores aritméticos se utilizan para realizar operaciones matemáticas. Los operadores aritméticos en Java incluyen:
* ``+`` : suma
* ``-`` : resta
* ``*`` : multiplicación
* ``/`` : división
* ``%`` : módulo (el resto de la división)
```java
int x = 5;
int y = 10;
int suma = x + y; // resultado: 15
int resta = x - y; // resultado: -5
int multiplicacion = x * y; // resultado: 50
int division = y / x; // resultado: 2
int modulo = y % x; // resultado: 0
```

### Operadores de Asignación
Los operadores de asignación se utilizan para asignar un valor a una variable. Los operadores de asignación en Java incluyen:

* ``=`` : asignación simple
* ``+=`` : suma y asignación
* ``-=`` : resta y asignación
* ``*=`` : multiplicación y asignación
* ``/=`` : división y asignación
* ``%=`` : módulo y asignación
```java
int x = 5;
x += 3; // x ahora vale 8
x -= 2; // x ahora vale 6
x *= 4; // x ahora vale 24
x /= 3; // x ahora vale 8
x %= 5; // x ahora vale 3
```

### Operadores de Comparación
Los operadores de comparación se utilizan para comparar dos valores. Los operadores de comparación en Java incluyen:

* ``==`` : igual a
* ``!=`` : diferente de
* ``>`` : mayor que
* ``<`` : menor que
* ``>=`` : mayor o igual que
* ``<=`` : menor o igual que
```java
int x = 5;
int y = 10;
boolean igual = x == y; // resultado: false
boolean diferente = x != y; // resultado: true
boolean mayorQue = x > y; // resultado: false
boolean menorQue = x < y; // resultado: true
boolean mayorIgualQue = x >= y; // resultado: false
boolean menorIgualQue = x <= y; // resultado: true
```

## Clase Math
La clase ``Math`` proporciona funciones matemáticas útiles.
```java
double x = 5.0;
double y = 10.0;
double pi = Math.PI; // resultado: 3.141592653589793
double e = Math.E; // resultado: 2.718281828459045
double radianesPorGrado = Math.PI / 180; // resultado: 0.017453292519943295

double raiz = Math.sqrt(x); // resultado: 2.23606797749979
double potencia = Math.pow(x, y); // resultado: 9765625.0

// Funciones trigonométricas
double seno = Math.sin(x); // resultado: -0.9589242746631385
double coseno = Math.cos(x); // resultado: 0.28366218546322625
double tangente = Math.tan(x); // resultado: -3.380515006246586

// Funciones exponenciales y logarítmicas
double exponencial = Math.exp(x); // resultado: 148.4131591025766
double logaritmo = Math.log(y); // resultado: 2.302585092994046

// Funciones de redondeo

// Redondeo al entero más cercano
int redondeoEntero = (int) Math.round(e); // resultado: 3

// Redondeo hacia arriba al primer decimal
double redondeoArriba = Math.ceil(e * 10) / 10; // resultado: 2.8

// Redondeo hacia abajo al segundo decimal
double redondeoAbajo = Math.floor(e * 100) / 100; // resultado: 2.71

// Redondeo hacia el decimal más cercano con dos decimales
double redondeoCercano = Math.round(e * 100) / 100.0; // resultado: 2.72


// Funciones aleatorias
double aleatorio = Math.random(); // resultado: un número aleatorio entre 0.0 y 1.0
int aleatorioEntero = (int)(Math.random() * 10); // resultado: un número aleatorio entero entre 0 y 9

```

## Entrada y Salida
La entrada y salida se pueden realizar utilizando las clases ``Scanner`` y ``System.out``.

La clase Scanner se utiliza para leer la entrada del usuario.
```java
import java.util.Scanner;

Scanner sc = new Scanner(System.in);
System.out.println("Ingrese su nombre: ");
String nombre = sc.nextLine();
System.out.println("Hola " + nombre + "!");
```

La clase System.out se utiliza para imprimir la salida en la consola.
```java
System.out.println("Hola mundo!"); // imprimirá "Hola mundo!" en la consola
```

## Control de flujo
### Estructuras de control
#### ``if`` y ``else``
La estructura de control ``if`` se utiliza para evaluar una condición y, en caso de que sea verdadera, ejecutar un bloque de código. Si la condición es falsa, se puede proporcionar una rama alternativa usando la estructura ``else``.`
```java
if (condicion) {
    // bloque de codigo si la condicion es verdadera
} else {
    // bloque de codigo si la condicion es falsa
}
```
#### `switch`
La estructura de control switch se utiliza para seleccionar uno de varios bloques de código para ejecutar, en función del valor de una expresión.
```java
switch (expresion) {
    case valor1:
        // bloque de codigo si la expresion es igual a valor1
        break;
    case valor2:
        // bloque de codigo si la expresion es igual a valor2
        break;
    // agregar mas casos si es necesario
    default:
        // bloque de codigo si la expresion no coincide con ningun valor
        break;
}
```
### Ciclos
#### ``while``
La estructura de control while se utiliza para repetir un bloque de código mientras se cumpla una condición.
```java
while (condicion) {
    // bloque de codigo
}
```
#### ``do-while``
La estructura de control do-while es similar a while, pero garantiza que el bloque de código se ejecutará al menos una vez.
```java
do {
    // bloque de codigo
} while (condicion);
```
#### ``for``
La estructura de control for se utiliza para repetir un bloque de código un número conocido de veces.
```java
for (inicializacion; condicion; actualizacion) {
    // bloque de codigo
}
```
La inicialización se realiza antes del primer ciclo, la condición se evalúa antes de cada ciclo y la actualización se realiza al final de cada ciclo.

## Función main
La función main o principal en Java es el punto de entrada para cualquier programa Java y Se define de la siguiente manera:
```java
public static void main(String[] args) {
    // bloque de codigo
}
```
La función ``main`` debe ser pública, estática y no devolver ningún valor. Recibe un argumento de tipo ``String`` que contiene los argumentos pasados al programa en la línea de comandos.