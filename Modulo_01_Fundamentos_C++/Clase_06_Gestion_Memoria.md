# Módulo 01: Fundamentos de C++ para Gráficos

## Clase 06: Gestión de Memoria

### 1. Introducción a la Gestión de Memoria

La gestión de memoria es un aspecto crítico en C++, especialmente en programación gráfica, donde el rendimiento y el uso eficiente de los recursos son fundamentales. A diferencia de lenguajes con recolectores de basura automáticos, en C++ el programador es responsable de asignar y liberar la memoria de forma explícita. Una gestión de memoria incorrecta puede llevar a fugas de memoria (memory leaks), accesos a memoria no válidos (segmentation faults) o corrupción de datos.

En esta clase, exploraremos cómo C++ maneja la memoria, los diferentes tipos de almacenamiento y las herramientas para gestionar la memoria de forma segura y eficiente.

### 2. Tipos de Almacenamiento de Memoria

En C++, las variables y los datos se almacenan en diferentes áreas de la memoria, cada una con sus propias características y ciclo de vida:

#### a. Memoria Estática (Static/Global Storage)

*   **Ubicación:** Segmento de datos del programa.
*   **Ciclo de Vida:** Existe durante toda la ejecución del programa. Se inicializa una vez antes de `main` y se destruye al finalizar el programa.
*   **Uso:** Variables globales, variables estáticas (dentro de funciones o clases).
*   **Ejemplo:**

    ```cpp
    #include <iostream>

    int globalVar = 10; // Variable global (almacenamiento estático)

    void func() {
        static int staticVar = 0; // Variable estática (almacenamiento estático)
        staticVar++;
        std::cout << "staticVar: " << staticVar << std::endl;
    }

    int main() {
        func(); // staticVar: 1
        func(); // staticVar: 2
        return 0;
    }
    ```

#### b. Memoria Automática (Stack Storage)

*   **Ubicación:** Pila de llamadas (stack).
*   **Ciclo de Vida:** Se crea cuando se entra en el ámbito donde se declara la variable (función, bloque de código) y se destruye automáticamente cuando se sale de ese ámbito.
*   **Uso:** Variables locales, parámetros de funciones.
*   **Ventajas:** Rápida asignación y liberación, gestión automática.
*   **Desventajas:** Tamaño limitado, no se puede devolver un puntero a una variable local después de que la función termina (porque la memoria se libera).
*   **Ejemplo:**

    ```cpp
    #include <iostream>

    void ejemploStack() {
        int a = 5; // 'a' se crea en el stack
        double b = 10.5; // 'b' se crea en el stack
        std::cout << "a: " << a << ", b: " << b << std::endl;
    } // 'a' y 'b' se destruyen al salir de la función

    int main() {
        ejemploStack();
        return 0;
    }
    ```

#### c. Memoria Dinámica (Heap/Free Store Storage)

*   **Ubicación:** Montón (heap).
*   **Ciclo de Vida:** El programador la asigna y libera explícitamente. Permanece asignada hasta que se libera o hasta que el programa termina.
*   **Uso:** Objetos cuyo tamaño no se conoce en tiempo de compilación, objetos que necesitan persistir más allá del ámbito de una función, estructuras de datos dinámicas (listas, árboles).
*   **Operadores:**
    *   `new`: Asigna memoria en el heap y devuelve un puntero a la memoria asignada.
    *   `delete`: Libera la memoria previamente asignada con `new`.
    *   `new[]`: Asigna un array de objetos en el heap.
    *   `delete[]`: Libera un array de objetos asignado con `new[]`.
*   **Ventajas:** Flexibilidad, tamaño ilimitado (limitado por la memoria disponible del sistema).
*   **Desventajas:** Gestión manual, riesgo de fugas de memoria si no se libera, riesgo de accesos a memoria no válidos (dangling pointers, double free).
*   **Ejemplo:**

    ```cpp
    #include <iostream>

    int main() {
        int *ptr = new int; // Asigna memoria para un entero en el heap
        *ptr = 100;
        std::cout << "Valor en heap: " << *ptr << std::endl;
        delete ptr; // Libera la memoria
        ptr = nullptr; // Buena práctica: evitar dangling pointers

        int *arr = new int[5]; // Asigna memoria para un array de 5 enteros
        for (int i = 0; i < 5; ++i) {
            arr[i] = i * 10;
        }
        std::cout << "Array en heap: " << arr[2] << std::endl;
        delete[] arr; // Libera el array
        arr = nullptr;

        return 0;
    }
    ```

### 3. Problemas Comunes de Gestión de Memoria

*   **Fugas de Memoria (Memory Leaks):** Ocurren cuando la memoria asignada dinámicamente no se libera, lo que lleva a un consumo creciente de memoria y, eventualmente, a la inestabilidad del programa o del sistema. Siempre que uses `new`, debes usar `delete`.
*   **Punteros Colgantes (Dangling Pointers):** Un puntero que apunta a una dirección de memoria que ya ha sido liberada. Acceder a un puntero colgante resulta en un comportamiento indefinido.
*   **Doble Liberación (Double Free):** Intentar liberar la misma memoria dos veces. Esto también conduce a un comportamiento indefinido y puede corromper el heap.
*   **Acceso a Memoria No Válida:** Intentar leer o escribir en una dirección de memoria que no ha sido asignada o que no pertenece al programa.

