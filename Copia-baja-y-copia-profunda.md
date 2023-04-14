# Copia baja y copia profunda
* **Copia baja** o "shallow copy" crea una copia superficial de un objeto. Esto significa que se copia la referencia al objeto original y no los valores individuales que contiene. Por lo tanto, cualquier cambio en el objeto copiado afectará al objeto original y viceversa.

* **Copia profunda** o "deep copy" crea una copia completa de un objeto. En este caso, se crean nuevos objetos que contienen copias de los valores individuales del objeto original. Por lo tanto, los cambios en el objeto copiado no afectarán al objeto original.

* **Clone es un método** utilizado en Java para crear copias de objetos. Al igual que con la copia profunda, se crean nuevos objetos que contienen copias de los valores individuales del objeto original. Sin embargo, a diferencia de la copia profunda, el método clone se utiliza para crear una copia de un objeto existente en lugar de crear un nuevo objeto.

## Ejemplos
```java
public class ShallowCopyExample implements Cloneable {
    private int[] data;

    public ShallowCopyExample(int[] data) {
        this.data = data;
    }

    public int[] getData() {
        return data;
    }

    public Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}

int[] originalArray = {1, 2, 3};
ShallowCopyExample originalObject = new ShallowCopyExample(originalArray);

ShallowCopyExample copiedObject = (ShallowCopyExample) originalObject.clone();
// Ahora tanto originalObject como copiedObject comparten el mismo int[] data array.

copiedObject.getData()[0] = 10;
// El cambio al data array de copiedObject afecta al data array de originalObject.
System.out.println(Arrays.toString(originalObject.getData())); // Output: [10, 2, 3]
System.out.println(Arrays.toString(copiedObject.getData())); // Output: [10, 2, 3]
```

```java
public class DeepCopyExample implements Cloneable {
    private int[] data;

    public DeepCopyExample(int[] data) {
        this.data = data;
    }

    public int[] getData() {
        return data;
    }

    public Object clone() throws CloneNotSupportedException {
        DeepCopyExample clonedObject = (DeepCopyExample) super.clone();
        clonedObject.data = this.data.clone();
        return clonedObject;
    }
}

int[] originalArray = {1, 2, 3};
DeepCopyExample originalObject = new DeepCopyExample(originalArray);

DeepCopyExample copiedObject = (DeepCopyExample) originalObject.clone();
// Ahora originalObject and copiedObject tienen diferente int[] data arrays.

copiedObject.getData()[0] = 10;
// al cambiar data array de copiedObject no afecta al data array of originalObject.
System.out.println(Arrays.toString(originalObject.getData())); // Output: [1, 2, 3]
System.out.println(Arrays.toString(copiedObject.getData())); // Output: [10, 2, 3]
```