# TEMA 1. Clases y objetos

## 1. ¿Cuáles son las cuatro características básicas de la programación orientada a objetos? Describe brevemente cada una

### Respuesta

Las cuatro características básicas de la programación orientada a objetos son **encapsulación, abstracción, herencia y polimorfismo**. Estas propiedades permiten organizar el software en unidades independientes, más fáciles de mantener y reutilizar, modelando el programa de forma más cercana al mundo real.

La **encapsulación** agrupa datos y métodos dentro de una clase y controla el acceso a ellos. La **abstracción** oculta los detalles internos y muestra solo la funcionalidad esencial. La **herencia** permite crear nuevas clases reutilizando comportamiento de otras. El **polimorfismo** posibilita que distintos objetos respondan de manera diferente al mismo método.

---

## 2. Cita cuatro lenguajes populares que permitan la programación orientada a objetos

### Respuesta

Entre los lenguajes más populares que soportan programación orientada a objetos se encuentran **Java, C++, Python y C#**. Todos permiten definir clases, crear objetos y asociar comportamiento mediante métodos.

Java y C# fueron diseñados con la orientación a objetos como paradigma principal. C++ combina programación estructurada y orientada a objetos, mientras que Python ofrece un modelo más flexible y dinámico.

---

## 3. Programación estructurada y programación modular

### Respuesta

La **programación estructurada** organiza el código utilizando estructuras de control claras como secuencias, condicionales y bucles, evitando saltos incontrolados como `goto`. Esto mejora la legibilidad y facilita el mantenimiento del software.

La **programación modular** divide el sistema en funciones o módulos independientes, cada uno con una responsabilidad concreta. Este enfoque favorece la reutilización del código y sirve como base conceptual para la programación orientada a objetos.

---

## 4. ¿Qué tres elementos definen a un objeto en programación orientada a objetos?

### Respuesta

Un objeto se define por **estado, comportamiento e identidad**. El estado está formado por los valores almacenados en sus atributos o variables internas. El comportamiento corresponde a las acciones que puede realizar mediante métodos.

La identidad permite distinguir un objeto de otro, incluso cuando sus datos son iguales. En memoria, cada objeto ocupa una dirección distinta, lo que los convierte en entidades independientes.

---

## 5. ¿Qué es una clase? ¿Es lo mismo que un objeto? ¿Qué es una instancia? ¿Todos los lenguajes orientados a objetos manejan el concepto de clase?

### Respuesta

Una **clase** es una plantilla que describe los atributos y métodos que tendrán los objetos creados a partir de ella. Define la estructura y el comportamiento, pero no representa un elemento concreto en memoria.

Un **objeto** es una **instancia** de una clase, es decir, una realización concreta creada a partir del molde. Aunque la mayoría de lenguajes usan clases, algunos como JavaScript emplean modelos basados en prototipos.

---

## 6. ¿Dónde se almacenan en memoria los objetos? ¿Es igual en todos los lenguajes? ¿Qué es la recolección de basura?

### Respuesta

En Java, los objetos se almacenan en el **heap**, una zona de memoria dinámica reservada para datos cuya duración no se conoce de antemano. Las variables locales suelen guardar solo referencias a esos objetos.

La **recolección de basura** es un mecanismo automático que libera la memoria ocupada por objetos que ya no se utilizan. Esto evita errores comunes en C/C++ como fugas de memoria o liberaciones incorrectas.

---

## 7. ¿Qué es un método? ¿Qué es la sobrecarga de métodos?

### Respuesta

Un **método** es una función asociada a una clase que define una operación que los objetos pueden realizar. Permite encapsular comportamiento y operar sobre los datos internos del objeto.

La **sobrecarga de métodos** consiste en definir varios métodos con el mismo nombre pero con diferentes parámetros. El compilador selecciona automáticamente cuál ejecutar según los argumentos proporcionados.

---

## 8. Ejemplo mínimo de clase Punto

### Respuesta

```java
class Punto {
    double x;
    double y;

    double calculaDistanciaAOrigen() {
        return Math.sqrt(x*x + y*y);
    }
}

public class Main {
    public static void main(String[] args) {
        Punto p = new Punto();
        p.x = 3;
        p.y = 4;
        System.out.println(p.calculaDistanciaAOrigen());
    }
}
```

---

## 9. Punto de entrada y static

### Respuesta

El punto de entrada de un programa Java es el método `main`. Es el primer método que ejecuta la máquina virtual cuando se inicia el programa.

La palabra clave **static** indica que el método o atributo pertenece a la clase y no a una instancia concreta. Puede utilizarse en muchos contextos, como métodos utilitarios o constantes, a menudo combinado con `final` para impedir modificaciones.

---

## 10. Compilar y ejecutar Java

### Respuesta

Para compilar un programa se utiliza `javac`, que genera archivos `.class`. Posteriormente se ejecuta con `java NombreClase`. Por ejemplo: `javac Main.java` y luego `java Main`.

Java compila a **bytecode**, que es ejecutado por la **máquina virtual de Java (JVM)**. Esto permite que el mismo programa funcione en diferentes sistemas operativos sin recompilar.

---

## 11. ¿Qué es new? ¿Qué es un constructor?

### Respuesta

La palabra clave **new** reserva memoria para un objeto en el heap y llama automáticamente a su constructor. Sin ella no se crea la instancia real.

Un **constructor** es un método especial que se ejecuta al crear el objeto y se utiliza para inicializar sus atributos.

```java
class Empleado {
    String dni, nombre, apellidos;

    Empleado(String d, String n, String a) {
        dni = d;
        nombre = n;
        apellidos = a;
    }
}
```

---

## 12. ¿Qué es this?

### Respuesta

La referencia **this** apunta al objeto actual que está ejecutando el método. Permite diferenciar los atributos del objeto de los parámetros del método cuando tienen el mismo nombre.

Aunque el nombre puede variar en otros lenguajes, el concepto de referirse al objeto actual es común en la mayoría de ellos.

```java
void set(double x, double y) {
    this.x = x;
    this.y = y;
}
```

---

## 13. Método distanciaA

### Respuesta

```java
double distanciaA(Punto p) {
    double dx = x - p.x;
    double dy = y - p.y;
    return Math.sqrt(dx*dx + dy*dy);
}
```

---

## 14. Paso de parámetros

### Respuesta

En Java, los objetos se pasan por **copia de la referencia**, por lo que modificar sus atributos dentro del método afecta al objeto original.

Sin embargo, los tipos primitivos como `int` se pasan por copia del valor, por lo que los cambios realizados dentro del método no se reflejan fuera.

---

## 15. toString()

### Respuesta

El método `toString()` devuelve una representación textual del objeto. Se utiliza automáticamente cuando se imprime el objeto con `System.out.println`.

```java
public String toString() {
    return "(" + x + ", " + y + ")";
}
```

---

## 16. Clase vs struct

### Respuesta

Un `struct` en C agrupa únicamente datos, mientras que una clase agrupa datos y comportamiento. Además, las clases permiten encapsulación, visibilidad y otros mecanismos avanzados.

Por tanto, una clase puede considerarse una evolución del `struct`, añadiendo métodos y control de acceso.

---

## 17. Emulación con struct en C

### Respuesta

```c
typedef struct {
    double x;
    double y;
} Punto;

double distanciaOrigen(Punto *p) {
    return sqrt(p->x*p->x + p->y*p->y);
}
```

En este caso, el puntero `p` actúa como equivalente a `this`, ya que representa el objeto sobre el que se ejecuta la función.
