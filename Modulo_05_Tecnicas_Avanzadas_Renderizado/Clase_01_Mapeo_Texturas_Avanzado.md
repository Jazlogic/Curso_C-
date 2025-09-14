# Módulo 05: Técnicas Avanzadas de Renderizado

## Clase 01: Mapeo de Texturas Avanzado

### 1. Introducción al Mapeo de Texturas Avanzado

El mapeo de texturas avanzado permite simular detalles complejos en superficies sin aumentar la geometría del modelo. En esta clase, exploraremos técnicas como el mapeo de normales, mapeo de relieve y mapeo de paralaje, que mejoran significativamente el realismo visual.

### 2. Mapeo de Normales (Normal Mapping)

El mapeo de normales utiliza una textura especial (normal map) para alterar las normales de la superficie, simulando detalles como golpes o relieves sin modificar la geometría.

*   **Implementación en GLSL:**
    ```glsl
    vec3 normal = texture(normalMap, TexCoords).rgb;
    normal = normalize(normal * 2.0 - 1.0); // Convertir de [0,1] a [-1,1]
    normal = normalize(TBN * normal); // Transformar al espacio del mundo
    ```

### 3. Mapeo de Relieve (Bump Mapping)

Similar al mapeo de normales, pero utiliza una textura de altura (height map) para modificar las normales basándose en variaciones de intensidad.

### 4. Mapeo de Paralaje (Parallax Mapping)

Mejora el mapeo de relieve ajustando las coordenadas de textura basándose en la altura y la dirección de la vista, creando una ilusión de profundidad más realista.

*   **Implementación en GLSL:**
    ```glsl
    vec2 texCoords = ParallaxMapping(TexCoords, viewDir);
    ```

### 5. Mapeo de Oclusión Ambiental (Ambient Occlusion Mapping)

Simula cómo las áreas ocluidas reciben menos luz ambiental, añadiendo profundidad y realismo.

### 6. Preguntas y Respuestas

1.  **Pregunta:** ¿Qué ventaja tiene el mapeo de normales sobre el aumento de geometría?
    **Respuesta:** El mapeo de normales consume menos recursos al simular detalles sin añadir vértices.

2.  **Pregunta:** ¿Cómo afecta el mapeo de paralaje al rendimiento?
    **Respuesta:** Es más costoso que el mapeo de normales pero más eficiente que técnicas como el desplazamiento geométrico.

### 7. Ejercicios

1.  **Ejercicio 1:** Implementa un shader con mapeo de normales para un modelo 3D.
2.  **Ejercicio 2:** Crea un efecto de relieve usando bump mapping.
3.  **Ejercicio 3:** Experimenta con parallax mapping para simular profundidad en una superficie.

---

### Navegación

*   [Siguiente: Clase 02 - Renderizado Diferido](Clase_02_Renderizado_Diferido.md)