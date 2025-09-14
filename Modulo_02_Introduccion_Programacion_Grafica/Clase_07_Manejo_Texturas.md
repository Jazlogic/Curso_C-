# Módulo 02: Introducción a la Programación Gráfica

## Clase 07: Manejo de Texturas

### 1. ¿Qué son las Texturas?

Las **texturas** son imágenes (2D, 1D o 3D) que se utilizan para añadir detalle, color y realismo a las superficies de los objetos 3D. En lugar de definir el color de cada vértice o fragmento manualmente, podemos "envolver" una imagen alrededor de un modelo, lo que permite una gran variedad de apariencias con relativamente pocos datos geométricos.

### 2. Coordenadas de Textura (UV Coordinates)

Para mapear una textura sobre un objeto, necesitamos especificar cómo los píxeles de la textura (llamados **texels**) corresponden a los vértices del objeto. Esto se hace utilizando **coordenadas de textura**, comúnmente conocidas como coordenadas UV.

*   **U:** Representa la coordenada horizontal de la textura, variando de 0.0 a 1.0.
*   **V:** Representa la coordenada vertical de la textura, variando de 0.0 a 1.0.

Cada vértice de un modelo 3D tiene asociada una coordenada UV, que indica qué parte de la textura debe aplicarse a ese vértice. OpenGL interpola estas coordenadas UV a través de los triángulos para determinar qué texel corresponde a cada fragmento.

```cpp
// Ejemplo de datos de vértice con coordenadas de textura
float vertices[] = {
    // Posición (x, y, z)  // Coordenadas de Textura (u, v)
     0.5f,  0.5f, 0.0f,   1.0f, 1.0f, // Vértice superior derecho
     0.5f, -0.5f, 0.0f,   1.0f, 0.0f, // Vértice inferior derecho
    -0.5f, -0.5f, 0.0f,   0.0f, 0.0f, // Vértice inferior izquierdo
    -0.5f,  0.5f, 0.0f,   0.0f, 1.0f  // Vértice superior izquierdo
};
```

### 3. Carga de Imágenes para Texturas

OpenGL no tiene funciones integradas para cargar imágenes directamente desde archivos (PNG, JPG, etc.). Necesitamos una biblioteca externa para esto. Una opción popular es **stb_image.h**, una biblioteca de una sola cabecera fácil de integrar.

#### Pasos para cargar una imagen con `stb_image.h`:

1.  Incluir `stb_image.h` en tu proyecto.
2.  Definir `STB_IMAGE_IMPLEMENTATION` en un archivo `.cpp` antes de incluir la cabecera.
3.  Usar `stbi_load()` para cargar la imagen en memoria.
4.  Generar y enlazar una textura OpenGL.
5.  Copiar los datos de la imagen a la textura OpenGL.
6.  Liberar la memoria de la imagen con `stbi_image_free()`.

```cpp
#define STB_IMAGE_IMPLEMENTATION
#include "stb_image.h"

// ...

unsigned int texture;
glGenTextures(1, &texture);
glBindTexture(GL_TEXTURE_2D, texture);

// Configurar opciones de envoltura y filtrado
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);

int width, height, nrChannels;
unsigned char *data = stbi_load("container.jpg", &width, &height, &nrChannels, 0);
if (data)
{
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, width, height, 0, GL_RGB, GL_UNSIGNED_BYTE, data);
    glGenerateMipmap(GL_TEXTURE_2D);
}
else
{
    std::cout << "Failed to load texture" << std::endl;
}
stbi_image_free(data);
```

### 4. Objetos de Textura en OpenGL

Similar a los VBOs y VAOs, OpenGL utiliza **objetos de textura** para gestionar las texturas en la GPU. Los pasos básicos son:

