# Módulo 01: Fundamentos de C++ para Gráficos

## Clase 05: Clases y Objetos (Programación Orientada a Objetos)

### 1. Introducción a la Programación Orientada a Objetos (POO)

La Programación Orientada a Objetos (POO) es un paradigma de programación que organiza el diseño del software en torno a datos u objetos, en lugar de funciones y lógica. Un objeto puede definirse como un campo de datos que tiene atributos y comportamiento únicos. La POO se centra en la creación de objetos que contienen tanto datos como funciones que operan sobre esos datos. En la programación gráfica, la POO es fundamental para representar elementos visuales como cámaras, luces, modelos 3D, texturas, etc., como objetos con sus propias propiedades y comportamientos.

**Conceptos Clave de la POO:**

*   **Clase:** Una plantilla o "plano" para crear objetos. Define las propiedades (atributos) y los comportamientos (métodos) que tendrán los objetos de ese tipo.
*   **Objeto:** Una instancia de una clase. Es una entidad real que existe en la memoria y tiene los atributos y comportamientos definidos por su clase.
*   **Encapsulamiento:** El principio de agrupar datos (atributos) y los métodos que operan sobre esos datos dentro de una única unidad (la clase), y ocultar los detalles internos de la implementación al mundo exterior. Esto se logra mediante modificadores de acceso (`public`, `private`, `protected`).
*   **Herencia:** Un mecanismo que permite a una clase (clase derivada o subclase) heredar propiedades y comportamientos de otra clase (clase base o superclase). Promueve la reutilización de código.
*   **Polimorfismo:** La capacidad de un objeto de tomar muchas formas. En C++, se logra principalmente a través de funciones virtuales y sobrecarga de operadores/funciones. Permite que objetos de diferentes clases sean tratados como objetos de una clase común.
*   **Abstracción:** El proceso de mostrar solo la información esencial y ocultar los detalles de implementación. Las clases abstractas y las interfaces son ejemplos de abstracción.

### 2. Clases y Objetos en C++

#### a. Definición de una Clase

Una clase se define usando la palabra clave `class`, seguida del nombre de la clase y un bloque de código que contiene sus miembros (atributos y métodos).

```cpp
class NombreClase {
public:
    // Miembros públicos (accesibles desde fuera de la clase)
    int atributoPublico;
    void metodoPublico();

private:
    // Miembros privados (accesibles solo desde dentro de la clase)
    int atributoPrivado;
    void metodoPrivado();

protected:
    // Miembros protegidos (accesibles desde la clase y sus clases derivadas)
    int atributoProtegido;
};
```

*   **`public`**: Los miembros declarados como `public` son accesibles desde cualquier parte del programa.
*   **`private`**: Los miembros declarados como `private` solo son accesibles desde dentro de la propia clase. Este es el nivel de acceso por defecto para los miembros de una clase si no se especifica nada.
*   **`protected`**: Los miembros declarados como `protected` son accesibles desde la propia clase y desde las clases que heredan de ella.

#### b. Creación de Objetos

Una vez que se define una clase, se pueden crear objetos (instancias) de esa clase.

```cpp
NombreClase miObjeto; // Creación de un objeto en la pila (stack)
NombreClase *punteroObjeto = new NombreClase(); // Creación de un objeto en el heap (memoria dinámica)
```

#### c. Atributos (Miembros de Datos)

Los atributos son variables que pertenecen a una clase y describen las propiedades de los objetos de esa clase.

#### d. Métodos (Funciones Miembro)

Los métodos son funciones que pertenecen a una clase y definen el comportamiento de los objetos de esa clase.

**Ejemplo de Clase Simple:**

```cpp
#include <iostream>
#include <string>

class Coche {
public:
    // Atributos públicos
    std::string marca;
    std::string modelo;
    int anio;

    // Método público
    void mostrarInformacion() {
        std::cout << "Marca: " << marca << std::endl;
        std::cout << "Modelo: " << modelo << std::endl;
        std::cout << "Año: " << anio << std::endl;
    }
};

int main() {
    // Crear un objeto de la clase Coche
    Coche miCoche;

    // Asignar valores a los atributos
    miCoche.marca = "Toyota";
    miCoche.modelo = "Corolla";
    miCoche.anio = 2020;

    // Llamar a un método del objeto
    miCoche.mostrarInformacion();

    return 0;
}
```

