# Módulo 02: Introducción a la Programación Gráfica

## Clase 06: Introducción a los Shaders (GLSL)

### 1. ¿Qué son los Shaders?

Los **shaders** son pequeños programas que se ejecutan en la GPU (Unidad de Procesamiento Gráfico). Son el corazón de la programación gráfica moderna, permitiendo un control sin precedentes sobre cómo se renderizan los objetos. A diferencia de la "pipeline de función fija" de OpenGL antigua, donde las operaciones estaban predefinidas, los shaders nos permiten programar estas etapas de forma personalizada.

Existen varios tipos de shaders, pero los más fundamentales son:

*   **Vertex Shader:** Se ejecuta una vez por cada vértice. Su función principal es transformar la posición del vértice del espacio de objeto al espacio de clip, y pasar atributos (como color, coordenadas de textura) al fragment shader.
*   **Fragment Shader:** Se ejecuta una vez por cada "fragmento" (que puede considerarse un píxel potencial). Su función principal es calcular el color final de ese fragmento, teniendo en cuenta factores como la iluminación, las texturas y los materiales.

### 2. GLSL (OpenGL Shading Language)

**GLSL** es el lenguaje de programación de alto nivel utilizado para escribir shaders en OpenGL. Es un lenguaje similar a C/C++, pero optimizado para operaciones vectoriales y matriciales, y con tipos de datos específicos para gráficos.

#### Tipos de Datos Comunes en GLSL:

*   `vec2`, `vec3`, `vec4`: Vectores de 2, 3 y 4 componentes (flotantes).
*   `mat2`, `mat3`, `mat4`: Matrices de 2x2, 3x3 y 4x4.
*   `int`, `float`, `bool`: Tipos de datos básicos.
*   `sampler2D`, `samplerCube`: Tipos para texturas.

#### Calificadores de Variables:

*   `in`: Variables de entrada a un shader (ej. atributos de vértice para el vertex shader, o valores interpolados del vertex shader para el fragment shader).
*   `out`: Variables de salida de un shader (ej. posición transformada del vertex shader, o color final del fragment shader).
*   `uniform`: Variables globales que se establecen desde la aplicación C++ y son las mismas para todos los vértices/fragmentos de un dibujo (ej. matrices de transformación, propiedades de luz).
*   `attribute`: (Obsoleto en OpenGL 3.3+ Core Profile, reemplazado por `in` en vertex shader) Atributos de vértice por-vértice.
*   `varying`: (Obsoleto en OpenGL 3.3+ Core Profile, reemplazado por `in`/`out` entre stages) Variables que se interpolan entre el vertex shader y el fragment shader.

### 3. Vertex Shader

El vertex shader recibe los atributos de cada vértice (posición, color, etc.) y su tarea principal es calcular la posición final del vértice en el espacio de clip. También puede pasar otros atributos al fragment shader, que serán interpolados a través de la primitiva.

```glsl
#version 330 core
layout (location = 0) in vec3 aPos;   // La posición del vértice (desde el VBO)
layout (location = 1) in vec3 aColor; // El color del vértice (desde el VBO)

out vec3 ourColor; // Se pasa al fragment shader

uniform mat4 model;
uniform mat4 view;
uniform mat4 projection;

void main()
{
    gl_Position = projection * view * model * vec4(aPos, 1.0); // Transformación de posición
    ourColor = aColor; // Pasar el color al fragment shader
}
```

*   `gl_Position`: Variable de salida predefinida que debe contener la posición final del vértice en el espacio de clip.

### 4. Fragment Shader

El fragment shader recibe los atributos interpolados del vertex shader (ej. `ourColor` en el ejemplo anterior) y su tarea es calcular el color final de cada fragmento. Este color se escribe en el framebuffer.

```glsl
#version 330 core
out vec4 FragColor; // El color final del fragmento

in vec3 ourColor; // Recibido e interpolado del vertex shader

void main()
{
    FragColor = vec4(ourColor, 1.0f); // Usar el color interpolado
}
```

*   `FragColor`: Variable de salida predefinida que debe contener el color final del fragmento.

### 5. Compilación y Enlace de Shaders

Para usar shaders, debemos escribirlos en GLSL, compilarlos en tiempo de ejecución y luego enlazarlos a un "programa de shader" (shader program). Este programa de shader es el que se activa antes de dibujar.

Los pasos generales son:

1.  **Crear objetos shader:** `glCreateShader(GL_VERTEX_SHADER)` y `glCreateShader(GL_FRAGMENT_SHADER)`.
2.  **Adjuntar código fuente:** `glShaderSource(shader, 1, &shaderSource, NULL)`.
3.  **Compilar shaders:** `glCompileShader(shader)`.
4.  **Verificar errores de compilación:** `glGetShaderiv(shader, GL_COMPILE_STATUS, &success)`.
5.  **Crear programa de shader:** `glCreateProgram()`.
6.  **Adjuntar shaders compilados al programa:** `glAttachShader(program, vertexShader)`.
7.  **Enlazar el programa:** `glLinkProgram(program)`.
8.  **Verificar errores de enlace:** `glGetProgramiv(program, GL_LINK_STATUS, &success)`.
9.  **Eliminar shaders (opcional):** `glDeleteShader(vertexShader)` (una vez enlazados al programa, ya no son necesarios).

