# Propiedades y vinculos
Las propiedades y vinculaciones (bindings) son características importantes de JavaFX que permiten la sincronización automática de valores entre distintos elementos de la interfaz gráfica de usuario.

Las propiedades son objetos que contienen un valor y pueden ser observables, es decir, pueden notificar a otros objetos cuando cambian de valor. Por ejemplo, una propiedad puede representar la posición de un objeto gráfico en una escena y notificar a los observadores cuando su valor cambia.

Las vinculaciones, por otro lado, permiten establecer una relación entre dos o más propiedades de manera que cuando una de ellas cambia de valor, las otras se actualizan automáticamente. Por ejemplo, se puede establecer una vinculación entre la posición de dos objetos gráficos de manera que cuando uno se mueve, el otro se mueva también de forma sincronizada.

El uso de propiedades y vinculaciones simplifica enormemente la gestión de la interfaz gráfica de usuario, ya que evita la necesidad de escribir código para actualizar manualmente los valores de las propiedades. Además, ayuda a mantener la coherencia de la interfaz y mejora la eficiencia del programa al minimizar el número de operaciones de actualización.

## Ejemplo
```java
import javafx.beans.property.IntegerProperty;
import javafx.beans.property.SimpleIntegerProperty;
import javafx.beans.binding.Bindings;

public class BindingExample {
    public static void main(String[] args) {
        IntegerProperty x = new SimpleIntegerProperty(10);
        IntegerProperty y = new SimpleIntegerProperty(20);
        IntegerProperty z = new SimpleIntegerProperty();
        
        // Bind z to the sum of x and y
        z.bind(x.add(y));
        
        System.out.println("x = " + x.get() + ", y = " + y.get() + ", z = " + z.get()); // x = 10, y = 20, z = 30
        
        // Change the value of x and y
        x.set(5);
        y.set(15);
        
        System.out.println("x = " + x.get() + ", y = " + y.get() + ", z = " + z.get()); // x = 5, y = 15, z = 20
    }
}
```
En este ejemplo creamos 3 propiedades (x,y,z) del tipo `IntegerProperty`. Luego vinculamos ``z`` a la suma de ``x`` e ``y``. Esto significa que cuando sea que `x` o `y` cambie su valor, `z` automaticamente actualizara su valor a la suma correspondiente.

# Eventos
En JavaFX, un evento se refiere a cualquier acción que el usuario realiza en la aplicación, como hacer clic en un botón, mover el ratón, escribir en un campo de texto, etc. La programación de eventos es esencial para crear aplicaciones interactivas.

JavaFX proporciona una amplia variedad de eventos que se pueden manejar en las aplicaciones, incluyendo eventos de teclado, eventos de ratón, eventos de escena, eventos de temporizador y más. Para manejar estos eventos, se debe implementar una interfaz de controlador de eventos y definir los métodos correspondientes para manejar los eventos.

Por ejemplo, para manejar el evento de clic en un botón, podemos crear un controlador de eventos y adjuntarlo al botón:
```java
// Crear un botón
Button boton = new Button("Haz clic aquí");
// Agregar un manejador de eventos al botón
boton.setOnAction(new EventHandler<ActionEvent>() {
    @Override
    public void handle(ActionEvent event) {
        System.out.println("¡Se hizo clic en el botón!");
    }
});
```

Aquí, hemos creado un botón y adjuntado un controlador de eventos usando el método ``setOnAction()``. El controlador de eventos se implementa como una clase anónima que extiende la interfaz ``EventHandler<ActionEvent>`` y define el método ``handle()``. En este ejemplo, simplemente imprimimos un mensaje en la consola cuando se hace clic en el botón.

También podemos manejar eventos de teclado, como presionar una tecla, soltar una tecla o escribir en un campo de texto. Por ejemplo, para manejar el evento de presionar una tecla en un campo de texto, podemos hacer lo siguiente:
```java
TextField campoTexto = new TextField();
campoTexto.setOnKeyPressed((event) -> {
        System.out.println("Se presionó la tecla: " + event.getCode());
});
```
Aquí, hemos creado un campo de texto y adjuntado un controlador de eventos usando el método setOnKeyPressed(). El controlador de eventos se implementa como una funcion lambda, pero tambien se podria hacer usando una clase anónima que extiende la interfaz EventHandler<KeyEvent> y define el método handle(). En este ejemplo, simplemente imprimimos el código de la tecla que se presionó en la consola.

## Ejemplos
### Eventos de teclado
```java
import javafx.application.Application;
import javafx.event.EventHandler;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.scene.input.KeyEvent;
import javafx.scene.layout.StackPane;
import javafx.stage.Stage;

public class Main extends Application {

    @Override
    public void start(Stage primaryStage) throws Exception {
        StackPane root = new StackPane();
        Label label = new Label("Presiona una tecla");
        root.getChildren().add(label);

        Scene scene = new Scene(root, 200, 200);

        scene.setOnKeyPressed(new EventHandler<KeyEvent>() {
            @Override
            public void handle(KeyEvent event) {
                label.setText("Tecla presionada: " + event.getCode().toString());
            }
        });

        primaryStage.setScene(scene);
        primaryStage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```
En este ejemplo, creamos una ventana con un ``Label`` que muestra un mensaje y detectamos cuando el usuario presiona una tecla en la ventana. Para hacer esto, agregamos un ``EventHandler`` al evento ``setOnKeyPressed`` de la ``Scene``. Dentro del manejador, actualizamos el mensaje del ``Label`` con el código de la tecla presionada.

### Eventos de ratón
```java
import javafx.application.Application;
import javafx.event.EventHandler;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.scene.input.MouseEvent;
import javafx.scene.layout.StackPane;
import javafx.stage.Stage;

public class Main extends Application {

    @Override
    public void start(Stage primaryStage) throws Exception {
        StackPane root = new StackPane();
        Label label = new Label("Haz clic en la ventana");
        root.getChildren().add(label);

        Scene scene = new Scene(root, 200, 200);

        scene.setOnMouseClicked(new EventHandler<MouseEvent>() {
            @Override
            public void handle(MouseEvent event) {
                label.setText("Clic en: (" + event.getX() + ", " + event.getY() + ")");
            }
        });

        primaryStage.setScene(scene);
        primaryStage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```
En este ejemplo, creamos una ventana con un ``Label`` que muestra un mensaje y detectamos cuando el usuario hace clic en la ventana. Para hacer esto, agregamos un ``EventHandler`` al evento ``setOnMouseClicked`` de la ``Scene``. Dentro del manejador, actualizamos el mensaje del ``Label`` con la posición del clic en la ventana.