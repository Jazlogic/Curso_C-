# Módulo 01: Fundamentos de C++ para Gráficos

## Clase 04: Funciones y Punteros

### 1. Funciones

Las funciones son bloques de código que realizan una tarea específica y pueden ser reutilizadas en diferentes partes de un programa. Organizar el código en funciones mejora la legibilidad, la modularidad y facilita el mantenimiento. En programación gráfica, las funciones son esenciales para tareas como dibujar objetos, aplicar transformaciones o manejar eventos.

**Sintaxis de una Función:**

```cpp
tipo_retorno nombre_funcion(tipo_parametro1 parametro1, tipo_parametro2 parametro2, ...) {
    // Cuerpo de la función
    // ...
    return valor_retorno; // Opcional, si el tipo_retorno no es void
}
```

*   **`tipo_retorno`**: El tipo de dato que la función devolverá. Si la función no devuelve ningún valor, se usa `void`.
*   **`nombre_funcion`**: Un identificador único para la función.
*   **`tipo_parametroX parametroX`**: Los parámetros son variables que la función recibe como entrada. Son opcionales.
*   **`return valor_retorno`**: La sentencia `return` se utiliza para devolver un valor desde la función. Debe coincidir con `tipo_retorno`.

**Ejemplo de Función Simple:**

```cpp
#include <iostream>

// Declaración de la función (prototipo)
int sumar(int a, int b);

int main() {
    int resultado = sumar(5, 3);
    std::cout << "La suma es: " << resultado << std::endl;
    return 0;
}

// Definición de la función
int sumar(int a, int b) {
    return a + b;
}
```

**Funciones `void`:**

Las funciones `void` no devuelven ningún valor.

```cpp
#include <iostream>

void saludar(std::string nombre) {
    std::cout << "Hola, " << nombre << "!" << std::endl;
}

int main() {
    saludar("Mundo");
    return 0;
}
```

**Paso de Parámetros:**

*   **Paso por Valor:** Se pasa una copia del valor del argumento a la función. Los cambios dentro de la función no afectan a la variable original.

    ```cpp
    void incrementarPorValor(int num) {
        num++; // Solo incrementa la copia local
    }
    // ...
    int x = 10;
    incrementarPorValor(x); // x sigue siendo 10
    ```

*   **Paso por Referencia:** Se pasa una referencia a la variable original. Los cambios dentro de la función afectan a la variable original.

    ```cpp
    void incrementarPorReferencia(int &num) {
        num++; // Incrementa la variable original
    }
    // ...
    int x = 10;
    incrementarPorReferencia(x); // x ahora es 11
    ```

### 2. Punteros

Un puntero es una variable que almacena la dirección de memoria de otra variable. Los punteros son una característica poderosa de C++ que permite la manipulación directa de la memoria, lo que es crucial para la programación de bajo nivel y la optimización en gráficos.

**Declaración de Punteros:**

```cpp
tipo_dato *nombre_puntero;
```

*   `*`: El operador de desreferencia o indirección. Se usa para declarar un puntero y para acceder al valor al que apunta el puntero.

**Operadores de Punteros:**

*   `&` (Operador de Dirección): Devuelve la dirección de memoria de una variable.
*   `*` (Operador de Desreferencia): Accede al valor almacenado en la dirección de memoria a la que apunta el puntero.

**Ejemplo de Punteros:**

```cpp
#include <iostream>

int main() {
    int valor = 10;
    int *puntero_a_valor; // Declara un puntero a un entero

    puntero_a_valor = &valor; // Asigna la dirección de 'valor' al puntero

    std::cout << "Valor de la variable: " << valor << std::endl; // 10
    std::cout << "Dirección de la variable: " << &valor << std::endl; // Dirección de memoria
    std::cout << "Valor del puntero (dirección): " << puntero_a_valor << std::endl; // Misma dirección
    std::cout << "Valor al que apunta el puntero: " << *puntero_a_valor << std::endl; // 10

    *puntero_a_valor = 20; // Cambia el valor a través del puntero
    std::cout << "Nuevo valor de la variable: " << valor << std::endl; // 20

    return 0;
}
```

**Punteros `nullptr`:**

Es una buena práctica inicializar los punteros a `nullptr` (o `NULL` en C++ antiguo) si no apuntan a ninguna dirección válida. Esto ayuda a evitar errores de acceso a memoria no válida.

```cpp
int *p = nullptr;
// ...
if (p != nullptr) {
    // Acceder a *p solo si no es nullptr
}
```

**Aritmética de Punteros:**

Los punteros pueden ser incrementados o decrementados. Cuando se incrementa un puntero, se mueve a la siguiente ubicación de memoria del tipo de dato al que apunta.

```cpp
int arr[] = {10, 20, 30};
int *ptr = arr; // ptr apunta al primer elemento (arr[0])

std::cout << *ptr << std::endl; // Imprime 10
ptr++; // ptr ahora apunta al segundo elemento (arr[1])
std::cout << *ptr << std::endl; // Imprime 20
```

**Punteros y Arrays:**

Los nombres de los arrays en C++ a menudo se comportan como punteros al primer elemento del array.

