# Módulo 04: Iluminación Avanzada y Sombras

## Clase 04: Shaders Avanzados (GLSL)

### 1. Introducción a Shaders Avanzados

Los shaders avanzados permiten crear efectos visuales complejos y personalizados en tiempo real, como iluminación dinámica, sombras, reflejos y efectos post-procesamiento. En esta clase, exploraremos técnicas avanzadas de programación de shaders utilizando GLSL (OpenGL Shading Language).

### 2. Shaders de Geometría (Geometry Shaders)

Los shaders de geometría operan en primitivas completas (puntos, líneas o triángulos) y pueden generar nuevas geometrías o modificar las existentes. Son útiles para efectos como:

*   **Tessellation (Teselación):** Dividir primitivas en geometrías más detalladas.
*   **Explosión de Modelos:** Dividir un modelo en fragmentos para efectos visuales.
*   **Generación de Normales:** Calcular normales en tiempo de ejecución.

```glsl
#version 330 core
layout (triangles) in;
layout (triangle_strip, max_vertices = 3) out;

void main()
{
    for (int i = 0; i < 3; i++)
    {
        gl_Position = gl_in[i].gl_Position;
        EmitVertex();
    }
    EndPrimitive();
}
```

### 3. Shaders de Teselación (Tessellation Shaders)

Los shaders de teselación permiten aumentar el detalle geométrico de un modelo dinámicamente. Constan de dos etapas:

*   **Tessellation Control Shader (TCS):** Define cómo se divide la primitiva.
*   **Tessellation Evaluation Shader (TES):** Calcula las posiciones de los nuevos vértices.

```glsl
// Tessellation Control Shader
#version 450 core
layout (vertices = 3) out;

void main()
{
    gl_TessLevelOuter[0] = 4.0;
    gl_TessLevelOuter[1] = 4.0;
    gl_TessLevelOuter[2] = 4.0;
    gl_TessLevelInner[0] = 4.0;
}

// Tessellation Evaluation Shader
#version 450 core
layout (triangles, equal_spacing, cw) in;

void main()
{
    vec3 p0 = gl_TessCoord.x * gl_in[0].gl_Position.xyz;
    vec3 p1 = gl_TessCoord.y * gl_in[1].gl_Position.xyz;
    vec3 p2 = gl_TessCoord.z * gl_in[2].gl_Position.xyz;
    gl_Position = vec4(p0 + p1 + p2, 1.0);
}
```

### 4. Shaders de Computación (Compute Shaders)

Los shaders de computación permiten realizar cálculos generales en la GPU, independientemente del pipeline de renderizado. Son ideales para:

*   **Simulaciones Físicas:** Partículas, fluidos, colisiones.
*   **Procesamiento de Imágenes:** Filtros, convoluciones.
*   **Machine Learning en GPU:** Inferencia de modelos.

```glsl
#version 430 core
layout (local_size_x = 16, local_size_y = 16) in;
layout (rgba32f, binding = 0) uniform image2D imgOutput;

void main()
{
    ivec2 pixelCoords = ivec2(gl_GlobalInvocationID.xy);
    vec4 pixel = vec4(0.0, 0.0, 1.0, 1.0); // Azul
    imageStore(imgOutput, pixelCoords, pixel);
}
```

### 5. Efectos de Post-Procesamiento

Los efectos de post-procesamiento se aplican después del renderizado principal. Algunos ejemplos incluyen:

*   **Bloom:** Simular luz brillante y desenfoque.
*   **Motion Blur:** Desenfoque por movimiento.
*   **Depth of Field:** Enfoque selectivo.

```glsl
#version 330 core
out vec4 FragColor;
in vec2 TexCoords;

uniform sampler2D sceneTexture;
uniform sampler2D bloomTexture;

void main()
{
    vec3 sceneColor = texture(sceneTexture, TexCoords).rgb;
    vec3 bloomColor = texture(bloomTexture, TexCoords).rgb;
    FragColor = vec4(sceneColor + bloomColor, 1.0);
}
```

### 6. Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la principal diferencia entre un shader de geometría y un shader de teselación?
    **Respuesta:** El shader de geometría opera en primitivas completas y puede generar nuevas geometrías, mientras que el shader de teselación divide primitivas en geometrías más detalladas sin generar nuevas primitivas.

2.  **Pregunta:** ¿Qué tipo de cálculos se pueden realizar con un shader de computación?
    **Respuesta:** Cualquier cálculo general que pueda beneficiarse del paralelismo masivo de la GPU, como simulaciones físicas, procesamiento de imágenes o inferencia de modelos de machine learning.

3.  **Pregunta:** ¿Por qué es útil el post-procesamiento en gráficos en tiempo real?
    **Respuesta:** Permite aplicar efectos visuales complejos sin modificar la geometría o la iluminación de la escena, mejorando el realismo y la calidad visual.

### 7. Ejercicios

1.  **Ejercicio 1:** Implementa un shader de geometría que duplique cada triángulo en la escena.
2.  **Ejercicio 2:** Crea un shader de teselación para aumentar el detalle de un modelo 3D.
3.  **Ejercicio 3:** Usa un shader de computación para aplicar un filtro de convolución a una textura.
4.  **Ejercicio 4:** Implementa un efecto de bloom combinando el renderizado principal con una textura de brillo.
5.  **Ejercicio 5:** (Desafío) Investiga y experimenta con shaders de ray tracing en tiempo real utilizando GLSL.

---

### Navegación

*   [Anterior: Clase 03 - Materiales y Texturas Avanzadas](Clase_03_Materiales_Texturas_Avanzadas.md)
*   [Siguiente: Actualizar README.md](README.md)