### 3. Constructores y Destructores

#### a. Constructores

Un constructor es un método especial de una clase que se llama automáticamente cuando se crea un objeto de esa clase. Se utiliza para inicializar los atributos del objeto.

*   Tiene el mismo nombre que la clase.
*   No tiene tipo de retorno (ni siquiera `void`).
*   Puede tener parámetros.

**Ejemplo de Constructor:**

```cpp
#include <iostream>
#include <string>

class Coche {
public:
    std::string marca;
    std::string modelo;
    int anio;

    // Constructor por defecto
    Coche() {
        marca = "Desconocida";
        modelo = "Desconocido";
        anio = 0;
        std::cout << "Constructor por defecto llamado." << std::endl;
    }

    // Constructor con parámetros
    Coche(std::string m, std::string mod, int a) {
        marca = m;
        modelo = mod;
        anio = a;
        std::cout << "Constructor con parámetros llamado." << std::endl;
    }

    void mostrarInformacion() {
        std::cout << "Marca: " << marca << ", Modelo: " << modelo << ", Año: " << anio << std::endl;
    }
};

int main() {
    Coche coche1; // Llama al constructor por defecto
    coche1.mostrarInformacion();

    Coche coche2("Honda", "Civic", 2022); // Llama al constructor con parámetros
    coche2.mostrarInformacion();

    return 0;
}
```

#### b. Destructores

Un destructor es un método especial de una clase que se llama automáticamente cuando un objeto de esa clase es destruido (cuando sale de su ámbito o se libera explícitamente con `delete`). Se utiliza para liberar recursos que el objeto haya adquirido (como memoria dinámica).

*   Tiene el mismo nombre que la clase, precedido por una tilde (`~`).
*   No tiene tipo de retorno.
*   No puede tener parámetros.
*   Solo puede haber un destructor por clase.

**Ejemplo de Destructor:**

```cpp
#include <iostream>

class Recurso {
public:
    Recurso() {
        std::cout << "Recurso adquirido." << std::endl;
    }

    ~Recurso() {
        std::cout << "Recurso liberado." << std::endl;
    }
};

int main() {
    Recurso r1; // Se crea el objeto, se llama al constructor
    {
        Recurso r2; // Se crea otro objeto, se llama al constructor
    } // r2 sale de ámbito, se llama a su destructor
    std::cout << "Fin de main." << std::endl;
    return 0;
} // r1 sale de ámbito, se llama a su destructor
```

### 4. Encapsulamiento: Getters y Setters

Para implementar el encapsulamiento, los atributos de una clase suelen declararse como `private` o `protected`. Para permitir el acceso controlado a estos atributos desde fuera de la clase, se utilizan métodos públicos especiales:

*   **Getters (métodos de acceso):** Permiten leer el valor de un atributo.
*   **Setters (métodos de modificación):** Permiten cambiar el valor de un atributo, a menudo con validación.

**Ejemplo de Getters y Setters:**

```cpp
#include <iostream>
#include <string>

class Persona {
private:
    std::string nombre;
    int edad;

public:
    // Constructor
    Persona(std::string n, int e) {
        nombre = n;
        setEdad(e); // Usar el setter para validar la edad
    }

    // Getter para nombre
    std::string getNombre() {
        return nombre;
    }

    // Setter para edad con validación
    void setEdad(int e) {
        if (e >= 0 && e <= 120) {
            edad = e;
        } else {
            std::cout << "Edad inválida. Se establecerá en 0." << std::endl;
            edad = 0;
        }
    }

    // Getter para edad
    int getEdad() {
        return edad;
    }

    void mostrarInfo() {
        std::cout << "Nombre: " << nombre << ", Edad: " << edad << std::endl;
    }
};

int main() {
    Persona p1("Ana", 30);
    p1.mostrarInfo();

    p1.setEdad(150); // Intentar establecer una edad inválida
    p1.mostrarInfo();

    std::cout << "La edad de Ana es: " << p1.getEdad() << std::endl;

    return 0;
}
```

### Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la diferencia fundamental entre una clase y un objeto?
    **Respuesta:** Una clase es una plantilla o plano que define la estructura y el comportamiento. Un objeto es una instancia concreta de esa clase, una entidad real creada a partir de la plantilla.