### 4. Punteros Inteligentes (Smart Pointers)

Para mitigar los problemas de la gestión manual de memoria, C++11 introdujo los punteros inteligentes. Estos son objetos que actúan como punteros pero gestionan automáticamente la memoria a la que apuntan, liberándola cuando ya no es necesaria.

#### a. `std::unique_ptr`

*   **Propiedad:** Exclusiva. Solo un `unique_ptr` puede poseer un recurso en un momento dado. No se puede copiar, solo se puede mover.
*   **Uso:** Cuando un objeto tiene un único propietario y su vida útil está ligada al ámbito del puntero.
*   **Ejemplo:**

    ```cpp
    #include <iostream>
    #include <memory> // Para unique_ptr

    class Recurso {
    public:
        Recurso() { std::cout << "Recurso creado" << std::endl; }
        ~Recurso() { std::cout << "Recurso destruido" << std::endl; }
        void hacerAlgo() { std::cout << "Haciendo algo con el recurso" << std::endl; }
    };

    int main() {
        std::unique_ptr<Recurso> ptr1(new Recurso()); // O mejor: std::make_unique<Recurso>();
        ptr1->hacerAlgo();

        std::unique_ptr<Recurso> ptr2 = std::move(ptr1); // Mueve la propiedad
        // ptr1 ahora es nullptr
        ptr2->hacerAlgo();

        // Cuando ptr2 sale de ámbito, el recurso se destruye automáticamente
        return 0;
    }
    ```

#### b. `std::shared_ptr`

*   **Propiedad:** Compartida. Múltiples `shared_ptr` pueden poseer el mismo recurso. Utiliza un contador de referencias para saber cuándo liberar la memoria.
*   **Uso:** Cuando varios objetos necesitan compartir la propiedad de un recurso.
*   **Ejemplo:**

    ```cpp
    #include <iostream>
    #include <memory> // Para shared_ptr

    class Recurso {
    public:
        Recurso() { std::cout << "Recurso creado" << std::endl; }
        ~Recurso() { std::cout << "Recurso destruido" << std::endl; }
        void hacerAlgo() { std::cout << "Haciendo algo con el recurso" << std::endl; }
    };

    int main() {
        std::shared_ptr<Recurso> ptr1 = std::make_shared<Recurso>();
        std::cout << "Contador de referencias: " << ptr1.use_count() << std::endl; // 1

        std::shared_ptr<Recurso> ptr2 = ptr1; // Copia la propiedad
        std::cout << "Contador de referencias: " << ptr1.use_count() << std::endl; // 2

        std::shared_ptr<Recurso> ptr3 = ptr1;
        std::cout << "Contador de referencias: " << ptr1.use_count() << std::endl; // 3

        // Cuando el último shared_ptr que apunta al recurso sale de ámbito, el recurso se destruye
        return 0;
    }
    ```

#### c. `std::weak_ptr`

*   **Propiedad:** No posee el recurso. Se utiliza junto con `shared_ptr` para romper ciclos de referencia y evitar fugas de memoria en estructuras de datos complejas.
*   **Uso:** Para observar un recurso gestionado por `shared_ptr` sin incrementar el contador de referencias.
*   **Ejemplo:**

    ```cpp
    #include <iostream>
    #include <memory>

    class B;

    class A {
    public:
        std::shared_ptr<B> b_ptr;
        A() { std::cout << "A creado" << std::endl; }
        ~A() { std::cout << "A destruido" << std::endl; }
    };

    class B {
    public:
        std::weak_ptr<A> a_ptr; // weak_ptr para evitar ciclo de referencia
        B() { std::cout << "B creado" << std::endl; }
        ~B() { std::cout << "B destruido" << std::endl; }
    };

    int main() {
        std::shared_ptr<A> a = std::make_shared<A>();
        std::shared_ptr<B> b = std::make_shared<B>();

        a->b_ptr = b;
        b->a_ptr = a; // Si fuera shared_ptr, habría un ciclo y no se destruirían

        // Los objetos se destruyen correctamente al salir de ámbito
        return 0;
    }
    ```

### 5. Asignación de Memoria en Gráficos

En programación gráfica, la gestión de memoria es aún más crítica debido a la gran cantidad de datos (mallas, texturas, shaders) que se manejan. Se utilizan técnicas avanzadas como:

*   **Pools de Memoria:** Pre-asignar grandes bloques de memoria y gestionarlos manualmente para evitar la fragmentación y reducir la sobrecarga de `new`/`delete`.
*   **Asignadores Personalizados:** Implementar asignadores de memoria específicos para tipos de datos o patrones de uso particulares.
*   **Gestión de Recursos de GPU:** La memoria de la GPU se gestiona de forma diferente, a menudo a través de APIs gráficas (OpenGL, DirectX, Vulkan) que requieren asignación y liberación explícita de búferes y texturas.

### Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la principal diferencia entre la memoria stack y la memoria heap?
    **Respuesta:** La memoria stack es de asignación automática y se gestiona por el compilador, con un ciclo de vida ligado al ámbito de la función. Es rápida pero de tamaño limitado. La memoria heap es de asignación dinámica, gestionada manualmente por el programador, con un ciclo de vida que persiste hasta que se libera explícitamente. Es más flexible pero propensa a errores.

2.  **Pregunta:** ¿Qué es una fuga de memoria y cómo se puede prevenir en C++?
    **Respuesta:** Una fuga de memoria ocurre cuando la memoria asignada dinámicamente (`new`) no se libera (`delete`), lo que lleva a un consumo excesivo de memoria. Se previene asegurándose de que cada `new` tenga un `delete` correspondiente, o mejor aún, utilizando punteros inteligentes (`std::unique_ptr`, `std::shared_ptr`).

3.  **Pregunta:** Explica la diferencia entre `std::unique_ptr` y `std::shared_ptr`.
    **Respuesta:** `std::unique_ptr` garantiza la propiedad exclusiva de un recurso; no se puede copiar, solo mover. `std::shared_ptr` permite la propiedad compartida de un recurso; múltiples `shared_ptr` pueden apuntar al mismo objeto, y el recurso se libera cuando el último `shared_ptr` deja de apuntar a él (el contador de referencias llega a cero).

4.  **Pregunta:** ¿Cuándo usarías `std::weak_ptr`?
    **Respuesta:** `std::weak_ptr` se usa para observar un recurso gestionado por `std::shared_ptr` sin incrementar el contador de referencias. Es útil para romper ciclos de referencia entre objetos que se apuntan mutuamente con `shared_ptr`, evitando así fugas de memoria.

5.  **Pregunta:** ¿Qué son los "dangling pointers" y cómo se evitan?
    **Respuesta:** Un "dangling pointer" es un puntero que apunta a una dirección de memoria que ya ha sido liberada. Se evitan estableciendo el puntero a `nullptr` inmediatamente después de liberar la memoria a la que apuntaba, y utilizando punteros inteligentes que gestionan automáticamente la vida útil de la memoria.

### Ejercicios

1.  **Ejercicio 1:** Escribe un programa que asigne dinámicamente un entero en el heap, le asigne un valor, lo imprima y luego libere la memoria. Asegúrate de establecer el puntero a `nullptr` después de liberar.

2.  **Ejercicio 2:** Crea una función que asigne dinámicamente un array de 10 `double`s, los inicialice con valores aleatorios, los imprima y luego libere la memoria del array. Llama a esta función desde `main`.

3.  **Ejercicio 3:** Modifica el Ejercicio 1 para usar `std::unique_ptr` en lugar de `new` y `delete` manuales. Observa cómo la memoria se libera automáticamente.

4.  **Ejercicio 4:** Crea una clase simple `Caja` con un constructor y un destructor que impriman mensajes cuando se crean y destruyen instancias. Luego, en `main`, crea un `std::unique_ptr<Caja>` y observa la salida.

5.  **Ejercicio 5:** Implementa un ejemplo donde dos `std::shared_ptr` compartan la propiedad de un objeto `Recurso` (similar al ejemplo de la clase). Imprime el contador de referencias en diferentes puntos para observar su comportamiento.

6.  **Ejercicio 6:** Diseña una pequeña jerarquía de clases (por ejemplo, `Forma` base, `Circulo` y `Cuadrado` derivadas). Utiliza `std::unique_ptr` para gestionar objetos de estas clases de forma polimórfica en un `std::vector<std::unique_ptr<Forma>>`.

7.  **Ejercicio 7:** Investiga y explica brevemente el concepto de "fragmentación de memoria" en el heap. ¿Cómo puede afectar al rendimiento de una aplicación gráfica?

8.  **Ejercicio 8:** Escribe un programa que simule una fuga de memoria creando objetos dinámicamente en un bucle sin liberarlos. Observa cómo el uso de memoria del programa aumenta (puedes usar el administrador de tareas de tu sistema operativo).

9.  **Ejercicio 9:** Explica con tus propias palabras por qué `std::make_unique` y `std::make_shared` son preferibles a usar `new` directamente con punteros inteligentes.

10. **Ejercicio 10:** (Desafío) Implementa un pequeño "pool de objetos" para una clase simple. El pool debe pre-asignar un número fijo de objetos y proporcionar métodos para "obtener" y "devolver" objetos del pool, en lugar de usar `new` y `delete` cada vez.

---

### Navegación

*   [Anterior: Clase 05 - Clases y Objetos (POO)](Clase_05_Clases_Objetos_POO.md)
*   [Siguiente: Módulo 02 - Introducción a la Programación Gráfica](..\Modulo_02_Introduccion_Programacion_Grafica\README.md)