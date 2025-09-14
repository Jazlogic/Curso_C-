# Módulo 02: Introducción a la Programación Gráfica

## Clase 04: Dibujo de Primitivas (Puntos, Líneas, Triángulos)

### 1. Introducción al Dibujo de Primitivas

En gráficos por computadora, todas las formas complejas se construyen a partir de primitivas geométricas básicas. Las más fundamentales son los puntos, las líneas y los triángulos. Comprender cómo se definen y dibujan estas primitivas es el primer paso para crear cualquier tipo de visualización 2D o 3D.

### 2. Vértices y Atributos de Vértice

Un **vértice** es un punto en el espacio 2D o 3D. Sin embargo, en gráficos, un vértice es más que una simple posición; es una colección de **atributos** que describen ese punto. Estos atributos pueden incluir:

*   **Posición:** Las coordenadas (x, y, z) del vértice en el espacio.
*   **Color:** El color del vértice (RGB o RGBA).
*   **Coordenadas de Textura:** Usadas para mapear imágenes (texturas) sobre la superficie de un objeto.
*   **Normal:** Un vector que indica la dirección de la superficie en ese punto, crucial para cálculos de iluminación.

### 3. Especificación de Vértices (Vertex Data)

Los datos de los vértices se almacenan típicamente en arreglos o buffers en la memoria de la GPU. Cada conjunto de atributos para un vértice se agrupa. Por ejemplo, para un triángulo con posición y color:

```cpp
// Ejemplo de datos de vértice para un triángulo (posición y color)
float vertices[] = {
    // Posición (x, y, z)  // Color (r, g, b)
     0.5f,  0.5f, 0.0f,   1.0f, 0.0f, 0.0f, // Vértice superior derecho (Rojo)
     0.5f, -0.5f, 0.0f,   0.0f, 1.0f, 0.0f, // Vértice inferior derecho (Verde)
    -0.5f, -0.5f, 0.0f,   0.0f, 0.0f, 1.0f  // Vértice inferior izquierdo (Azul)
};
```

### 4. Vertex Buffer Objects (VBOs)

Para enviar los datos de los vértices a la GPU de manera eficiente, se utilizan los **Vertex Buffer Objects (VBOs)**. Un VBO es un objeto de buffer en la memoria de la GPU que almacena los datos de los vértices. Esto permite que la GPU acceda a los datos directamente, sin tener que copiarlos desde la CPU cada vez que se dibuja.

Los pasos básicos para usar un VBO son:

1.  **Generar un VBO:** `glGenBuffers(1, &VBO);`
2.  **Enlazar el VBO:** `glBindBuffer(GL_ARRAY_BUFFER, VBO);` (Indica que este VBO es el buffer activo para operaciones de arreglo de vértices).
3.  **Copiar datos al VBO:** `glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);` (Copia los datos de la CPU a la GPU).

### 5. Vertex Array Objects (VAOs)

Los **Vertex Array Objects (VAOs)** son objetos que almacenan la configuración de los atributos de los vértices. Un VAO guarda:

*   Las llamadas a `glEnableVertexAttribArray` y `glDisableVertexAttribArray`.
*   Las configuraciones hechas por `glVertexAttribPointer`.
*   El VBO enlazado actualmente por `glBindBuffer(GL_ARRAY_BUFFER, ...)`.

Esto significa que, una vez que configuras un VAO, puedes simplemente enlazarlo (`glBindVertexArray(VAO);`) y todas las configuraciones de los atributos de los vértices se restaurarán automáticamente, lo que simplifica el código de dibujo.

Los pasos básicos para usar un VAO son:

1.  **Generar un VAO:** `glGenVertexArrays(1, &VAO);`
2.  **Enlazar el VAO:** `glBindVertexArray(VAO);`
3.  **Enlazar y configurar el VBO:** (Pasos del VBO, incluyendo `glVertexAttribPointer` para cada atributo).
4.  **Desenlazar el VAO:** `glBindVertexArray(0);` (Opcional, pero buena práctica).

### 6. Configuración de Atributos de Vértice (`glVertexAttribPointer`)

Esta función es crucial para decirle a OpenGL cómo interpretar los datos en el VBO. Para cada atributo (posición, color, etc.), debes especificar:

*   **`index`:** La ubicación del atributo en el shader (ej. `layout (location = 0)` para posición).
*   **`size`:** El número de componentes por atributo (ej. 3 para `vec3` de posición, 4 para `vec4` de color).
*   **`type`:** El tipo de datos de cada componente (ej. `GL_FLOAT`).
*   **`normalized`:** Si los datos deben ser normalizados (convertidos a un rango de -1 a 1 o 0 a 1).
*   **`stride`:** El espacio en bytes entre atributos consecutivos del mismo tipo (ej. `6 * sizeof(float)` si cada vértice tiene 3 floats de posición y 3 floats de color).
*   **`pointer`:** El desplazamiento (offset) en bytes del primer componente de este atributo dentro del primer vértice (ej. `(void*)0` para posición, `(void*)(3 * sizeof(float))` para color).

```cpp
// Ejemplo de configuración de atributos para posición y color
// Posición (layout = 0)
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 6 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);

// Color (layout = 1)
glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, 6 * sizeof(float), (void*)(3 * sizeof(float)));
glEnableVertexAttribArray(1);
```

### 7. Dibujo de Primitivas

Una vez que los vértices están en la GPU y sus atributos configurados, podemos dibujar usando `glDrawArrays` o `glDrawElements`.

