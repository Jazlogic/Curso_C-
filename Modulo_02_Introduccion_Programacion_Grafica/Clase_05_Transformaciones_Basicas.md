# Módulo 02: Introducción a la Programación Gráfica

## Clase 05: Transformaciones Básicas (Traslación, Rotación, Escalado)

### 1. Introducción a las Transformaciones

Las transformaciones son operaciones fundamentales en gráficos por computadora que nos permiten manipular la posición, orientación y tamaño de los objetos en una escena 2D o 3D. Las tres transformaciones básicas son la traslación, la rotación y el escalado. Estas operaciones se realizan comúnmente utilizando matrices, lo que permite combinarlas de manera eficiente.

### 2. Vectores y Matrices en Transformaciones

*   **Vectores:** Se utilizan para representar puntos en el espacio (posición) y direcciones. Para transformaciones, a menudo se usan vectores de 3 o 4 componentes (para coordenadas homogéneas).
*   **Matrices:** Son arreglos bidimensionales de números que se utilizan para aplicar transformaciones a vectores. Multiplicar un vector por una matriz de transformación produce un nuevo vector que representa el punto o dirección transformado.

En gráficos 3D, se suelen usar matrices de 4x4 para transformaciones, ya que permiten combinar traslación, rotación y escalado en una sola matriz, y también facilitan el uso de coordenadas homogéneas.

### 3. Traslación (Translation)

La traslación es el movimiento de un objeto de una posición a otra sin cambiar su orientación ni su tamaño. Se define por un vector de traslación (Tx, Ty, Tz) que indica cuánto se debe mover el objeto en cada eje.

#### Matriz de Traslación (4x4):

```
| 1  0  0  Tx |
| 0  1  0  Ty |
| 0  0  1  Tz |
| 0  0  0  1  |
```

Para trasladar un punto (x, y, z), se multiplica su vector de coordenadas homogéneas (x, y, z, 1) por esta matriz.

### 4. Escalado (Scaling)

El escalado es la operación que cambia el tamaño de un objeto. Se define por factores de escalado (Sx, Sy, Sz) para cada eje. Un factor de escalado mayor que 1.0 agranda el objeto, mientras que uno menor que 1.0 lo encoge.

#### Matriz de Escalado (4x4):

```
| Sx 0  0  0 |
| 0  Sy 0  0 |
| 0  0  Sz 0 |
| 0  0  0  1 |
```

Para escalar un punto (x, y, z), se multiplica su vector de coordenadas homogéneas (x, y, z, 1) por esta matriz.

### 5. Rotación (Rotation)

La rotación es el movimiento de un objeto alrededor de un punto o eje. Las rotaciones son más complejas que la traslación o el escalado, ya que dependen del eje de rotación y del ángulo. Se pueden definir matrices de rotación para cada eje principal (X, Y, Z).

#### Matriz de Rotación alrededor del Eje X (4x4):

```
| 1  0       0        0 |
| 0  cos(θ) -sin(θ)  0 |
| 0  sin(θ)  cos(θ)  0 |
| 0  0       0        1 |
```

#### Matriz de Rotación alrededor del Eje Y (4x4):

```
| cos(θ)  0  sin(θ)  0 |
| 0       1  0       0 |
| -sin(θ) 0  cos(θ)  0 |
| 0       0  0       1 |
```

#### Matriz de Rotación alrededor del Eje Z (4x4):

```
| cos(θ) -sin(θ) 0  0 |
| sin(θ)  cos(θ) 0  0 |
| 0       0      1  0 |
| 0       0      0  1 |
```

Para rotar un punto (x, y, z), se multiplica su vector de coordenadas homogéneas (x, y, z, 1) por la matriz de rotación correspondiente.

### 6. Combinación de Transformaciones (Matrix Concatenation)

Una de las mayores ventajas de usar matrices para transformaciones es que se pueden combinar múltiples transformaciones en una sola matriz. Esto se logra multiplicando las matrices de transformación en el orden inverso al que se desean aplicar las transformaciones.

Por ejemplo, para escalar un objeto, luego rotarlo y finalmente trasladarlo, la matriz de transformación final (M) sería:

`M = T * R * S`

Donde T es la matriz de traslación, R la de rotación y S la de escalado. El orden de multiplicación es crucial, ya que la multiplicación de matrices no es conmutativa.

### 7. Orden de las Transformaciones

El orden en que se aplican las transformaciones es muy importante y afecta el resultado final. Un orden común y lógico es: **Escalado -> Rotación -> Traslación**.

*   **Escalado:** Se aplica primero para cambiar el tamaño del objeto alrededor de su origen local.
*   **Rotación:** Se aplica después del escalado, rotando el objeto alrededor de su origen local (que ya ha sido escalado).
*   **Traslación:** Se aplica al final para mover el objeto a su posición final en el espacio mundial.

### 8. Implementación con GLM

La biblioteca GLM (OpenGL Mathematics) simplifica enormemente el trabajo con vectores y matrices en C++. Proporciona tipos de datos y funciones para crear y manipular matrices de transformación.

