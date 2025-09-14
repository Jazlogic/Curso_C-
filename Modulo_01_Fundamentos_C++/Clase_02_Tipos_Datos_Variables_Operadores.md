# Módulo 01: Fundamentos de C++ para Gráficos

## Clase 02: Tipos de Datos, Variables y Operadores

### 1. Tipos de Datos Fundamentales

En C++, cada variable debe tener un tipo de dato. El tipo de dato determina el tamaño y el diseño del almacenamiento de la variable, el rango de valores que puede almacenar y el conjunto de operaciones que se pueden aplicar a la variable.

Aquí están los tipos de datos fundamentales más comunes en C++:

*   **`int`**: Para números enteros (sin decimales). Generalmente ocupa 4 bytes y puede almacenar valores desde aproximadamente -2 mil millones hasta +2 mil millones.
    ```cpp
    int edad = 30;
    int puntuacion = -100;
    ```
*   **`float`**: Para números de punto flotante de precisión simple (con decimales). Generalmente ocupa 4 bytes.
    ```cpp
    float precio = 19.99f; // La 'f' es importante para indicar que es un float literal
    float temperatura = 25.5f;
    ```
*   **`double`**: Para números de punto flotante de doble precisión. Ofrece mayor precisión que `float` y generalmente ocupa 8 bytes. Es el tipo de punto flotante por defecto.
    ```cpp
    double pi = 3.1415926535;
    double distancia = 12345.6789;
    ```
*   **`char`**: Para almacenar un solo carácter. Generalmente ocupa 1 byte.
    ```cpp
    char inicial = 'J';
    char letra = 'a';
    ```
*   **`bool`**: Para valores booleanos, que pueden ser `true` (verdadero) o `false` (falso). Generalmente ocupa 1 byte.
    ```cpp
    bool esActivo = true;
    bool estaTerminado = false;
    ```
*   **`void`**: Es un tipo incompleto que significa "sin tipo". Se usa principalmente para indicar que una función no devuelve ningún valor o para punteros genéricos.

**Modificadores de Tipo:**

Se pueden usar modificadores con los tipos de datos fundamentales para alterar su significado:

*   **`short`**: Reduce el rango de `int`.
*   **`long`**: Aumenta el rango de `int` y `double`.
*   **`signed`**: Permite valores positivos y negativos (por defecto para `int`, `short`, `long`).
*   **`unsigned`**: Solo permite valores positivos (duplica el rango positivo).

Ejemplos:
```cpp
unsigned int contador = 0;
long long poblacionMundial = 7000000000LL; // 'LL' para long long literal
short int anio = 2023;
```

### 2. Variables

Una variable es un nombre que se le da a un área de almacenamiento que el programa puede manipular. Cada variable en C++ tiene un tipo específico, que determina el tamaño y el diseño de la memoria de la variable; el rango de valores que se pueden almacenar dentro de esa memoria; y el conjunto de operaciones que se pueden aplicar a la variable.

**Declaración de Variables:**

Para declarar una variable, se especifica el tipo de dato seguido del nombre de la variable:

```cpp
int numero;
float saldo;
char opcion;
```

**Inicialización de Variables:**

Es una buena práctica inicializar las variables al declararlas para evitar valores basura.

```cpp
int numero = 10;
float saldo = 100.50f;
char opcion = 'S';
bool juegoTerminado = false;
```

También se puede usar la inicialización uniforme (desde C++11):

```cpp
int numero {10};
float saldo {100.50f};
```

### 3. Operadores

Los operadores son símbolos que le dicen al compilador que realice manipulaciones matemáticas o lógicas específicas. C++ es rico en operadores y proporciona los siguientes tipos:

*   **Operadores Aritméticos:** Realizan operaciones matemáticas.
    *   `+` (Suma)
    *   `-` (Resta)
    *   `*` (Multiplicación)
    *   `/` (División)
    *   `%` (Módulo - resto de la división entera)

    ```cpp
    int a = 10, b = 3;
    int suma = a + b;     // 13
    int resta = a - b;    // 7
    int producto = a * b; // 30
    int division = a / b; // 3 (división entera)
    int modulo = a % b;   // 1
    ```

*   **Operadores de Asignación:** Asignan un valor a una variable.
    *   `=` (Asignación simple)
    *   `+=`, `-=`, `*=`, `/=`, `%=` (Asignación compuesta)

    ```cpp
    int x = 5;
    x += 3; // x ahora es 8 (x = x + 3)
    x *= 2; // x ahora es 16 (x = x * 2)
    ```

*   **Operadores de Incremento/Decremento:** Aumentan o disminuyen el valor de una variable en 1.
    *   `++` (Incremento)
    *   `--` (Decremento)

    ```cpp
    int i = 5;
    i++; // i ahora es 6 (post-incremento)
    ++i; // i ahora es 7 (pre-incremento)
    ```
    **Diferencia entre pre y post-incremento/decremento:**
    *   **Pre-incremento (`++i`):** Incrementa el valor de `i` y luego usa el nuevo valor en la expresión.
    *   **Post-incremento (`i++`):** Usa el valor actual de `i` en la expresión y luego incrementa `i`.

    ```cpp
    int j = 5;
    int k = ++j; // j es 6, k es 6

    int m = 5;
    int n = m++; // m es 6, n es 5
    ```

*   **Operadores de Comparación (Relacionales):** Comparan dos valores y devuelven un valor booleano (`true` o `false`).
    *   `==` (Igual a)
    *   `!=` (Diferente de)
    *   `>` (Mayor que)
    *   `<` (Menor que)
    *   `>=` (Mayor o igual que)
    *   `<=` (Menor o igual que)

    ```cpp
    int p = 10, q = 20;
    bool esIgual = (p == q);   // false
    bool esMenor = (p < q);    // true
    ```

