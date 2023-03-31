# Clases Anidadas
En Java, una clase anidada es una clase que está declarada dentro de otra clase. Las clases anidadas se utilizan para mantener una relación más estrecha entre dos clases que están lógicamente relacionadas, o para agrupar clases que sólo se utilizan en un contexto particular. Hay dos tipos de clases anidadas: las clases internas (también conocidas como clases internas regulares o clases anidadas no estáticas) y las clases anónimas.

## Clases internas
Las clases internas son clases definidas dentro de otra clase. Tienen acceso a los miembros de la clase externa, incluso a los miembros privados. Se pueden declarar como static o non-static.

### Clases internas no estáticas
Las clases internas no estáticas (también conocidas como clases internas regulares) se declaran dentro de una clase sin la palabra clave static. Pueden acceder a los miembros de la clase externa, incluso a los miembros privados, y pueden ser utilizadas para implementar una estructura de datos específica de la clase externa.
```java
public class ClaseExterna {
    private int x = 10;

    class ClaseInterna {
        public void mostrar() {
            System.out.println("El valor de x es: " + x);
        }
    }
}


public class Main {
    public static void main(String[] args) {
        ClaseExterna externa = new ClaseExterna();
        ClaseExterna.ClaseInterna interna = externa.new ClaseInterna();
        interna.mostrar(); // El valor de x es: 10
    }
}
```

### Clases internas estáticas
Las clases internas estáticas se declaran dentro de una clase con la palabra clave static. A diferencia de las clases internas no estáticas, no tienen acceso a los miembros no estáticos de la clase externa. Se utilizan para agrupar clases que sólo se utilizan en el contexto de la clase externa.
```java
public class ClaseExterna {
    private static int x = 10;

    static class ClaseInterna {
        public void mostrar() {
            System.out.println("El valor de x es: " + x);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        ClaseExterna.ClaseInterna interna = new ClaseExterna.ClaseInterna();
        interna.mostrar(); // El valor de x es: 10
    }
}
```

### Ejemplo practico
Supongamos que tenemos una clase ``Auto`` que tiene una clase interna ``Motor``. La clase ``Motor`` se encarga de manejar los datos y métodos específicos del motor del auto.
```java
public class Auto {
    
    private String modelo;
    private int anio;
    private Motor motor;

    public Auto(String modelo, int anio, int cilindros) {
        this.modelo = modelo;
        this.anio = anio;
        this.motor = new Motor(cilindros);
    }
    
    public void encender() {
        motor.arrancar();
        System.out.println("El auto " + modelo + " del año " + anio + " ha encendido el motor.");
    }

    private class Motor {

        private int cilindros;

        public Motor(int cilindros) {
            this.cilindros = cilindros;
        }

        public void arrancar() {
            System.out.println("El motor de " + cilindros + "cilindros ha arrancado.");
        }
    }
}
```
En este ejemplo, la clase ``Motor`` se declara como una clase interna de la clase ``Auto``. La clase ``Motor`` tiene acceso a los atributos privados de la clase ``Auto`` y puede ser utilizada para encapsular la lógica específica del motor. En el constructor de la clase ``Auto``, se crea una instancia de la clase ``Motor`` y se la asigna al atributo ``motor``.

Luego, en el método ``encender()``, se llama al método ``arrancar()`` de la instancia ``motor`` para encender el motor del auto.

De esta forma, se puede utilizar una clase interna para encapsular y organizar el código dentro de una clase principal.

## Clases anónimas
Las clases anónimas son clases que no tienen nombre y se definen y crean en una sola expresión. Se utilizan para crear una implementación de una interfaz o una subclase de una clase abstracta sin tener que crear una clase separada.
```java
public interface Saludo {
   public void saludar();
}

public class MyClass {
   public void sayHello() {
      Saludo saludo = new Saludo() {
         @Override
         public void saludar() {
            System.out.println("Hola!");
         }
      };
      saludo.saludar();
   }
}

public class Main {
    public static void main(String[] args) {
        MyClass myClass = new MyClass();
        myClass.sayHello(); // Output: Hola!
    }
}
```