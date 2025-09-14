# Módulo 05: Técnicas Avanzadas de Renderizado

## Clase 04: Sombras

### 1. Introducción a las Sombras

Las sombras son esenciales para aumentar el realismo en gráficos por computadora, ya que proporcionan información sobre la posición relativa de los objetos y las fuentes de luz. En esta clase, exploraremos técnicas para implementar sombras en tiempo real utilizando OpenGL.

### 2. Tipos de Sombras

#### a. Sombras Planas (Planar Shadows)

Proyectan sombras sobre un plano específico (como el suelo). Son simples pero limitadas a superficies planas.

#### b. Sombras de Mapa de Profundidad (Shadow Mapping)

La técnica más común para sombras dinámicas. Utiliza un mapa de profundidad desde la perspectiva de la luz para determinar qué áreas están en sombra.

#### c. Sombras Suaves (PCF - Percentage Closer Filtering)

Suaviza los bordes de las sombras para evitar el aliasing.

#### d. Sombras en Volumen (Volumetric Shadows)

Simulan efectos de luz dispersa, como "god rays".

### 3. Shadow Mapping

#### a. Concepto Básico

1.  **Renderizar desde la Luz:** Se renderiza la escena desde la perspectiva de la luz y se almacena la profundidad en una textura (shadow map).
2.  **Renderizar desde la Cámara:** Durante el renderizado normal, se compara la profundidad de cada fragmento con la almacenada en el shadow map para determinar si está en sombra.

#### b. Implementación en OpenGL

**Paso 1: Crear el Shadow Map**

```cpp
// Crear framebuffer para el shadow map
unsigned int depthMapFBO;
glGenFramebuffers(1, &depthMapFBO);

// Crear textura para el shadow map
unsigned int depthMap;
glGenTextures(1, &depthMap);
glBindTexture(GL_TEXTURE_2D, depthMap);
glTexImage2D(GL_TEXTURE_2D, 0, GL_DEPTH_COMPONENT, SHADOW_WIDTH, SHADOW_HEIGHT, 0, GL_DEPTH_COMPONENT, GL_FLOAT, NULL);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_NEAREST);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_NEAREST);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_BORDER);
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_BORDER);
float borderColor[] = { 1.0f, 1.0f, 1.0f, 1.0f };
glTexParameterfv(GL_TEXTURE_2D, GL_TEXTURE_BORDER_COLOR, borderColor);

// Adjuntar la textura al framebuffer
glBindFramebuffer(GL_FRAMEBUFFER, depthMapFBO);
glFramebufferTexture2D(GL_FRAMEBUFFER, GL_DEPTH_ATTACHMENT, GL_TEXTURE_2D, depthMap, 0);
glDrawBuffer(GL_NONE);
glReadBuffer(GL_NONE);
glBindFramebuffer(GL_FRAMEBUFFER, 0);
```

**Paso 2: Renderizar desde la Perspectiva de la Luz**

```cpp
// Configurar matriz de vista y proyección desde la luz
glm::mat4 lightProjection = glm::ortho(-10.0f, 10.0f, -10.0f, 10.0f, 1.0f, 7.5f);
glm::mat4 lightView = glm::lookAt(lightPos, glm::vec3(0.0f), glm::vec3(0.0, 1.0, 0.0));
glm::mat4 lightSpaceMatrix = lightProjection * lightView;

// Renderizar la escena en el shadow map
simpleDepthShader.use();
simpleDepthShader.setMat4("lightSpaceMatrix", lightSpaceMatrix);

glViewport(0, 0, SHADOW_WIDTH, SHADOW_HEIGHT);
glBindFramebuffer(GL_FRAMEBUFFER, depthMapFBO);
glClear(GL_DEPTH_BUFFER_BIT);
// Renderizar objetos aquí
glBindFramebuffer(GL_FRAMEBUFFER, 0);
```

**Paso 3: Renderizar desde la Cámara y Aplicar Sombras**

```glsl
// Fragment Shader para sombras
float ShadowCalculation(vec4 fragPosLightSpace)
{
    // Convertir a coordenadas NDC [-1,1]
    vec3 projCoords = fragPosLightSpace.xyz / fragPosLightSpace.w;
    projCoords = projCoords * 0.5 + 0.5; // Convertir a [0,1]
    
    // Obtener la profundidad más cercana desde el shadow map
    float closestDepth = texture(shadowMap, projCoords.xy).r;
    
    // Obtener la profundidad actual del fragmento desde la luz
    float currentDepth = projCoords.z;
    
    // Comparar profundidades
    float shadow = currentDepth > closestDepth ? 1.0 : 0.0;
    
    return shadow;
}
```

### 4. Mejoras al Shadow Mapping

#### a. Percentage Closer Filtering (PCF)

Suaviza los bordes de las sombras muestreando múltiples puntos alrededor del fragmento:

```glsl
float shadow = 0.0;
vec2 texelSize = 1.0 / textureSize(shadowMap, 0);
for(int x = -1; x <= 1; ++x)
{
    for(int y = -1; y <= 1; ++y)
    {
        float pcfDepth = texture(shadowMap, projCoords.xy + vec2(x, y) * texelSize).r;
        shadow += currentDepth > pcfDepth ? 1.0 : 0.0;
    }
}
shadow /= 9.0;
```

#### b. Shadow Mapping Omnidireccional (Point Light Shadows)

Utiliza un cubemap para almacenar profundidades en todas las direcciones, ideal para luces puntuales.

### 5. Preguntas y Respuestas

1.  **Pregunta:** ¿Por qué el shadow mapping es la técnica más utilizada para sombras dinámicas?
    **Respuesta:** Porque es eficiente y funciona bien con hardware moderno, permitiendo sombras en tiempo real para escenas complejas.

2.  **Pregunta:** ¿Qué es el "shadow acne" y cómo se soluciona?
    **Respuesta:** Son artefactos visuales causados por imprecisiones en la comparación de profundidades. Se soluciona añadiendo un pequeño bias (desplazamiento) a la comparación.

3.  **Pregunta:** ¿Cuál es la ventaja del PCF?
    **Respuesta:** Suaviza los bordes de las sombras, eliminando el efecto de "dientes de sierra" (aliasing).

### 6. Ejercicios

1.  **Ejercicio 1:** Implementa un shadow map básico para una luz direccional.
2.  **Ejercicio 2:** Aplica PCF para suavizar los bordes de las sombras.
3.  **Ejercicio 3:** Experimenta con diferentes resoluciones de shadow map para observar su impacto en la calidad.
4.  **Ejercicio 4:** (Desafío) Implementa sombras omnidireccionales para una luz puntual.
5.  **Ejercicio 5:** (Desafío) Combina shadow mapping con técnicas de post-procesado para crear efectos de luz volumétrica.

---

### Navegación

*   [Anterior: Clase 03 - Post-Procesado](Clase_03_Post-Procesado.md)
*   [Siguiente: Actualizar README.md](README.md)