### 6. Uso de Uniforms

Los `uniforms` son variables globales que se pueden pasar desde la aplicación C++ a los shaders. Son útiles para datos que no cambian por vértice, como matrices de transformación, propiedades de luz, o el tiempo.

```cpp
// En C++
unsigned int transformLoc = glGetUniformLocation(shaderProgram, "transform");
glUniformMatrix4fv(transformLoc, 1, GL_FALSE, glm::value_ptr(transform));

// En GLSL (vertex shader)
uniform mat4 transform;
// ...
gl_Position = transform * vec4(aPos, 1.0);
```

### Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la función principal de un Vertex Shader?
    **Respuesta:** La función principal de un Vertex Shader es transformar la posición de cada vértice del espacio de objeto al espacio de clip, y pasar atributos (como color o coordenadas de textura) al Fragment Shader para su interpolación.

2.  **Pregunta:** ¿Cuál es la función principal de un Fragment Shader?
    **Respuesta:** La función principal de un Fragment Shader es calcular el color final de cada fragmento (píxel potencial), teniendo en cuenta factores como la iluminación, las texturas y los materiales, y escribir este color en el framebuffer.

3.  **Pregunta:** ¿Qué es GLSL y por qué es importante en la programación gráfica moderna?
    **Respuesta:** GLSL (OpenGL Shading Language) es el lenguaje de programación utilizado para escribir shaders en OpenGL. Es importante porque permite a los desarrolladores programar de forma personalizada las etapas de renderizado en la GPU, ofreciendo un control flexible sobre la apariencia visual de los objetos.

4.  **Pregunta:** ¿Qué es una variable `uniform` en GLSL y cuándo la usarías?
    **Respuesta:** Una variable `uniform` en GLSL es una variable global que se establece desde la aplicación C++ y cuyo valor es el mismo para todos los vértices o fragmentos de un dibujo. Se usaría para datos que no cambian por vértice, como matrices de transformación, propiedades de luz o el tiempo.

5.  **Pregunta:** Describe el proceso básico para compilar y enlazar shaders en OpenGL.
    **Respuesta:** El proceso implica crear objetos shader, adjuntar el código fuente GLSL, compilar cada shader, verificar errores, crear un programa de shader, adjuntar los shaders compilados al programa, enlazar el programa y verificar errores de enlace. Finalmente, se puede activar el programa antes de dibujar.

### Ejercicios

1.  **Ejercicio 1:** Escribe un par de shaders GLSL (vertex y fragment) muy simples que solo pasen la posición del vértice y le den un color fijo (por ejemplo, rojo) a todos los fragmentos. Compílalos y enlázalos en tu aplicación C++.

2.  **Ejercicio 2:** Modifica el ejercicio anterior para que el color del triángulo cambie con el tiempo. Pasa una variable `uniform float time` desde tu aplicación C++ al fragment shader y úsala para variar el color (por ejemplo, usando `sin(time)` para uno de los componentes RGB).

3.  **Ejercicio 3:** Modifica el vertex shader para que reciba un atributo de color por vértice (como en la Clase 04) y pásalo al fragment shader usando una variable `out` en el vertex shader y una `in` en el fragment shader. Dibuja un triángulo con colores interpolados.

4.  **Ejercicio 4:** Implementa las matrices de modelo, vista y proyección en tu aplicación C++ usando GLM. Pásalas como `uniforms` al vertex shader y úsalas para transformar la posición del vértice.

5.  **Ejercicio 5:** Investiga qué es la "interpolación de atributos" y cómo funciona entre el vertex shader y el fragment shader. Explica cómo se relaciona con el color interpolado de un triángulo.

6.  **Ejercicio 6:** Crea un programa que dibuje un cuadrado y que, al presionar una tecla, cambie el shader utilizado para renderizarlo (por ejemplo, un shader que lo haga rojo y otro que lo haga azul).

7.  **Ejercicio 7:** Explica la diferencia entre `gl_Position` y `FragColor` en GLSL.

8.  **Ejercicio 8:** Investiga qué es un "shader program" y por qué es necesario enlazar múltiples shaders a él.

9.  **Ejercicio 9:** (Desafío) Implementa un shader que dibuje un degradado de color en el triángulo, donde el color varía suavemente de un color en la parte superior a otro en la parte inferior, independientemente de los colores de los vértices.

10. **Ejercicio 10:** (Desafío) Investiga cómo se puede pasar una textura simple a un fragment shader como un `sampler2D` y cómo se usa la función `texture()` para muestrear el color de la textura. Intenta aplicar una textura a un cuadrado.

---

### Navegación

*   [Anterior: Clase 05 - Transformaciones Básicas (Traslación, Rotación, Escalado)](Clase_05_Transformaciones_Basicas.md)
*   [Siguiente: Clase 07 - Manejo de Texturas](Clase_07_Manejo_Texturas.md)