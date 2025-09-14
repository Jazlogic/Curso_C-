# Módulo 01: Fundamentos de C++ para Gráficos

## Clase 01: Introducción a C++ y su Entorno de Desarrollo

### 1. ¿Qué es C++?

C++ es un lenguaje de programación de propósito general creado por Bjarne Stroustrup como una extensión del lenguaje C. Es un lenguaje compilado, lo que significa que el código fuente se traduce directamente a código máquina, lo que lo hace muy rápido y eficiente. C++ es ampliamente utilizado en el desarrollo de sistemas operativos, juegos, aplicaciones de alto rendimiento, y por supuesto, programación gráfica.

**Características Clave:**

*   **Orientado a Objetos (POO):** Soporta clases, objetos, herencia, polimorfismo y encapsulamiento.
*   **Rendimiento:** Ofrece un control de bajo nivel sobre el hardware, lo que permite optimizar el rendimiento.
*   **Compatibilidad con C:** Puede usar bibliotecas y código C.
*   **Gestión de Memoria:** Permite la gestión manual de la memoria (punteros) y también ofrece características de gestión automática (RAII).

### 2. ¿Por qué C++ para Programación Gráfica?

C++ es la elección preferida para la programación gráfica por varias razones:

*   **Rendimiento:** Los gráficos requieren un procesamiento intensivo. C++ ofrece la velocidad necesaria para renderizar escenas complejas en tiempo real.
*   **Control de Hardware:** Permite interactuar directamente con la GPU a través de APIs como OpenGL o DirectX.
*   **Bibliotecas Existentes:** Gran cantidad de bibliotecas y frameworks gráficos están escritos en C++ (ej. OpenGL, DirectX, Vulkan, SFML, SDL, Unreal Engine, Unity).

### 3. Entorno de Desarrollo (IDE)

Un Entorno de Desarrollo Integrado (IDE) es un software que proporciona facilidades integradas para el desarrollo de software. Incluye un editor de código, un compilador, un depurador y otras herramientas.

**IDEs Populares para C++:**

*   **Visual Studio (Windows):** Un IDE muy completo y potente, especialmente para desarrollo en Windows.
*   **Code::Blocks (Multiplataforma):** Ligero y de código abierto.
*   **CLion (Multiplataforma):** Un IDE inteligente de JetBrains.
*   **VS Code (Multiplataforma):** Un editor de código con muchas extensiones que lo convierten en un IDE.

**Componentes Clave:**

*   **Editor de Código:** Donde escribes tu código.
*   **Compilador:** Traduce tu código C++ a código máquina. Ejemplos: GCC (GNU Compiler Collection), Clang, MSVC.
*   **Depurador:** Ayuda a encontrar y corregir errores en tu código.

### 4. Primer Programa en C++: "Hola Mundo"

Vamos a escribir nuestro primer programa en C++.

```cpp
#include <iostream> // Incluye la biblioteca iostream para entrada/salida

int main() { // Función principal donde comienza la ejecución del programa
    std::cout << "Hola Mundo!" << std::endl; // Imprime "Hola Mundo!" en la consola
    return 0; // Indica que el programa finalizó correctamente
}
```

**Explicación del Código:**

*   `#include <iostream>`: Esta línea es una directiva de preprocesador que le dice al compilador que incluya la biblioteca `iostream`. Esta biblioteca nos proporciona funcionalidades para realizar operaciones de entrada y salida, como imprimir texto en la consola.
*   `int main() { ... }`: Esta es la función principal de cualquier programa en C++. La ejecución del programa siempre comienza aquí. `int` indica que la función devuelve un valor entero (generalmente 0 para indicar éxito) y `main` es el nombre de la función.
*   `std::cout`: Es un objeto de la biblioteca `iostream` que se utiliza para imprimir datos en la consola (salida estándar).
*   `<<`: Es el operador de inserción, que se utiliza para enviar datos a `std::cout`.
*   `"Hola Mundo!"`: Es la cadena de texto que queremos imprimir.
*   `std::endl`: Es un manipulador que inserta un salto de línea y vacía el búfer de salida, asegurando que el texto se muestre inmediatamente en la consola.
*   `return 0;`: Esta línea indica que la función `main` ha terminado su ejecución con éxito. Un valor de retorno de 0 es una convención estándar para indicar que no hubo errores.

### 5. Compilación y Ejecución

Para compilar y ejecutar el programa "Hola Mundo", puedes seguir estos pasos (usando g++ como compilador):

1.  **Guarda el código:** Guarda el código anterior en un archivo llamado `hola_mundo.cpp`.
2.  **Abre una terminal/línea de comandos:** Navega hasta el directorio donde guardaste el archivo.
3.  **Compila:** Ejecuta el siguiente comando:
    ```bash
g++ hola_mundo.cpp -o hola_mundo
    ```
    *   `g++`: Es el comando para invocar el compilador GCC.
    *   `hola_mundo.cpp`: Es el archivo de código fuente que queremos compilar.
    *   `-o hola_mundo`: Es una opción que especifica el nombre del archivo ejecutable de salida. Si no se especifica, se creará un archivo `a.out` (en Linux/macOS) o `a.exe` (en Windows).