```cpp
int numeros[] = {1, 2, 3, 4, 5};
int *p = numeros; // p apunta a numeros[0]

std::cout << p[2] << std::endl; // Acceso como array: 3
std::cout << *(p + 2) << std::endl; // Acceso con aritmética de punteros: 3
```

### 3. Punteros a Funciones

Los punteros a funciones almacenan la dirección de una función y permiten llamar a esa función a través del puntero. Son útiles para implementar callbacks o estrategias de diseño.

**Sintaxis:**

```cpp
tipo_retorno (*nombre_puntero_funcion)(tipo_parametro1, tipo_parametro2, ...);
```

**Ejemplo:**

```cpp
#include <iostream>

int sumar(int a, int b) {
    return a + b;
}

int restar(int a, int b) {
    return a - b;
}

int main() {
    int (*operacion)(int, int); // Declara un puntero a función

    operacion = sumar; // Asigna la función sumar al puntero
    std::cout << "Suma: " << operacion(10, 5) << std::endl; // Llama a sumar

    operacion = restar; // Asigna la función restar al puntero
    std::cout << "Resta: " << operacion(10, 5) << std::endl; // Llama a restar

    return 0;
}
```

### Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la diferencia entre pasar un argumento a una función por valor y por referencia?
    **Respuesta:** Al pasar por valor, se envía una copia del argumento a la función, por lo que los cambios dentro de la función no afectan a la variable original. Al pasar por referencia, se envía una referencia a la variable original, permitiendo que la función modifique directamente la variable original.

2.  **Pregunta:** ¿Qué es un puntero y qué operadores se utilizan para trabajar con ellos?
    **Respuesta:** Un puntero es una variable que almacena la dirección de memoria de otra variable. Los operadores principales son `&` (operador de dirección, para obtener la dirección de una variable) y `*` (operador de desreferencia, para acceder al valor en la dirección a la que apunta el puntero).

3.  **Pregunta:** ¿Por qué es importante inicializar los punteros a `nullptr` si no apuntan a nada?
    **Respuesta:** Inicializar los punteros a `nullptr` ayuda a prevenir errores de acceso a memoria no válida (segmentation faults o access violations). Permite verificar si un puntero es válido antes de intentar desreferenciarlo.

4.  **Pregunta:** Si tienes un array `int arr[5];` y un puntero `int *p = arr;`, ¿cómo puedes acceder al tercer elemento del array usando el puntero y aritmética de punteros?
    **Respuesta:** Puedes acceder al tercer elemento (índice 2) usando `*(p + 2)`.

5.  **Pregunta:** ¿Para qué se utilizan los punteros a funciones?
    **Respuesta:** Los punteros a funciones se utilizan para almacenar la dirección de una función y poder llamarla a través del puntero. Son útiles para implementar callbacks, tablas de funciones o patrones de diseño como Strategy.

### Ejercicios

1.  **Ejercicio 1:** Escribe una función llamada `multiplicar` que tome dos enteros como parámetros y devuelva su producto. Llama a esta función desde `main` e imprime el resultado.

2.  **Ejercicio 2:** Crea una función `intercambiar` que tome dos enteros por referencia y los intercambie. Llama a esta función desde `main` y verifica que los valores se hayan intercambiado.

3.  **Ejercicio 3:** Declara una variable entera, un puntero a esa variable y un puntero a puntero a esa variable. Imprime el valor de la variable, su dirección, el valor del puntero, la dirección del puntero, el valor del pun puntero y la dirección del pun puntero.

    *   **Pista:** `int **pptr;`

4.  **Ejercicio 4:** Escribe una función que tome un puntero a un entero y duplique el valor al que apunta. Llama a esta función desde `main` y muestra el efecto.

5.  **Ejercicio 5:** Crea un array de 5 enteros. Declara un puntero al primer elemento del array. Utiliza aritmética de punteros para imprimir todos los elementos del array.

6.  **Ejercicio 6:** Escribe una función `imprimirArray` que tome un puntero a un entero y el tamaño del array como parámetros, y luego imprima todos los elementos del array. Llama a esta función con un array de ejemplo.

7.  **Ejercicio 7:** Declara un puntero a una función que no tome parámetros y no devuelva nada (`void (*ptr_func)();`). Asigna a este puntero una función simple que imprima un mensaje y luego llama a la función a través del puntero.

8.  **Ejercicio 8:** Crea una función `calcular` que tome dos enteros y un puntero a una función (que tome dos enteros y devuelva un entero) como parámetros. Dentro de `calcular`, llama a la función a través del puntero y devuelve el resultado. Usa `calcular` para realizar sumas y restas.

9.  **Ejercicio 9:** Investiga y explica brevemente el concepto de "memoria dinámica" en C++ y cómo se relaciona con los punteros. Menciona los operadores `new` y `delete`.

10. **Ejercicio 10:** Escribe un programa que declare un puntero a un `float`. Asigna memoria dinámicamente para un `float` usando `new`, asigna un valor a esa memoria a través del puntero, imprime el valor y luego libera la memoria usando `delete`.


---

### Navegación

*   [Anterior: Clase 03 - Estructuras de Control de Flujo](Clase_03_Estructuras_Control_Flujo.md)
*   [Siguiente: Clase 05 - Clases y Objetos (POO)](Clase_05_Clases_Objetos_POO.md)