1.  **Generar un ID de textura:** `glGenTextures(1, &textureID);`
2.  **Enlazar la textura:** `glBindTexture(GL_TEXTURE_2D, textureID);` (Activa esta textura para futuras operaciones).
3.  **Cargar datos de imagen:** `glTexImage2D(...)`.
4.  **Generar mipmaps:** `glGenerateMipmap(GL_TEXTURE_2D);` (Opcional, pero recomendado para rendimiento).

### 5. Opciones de Textura: Envoltura y Filtrado

Cuando las coordenadas de textura están fuera del rango [0, 1] o cuando un texel no se mapea directamente a un píxel, OpenGL necesita saber cómo manejarlo. Esto se configura con las opciones de envoltura y filtrado.

#### Opciones de Envoltura (Wrapping):

Controlan cómo se comporta la textura cuando las coordenadas UV están fuera del rango [0, 1].

*   `GL_REPEAT`: Repite la textura.
*   `GL_MIRRORED_REPEAT`: Repite la textura, pero la invierte en cada repetición.
*   `GL_CLAMP_TO_EDGE`: Extiende el color del borde de la textura.
*   `GL_CLAMP_TO_BORDER`: Usa un color de borde especificado.

```cpp
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT); // Para el eje U
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT); // Para el eje V
```

#### Opciones de Filtrado (Filtering):

Controlan cómo se interpola el color de la textura cuando un texel no se mapea directamente a un píxel (magnificación) o cuando varios texels se mapean a un solo píxel (minificación).

*   `GL_NEAREST`: Selecciona el texel más cercano (produce un efecto pixelado).
*   `GL_LINEAR`: Interpola linealmente entre los texels vecinos (produce un efecto más suave).

```cpp
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR); // Para minificación
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR); // Para magnificación
```

### 6. Mipmaps

Los **mipmaps** son colecciones de texturas precalculadas de menor resolución de la misma imagen. Se utilizan para mejorar el rendimiento y la calidad visual cuando un objeto texturizado se ve a distancia. OpenGL selecciona automáticamente el mipmap más apropiado para el nivel de detalle del objeto.

*   `glGenerateMipmap(GL_TEXTURE_2D);` genera automáticamente todos los niveles de mipmap.

### 7. Unidades de Textura

Una GPU puede tener múltiples texturas activas al mismo tiempo. Para ello, se utilizan **unidades de textura**. Cada unidad de textura es un "slot" al que podemos asignar una textura. En el shader, especificamos qué unidad de textura queremos muestrear.

```cpp
// En C++: Activar la unidad de textura 0 y enlazar la textura
glActiveTexture(GL_TEXTURE0);
glBindTexture(GL_TEXTURE_2D, textureID);
// Pasar el índice de la unidad de textura al shader
glUniform1i(glGetUniformLocation(shaderProgram, "ourTexture"), 0);

// En GLSL (fragment shader):
uniform sampler2D ourTexture;
// ...
FragColor = texture(ourTexture, TexCoords);
```

### 8. Shaders y Texturas

El fragment shader es donde se realiza el muestreo de la textura. Se utiliza la función `texture()` de GLSL, que toma un `sampler2D` (la textura) y las coordenadas de textura UV como entrada, y devuelve el color del texel correspondiente.

```glsl
#version 330 core
out vec4 FragColor;

in vec2 TexCoords; // Coordenadas de textura interpoladas del vertex shader

uniform sampler2D ourTexture; // La textura que vamos a muestrear

void main()
{
    FragColor = texture(ourTexture, TexCoords); // Muestrear la textura
}
```

### Preguntas y Respuestas

1.  **Pregunta:** ¿Qué son las coordenadas UV y para qué se utilizan?
    **Respuesta:** Las coordenadas UV son coordenadas de textura que se utilizan para mapear una imagen (textura) sobre la superficie de un objeto 3D. Indican qué parte de la textura corresponde a cada vértice del modelo.

