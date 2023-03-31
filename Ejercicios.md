# Ejercicio ArrayList-Interfaces-Clases anidadas
Se desea implementar un sistema para almacenar información de diferentes tipos de vehículos (automóviles, motocicletas, camiones, etc.). Se pide:

1. Definir una interfaz llamada Vehiculo que tenga los métodos ``int obtenerNumeroRuedas()`` y ``void acelerar(int velocidad)``.

2. Implementar una clase abstracta llamada ``VehiculoAbstracto`` que implemente la interfaz ``Vehiculo`` y tenga como atributos un número de serie y un año de fabricación, así como los métodos ``get`` y ``set`` correspondientes.

3. Implementar una clase llamada VehiculoArrayList que tenga como atributo un ArrayList de objetos de tipo VehiculoAbstracto. Esta clase debe tener los siguientes métodos:

    * ``void agregarVehiculo(VehiculoAbstracto vehiculo)``: agrega un vehículo al ``ArrayList``.
    * ``void eliminarVehiculo(int indice)``: elimina un vehículo del ArrayList según su índice.
    * ``void mostrarVehiculos()``: muestra la información de todos los vehículos almacenados en el ``ArrayList``.
    * ``void ordenarVehiculos(Comparator comparador)``: Ordena la lista de vehiculos dado un objeto tipo ``Comparator``
4. Definir una clase anidada dentro de ``VehiculoArrayList`` llamada ``ComparadorVehiculos`` que implemente la interfaz ``Comparator<VehiculoAbstracto>``. Esta clase debe tener como método ``compare`` que permita ordenar los vehículos del ``ArrayList`` según su año de fabricación.
<details>
  <summary>Solución</summary>
  
  ```java
  import java.util.ArrayList;
import java.util.Comparator;
import java.util.Collections;

interface Vehiculo {
    int obtenerNumeroRuedas();
    void acelerar(int velocidad);
}

abstract class VehiculoAbstracto implements Vehiculo {
    private int numeroSerie;
    private int anoFabricacion;
    
    public int getNumeroSerie() {
        return numeroSerie;
    }
    
    public void setNumeroSerie(int numeroSerie) {
        this.numeroSerie = numeroSerie;
    }
    
    public int getAnoFabricacion() {
        return anoFabricacion;
    }
    
    public void setAnoFabricacion(int anoFabricacion) {
        this.anoFabricacion = anoFabricacion;
    }
}

class VehiculoArrayList {
    private ArrayList<VehiculoAbstracto> listaVehiculos;
    
    public VehiculoArrayList() {
        listaVehiculos = new ArrayList<VehiculoAbstracto>();
    }
    
    public void agregarVehiculo(VehiculoAbstracto vehiculo) {
        listaVehiculos.add(vehiculo);
    }
    
    public void eliminarVehiculo(int indice) {
        listaVehiculos.remove(indice);
    }
    
    public void mostrarVehiculos() {
        for (VehiculoAbstracto vehiculo : listaVehiculos) {
            System.out.println("Número de serie: " + vehiculo.getNumeroSerie());
            System.out.println("Año de fabricación: " + vehiculo.getAnoFabricacion());
            System.out.println("Número de ruedas: " + vehiculo.obtenerNumeroRuedas());
            vehiculo.acelerar(100);
            System.out.println();
        }
    }
    
    public void ordenarVehiculos(Comparator comparador){
        Collections.sort(listaVehiculos, comparador);
    }
    
    class ComparadorVehiculos implements Comparator<VehiculoAbstracto> {
        public int compare(VehiculoAbstracto vehiculo1, VehiculoAbstracto vehiculo2) {
            return vehiculo1.getAnoFabricacion() - vehiculo2.getAnoFabricacion();
        }
    }
}

class Auto extends VehiculoAbstracto {
    private int numeroPuertas;
    public int getNumeroPuertas() {
        return numeroPuertas;
    }
    
    public void setNumeroPuertas(int numeroPuertas) {
        this.numeroPuertas = numeroPuertas;
    }
    
    public int obtenerNumeroRuedas() {
        return 4;
    }
    
    public void acelerar(int velocidad) {
        System.out.println("El auto acelera a " + velocidad + " km/h.");
    }
}

class Moto extends VehiculoAbstracto {
    private String tipo;
    public String getTipo() {
        return tipo;
    }
    
    public void setTipo(String tipo) {
        this.tipo = tipo;
    }
    
    public int obtenerNumeroRuedas() {
        return 2;
    }
    
    public void acelerar(int velocidad) {
        System.out.println("La moto acelera a " + velocidad + " km/h.");
    }

}


public class Ejemplo {
    public static void main(String[] args) {
        VehiculoArrayList vehiculos = new VehiculoArrayList();
    
        Auto auto1 = new Auto();
        auto1.setNumeroSerie(12345);
        auto1.setAnoFabricacion(2020);
        auto1.setNumeroPuertas(4);
        vehiculos.agregarVehiculo(auto1);
        
        Moto moto1 = new Moto();
        moto1.setNumeroSerie(67890);
        moto1.setAnoFabricacion(2015);
        moto1.setTipo("Deportiva");
        vehiculos.agregarVehiculo(moto1);
        
        // Creamos un objeto de la clase interna ComparadorVehiculos
        VehiculoArrayList.ComparadorVehiculos comparador = vehiculos.new ComparadorVehiculos();
        
        // Ordenamos la lista de vehículos por año de fabricación utilizando el comparador creado
        vehiculos.ordenarVehiculos(comparador);
        
        // Mostramos la lista de vehículos ordenada por año de fabricación
        vehiculos.mostrarVehiculos();
    }

}
```
  
</details>