# Programación Orientada a Eventos (POE) en Java con JavaFX
## ¿Qué es la Programación Orientada a Eventos (POE)?
La POE es un paradigma de programación en el que el flujo de ejecución de un programa se basa en eventos que ocurren en el sistema. Un evento es una señal que indica que algo ha sucedido, como un clic de ratón, una tecla pulsada o un cambio en el estado de una variable. En la POE, se escriben manejadores de eventos que se ejecutan en respuesta a estos eventos.

La POE se utiliza ampliamente en las aplicaciones gráficas de usuario (GUI), ya que los eventos son comunes en la interacción con una GUI. Por ejemplo, cuando se hace clic en un botón de una GUI, se genera un evento que activa el manejador de eventos correspondiente.

## ¿Cómo funciona la POE en Java con JavaFX?
JavaFX es una plataforma que permite crear aplicaciones interactivas utilizando POE. En JavaFX, los eventos son representados por objetos de la clase ``Event``. Los eventos se generan en respuesta a la interacción del usuario con la aplicación, como hacer clic en un botón o mover el ratón sobre un objeto.

Para manejar los eventos, se utilizan los event handlers. Un event handler es un método que se ejecuta en respuesta a un evento específico. En JavaFX, los event handlers son implementados como interfaces funcionales, lo que significa que sólo tienen un método abstracto. La firma de este método determina el tipo de evento que se manejará.

Todo esto lo veremos con mas detalle mas adelante.

## Estructura basica de JavaFX
```java
import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.scene.layout.StackPane;
import javafx.stage.Stage;

public class MiApp extends Application {

    @Override
    public void start(Stage primaryStage) {
        // Crear un objeto Label con el texto "Hola, mundo!"
        Label label = new Label("Hola, mundo!");

        // Crear un objeto StackPane para contener el Label
        StackPane root = new StackPane();
        root.getChildren().add(label);

        // Crear una escena con el StackPane como raíz
        Scene scene = new Scene(root, 300, 250);

        // Establecer la escena en el primaryStage
        primaryStage.setScene(scene);

        // Establecer el título de la ventana
        primaryStage.setTitle("Mi aplicación JavaFX");

        // Mostrar la ventana
        primaryStage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```
La estructura básica de una aplicación JavaFX incluye:

1. Importaciones de las clases necesarias para la aplicación.
1. Declaración de la clase que extiende de ``Application``.
1. Implementación del método ``start()``, que es el punto de entrada de la aplicación.
1. Creación de los componentes gráficos de la aplicación, como ``Label``, ``Button``, ``TextField``, etc.
1. Creación de un contenedor, como ``StackPane`` o ``GridPane``, para colocar los componentes gráficos.
1. Creación de una escena que contenga el contenedor.
1. Establecimiento de la escena en la ventana principal (``primaryStage``).
1. Configuración de la ventana principal, como título y tamaño.
1. Mostrar la ventana principal usando el método ``show()``.
1. Implementación del método ``main()`` para lanzar la aplicación.

Esta estructura básica se puede personalizar y ampliar según las necesidades de la aplicación, agregando más componentes, eventos y funcionalidades.

## Ejemplos
### Creación de múltiples Stages
```java
import javafx.application.Application;
import javafx.stage.Stage;

public class MultipleStages extends Application {

    @Override
    public void start(Stage primaryStage) {
        primaryStage.setTitle("Stage principal");
        primaryStage.show();
        
        Stage secondaryStage = new Stage();
        secondaryStage.setTitle("Stage secundario");
        secondaryStage.show();
    }
    
    public static void main(String[] args) {
        launch(args);
    }
}
```

### Dibujo de formas
```java
import javafx.application.Application;
import javafx.scene.Group;
import javafx.scene.Scene;
import javafx.scene.paint.Color;
import javafx.scene.shape.Circle;
import javafx.scene.shape.Rectangle;
import javafx.stage.Stage;

public class DrawingShapes extends Application {

    @Override
    public void start(Stage primaryStage) {
        Group root = new Group();
        Scene scene = new Scene(root, 400, 400, Color.WHITE);
        
        Circle circle = new Circle(50, 50, 30, Color.BLUE);
        Rectangle rect = new Rectangle(100, 100, 50, 50);
        rect.setFill(Color.RED);
        
        root.getChildren().addAll(circle, rect);
        
        primaryStage.setTitle("Dibujo de formas");
        primaryStage.setScene(scene);
        primaryStage.show();
    }
    
    public static void main(String[] args) {
        launch(args);
    }
}
```

### Formulario con componentes basicos
```java
import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.geometry.Pos;
import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.TextField;
import javafx.scene.layout.GridPane;
import javafx.stage.Stage;

public class CommonComponents extends Application {

    @Override
    public void start(Stage primaryStage) {
        GridPane grid = new GridPane();
        grid.setAlignment(Pos.CENTER);
        grid.setHgap(10);
        grid.setVgap(10);
        grid.setPadding(new Insets(25, 25, 25, 25));
        
        Label userName = new Label("Usuario:");
        TextField userTextField = new TextField();
        Label password = new Label("Contraseña:");
        TextField passwordTextField = new TextField();
        Button btn = new Button("Ingresar");
        
        grid.add(userName, 0, 0);
        grid.add(userTextField, 1, 0);
        grid.add(password, 0, 1);
        grid.add(passwordTextField, 1, 1);
        grid.add(btn, 1, 2);
        
        Scene scene = new Scene(grid, 300, 200);
        
        primaryStage.setTitle("Componentes gráficos comunes");
        primaryStage.setScene(scene);
        primaryStage.show();
    }
    
    public static void main(String[] args) {
        launch(args);
    }
}
```