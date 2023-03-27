# Creación de clases, objetos y definición de constructores
## Clases en Java
Una clase en Java es una plantilla para crear objetos. Define los datos y el comportamiento de un objeto, pero no crea un objeto real. En su lugar, se utilizan los datos y el comportamiento de una clase para crear objetos individuales.

Una clase en Java se declara de la siguiente manera:
```java
public class MiClase{

}
```

## Creación de objetos
Un objeto es una instancia de una clase. Para crear un objeto, se utiliza la palabra clave ``new``, seguida del nombre de la clase y los argumentos necesarios para su construcción, si los hay.
```java
MiClase objeto = new MiClase();
```

## Constructores
Un constructor es un método especial que se llama automáticamente cuando se crea un objeto. Su objetivo es inicializar los valores de los miembros de datos de la clase.

Un constructor tiene el mismo nombre que la clase y no tiene ningún tipo de retorno. Se puede definir más de un constructor en una clase, siempre y cuando tengan diferentes parámetros.
```java
public class MiClase {
    private int x;
    private int y;

    public MiClase() {
        x = 0;
        y = 0;
    }

    public MiClase(int x, int y) {
        this.x = x;
        this.y = y;
    }
}
```
En este ejemplo, ``MiClase`` tiene dos constructores: uno sin parámetros que inicializa ``x`` e ``y`` a cero, y otro que toma dos parámetros ``x`` e ``y`` y los utiliza para inicializar los valores de los miembros de datos de la clase.

## Métodos
Los métodos son funciones que definen el comportamiento de una clase. Se pueden definir métodos en una clase para realizar acciones y para devolver valores.
```java
public class MiClase {
    private int x;
    private int y;

    public MiClase(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public int sumar() {
        return x + y;
    }

    public void cambiarX(int nuevoX) {
        x = nuevoX;
    }
}
```
En este ejemplo, ``MiClase`` tiene dos métodos: ``sumar()`` devuelve la suma de ``x`` e ``y``, y ``cambiarX()`` cambia el valor de ``x`` a un nuevo valor dado.

## Variables de instancia y variables de clase
Una variable de instancia es una variable que pertenece a cada instancia individual de una clase. Cada objeto tiene su propia copia de la variable.

En este ejemplo, ``x`` es una variable de instancia de ``MiClase``.
```java
public class MiClase {
    private int x;

    public MiClase(int x) {
        this.x = x;
    }
}
```


Una variable de clase es una variable que pertenece a la clase en sí, no a una instancia individual. Hay una sola copia de la variable, que es compartida por todas las instancias de la clase.

En este ejemplo, ``contador`` es una variable de clase de ``MiClase``. El constructor de ``MiClase`` incrementa ``contador`` cada vez que se crea una nueva instancia de ``MiClase``.
```java
public class MiClase {
    private static int contador = 0;

    public MiClase() {
        contador++;
    }
}
```

## Uso de `this`
El uso de la palabra clave ``this`` se refiere a la instancia actual de la clase en la que se encuentra. Es decir, ``this`` hace referencia al objeto que se está utilizando en ese momento.

``this`` se utiliza principalmente para evitar ambigüedades en el código, especialmente cuando se utilizan variables de instancia y variables locales con el mismo nombre. Al utilizar ``this``, se le está indicando al compilador que la variable que se está utilizando pertenece a la instancia actual de la clase, y no a una variable local con el mismo nombre.

Por ejemplo, si tenemos una clase Persona con una variable de instancia nombre, y un constructor que recibe un parámetro nombre, podemos utilizar ``this``.nombre para referirnos a la variable de instancia nombre, y nombre para referirnos al parámetro del constructor:
```java
public class Persona {
    private String nombre;
    
    public Persona(String nombre) {
        this.nombre = nombre;
    }
    
    public void imprimirNombre() {
        System.out.println("Nombre: " + this.nombre);
    }
}
```
En el ejemplo anterior, al utilizar ``this.nombre`` dentro del constructor, se está asignando el valor del parámetro ``nombre`` a la variable de instancia ``nombre``. Y en el método ``imprimirNombre()``, se utiliza ``this.nombre`` para imprimir el valor de la variable de instancia.
