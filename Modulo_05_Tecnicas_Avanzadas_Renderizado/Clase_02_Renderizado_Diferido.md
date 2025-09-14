# Módulo 05: Técnicas Avanzadas de Renderizado

## Clase 02: Renderizado Diferido

### 1. Introducción al Renderizado Diferido

El renderizado diferido (Deferred Shading) es una técnica de renderizado que separa el cálculo de la iluminación del cálculo de la geometría. En lugar de calcular la iluminación para cada fragmento mientras se renderiza la geometría, el renderizado diferido almacena la información necesaria (posición, normal, color, etc.) en un conjunto de texturas llamado G-buffer. Una vez que toda la geometría ha sido renderizada en el G-buffer, se realiza un segundo paso para calcular la iluminación utilizando la información almacenada.

### 2. Ventajas del Renderizado Diferido

*   **Eficiencia con Múltiples Luces:** La principal ventaja es que el costo de la iluminación es independiente del número de objetos en la escena y solo depende del número de píxeles afectados por las luces. Esto lo hace ideal para escenas con muchas fuentes de luz.
*   **Simplificación del Shader:** Los shaders de geometría son más simples ya que no necesitan calcular la iluminación.

### 3. Desventajas del Renderizado Diferido

*   **Alto Consumo de Memoria:** El G-buffer puede consumir una gran cantidad de memoria de video, especialmente con altas resoluciones y muchos atributos.
*   **Transparencia:** Manejar objetos transparentes es más complejo, ya que la información de profundidad y color se sobrescribe en el G-buffer.
*   **Anti-aliasing:** Técnicas de anti-aliasing como MSAA son más difíciles de implementar directamente con el G-buffer.

### 4. El G-buffer

El G-buffer (Geometry Buffer) es una colección de texturas que almacenan la información de la escena necesaria para el cálculo de la iluminación. Típicamente, un G-buffer puede contener:

*   **Posición (World Space Position):** La posición de cada fragmento en el espacio del mundo.
*   **Normal (World Space Normal):** La normal de cada fragmento en el espacio del mundo.
*   **Color Difuso (Diffuse Color / Albedo):** El color base del objeto.
*   **Color Especular y Brillo (Specular Color and Shininess):** Información sobre la reflectividad especular y el brillo.
*   **Profundidad (Depth):** La profundidad de cada fragmento.

### 5. Proceso de Renderizado Diferido

El proceso se divide en dos pases principales:

1.  **Pase de Geometría (Geometry Pass):**
    *   Se renderiza toda la geometría de la escena. En lugar de calcular la iluminación, el Fragment Shader escribe la información de posición, normal, color, etc., en las texturas del G-buffer.
    *   Se utiliza un Framebuffer Object (FBO) con múltiples adjuntos de color (Multiple Render Targets - MRT) para escribir en varias texturas a la vez.

2.  **Pase de Iluminación (Lighting Pass):**
    *   Se renderiza un quad (o un cubo para luces puntuales) que cubre toda la pantalla. Para cada píxel de este quad, el Fragment Shader lee la información correspondiente del G-buffer.
    *   Con la posición, normal y color del G-buffer, se calcula la iluminación para ese píxel utilizando las fuentes de luz de la escena.
    *   El resultado de la iluminación se escribe en el framebuffer final.

### 6. Implementación en OpenGL (Esquema)

**Pase de Geometría (Fragment Shader):**

```glsl
#version 330 core
layout (location = 0) out vec3 gPosition;
layout (location = 1) out vec3 gNormal;
layout (location = 2) out vec4 gAlbedoSpec;

in vec2 TexCoords;
in vec3 FragPos;
in vec3 Normal;

uniform sampler2D texture_diffuse1;
uniform sampler2D texture_specular1;

void main()
{
    // Almacenar la posición en el espacio del mundo
    gPosition = FragPos;
    // Almacenar la normal en el espacio del mundo
    gNormal = normalize(Normal);
    // Almacenar el color difuso y el componente especular en el canal alfa
    gAlbedoSpec = vec4(texture(texture_diffuse1, TexCoords).rgb, texture(texture_specular1, TexCoords).r);
}
```

