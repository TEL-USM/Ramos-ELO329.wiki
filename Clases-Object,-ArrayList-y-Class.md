# Clases Object, ArrayList y Class
## Clase Object
En Java, todas las clases heredan de la clase ``Object``, que define ciertos métodos que pueden ser utilizados por todas las instancias de objetos, como por ejemplo:

* `equals(Object obj)`: para comparar dos objetos por igualdad
* `hashCode()`: para obtener un código hash del objeto
* `toString()`: para obtener una representación de cadena del objeto
* `getClass()`: para obtener la clase del objeto

## Arraylist
Además de la clase ``Object``, existen otras clases que facilitan la reutilización de código y la implementación de estructuras de datos complejas. Una de ellas es la clase ``ArrayList``, que permite crear una lista dinámica de objetos de cualquier tipo.

Por ejemplo, para crear una lista de enteros, se puede hacer lo siguiente:
```java
ArrayList<Integer> lista = new ArrayList<Integer>();
lista.add(1);
lista.add(2);
lista.add(3);

for (Integer i : lista) {
    System.out.println(i);
}
```
En este caso, se crea una instancia de ``ArrayList`` que sólo admite objetos del tipo ``Integer``. Luego se agregan tres enteros a la lista y se recorren los elementos usando un ciclo ``for-each``, imprimiendo cada elemento por separado.

Algunas de las operaciones más comunes que se pueden realizar con un ArrayList son:

* Añadir elementos al final de la lista utilizando el método ``add()``.
* Insertar elementos en una posición específica de la lista con el método ``add(index, element)``.
* Eliminar elementos de la lista utilizando el método ``remove()``.
* Obtener un elemento de la lista utilizando el método ``get()``.
* Obtener el tamaño de la lista utilizando el método ``size()``.

## Class
Otra clase útil es la clase ``Class``, que representa una clase en tiempo de ejecución. Se puede usar para obtener información sobre la clase, como su nombre, sus métodos y sus campos.

Por ejemplo:
```java
import java.lang.reflect.Method;

class Persona {
    private String nombre;
    private int edad;

    public Persona(String nombre, int edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    public void saludar() {
        System.out.println("Hola, soy " + nombre + " y tengo " + edad + " años.");
    }
}

public class Main {
    public static void main(String[] args) {
        Persona p = new Persona("Juan", 30);
        Class clasePersona = p.getClass();
        System.out.println("Nombre de la clase: " + clasePersona.getName());

        Method[] metodos = clasePersona.getDeclaredMethods();
        for (Method metodo : metodos) {
            System.out.println("Nombre del método: " + metodo.getName());
        }
    }
}
```

En este ejemplo, se define una clase ``Persona`` con un constructor que acepta un nombre y una edad, y un método ``saludar()`` que imprime un mensaje de saludo. Luego, en la función ``main()``, se crea una instancia de ``Persona`` y se obtiene su clase usando el método ``getClass()``. Se imprime el nombre de la clase y se obtienen los métodos de la clase usando el método ``getDeclaredMethods()``. Se recorren los métodos y se imprime el nombre de cada uno.