*   **`glDrawArrays(mode, first, count)`:** Dibuja una secuencia de primitivas a partir de un arreglo de vértices.
    *   `mode`: Tipo de primitiva a dibujar (ej. `GL_POINTS`, `GL_LINES`, `GL_TRIANGLES`).
    *   `first`: Índice del primer vértice a dibujar.
    *   `count`: Número de vértices a dibujar.

*   **`glDrawElements(mode, count, type, indices)`:** Dibuja primitivas usando un arreglo de índices (Element Buffer Object - EBO). Esto es útil para evitar la duplicación de vértices cuando varias primitivas comparten vértices.

#### Ejemplos de Modos de Dibujo:

*   **Puntos:** `glDrawArrays(GL_POINTS, 0, 3);` (Dibuja 3 puntos)
*   **Líneas:** `glDrawArrays(GL_LINES, 0, 6);` (Dibuja 3 líneas, cada una con 2 vértices)
*   **Triángulos:** `glDrawArrays(GL_TRIANGLES, 0, 3);` (Dibuja 1 triángulo con 3 vértices)

### Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la diferencia entre un VBO y un VAO?
    **Respuesta:** Un VBO (Vertex Buffer Object) almacena los datos de los vértices en la GPU, mientras que un VAO (Vertex Array Object) almacena la configuración de cómo se interpretan esos datos (qué atributos hay, dónde están en el VBO, etc.). Un VAO puede contener referencias a múltiples VBOs.

2.  **Pregunta:** ¿Qué es un atributo de vértice y nombra al menos tres ejemplos?
    **Respuesta:** Un atributo de vértice es una propiedad asociada a cada vértice que describe sus características. Ejemplos incluyen posición, color, coordenadas de textura y normales.

3.  **Pregunta:** ¿Por qué es más eficiente usar VBOs en lugar de copiar los datos de los vértices a la GPU en cada fotograma?
    **Respuesta:** Es más eficiente porque los VBOs almacenan los datos directamente en la memoria de la GPU, lo que elimina la necesidad de transferir grandes cantidades de datos desde la CPU a la GPU en cada fotograma, reduciendo el cuello de botella del bus.

4.  **Pregunta:** ¿Qué hace la función `glVertexAttribPointer`?
    **Respuesta:** `glVertexAttribPointer` le dice a OpenGL cómo interpretar los datos de un VBO para un atributo de vértice específico, incluyendo su tamaño, tipo, si está normalizado, el 'stride' (espacio entre vértices) y el 'offset' (desplazamiento dentro del vértice).

5.  **Pregunta:** ¿Cuándo usarías `glDrawElements` en lugar de `glDrawArrays`?
    **Respuesta:** Usarías `glDrawElements` cuando tus primitivas comparten vértices, lo que permite definir los vértices una sola vez y luego usar un arreglo de índices (EBO) para especificar el orden en que se deben dibujar, evitando la duplicación de datos de vértices y ahorrando memoria.

### Ejercicios

1.  **Ejercicio 1:** Crea un programa OpenGL que dibuje un solo punto en el centro de la pantalla. Utiliza un VBO y un VAO.

2.  **Ejercicio 2:** Modifica el programa anterior para dibujar una línea que vaya desde la esquina inferior izquierda hasta la esquina superior derecha de la ventana.

3.  **Ejercicio 3:** Dibuja un triángulo equilátero en el centro de la pantalla. Asigna un color diferente a cada vértice (rojo, verde, azul) y observa cómo OpenGL interpola los colores a través del triángulo.

4.  **Ejercicio 4:** Investiga qué es un "Element Buffer Object" (EBO) y cómo se utiliza con `glDrawElements`. Modifica el ejercicio del triángulo para usar un EBO, incluso si no es estrictamente necesario para un solo triángulo.

5.  **Ejercicio 5:** Dibuja un cuadrado utilizando dos triángulos. Intenta hacerlo de dos maneras: primero, duplicando los vértices necesarios para cada triángulo (usando `glDrawArrays`), y luego, usando un EBO para compartir los vértices comunes (usando `glDrawElements`). Compara la cantidad de datos de vértices necesarios en cada caso.

6.  **Ejercicio 6:** Explica el concepto de "intercalado de atributos" (interleaving attributes) en un VBO y por qué es una buena práctica.

7.  **Ejercicio 7:** Investiga qué es el "orden de los vértices" (winding order) en OpenGL y por qué es importante para el "culling" de caras.

8.  **Ejercicio 8:** Dibuja una "tira de triángulos" (`GL_TRIANGLE_STRIP`) o un "abanico de triángulos" (`GL_TRIANGLE_FAN`) y explica cómo estos modos de dibujo reducen la cantidad de vértices que necesitas especificar.

9.  **Ejercicio 9:** (Desafío) Crea un programa que dibuje un triángulo y que, al presionar una tecla, cambie el color de uno de sus vértices. (Esto requerirá actualizar los datos del VBO).

10. **Ejercicio 10:** (Desafío) Investiga cómo se puede dibujar un círculo aproximado utilizando `GL_TRIANGLE_FAN` y un número de vértices determinado. Implementa un programa que dibuje un círculo de esta manera.

---

### Navegación

*   [Anterior: Clase 03 - Primeros Pasos con OpenGL/DirectX (Introducción)](Clase_03_Primeros_Pasos_OpenGL_DirectX.md)
*   [Siguiente: Clase 05 - Transformaciones Básicas (Traslación, Rotación, Escalado)](Clase_05_Transformaciones_Basicas.md)