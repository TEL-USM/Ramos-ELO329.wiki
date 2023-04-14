# Excepciones en Java
Las excepciones son un mecanismo que permite manejar errores y situaciones inesperadas en tiempo de ejecución en Java. Una excepción se produce cuando se encuentra un error o una condición inesperada durante la ejecución del código y se detiene la ejecución normal del programa.

## ¿Qué son las excepciones?
Las excepciones son objetos que representan una situación anómala o un error que se ha producido durante la ejecución del código de un programa. En Java, todas las excepciones son subclases de la clase ``Throwable``. Cuando se produce una excepción, se crea un objeto de la clase correspondiente a la excepción y se lanza (throw) para interrumpir el flujo normal del programa y transferir el control a otro lugar del código que esté preparado para manejar la excepción.

## Casos de uso
Las excepciones se usan para manejar errores y situaciones inesperadas en tiempo de ejecución, tales como:

* Acceso a recursos (archivos, bases de datos, red) que no están disponibles o han sido cerrados.
* Errores de sintaxis o de tipo en tiempo de ejecución.
* División por cero o acceso a elementos de una matriz fuera de rango.
* Violación de reglas de negocio.
* Situaciones imprevistas, como errores en la comunicación con otros sistemas.

## ¿Cómo usar las excepciones en Java?
Para usar las excepciones en Java, se utiliza un bloque ``try-catch``. El bloque ``try`` se utiliza para envolver el código que puede producir una excepción, y el bloque ``catch`` se utiliza para capturar y manejar la excepción. Si una excepción es lanzada dentro del bloque ``try``, el control se transfiere al primer bloque ``catch`` que corresponda con el tipo de excepción lanzada. Si no hay ningún bloque ``catch`` que corresponda, la excepción se propaga hacia arriba en la pila de llamadas hasta que se encuentra un bloque ``catch`` que pueda manejarla o hasta que se llega al método main, en cuyo caso se detiene la ejecución del programa y se muestra un mensaje de error.
```java
try {
    // Código que puede lanzar una excepción
} catch (Excepcion1 e) {
    // Manejo de la excepción de tipo Excepcion1
} catch (Excepcion2 e) {
    // Manejo de la excepción de tipo Excepcion2
} catch (Exception e) {
    // Manejo de todas las excepciones restantes
}
```
En este ejemplo, se utiliza un bloque ``try`` para envolver el código que puede lanzar una excepción. A continuación, se utilizan varios bloques ``catch`` para manejar diferentes tipos de excepciones. El último bloque ``catch`` es genérico y maneja cualquier excepción que no haya sido capturada por los bloques anteriores.

## Tipos de excepciones:

En Java, existen dos tipos de excepciones: las excepciones comprobadas (checked exceptions) y las excepciones no comprobadas (unchecked exceptions).

### Excepciones comprobadas
Son excepciones que se producen en tiempo de compilación y que deben ser manejadas por el programador. Estas excepciones deben ser capturadas o declaradas en la firma del método donde se producen. Si no se hace esto, el código no compilará.
```java
public void leerArchivo() throws FileNotFoundException {
    File archivo = new File("ruta/al/archivo.txt");
    Scanner scanner = new Scanner(archivo);
    while(scanner.hasNext()) {
        System.out.println(scanner.nextLine());
    }
}
```
En este ejemplo, el método ``leerArchivo()`` utiliza la clase ``File`` y ``Scanner`` para leer un archivo de texto. La clase ``File`` lanza una excepción de tipo ``FileNotFoundException`` si el archivo no existe o no se puede acceder a él, y la clase ``Scanner`` lanza una excepción de tipo ``NoSuchElementException`` si se intenta leer más allá del final del archivo. Como ambas excepciones son comprobadas, es necesario declararlas en la firma del método, utilizando la palabra clave ``throws``.

### Excepciones no comprobadas
Las excepciones no comprobadas son aquellas que no es necesario manejar ni declarar en la firma del método. Estas excepciones son subclases de la clase RuntimeException, y suelen ser causadas por errores en el código que podrían haber sido evitados mediante una programación más cuidadosa.
```java
public int dividir(int numerador, int denominador) {
    return numerador / denominador;
}
```
En este ejemplo, el método ``dividir()`` realiza una división entre dos números enteros. Si el denominador es cero, se lanzará una excepción de tipo ``ArithmeticException``, que es una excepción no comprobada. Como no es necesario manejarla ni declararla en la firma del método, no es necesario utilizar la palabra clave ``throws``.

## Reenvío de excepciones
En algunos casos, puede ser necesario reenviar una excepción a un nivel superior de la jerarquía de llamadas, en lugar de manejarla en el nivel actual. Para hacer esto, se puede utilizar la palabra clave ``throws`` en la firma del método para indicar que el método puede lanzar una excepción, y luego dejar que el método que llama maneje la excepción.
```java
public void metodo1() throws IOException {
    // código que puede lanzar una excepción de tipo IOException
}

public void metodo2() throws IOException {
    metodo1(); // reenvía la excepción IOException al método que lo llama
}
```
En este ejemplo, el método ``metodo2()`` llama al método ``metodo1()``, que puede lanzar una excepción de tipo ``IOException``. Como el método ``metodo2()`` no puede manejar esta excepción, la reenvía al método que lo llama utilizando la palabra clave ``throws``.

## Creación de excepciones personalizadas
En Java, es posible crear excepciones personalizadas que se ajusten a las necesidades específicas del programa. Para crear una excepción personalizada, se debe crear una clase que extienda la clase ``Exception`` o alguna de sus subclases, y se debe proporcionar un constructor que tome una cadena de texto como parámetro, que describa el error que ha ocurrido.
```java
public class MiExcepcion extends Exception {
    public MiExcepcion(String mensaje) {
        super(mensaje);
    }
}
```
Una vez definida la clase de excepción personalizada, se puede lanzar la excepción en el código utilizando la palabra clave throw y el objeto de la excepción personalizada:
```java
public void miMetodo() throws MiExcepcion {
    //...
    if (condicionDeError) {
        throw new MiExcepcion("Se ha producido un error personalizado.");
    }
    //...
}
```

## Ventajas y desventajas de usar excepciones
### Ventajas:

* Permite un manejo claro y estructurado de los errores en un programa.
Ayuda a separar la lógica del manejo de errores del resto del código.
* Facilita la depuración de errores y la identificación de su origen.
* Proporciona una forma de notificar al usuario de un problema que ha ocurrido.
* Permite el reenvío de excepciones, es decir, el lanzamiento de una excepción en un método y su captura en otro lugar del programa.
### Desventajas:

* Pueden afectar negativamente el rendimiento del programa si se utilizan en exceso o se capturan de manera inadecuada.
* Pueden complicar el código si se usan de forma inadecuada o se abusa de ellas.
* Pueden hacer que el código sea más difícil de entender si se abusa de ellas o se capturan de manera inadecuada.
* No deben ser usadas para controlar el flujo normal de un programa, sino para manejar errores.
* Pueden ocultar errores si se capturan de manera inadecuada.

En general, el uso adecuado de excepciones puede hacer que el código sea más claro, más fácil de mantener y más resistente a los errores. Sin embargo, su uso inadecuado puede tener el efecto contrario. Es importante utilizar las excepciones de manera juiciosa y siempre seguir las mejores prácticas en su uso.