```cpp
#include <glm/glm.hpp>
#include <glm/gtc/matrix_transform.hpp>
#include <glm/gtc/type_ptr.hpp>

// ...

// Crear una matriz de identidad
glm::mat4 transform = glm::mat4(1.0f);

// Aplicar traslación
transform = glm::translate(transform, glm::vec3(0.5f, -0.5f, 0.0f));

// Aplicar rotación (ejemplo: 90 grados alrededor del eje Z)
transform = glm::rotate(transform, glm::radians(90.0f), glm::vec3(0.0f, 0.0f, 1.0f));

// Aplicar escalado
transform = glm::scale(transform, glm::vec3(0.5f, 0.5f, 0.5f));

// Pasar la matriz al shader (ejemplo)
// unsigned int transformLoc = glGetUniformLocation(shaderProgram, "transform");
// glUniformMatrix4fv(transformLoc, 1, GL_FALSE, glm::value_ptr(transform));
```

### Preguntas y Respuestas

1.  **Pregunta:** ¿Por qué se utilizan matrices de 4x4 para transformaciones en gráficos 3D?
    **Respuesta:** Las matrices de 4x4 permiten combinar las tres transformaciones básicas (traslación, rotación y escalado) en una sola matriz, y también facilitan el uso de coordenadas homogéneas, lo que simplifica los cálculos y la gestión de la pipeline gráfica.

2.  **Pregunta:** ¿Cuál es la diferencia entre traslación y rotación?
    **Respuesta:** La traslación mueve un objeto de un lugar a otro sin cambiar su orientación ni tamaño, mientras que la rotación cambia la orientación de un objeto alrededor de un punto o eje sin cambiar su posición ni tamaño.

3.  **Pregunta:** Si quieres aplicar múltiples transformaciones a un objeto, ¿en qué orden debes multiplicar las matrices?
    **Respuesta:** Las matrices deben multiplicarse en el orden inverso al que se desean aplicar las transformaciones. Si el orden deseado es A luego B, la multiplicación sería B * A.

4.  **Pregunta:** ¿Cuál es el orden común y lógico para aplicar las transformaciones de escalado, rotación y traslación a un objeto?
    **Respuesta:** El orden común y lógico es Escalado -> Rotación -> Traslación. Primero se escala el objeto, luego se rota alrededor de su origen local, y finalmente se traslada a su posición final.

5.  **Pregunta:** ¿Cómo ayuda la biblioteca GLM en la implementación de transformaciones?
    **Respuesta:** GLM proporciona tipos de datos (vectores, matrices) y funciones predefinidas para crear y manipular matrices de traslación, rotación y escalado, simplificando el código y haciendo que las operaciones matemáticas sean más intuitivas y eficientes.

### Ejercicios

1.  **Ejercicio 1:** Crea un programa OpenGL que dibuje un cuadrado. Aplica una traslación para mover el cuadrado a una esquina de la pantalla.

2.  **Ejercicio 2:** Modifica el programa anterior para que el cuadrado rote continuamente alrededor de su centro. Utiliza la función `glm::rotate` y un ángulo que cambie con el tiempo.

3.  **Ejercicio 3:** Haz que el cuadrado cambie de tamaño (escale) con el tiempo, haciéndose más grande y más pequeño de forma cíclica.

4.  **Ejercicio 4:** Combina las tres transformaciones (traslación, rotación y escalado) en una sola matriz de modelo. Aplica el escalado, luego la rotación y finalmente la traslación. Observa cómo el orden afecta el resultado.

5.  **Ejercicio 5:** Investiga el concepto de "pivote de rotación". Modifica el ejercicio de rotación para que el cuadrado rote alrededor de uno de sus vértices en lugar de su centro.

6.  **Ejercicio 6:** Explica la diferencia entre "transformaciones de modelo" y "transformaciones de vista" en el pipeline gráfico.

7.  **Ejercicio 7:** Investiga qué son los "cuaterniones" y por qué se utilizan a menudo para representar rotaciones en lugar de matrices de Euler (ángulos de Euler), especialmente para evitar el "gimbal lock".

8.  **Ejercicio 8:** Crea un programa que dibuje dos cuadrados. Aplica diferentes transformaciones a cada uno para que uno esté rotado y escalado, y el otro solo trasladado.

9.  **Ejercicio 9:** (Desafío) Implementa una función que permita al usuario mover el cuadrado con las teclas de flecha (traslación) y rotarlo con otras teclas (por ejemplo, 'Q' y 'E').

10. **Ejercicio 10:** (Desafío) Investiga cómo se puede implementar una "jerarquía de objetos" utilizando transformaciones. Por ejemplo, dibuja un brazo simple con dos segmentos (brazo superior y antebrazo) donde el antebrazo rota con respecto al final del brazo superior.

---

### Navegación

*   [Anterior: Clase 04 - Dibujo de Primitivas (Puntos, Líneas, Triángulos)](Clase_04_Dibujo_Primitivas.md)
*   [Siguiente: Clase 06 - Introducción a los Shaders (GLSL)](Clase_06_Introduccion_Shaders.md)