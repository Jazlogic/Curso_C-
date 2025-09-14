# Módulo 03: Gráficos 3D y Transformaciones

## Clase 02: Matrices y Transformaciones 3D (Traslación, Rotación, Escalado)

### 1. Introducción a las Transformaciones 3D

Las transformaciones geométricas son operaciones que modifican la posición, orientación o tamaño de los objetos en un espacio 3D. Estas transformaciones se aplican utilizando **matrices**, que son estructuras matemáticas que permiten representar y combinar operaciones de manera eficiente. Las transformaciones básicas en gráficos 3D son:

- **Traslación (Translation):** Mueve un objeto de un punto a otro en el espacio.
- **Rotación (Rotation):** Gira un objeto alrededor de un eje.
- **Escalado (Scaling):** Cambia el tamaño de un objeto, ya sea uniformemente o de manera no uniforme en diferentes ejes.

### 2. Matrices de Transformación

Cada transformación se representa mediante una matriz 4x4 (en coordenadas homogéneas) para facilitar su combinación. A continuación, se describen las matrices básicas:

#### a) Matriz de Traslación

La matriz de traslación desplaza un objeto en el espacio 3D. Se define como:

```
[ 1  0  0  Tx ]
[ 0  1  0  Ty ]
[ 0  0  1  Tz ]
[ 0  0  0  1  ]
```
Donde `(Tx, Ty, Tz)` son las distancias de traslación en los ejes X, Y y Z, respectivamente.

#### b) Matriz de Rotación

Las rotaciones se definen alrededor de los ejes X, Y o Z. Las matrices para cada eje son:

- **Rotación alrededor del eje X (ángulo θ):**
  ```
  [ 1     0        0      0 ]
  [ 0   cosθ   -sinθ    0 ]
  [ 0   sinθ    cosθ    0 ]
  [ 0     0        0      1 ]
  ```

- **Rotación alrededor del eje Y (ángulo θ):**
  ```
  [ cosθ    0    sinθ    0 ]
  [ 0        1     0        0 ]
  [ -sinθ   0    cosθ    0 ]
  [ 0        0     0        1 ]
  ```

- **Rotación alrededor del eje Z (ángulo θ):**
  ```
  [ cosθ   -sinθ    0      0 ]
  [ sinθ    cosθ    0      0 ]
  [ 0        0        1      0 ]
  [ 0        0        0      1 ]
  ```

#### c) Matriz de Escalado

La matriz de escalado modifica el tamaño de un objeto. Se define como:

```
[ Sx  0   0   0 ]
[ 0   Sy  0   0 ]
[ 0   0   Sz  0 ]
[ 0   0   0   1 ]
```
Donde `(Sx, Sy, Sz)` son los factores de escalado en los ejes X, Y y Z.

### 3. Combinación de Transformaciones

Las transformaciones pueden combinarse multiplicando sus matrices. El orden de multiplicación es crucial, ya que las transformaciones no son conmutativas. Por ejemplo:

- **Escalado seguido de Rotación:** `M = Rotación * Escalado`
- **Rotación seguida de Escalado:** `M = Escalado * Rotación`

En general, el orden recomendado es: **Escalado → Rotación → Traslación**.

### 4. Implementación en OpenGL

OpenGL proporciona funciones para aplicar transformaciones directamente:

- `glTranslatef(Tx, Ty, Tz)`: Aplica una traslación.
- `glRotatef(ángulo, ejeX, ejeY, ejeZ)`: Aplica una rotación.
- `glScalef(Sx, Sy, Sz)`: Aplica un escalado.

Estas funciones modifican la **matriz de modelo (model matrix)**, que se multiplica por las coordenadas de los vértices en el Vertex Shader.

### 5. Ejemplo de Código

```cpp
// Ejemplo de aplicación de transformaciones en OpenGL
glMatrixMode(GL_MODELVIEW);
glLoadIdentity(); // Reinicia la matriz

glTranslatef(2.0f, 0.0f, 0.0f); // Traslación
glRotatef(45.0f, 0.0f, 1.0f, 0.0f); // Rotación 45° alrededor del eje Y
glScalef(1.5f, 1.5f, 1.5f); // Escalado uniforme

drawCube(); // Dibuja un cubo con las transformaciones aplicadas
```

### 6. Preguntas y Respuestas

1. **Pregunta:** ¿Por qué se utilizan matrices 4x4 en lugar de 3x3 para las transformaciones 3D?
   **Respuesta:** Las matrices 4x4 permiten representar transformaciones afines (como traslaciones) en coordenadas homogéneas, lo que no es posible con matrices 3x3.

2. **Pregunta:** ¿Qué sucede si se aplica una rotación después de una traslación?
   **Respuesta:** El objeto rotará alrededor del origen del sistema de coordenadas, no de su posición trasladada. Para rotar alrededor de su centro, primero se debe trasladar al origen, rotar y luego trasladar de vuelta.

3. **Pregunta:** ¿Cómo se puede invertir una transformación?
   **Respuesta:** Calculando la matriz inversa de la transformación. Por ejemplo, la inversa de una traslación `(Tx, Ty, Tz)` es `(-Tx, -Ty, -Tz)`.

### 7. Ejercicios

1. **Ejercicio 1:** Implementa las matrices de traslación, rotación y escalado en código y aplícalas a un cubo.
2. **Ejercicio 2:** Experimenta con el orden de las transformaciones y observa cómo afecta el resultado final.
3. **Ejercicio 3:** Crea una función que combine múltiples transformaciones en una sola matriz.
4. **Ejercicio 4:** Implementa una rotación alrededor de un punto arbitrario en el espacio.
5. **Ejercicio 5:** Investiga cómo se manejan las transformaciones en shaders modernos (GLSL).

---

### Navegación

*   [Anterior: Clase 01 - Conceptos de Gráficos 3D](Clase_01_Conceptos_Graficos_3D.md)
*   [Siguiente: Clase 03 - Proyecciones (Ortográfica y Perspectiva)](Clase_03_Proyecciones.md)