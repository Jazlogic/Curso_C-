# Módulo 05: Técnicas Avanzadas de Renderizado

## Clase 03: Post-Procesado

### 1. Introducción al Post-Procesado

El post-procesado (post-processing) es una técnica que aplica efectos visuales a la imagen final después de que se ha renderizado la escena. Estos efectos pueden mejorar el realismo, añadir estilos artísticos o corregir problemas visuales. En esta clase, exploraremos cómo implementar efectos de post-procesado utilizando framebuffers y shaders en OpenGL.

### 2. Framebuffers para Post-Procesado

Un framebuffer es un objeto que almacena los resultados del renderizado (color, profundidad, stencil) en texturas en lugar de mostrarlos directamente en pantalla. Esto permite manipular la imagen antes de presentarla.

*   **Pasos básicos:**
    1. Crear un framebuffer (FBO).
    2. Adjuntar texturas para almacenar color y profundidad.
    3. Renderizar la escena en el framebuffer.
    4. Aplicar efectos de post-procesado a la textura resultante.
    5. Renderizar un quad que cubra toda la pantalla con la textura procesada.

### 3. Efectos Comunes de Post-Procesado

#### a. Inversión de Colores (Inversion)

Invierte los colores de la imagen para crear un efecto negativo.

```glsl
#version 330 core
out vec4 FragColor;
in vec2 TexCoords;

uniform sampler2D screenTexture;

void main()
{
    FragColor = vec4(vec3(1.0 - texture(screenTexture, TexCoords).rgb), 1.0);
}
```

#### b. Escala de Grises (Grayscale)

Convierte la imagen a escala de grises.

```glsl
void main()
{
    vec3 color = texture(screenTexture, TexCoords).rgb;
    float gray = 0.2126 * color.r + 0.7152 * color.g + 0.0722 * color.b;
    FragColor = vec4(vec3(gray), 1.0);
}
```

#### c. Desenfoque (Blur)

Aplica un desenfoque gaussiano para suavizar la imagen.

```glsl
void main()
{
    vec2 texelSize = 1.0 / textureSize(screenTexture, 0);
    vec3 result = vec3(0.0);
    for (int x = -2; x <= 2; ++x)
    {
        for (int y = -2; y <= 2; ++y)
        {
            vec2 offset = vec2(float(x), float(y)) * texelSize;
            result += texture(screenTexture, TexCoords + offset).rgb;
        }
    }
    result /= 25.0; // Normalizar (5x5 kernel)
    FragColor = vec4(result, 1.0);
}
```

#### d. Detección de Bordes (Edge Detection)

Resalta los bordes de la imagen utilizando el operador de Sobel.

```glsl
void main()
{
    vec2 texelSize = 1.0 / textureSize(screenTexture, 0);
    float kernelX[9] = float[](
        -1, 0, 1,
        -2, 0, 2,
        -1, 0, 1
    );
    float kernelY[9] = float[](
        -1, -2, -1,
         0,  0,  0,
         1,  2,  1
    );
    
    vec3 sampleTex[9];
    for (int i = 0; i < 9; i++)
    {
        int x = (i % 3) - 1;
        int y = (i / 3) - 1;
        sampleTex[i] = texture(screenTexture, TexCoords + vec2(x, y) * texelSize).rgb;
    }
    
    vec3 gradientX = vec3(0.0);
    vec3 gradientY = vec3(0.0);
    for (int i = 0; i < 9; i++)
    {
        gradientX += sampleTex[i] * kernelX[i];
        gradientY += sampleTex[i] * kernelY[i];
    }
    
    float edge = length(vec2(gradientX, gradientY));
    FragColor = vec4(vec3(edge), 1.0);
}
```

#### e. Bloom

Resalta las áreas brillantes de la imagen y aplica un desenfoque para simular luz difusa.

1.  **Extraer áreas brillantes:**
    ```glsl
    void main()
    {
        vec3 color = texture(screenTexture, TexCoords).rgb;
        float brightness = dot(color, vec3(0.2126, 0.7152, 0.0722));
        if (brightness > 1.0)
            FragColor = vec4(color, 1.0);
        else
            FragColor = vec4(0.0, 0.0, 0.0, 1.0);
    }
    ```