2.  **Pregunta:** ¿Por qué necesitamos una biblioteca externa como `stb_image.h` para cargar texturas en OpenGL?
    **Respuesta:** OpenGL es una API de bajo nivel que no incluye funcionalidades para cargar imágenes directamente desde formatos de archivo comunes (PNG, JPG). Una biblioteca externa se encarga de decodificar estos formatos y proporcionar los datos de píxeles en un formato que OpenGL pueda entender.

3.  **Pregunta:** Explica la diferencia entre las opciones de filtrado `GL_NEAREST` y `GL_LINEAR`.
    **Respuesta:** `GL_NEAREST` selecciona el texel más cercano al punto de muestreo, lo que produce un efecto pixelado. `GL_LINEAR` interpola linealmente entre los texels vecinos, resultando en una apariencia más suave y menos pixelada.

4.  **Pregunta:** ¿Qué problema resuelven los mipmaps en gráficos 3D?
    **Respuesta:** Los mipmaps resuelven problemas de rendimiento y calidad visual (aliasing) cuando los objetos texturizados se ven a distancia. Al tener versiones de menor resolución de la textura, OpenGL puede seleccionar la más adecuada, evitando muestrear una textura de alta resolución para un objeto pequeño en pantalla.

5.  **Pregunta:** ¿Cómo se comunica la aplicación C++ con el fragment shader para indicarle qué textura debe usar?
    **Respuesta:** La aplicación C++ activa una unidad de textura (`glActiveTexture`), enlaza la textura a esa unidad (`glBindTexture`), y luego pasa el índice de esa unidad de textura al fragment shader a través de una variable `uniform sampler2D`.

### Ejercicios

1.  **Ejercicio 1:** Descarga una imagen simple (por ejemplo, un `container.jpg` o `wall.jpg`) y cárgala en tu programa OpenGL usando `stb_image.h`. Crea un objeto de textura y enlaza la imagen a él.

2.  **Ejercicio 2:** Modifica el ejercicio del cuadrado de la Clase 04 para que tenga coordenadas de textura. Aplica la textura cargada al cuadrado. Asegúrate de que el vertex shader pase las coordenadas de textura al fragment shader.

3.  **Ejercicio 3:** Experimenta con las diferentes opciones de envoltura (`GL_REPEAT`, `GL_CLAMP_TO_EDGE`, etc.) y filtrado (`GL_NEAREST`, `GL_LINEAR`) para la textura. Observa cómo cambian la apariencia del cuadrado.

4.  **Ejercicio 4:** Dibuja dos cuadrados idénticos, pero aplica una textura diferente a cada uno. Esto requerirá usar dos unidades de textura diferentes y dos `uniform sampler2D` en el fragment shader.

5.  **Ejercicio 5:** Investiga cómo se pueden combinar dos texturas en el fragment shader (por ejemplo, multiplicando sus colores o mezclándolos con un factor).

6.  **Ejercicio 6:** Explica el concepto de "atlas de texturas" y por qué es una técnica común en el desarrollo de juegos.

7.  **Ejercicio 7:** Investiga qué es el "filtrado anisotrópico" y cómo mejora la calidad de las texturas vistas en ángulos oblicuos.

8.  **Ejercicio 8:** Crea un programa que dibuje un cubo y aplica una textura a cada una de sus caras. (Esto requerirá definir coordenadas de textura para cada cara del cubo).

9.  **Ejercicio 9:** (Desafío) Implementa un efecto de "desplazamiento de textura" donde la textura se mueve lentamente a través del cuadrado. Esto se puede lograr modificando las coordenadas de textura en el vertex shader o en el fragment shader usando el tiempo.

10. **Ejercicio 10:** (Desafío) Investiga qué son las "texturas de cubemap" y cómo se utilizan para crear entornos (skyboxes) o reflejos. Intenta cargar un cubemap simple y renderizarlo.

---

### Navegación

*   [Anterior: Clase 06 - Introducción a los Shaders (GLSL)](Clase_06_Introduccion_Shaders.md)
*   [Siguiente: Clase 08 - Iluminación Básica](Clase_08_Iluminacion_Basica.md)