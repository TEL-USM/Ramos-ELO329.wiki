# Herencia, Ligado Dinámico y Clases Abstractas
## Herencia
La herencia es un concepto fundamental en la programación orientada a objetos, que permite la creación de nuevas clases a partir de clases existentes. La nueva clase (llamada subclase o clase hija) hereda los atributos y métodos de la clase existente (llamada clase base o clase padre), y puede añadir nuevos atributos y métodos, o modificar los existentes.

La herencia es útil porque permite la reutilización de código y la organización jerárquica de clases. Por ejemplo, si tenemos una clase ``Animal`` con atributos y métodos comunes a todos los animales, podemos crear subclases como ``Perro``, ``Gato``, ``Ave``, etc., que heredan los atributos y métodos de ``Animal``, y añaden atributos y métodos específicos de cada subclase.

La sintaxis para crear una subclase en Java es la siguiente:
```java
public class Animal {
  protected String nombre;
  
  public Animal(String nombre) {
    this.nombre = nombre;
  }
  
  public void hacerSonido() {
    System.out.println(this.nombre+": *hace sonido*");
  }
}

public class Perro extends Animal {
  public Perro(String nombre) {
    super(nombre);
  }
  
  public void ladrar() {
    System.out.println(this.nombre+": *ladra*");
  }
}


public class Main {
  public static void main(String[] args) {
    Perro perro = new Perro("Fido");
    perro.hacerSonido();  // Fido: *hace sonido*
    perro.ladrar();       // Fido: *ladra*
  }
}
```
En este ejemplo, la clase ``Animal`` es la clase base y tiene un método ``hacerSonido()`` que simplemente imprime "hace sonido" en la consola. Luego, la clase ``Perro`` extiende (hereda de) la clase ``Animal`` y tiene métodos adicionales ``ladrar()``.

## Ligado Dinámico
El Ligado Dinámico es un proceso en el que se determina qué implementación de un método se utilizará en tiempo de ejecución. Esto permite que los métodos de una subclase sobrescriban los métodos de la clase padre, lo que a su vez permite la creación de clases polimórficas.

La utilización de Ligado Dinámico es muy útil en situaciones en las que se tiene una clase padre que define un método, pero las subclases necesitan una implementación diferente del mismo. En este caso, se puede sobrescribir el método en las subclases y el ligado dinámico se encargará de utilizar la implementación correcta en tiempo de ejecución.

Por ejemplo, si tenemos una subclase Perro que hereda el método hacerSonido() de la clase base Animal, y llamamos al método hacerSonido() en un objeto de tipo Perro, el ligado dinámico determinará en tiempo de ejecución que se debe llamar al método hacerSonido() de la clase Perro, en lugar del método de la clase base.

```java
public class Animal{
    protected String nombre;
    
    public Animal(String nombre){
        this.nombre = nombre;
    }
    
    public void hacerSonido(){
        System.out.println(this.nombre+": *hace sonido*");
    }
}

public class Perro extends Animal{
    public Perro(String nombre){
        super(nombre);
    }
    
    
    public void hacerSonido(){
        System.out.println(this.nombre+": *ladra*");
    }
}

public class Main {
    public static void main(String args[]) {
      Animal lazzy = new Animal("lazzy");
      Animal copito = new Perro("copito");
      Perro cookie = new Perro("cookie");

      lazzy.hacerSonido();  // lazzy: *hace sonido*
      copito.hacerSonido(); // copito: *ladra*
      cookie.hacerSonido(); // cookie: *ladra*
    }
}
```

El ligado dinámico es útil porque permite la flexibilidad en la programación orientada a objetos, y evita la necesidad de conocer el tipo exacto del objeto en tiempo de compilación.

## Clases Abstractas
Una Clase Abstracta es una clase que no puede ser instanciada, sino que se utiliza como base para definir otras clases. Las Clases Abstractas permiten definir métodos y atributos que deben ser implementados en las subclases.

Para definir una Clase Abstracta, se utiliza la palabra clave abstract antes de la definición de la clase. Los métodos abstractos, que son aquellos que deben ser implementados en las subclases, se definen sin cuerpo y utilizando la palabra clave abstract. Las subclases de una Clase Abstracta deben implementar todos los métodos abstractos.

Un ejemplo de una Clase Abstracta podría ser la clase Figura, que define un método abstracto ``getArea()``. Las subclases de Figura como Circulo o Rectangulo deben implementar el método ``getArea()`` según su propia lógica.

```java
abstract class Figura {
   private String color;
   
   public Figura(String c) {
      color = c;
   }
   
   public String getColor() {
      return color;
   }
   
   public abstract double getArea();
   
   public abstract String toString();
}

class Circulo extends Figura {
   private double radio;
   
   public Circulo(String c, double r) {
      super(c);
      radio = r;
   }
   
   public double getArea() {
      return Math.PI * Math.pow(radio, 2);
   }
   
   public String toString() {
      return "Soy un círculo de color " + getColor() + " y área " + getArea();
   }
}

class Rectangulo extends Figura {
   private double ancho;
   private double alto;
   
   public Rectangulo(String c, double a, double b) {
      super(c);
      ancho = a;
      alto = b;
   }
   
   public double getArea() {
      return ancho * alto;
   }
   
   public String toString() {
      return "Soy un rectángulo de color " + getColor() + " y área " + getArea();
   }
}

public class Main {
   public static void main(String[] args) {
      Figura f1 = new Circulo("rojo", 5);
      System.out.println(f1.toString()); // output: Soy un círculo de color rojo y área 78.53981633974483
      
      Figura f2 = new Rectangulo("azul", 2, 3);
      System.out.println(f2.toString()); // output: Soy un rectángulo de color azul y área 6.0
   }
}

```
En este ejemplo se puede observar el uso de una clase abstracta, ``Figura``, que es heredada por las clases ``Circulo`` y ``Rectangulo``. Ambas clases implementan los métodos ``getArea()`` y ``toString()``, que son definidos como abstractos en la clase padre.

En el método ``main()``, se crean dos objetos de tipo ``Figura``, uno de tipo ``Circulo`` y otro de tipo ``Rectangulo``. Al llamar al método ``toString()`` de cada objeto, se imprime una cadena que indica la forma geométrica correspondiente, su color y su área.