**Pase de Iluminación (Fragment Shader):**

```glsl
#version 330 core
out vec4 FragColor;

in vec2 TexCoords;

uniform sampler2D gPosition;
uniform sampler2D gNormal;
uniform sampler2D gAlbedoSpec;

struct Light {
    vec3 Position;
    vec3 Color;
    float Linear;
    float Quadratic;
};
uniform Light lights[NR_LIGHTS];

uniform vec3 viewPos;

void main()
{
    // Recuperar datos del G-buffer
    vec3 FragPos = texture(gPosition, TexCoords).rgb;
    vec3 Normal = texture(gNormal, TexCoords).rgb;
    vec4 AlbedoSpec = texture(gAlbedoSpec, TexCoords);
    vec3 Albedo = AlbedoSpec.rgb;
    float SpecularIntensity = AlbedoSpec.a;

    // Calcular iluminación para cada luz
    vec3 lighting = Albedo * 0.1; // Componente ambiental básico
    vec3 viewDir = normalize(viewPos - FragPos);
    for (int i = 0; i < NR_LIGHTS; ++i)
    {
        // ... (cálculos de iluminación difusa y especular)
        vec3 lightDir = normalize(lights[i].Position - FragPos);
        vec3 diffuse = max(dot(Normal, lightDir), 0.0) * Albedo * lights[i].Color;
        
        vec3 halfwayDir = normalize(lightDir + viewDir);
        float spec = pow(max(dot(Normal, halfwayDir), 0.0), 16.0);
        vec3 specular = lights[i].Color * spec * SpecularIntensity;

        float distance = length(lights[i].Position - FragPos);
        float attenuation = 1.0 / (1.0 + lights[i].Linear * distance + lights[i].Quadratic * (distance * distance));

        lighting += (diffuse + specular) * attenuation;
    }

    FragColor = vec4(lighting, 1.0);
}
```

### 7. Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la principal ventaja del renderizado diferido en comparación con el renderizado forward?
    **Respuesta:** Su eficiencia con un gran número de luces, ya que el costo de la iluminación es independiente del número de objetos y solo depende del número de píxeles afectados por las luces.

2.  **Pregunta:** ¿Qué información se almacena típicamente en un G-buffer?
    **Respuesta:** Posición en el espacio del mundo, normal en el espacio del mundo, color difuso (albedo), color especular y brillo, y profundidad.

3.  **Pregunta:** ¿Cuáles son las principales desventajas del renderizado diferido?
    **Respuesta:** Alto consumo de memoria para el G-buffer, complejidad en el manejo de la transparencia y dificultades con algunas técnicas de anti-aliasing como MSAA.

### 8. Ejercicios

1.  **Ejercicio 1:** Configura un FBO con múltiples adjuntos de color para crear un G-buffer que almacene la posición, normal y color/especular de la escena.
2.  **Ejercicio 2:** Implementa el pase de geometría, donde el Fragment Shader escribe la información necesaria en el G-buffer.
3.  **Ejercicio 3:** Implementa el pase de iluminación, donde un segundo Fragment Shader lee del G-buffer y calcula la iluminación para múltiples fuentes de luz.
4.  **Ejercicio 4:** Experimenta con diferentes números de luces para observar la eficiencia del renderizado diferido.
5.  **Ejercicio 5:** (Desafío) Investiga cómo se puede manejar la transparencia en un pipeline de renderizado diferido.

---

### Navegación

*   [Anterior: Clase 01 - Mapeo de Texturas Avanzado](Clase_01_Mapeo_Texturas_Avanzado.md)
*   [Siguiente: Clase 03 - Post-Procesado](Clase_03_Post-Procesado.md)