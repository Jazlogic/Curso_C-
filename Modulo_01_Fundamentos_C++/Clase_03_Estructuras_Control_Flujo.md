# Módulo 01: Fundamentos de C++ para Gráficos

## Clase 03: Estructuras de Control de Flujo

### 1. Introducción a las Estructuras de Control de Flujo

Las estructuras de control de flujo son fundamentales en cualquier lenguaje de programación, incluyendo C++. Permiten controlar el orden en que se ejecutan las instrucciones de un programa, lo que es crucial para tomar decisiones, repetir acciones y manejar diferentes escenarios. En la programación gráfica, estas estructuras son esenciales para, por ejemplo, decidir qué objetos renderizar, cómo reaccionar a la entrada del usuario o animar elementos en pantalla.

Existen dos tipos principales de estructuras de control de flujo:

*   **Estructuras de Decisión (Condicionales):** Permiten ejecutar un bloque de código si se cumple una determinada condición.
*   **Estructuras de Repetición (Bucles):** Permiten ejecutar un bloque de código varias veces.

### 2. Estructuras de Decisión (Condicionales)

#### a. `if`, `else if`, `else`

La sentencia `if` se utiliza para ejecutar un bloque de código solo si una condición especificada es verdadera. Puedes extenderla con `else if` para probar múltiples condiciones y `else` para ejecutar un bloque de código si ninguna de las condiciones anteriores es verdadera.

**Sintaxis:**

```cpp
if (condicion) {
    // Código a ejecutar si la condicion es verdadera
} else if (otra_condicion) {
    // Código a ejecutar si otra_condicion es verdadera
} else {
    // Código a ejecutar si ninguna de las condiciones anteriores es verdadera
}
```

**Ejemplo:**

```cpp
#include <iostream>

int main() {
    int puntuacion = 75;

    if (puntuacion >= 90) {
        std::cout << "Excelente!" << std::endl;
    } else if (puntuacion >= 70) {
        std::cout << "Buen trabajo." << std::endl;
    } else {
        std::cout << "Necesitas mejorar." << std::endl;
    }
    return 0;
}
```

#### b. `switch`

La sentencia `switch` se utiliza para seleccionar uno de muchos bloques de código a ejecutar. Es útil cuando tienes una única expresión que quieres comparar con múltiples valores posibles.

**Sintaxis:**

```cpp
switch (expresion) {
    case valor1:
        // Código a ejecutar si expresion == valor1
        break; // Importante: sale del switch
    case valor2:
        // Código a ejecutar si expresion == valor2
        break;
    default:
        // Código a ejecutar si expresion no coincide con ningún caso
        break;
}
```

**Ejemplo:**

```cpp
#include <iostream>

int main() {
    char opcion = 'B';

    switch (opcion) {
        case 'A':
            std::cout << "Seleccionaste la opción A." << std::endl;
            break;
        case 'B':
            std::cout << "Seleccionaste la opción B." << std::endl;
            break;
        case 'C':
            std::cout << "Seleccionaste la opción C." << std::endl;
            break;
        default:
            std::cout << "Opción inválida." << std::endl;
            break;
    }
    return 0;
}
```

### 3. Estructuras de Repetición (Bucles)

#### a. `for`

El bucle `for` se utiliza cuando sabes de antemano cuántas veces quieres repetir un bloque de código. Es ideal para iterar sobre rangos o colecciones.

**Sintaxis:**

```cpp
for (inicializacion; condicion; actualizacion) {
    // Código a ejecutar en cada iteración
}
```

*   `inicializacion`: Se ejecuta una vez al principio del bucle.
*   `condicion`: Se evalúa antes de cada iteración. Si es verdadera, el bucle continúa; si es falsa, el bucle termina.
*   `actualizacion`: Se ejecuta después de cada iteración.

**Ejemplo:**

```cpp
#include <iostream>

int main() {
    for (int i = 0; i < 5; ++i) {
        std::cout << "Iteración: " << i << std::endl;
    }
    return 0;
}
```

#### b. `while`

El bucle `while` se utiliza cuando quieres repetir un bloque de código mientras una condición sea verdadera. El número de iteraciones no se conoce de antemano.

**Sintaxis:**

```cpp
while (condicion) {
    // Código a ejecutar mientras la condicion sea verdadera
}
```

**Ejemplo:**

```cpp
#include <iostream>

int main() {
    int contador = 0;
    while (contador < 3) {
        std::cout << "Contador: " << contador << std::endl;
        contador++;
    }
    return 0;
}
```

#### c. `do-while`

El bucle `do-while` es similar al bucle `while`, pero garantiza que el bloque de código se ejecute al menos una vez, ya que la condición se evalúa al final de cada iteración.

**Sintaxis:**

```cpp
do {
    // Código a ejecutar al menos una vez
} while (condicion);
```

**Ejemplo:**

```cpp
#include <iostream>

int main() {
    int numero;
    do {
        std::cout << "Introduce un número positivo: ";
        std::cin >> numero;
    } while (numero <= 0);
    std::cout << "Número introducido: " << numero << std::endl;
    return 0;
}
```

### 4. Sentencias de Salto (`break` y `continue`)

