## 1. ¿Qué son las funciones y métodos?

En Java, el término correcto es **método**. Un **método** es un bloque de código con un nombre que realiza una tarea específica. Piensa en ello como una "receta" o una "instrucción" que puedes llamar cuando la necesitas, en lugar de tener que reescribir la receta completa cada vez.

El uso de métodos tiene varias ventajas:

* **Reutilización de código:** Escribes el código una sola vez y lo usas donde quieras.

* **Organización:** El código se vuelve más limpio, legible y fácil de entender.

* **Mantenimiento:** Si necesitas cambiar una tarea, solo tienes que modificar el código en un solo lugar: dentro del método.

***

## 2. Sintaxis de un método

La estructura básica de un método en Java es la siguiente:

``` Java
modificador tipoDeRetorno nombreDelMetodo(parametro1, parametro2, ...) {
    // Código del método
    return valor; // Opcional, dependiendo del tipo de retorno
}
```

* `modificador`: Controla la visibilidad del método (por ejemplo, `public` o `private`). Por ahora, usaremos `public`y `static`.

* `tipoDeRetorno`: El tipo de dato que el método devolverá (`int`, `double`, `String`, etc.). Si no devuelve nada, se usa la palabra clave `void`.

* `nombreDelMetodo`: El nombre que le das a tu método. Debe ser descriptivo (por ejemplo, `moverBrazo`, `calcularPuntuacion`).

* `parámetros`: Son variables que el método recibe para poder funcionar. Van entre paréntesis. Pueden ser cero, uno o más, separados por comas.

***

## 3. Ejemplos de Código en Java para FIRST

Aquí tienes 7 ejemplos prácticos que muestran cómo usar métodos para organizar y simplificar tu código de robot.

### Ejemplo 1: Método `void` simple (sin retorno)

Este método se encarga de detener ambos motores del tren de rodaje.

``` Java
public class Drivetrain {
    // Método para detener los motores del robot
    public static void detenerRobot() {
        System.out.println("Deteniendo motores del robot...");
        // myLeftMotor.setPower(0);
        // myRightMotor.setPower(0);
    }

    public static void main(String[] args) {
        System.out.println("Iniciando la rutina...");
        // Llamamos al método
        detenerRobot();
        System.out.println("Rutina finalizada.");
    }
}
```

***

### Ejemplo 2: Método con parámetros

Este método controla la potencia de los motores, pero recibe la velocidad como un parámetro.

``` Java
public class ControlVelocidad {
    // Método que recibe un parámetro para la velocidad
    public static void moverHaciaAdelante(double velocidad) {
        System.out.println("Moviendo el robot hacia adelante con una velocidad de: " + velocidad);
        // myLeftMotor.setPower(velocidad);
        // myRightMotor.setPower(velocidad);
    }

    public static void main(String[] args) {
        // Llamamos al método con diferentes velocidades
        moverHaciaAdelante(0.7);
        moverHaciaAdelante(0.4);
    }
}
```

***

### Ejemplo 3: Método que devuelve un valor (`return`)

Este método calcula el promedio de dos lecturas de un sensor y devuelve el resultado.

``` Java
public class PromedioSensor {
    // Método que recibe dos parámetros y devuelve un valor de tipo double
    public static double calcularPromedio(double lectura1, double lectura2) {
        double promedio = (lectura1 + lectura2) / 2.0;
        return promedio;
    }

    public static void main(String[] args) {
        double sensorLecturaA = 45.3;
        double sensorLecturaB = 47.1;

        // Llamamos al método y guardamos el valor que devuelve
        double promedioFinal = calcularPromedio(sensorLecturaA, sensorLecturaB);
        System.out.println("El promedio de las lecturas es: " + promedioFinal);
    }
}
```

***

### Ejemplo 4: Método con múltiples parámetros y retorno

Un método para calcular la puntuación total de una ronda.

``` Java
public class Puntuacion {
    // Método para sumar puntos de diferentes categorías
    public static int calcularPuntuacionTotal(int puntosObjetivo, int puntosAutonomo, int puntosAparcamiento) {
        int total = puntosObjetivo + puntosAutonomo + puntosAparcamiento;
        return total;
    }

    public static void main(String[] args) {
        int ronda1 = calcularPuntuacionTotal(10, 20, 5);
        int ronda2 = calcularPuntuacionTotal(15, 20, 10);

        System.out.println("Puntuación de la Ronda 1: " + ronda1);
        System.out.println("Puntuación de la Ronda 2: " + ronda2);
    }
}
```

***

### Ejemplo 5: Usando un método dentro de otro método

En un programa complejo, es muy común que un método llame a otro para realizar una tarea.

``` Java
public class RutinaDeAgarre {
    public static void subirBrazo() {
        System.out.println("Brazo subiendo...");
    }

    public static void agarrarObjeto() {
        System.out.println("Garra cerrándose para agarrar objeto.");
    }

    // Este método usa los dos anteriores para una rutina completa
    public static void agarrarYSubir() {
        agarrarObjeto();
        subirBrazo();
        System.out.println("Objeto agarrado y brazo en posición.");
    }

    public static void main(String[] args) {
        agarrarYSubir();
    }
}
```

***

### Ejemplo 6: Método para verificar el estado de un sensor

Este método encapsula la lógica para verificar si un sensor está activo.

``` Java
public class EstadoSensor {
    // Método que devuelve un boolean para el estado del sensor
    public static boolean sensorEstaActivado(String nombreSensor, boolean estado) {
        System.out.println("Verificando el estado de: " + nombreSensor);
        return estado;
    }

    public static void main(String[] args) {
        boolean sensorDeToque = false;

        if (sensorEstaActivado("Sensor de Toque", sensorDeToque)) {
            System.out.println("¡El sensor de toque está activado!");
        } else {
            System.out.println("El sensor de toque está inactivo.");
        }
    }
}
```

***

### Ejemplo 7: Método para imprimir el estado del robot

Un método útil para imprimir mensajes en la pantalla del driver station de forma consistente.

``` Java
public class Mensajes {
    // Método que imprime un mensaje de estado
    public static void imprimirEstado(String mensaje) {
        System.out.println("ESTADO: " + mensaje);
    }

    public static void main(String[] args) {
        imprimirEstado("Listo para la competencia");
        // El robot inicia una tarea
        imprimirEstado("Ejecutando rutina autónoma");
        // La rutina termina
        imprimirEstado("Esperando al conductor");
    }
}
```