*   **Operadores Lógicos:** Combinan o modifican expresiones booleanas.
    *   `&&` (AND lógico): `true` si ambas expresiones son `true`.
    *   `||` (OR lógico): `true` si al menos una expresión es `true`.
    *   `!` (NOT lógico): Invierte el valor booleano.

    ```cpp
    bool condicion1 = true;
    bool condicion2 = false;
    bool resultadoAnd = condicion1 && condicion2; // false
    bool resultadoOr = condicion1 || condicion2;   // true
    bool resultadoNot = !condicion1;             // false
    ```

*   **Operador Ternario (Condicional):** `condicion ? expresion1 : expresion2;` Si la condición es `true`, devuelve `expresion1`; de lo contrario, devuelve `expresion2`.

    ```cpp
    int edad = 18;
    std::string mensaje = (edad >= 18) ? "Mayor de edad" : "Menor de edad";
    // mensaje será "Mayor de edad"
    ```

### Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la diferencia principal entre `float` y `double`?
    **Respuesta:** `double` ofrece el doble de precisión que `float` para números de punto flotante, lo que significa que puede almacenar valores con más decimales de forma más precisa. `double` es el tipo de punto flotante por defecto en C++.

2.  **Pregunta:** ¿Por qué es importante inicializar las variables al declararlas?
    **Respuesta:** Es importante inicializar las variables para evitar que contengan "valores basura" (datos aleatorios de la memoria) que pueden llevar a comportamientos impredecibles o errores en el programa.

3.  **Pregunta:** Explica la diferencia entre el operador de asignación (`=`) y el operador de igualdad (`==`).
    **Respuesta:** El operador de asignación (`=`) se utiliza para asignar un valor a una variable. El operador de igualdad (`==`) se utiliza para comparar si dos valores son iguales y devuelve `true` o `false`.

4.  **Pregunta:** Si `int x = 5;` y luego ejecutas `int y = x++;`, ¿cuáles serán los valores finales de `x` e `y`?
    **Respuesta:** `x` será 6 e `y` será 5. Esto se debe a que `x++` (post-incremento) usa el valor actual de `x` (5) para la asignación a `y` antes de incrementar `x`.

5.  **Pregunta:** ¿Qué resultado produce la expresión `(true && false) || !false`?
    **Respuesta:** La expresión `(true && false)` es `false`. La expresión `!false` es `true`. Entonces, `false || true` produce `true`.

### Ejercicios

1.  **Ejercicio 1:** Declara una variable de cada tipo fundamental (`int`, `float`, `double`, `char`, `bool`) e inicialízalas con valores apropiados. Luego, imprime el valor de cada variable en la consola.

    *   **Pista:** Usa `std::cout` para imprimir.

2.  **Ejercicio 2:** Escribe un programa que declare dos variables enteras, `num1` y `num2`. Asigna valores a estas variables y luego calcula e imprime su suma, resta, multiplicación, división y el módulo.

    *   **Pista:** Recuerda que la división de enteros trunca los decimales.

3.  **Ejercicio 3:** Crea un programa que declare una variable `double` llamada `radio` e inicialízala con un valor. Calcula el área de un círculo (`Area = pi * radio * radio`) e imprímela. Puedes usar `3.14159` como valor de pi.

    *   **Pista:** Puedes declarar una constante para pi usando `const double PI = 3.14159;`.

4.  **Ejercicio 4:** Declara una variable entera `contador` e inicialízala en 0. Luego, usa el operador de pre-incremento para incrementarla y el operador de post-incremento para incrementarla nuevamente. Imprime el valor de `contador` después de cada operación.

    *   **Pista:** Observa cómo el valor se actualiza.

5.  **Ejercicio 5:** Escribe un programa que declare dos variables booleanas, `tienePermiso` y `esAdmin`. Asignales valores y luego usa operadores lógicos (`&&`, `||`, `!`) para imprimir los resultados de las siguientes expresiones:
    *   `tienePermiso && esAdmin`
    *   `tienePermiso || esAdmin`
    *   `!tienePermiso`

6.  **Ejercicio 6:** Utiliza el operador ternario para determinar si un número entero `x` es par o impar. Imprime "Par" o "Impar" según corresponda.

    *   **Pista:** Un número es par si su módulo con 2 es 0 (`x % 2 == 0`).

7.  **Ejercicio 7:** Declara una variable `char` y asígnale una letra mayúscula. Luego, usando una conversión de tipo (casting), imprime su valor ASCII (entero).

    *   **Pista:** Puedes hacer `int ascii_val = (int)mi_char;`.

8.  **Ejercicio 8:** Crea un programa que declare una variable `unsigned int` y una variable `int`. Intenta asignar un valor negativo a la variable `unsigned int` y observa qué sucede (el compilador puede dar una advertencia o el valor puede ser inesperado).

    *   **Pista:** Esto ilustra la importancia de los tipos con signo y sin signo.

9.  **Ejercicio 9:** Escribe un programa que calcule el promedio de tres calificaciones (`float`). Imprime el promedio con dos decimales de precisión.

    *   **Pista:** Puedes usar `std::fixed` y `std::setprecision` de la biblioteca `<iomanip>` para formatear la salida.

10. **Ejercicio 10:** Investiga y explica brevemente qué es la "precedencia de operadores" en C++. Da un ejemplo de cómo afecta el resultado de una expresión.

    *   **Pista:** Piensa en el orden en que se evalúan las operaciones en una expresión compleja (ej. `2 + 3 * 4`).

---

### Navegación

*   [Anterior: Clase 01 - Introducción a C++](Clase_01_Introduccion_C++.md)
*   [Siguiente: Clase 03 - Estructuras de Control de Flujo](Clase_03_Estructuras_Control_Flujo.md)