*   **`break`**: Se utiliza para salir inmediatamente de un bucle (`for`, `while`, `do-while`) o de una sentencia `switch`.

    **Ejemplo:**
    ```cpp
    #include <iostream>

    int main() {
        for (int i = 0; i < 10; ++i) {
            if (i == 5) {
                break; // Sale del bucle cuando i es 5
            }
            std::cout << i << " ";
        }
        // Salida: 0 1 2 3 4
        return 0;
    }
    ```

*   **`continue`**: Se utiliza para saltar la iteración actual de un bucle y pasar a la siguiente iteración.

    **Ejemplo:**
    ```cpp
    #include <iostream>

    int main() {
        for (int i = 0; i < 5; ++i) {
            if (i == 2) {
                continue; // Salta la iteración cuando i es 2
            }
            std::cout << i << " ";
        }
        // Salida: 0 1 3 4
        return 0;
    }
    ```

### Preguntas y Respuestas

1.  **Pregunta:** ¿Cuándo es más apropiado usar un bucle `for` en lugar de un bucle `while`?
    **Respuesta:** Es más apropiado usar un bucle `for` cuando se conoce de antemano el número de iteraciones, como al recorrer un rango de números o elementos de una colección. Un bucle `while` es mejor cuando el número de iteraciones es desconocido y depende de una condición.

2.  **Pregunta:** ¿Cuál es la principal diferencia entre un bucle `while` y un bucle `do-while`?
    **Respuesta:** La principal diferencia es que un bucle `do-while` garantiza que el bloque de código se ejecute al menos una vez, ya que la condición se evalúa al final de la iteración. En un bucle `while`, la condición se evalúa al principio, por lo que el bloque de código podría no ejecutarse si la condición es falsa desde el inicio.

3.  **Pregunta:** ¿Qué sucede si olvidas la sentencia `break` en un `case` de un `switch`?
    **Respuesta:** Si olvidas la sentencia `break`, el control del programa "caerá" al siguiente `case` (fall-through), ejecutando el código de ese `case` y los subsiguientes hasta que encuentre un `break` o el final del `switch`.

4.  **Pregunta:** ¿Cuál es el propósito de la sentencia `continue` dentro de un bucle?
    **Respuesta:** La sentencia `continue` se utiliza para saltar la iteración actual de un bucle y pasar directamente a la siguiente iteración, sin ejecutar el resto del código dentro del bloque del bucle para esa iteración.

5.  **Pregunta:** ¿Puedes usar un `if` dentro de otro `if`? Si es así, ¿cómo se llama esa estructura?
    **Respuesta:** Sí, se puede usar un `if` dentro de otro `if`. Esta estructura se conoce como `if` anidado.

### Ejercicios

1.  **Ejercicio 1:** Escribe un programa que pida al usuario un número entero y determine si es positivo, negativo o cero utilizando sentencias `if`, `else if`, `else`.

    *   **Pista:** Usa `std::cin` para leer la entrada del usuario.

2.  **Ejercicio 2:** Crea un programa que pida al usuario un número del 1 al 7 y use una sentencia `switch` para imprimir el día de la semana correspondiente (1 para Lunes, 2 para Martes, etc.). Si el número no está en el rango, imprime "Número inválido".

3.  **Ejercicio 3:** Escribe un bucle `for` que imprima los números del 1 al 10.

4.  **Ejercicio 4:** Crea un bucle `while` que pida al usuario que introduzca números hasta que introduzca el número 0. Al final, imprime la suma de todos los números introducidos (sin incluir el 0).

5.  **Ejercicio 5:** Escribe un bucle `do-while` que pida al usuario una contraseña. El bucle debe continuar pidiendo la contraseña hasta que el usuario introduzca "secreto".

6.  **Ejercicio 6:** Modifica el ejercicio 3 (bucle `for` del 1 al 10) para que, utilizando `continue`, no imprima el número 5.

7.  **Ejercicio 7:** Modifica el ejercicio 4 (suma de números hasta 0) para que, si el usuario introduce un número negativo, el programa use `break` para terminar el bucle inmediatamente y no sume ese número negativo.

8.  **Ejercicio 8:** Escribe un programa que imprima todos los números pares del 0 al 20 utilizando un bucle `for` y una sentencia `if`.

9.  **Ejercicio 9:** Crea un programa que simule un menú simple. El programa debe mostrar opciones (ej. 1. Jugar, 2. Opciones, 3. Salir) y pedir al usuario que elija una. Usa un bucle `do-while` para que el menú se muestre repetidamente hasta que el usuario elija "Salir". Utiliza un `switch` para manejar las opciones.

10. **Ejercicio 10:** Investiga y explica brevemente el concepto de "bucles anidados" en C++. Proporciona un ejemplo de un bucle `for` anidado que imprima una tabla de multiplicar (por ejemplo, del 1x1 al 5x5).


---

### Navegación

*   [Anterior: Clase 02 - Tipos de Datos, Variables y Operadores](Clase_02_Tipos_Datos_Variables_Operadores.md)
*   [Siguiente: Clase 04 - Funciones y Punteros](Clase_04_Funciones_Punteros.md)