2.  **Pregunta:** ¿Qué es el encapsulamiento y cómo se logra en C++?
    **Respuesta:** El encapsulamiento es el principio de agrupar datos y los métodos que operan sobre ellos en una única unidad (clase) y ocultar los detalles internos. Se logra en C++ utilizando modificadores de acceso (`private`, `protected`) para los atributos y proporcionando métodos públicos (getters y setters) para un acceso controlado.

3.  **Pregunta:** ¿Cuándo se llama a un constructor y a un destructor?
    **Respuesta:** Un constructor se llama automáticamente cuando se crea un objeto de una clase para inicializar sus atributos. Un destructor se llama automáticamente cuando un objeto es destruido (sale de su ámbito o se libera explícitamente) para liberar los recursos que haya adquirido.

4.  **Pregunta:** ¿Qué es un método `public` y uno `private` en una clase?
    **Respuesta:** Un método `public` es accesible desde cualquier parte del programa, permitiendo la interacción con el objeto. Un método `private` solo es accesible desde dentro de la propia clase, utilizado para operaciones internas que no necesitan ser expuestas al exterior.

5.  **Pregunta:** ¿Por qué es una buena práctica usar getters y setters en lugar de acceder directamente a los atributos públicos de una clase?
    **Respuesta:** Usar getters y setters promueve el encapsulamiento y permite un control más fino sobre cómo se accede y modifica el estado interno de un objeto. Permite añadir lógica de validación, formateo o procesamiento antes de que un valor sea asignado o devuelto, manteniendo la integridad de los datos.

### Ejercicios

1.  **Ejercicio 1:** Define una clase `Punto2D` con atributos `x` e `y` (ambos `double`). Incluye un constructor que inicialice `x` e `y`, y un método `mostrarCoordenadas` que imprima las coordenadas del punto.

2.  **Ejercicio 2:** Modifica la clase `Punto2D` del ejercicio anterior para que `x` e `y` sean `private`. Añade métodos `get` y `set` para ambos atributos. Asegúrate de que los setters validen que las coordenadas no sean negativas.

3.  **Ejercicio 3:** Crea una clase `Rectangulo` con atributos `ancho` y `alto` (ambos `double`). Incluye un constructor, un método `calcularArea()` y un método `calcularPerimetro()`. Crea un objeto `Rectangulo` y muestra su área y perímetro.

4.  **Ejercicio 4:** Diseña una clase `Circulo` con un atributo `radio` (double). Implementa un constructor, un método `calcularArea()` y un método `calcularCircunferencia()`. Utiliza `const double PI = 3.14159;` dentro de la clase o como una constante global.

5.  **Ejercicio 5:** Crea una clase `CuentaBancaria` con atributos `numeroCuenta` (string) y `saldo` (double). Implementa un constructor, un método `depositar(double cantidad)` y un método `retirar(double cantidad)`. Asegúrate de que no se pueda retirar más dinero del que hay en la cuenta.

6.  **Ejercicio 6:** Añade un destructor a la clase `CuentaBancaria` del ejercicio anterior que imprima un mensaje cuando una cuenta es cerrada (el objeto es destruido).

7.  **Ejercicio 7:** Define una clase `Vector3D` con atributos `x`, `y`, `z` (todos `float`). Incluye un constructor. Añade un método `longitud()` que calcule la magnitud del vector (raíz cuadrada de `x*x + y*y + z*z`).

8.  **Ejercicio 8:** Crea una clase `Material` con atributos `colorR`, `colorG`, `colorB` (todos `float` entre 0.0 y 1.0). Implementa un constructor que inicialice estos colores y un método `aplicarMaterial()` que imprima los valores de color. Asegúrate de que los setters validen el rango de los colores.

9.  **Ejercicio 9:** Investiga y explica brevemente el concepto de "sobrecarga de constructores" en C++. Proporciona un ejemplo de una clase con múltiples constructores.

10. **Ejercicio 10:** Diseña una clase `Camara` para un entorno gráfico. Piensa en qué atributos (posición, dirección, etc.) y métodos (mover, rotar, etc.) podría tener. Implementa un constructor y al menos dos métodos. No necesitas implementar la lógica gráfica real, solo la estructura de la clase.

---

### Navegación

*   [Anterior: Clase 04 - Funciones y Punteros](Clase_04_Funciones_Punteros.md)
*   [Siguiente: Clase 06 - Gestión de Memoria](Clase_06_Gestion_Memoria.md)