2.  **Aplicar desenfoque gaussiano** a la textura resultante.
3.  **Combinar** la imagen original con la textura difuminada.

### 4. Implementación en OpenGL

1.  **Crear el framebuffer:**
    ```cpp
    unsigned int framebuffer;
    glGenFramebuffers(1, &framebuffer);
    glBindFramebuffer(GL_FRAMEBUFFER, framebuffer);
    
    // Crear textura para almacenar el color
    unsigned int textureColorBuffer;
    glGenTextures(1, &textureColorBuffer);
    glBindTexture(GL_TEXTURE_2D, textureColorBuffer);
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, width, height, 0, GL_RGB, GL_UNSIGNED_BYTE, NULL);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
    glFramebufferTexture2D(GL_FRAMEBUFFER, GL_COLOR_ATTACHMENT0, GL_TEXTURE_2D, textureColorBuffer, 0);
    
    // Crear renderbuffer para almacenar profundidad y stencil
    unsigned int rbo;
    glGenRenderbuffers(1, &rbo);
    glBindRenderbuffer(GL_RENDERBUFFER, rbo);
    glRenderbufferStorage(GL_RENDERBUFFER, GL_DEPTH24_STENCIL8, width, height);
    glFramebufferRenderbuffer(GL_FRAMEBUFFER, GL_DEPTH_STENCIL_ATTACHMENT, GL_RENDERBUFFER, rbo);
    
    // Verificar que el framebuffer esté completo
    if (glCheckFramebufferStatus(GL_FRAMEBUFFER) != GL_FRAMEBUFFER_COMPLETE)
        std::cout << "ERROR::FRAMEBUFFER:: Framebuffer is not complete!" << std::endl;
    glBindFramebuffer(GL_FRAMEBUFFER, 0);
    ```

2.  **Renderizar la escena en el framebuffer:**
    ```cpp
    glBindFramebuffer(GL_FRAMEBUFFER, framebuffer);
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    // Renderizar la escena aquí
    glBindFramebuffer(GL_FRAMEBUFFER, 0);
    ```

3.  **Aplicar post-procesado:**
    ```cpp
    glDisable(GL_DEPTH_TEST); // No necesitamos profundidad para el quad
    postProcessingShader.use();
    glBindVertexArray(quadVAO);
    glBindTexture(GL_TEXTURE_2D, textureColorBuffer);
    glDrawArrays(GL_TRIANGLES, 0, 6);
    ```

### 5. Preguntas y Respuestas

1.  **Pregunta:** ¿Por qué es útil el post-procesado en gráficos por computadora?
    **Respuesta:** Permite aplicar efectos visuales complejos sin modificar la geometría o la iluminación de la escena, mejorando el realismo o el estilo artístico.

2.  **Pregunta:** ¿Qué es un framebuffer y cómo se utiliza en el post-procesado?
    **Respuesta:** Un framebuffer es un objeto que almacena los resultados del renderizado en texturas. Se utiliza para capturar la escena renderizada y luego aplicar efectos a la textura resultante.

3.  **Pregunta:** ¿Cuál es la diferencia entre el desenfoque gaussiano y el operador de Sobel?
    **Respuesta:** El desenfoque gaussiano suaviza la imagen promediando píxeles cercanos, mientras que el operador de Sobel resalta los bordes calculando gradientes de intensidad.

### 6. Ejercicios

1.  **Ejercicio 1:** Implementa un framebuffer y aplica un efecto de inversión de colores.
2.  **Ejercicio 2:** Crea un shader que convierta la imagen a escala de grises.
3.  **Ejercicio 3:** Implementa un desenfoque gaussiano utilizando un kernel de 5x5.
4.  **Ejercicio 4:** Aplica el operador de Sobel para detectar bordes en la imagen.
5.  **Ejercicio 5:** (Desafío) Implementa el efecto de bloom combinando extracción de brillo, desenfoque y mezcla.

---

### Navegación

*   [Anterior: Clase 02 - Renderizado Diferido](Clase_02_Renderizado_Diferido.md)
*   [Siguiente: Clase 04 - Sombras](Clase_04_Sombras.md)