4.  **Ejecuta:** Una vez compilado, ejecuta el programa:
    ```bash
./hola_mundo  # En Linux/macOS
hola_mundo.exe # En Windows
    ```
    Esto imprimirá "Hola Mundo!" en tu consola.

### Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la principal ventaja de C++ en comparación con lenguajes interpretados como Python para la programación gráfica?
    **Respuesta:** La principal ventaja es el rendimiento. C++ es un lenguaje compilado que se traduce directamente a código máquina, lo que resulta en una ejecución mucho más rápida, crucial para el procesamiento intensivo de gráficos en tiempo real.

2.  **Pregunta:** ¿Qué es un IDE y cuáles son sus componentes principales?
    **Respuesta:** Un IDE (Entorno de Desarrollo Integrado) es un software que proporciona un conjunto de herramientas para el desarrollo de software. Sus componentes principales son un editor de código, un compilador y un depurador.

3.  **Pregunta:** ¿Qué hace la directiva `#include <iostream>` en un programa C++?
    **Respuesta:** Incluye la biblioteca `iostream`, que proporciona funcionalidades para operaciones de entrada y salida, como imprimir texto en la consola (`std::cout`).

4.  **Pregunta:** ¿Cuál es el propósito de `return 0;` en la función `main`?
    **Respuesta:** Indica que el programa ha finalizado su ejecución con éxito. Un valor de retorno de 0 es una convención estándar para señalar que no hubo errores.

5.  **Pregunta:** Si no especificas `-o` al compilar con `g++`, ¿cómo se llamará el archivo ejecutable por defecto en Windows?
    **Respuesta:** Se llamará `a.exe`.

### Ejercicios

1.  **Ejercicio 1:** Modifica el programa "Hola Mundo" para que imprima tu nombre en lugar de "Hola Mundo!".

    *   **Pista:** Cambia la cadena de texto dentro de las comillas.

2.  **Ejercicio 2:** Escribe un programa que imprima dos líneas de texto diferentes en la consola. Cada línea debe estar en una línea separada.

    *   **Pista:** Usa `std::endl` o `\n` para los saltos de línea.

3.  **Ejercicio 3:** Investiga y explica brevemente qué es un "preprocesador" en C++ y qué otras directivas de preprocesador conoces además de `#include`.

    *   **Pista:** Busca en la documentación de C++ o tutoriales en línea.

4.  **Ejercicio 4:** Escribe un programa que imprima un pequeño patrón de asteriscos, como un cuadrado o un triángulo.

    *   **Pista:** Puedes usar múltiples `std::cout` o una sola línea con saltos de línea.

5.  **Ejercicio 5:** Compila y ejecuta tu programa "Hola Mundo" usando un IDE de tu elección (Visual Studio, Code::Blocks, CLion, VS Code, etc.). Documenta los pasos que seguiste.

    *   **Pista:** Cada IDE tiene su propia forma de crear proyectos y compilar. Busca tutoriales específicos para tu IDE.

6.  **Ejercicio 6:** ¿Qué sucede si eliminas la línea `return 0;` de la función `main`? Compila y ejecuta el programa para ver si hay algún cambio en el comportamiento o si el compilador emite alguna advertencia.

    *   **Pista:** En C++, si `main` no devuelve explícitamente un valor, se asume `return 0;` por defecto. Sin embargo, es buena práctica incluirlo.

7.  **Ejercicio 7:** Explica la diferencia entre `std::endl` y `\n` al imprimir un salto de línea en C++.

    *   **Pista:** Uno de ellos también vacía el búfer de salida.

8.  **Ejercicio 8:** Escribe un programa que imprima un mensaje de bienvenida y luego pida al usuario que presione Enter para continuar. (No necesitas leer la entrada del usuario todavía, solo imprimir el mensaje).

    *   **Pista:** Puedes usar `std::cout` para el mensaje.

9.  **Ejercicio 9:** Investiga qué es un "compilador" y un "depurador" en el contexto de la programación. Explica brevemente su función.

    *   **Pista:** Piensa en el proceso de transformar el código y encontrar errores.

10. **Ejercicio 10:** Crea un nuevo archivo `.cpp` en tu entorno de desarrollo y escribe un programa que imprima una cita famosa de tu elección. Compílalo y ejecútalo.

    *   **Pista:** Asegúrate de que la cita esté entre comillas dobles.

---

### Navegación

*   [Siguiente: Clase 02 - Tipos de Datos, Variables y Operadores](Clase_02_Tipos_Datos_Variables_Operadores.md)