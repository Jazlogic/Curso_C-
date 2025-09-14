# Módulo 04: Iluminación Avanzada y Sombras

## Clase 02: Fuentes de Luz (Direccional, Puntual, Foco)

### 1. Introducción a las Fuentes de Luz

En gráficos 3D, las fuentes de luz son los elementos que emiten luz en la escena, interactuando con los objetos y sus materiales para crear la iluminación. Comprender los diferentes tipos de fuentes de luz y cómo se modelan es crucial para lograr un renderizado realista. En esta clase, exploraremos los tres tipos más comunes de fuentes de luz: direccional, puntual y foco.

### 2. Luz Direccional (Directional Light)

Una luz direccional simula una fuente de luz muy distante, como el sol. Se caracteriza por tener una dirección constante en toda la escena, lo que significa que todos los rayos de luz son paralelos. No tiene una posición específica, y su intensidad no disminuye con la distancia.

*   **Características:**
    *   Dirección constante.
    *   No tiene posición.
    *   Intensidad uniforme en toda la escena.
    *   Ideal para simular luz solar o luz de luna.

*   **Cálculo en Shader:** Solo se necesita la dirección de la luz para los cálculos de iluminación (difuso y especular).

### 3. Luz Puntual (Point Light)

Una luz puntual simula una fuente de luz que emite luz en todas las direcciones desde un punto específico en el espacio, como una bombilla. La intensidad de la luz disminuye a medida que la distancia al objeto aumenta, lo que se conoce como **atenuación (attenuation)**.

*   **Características:**
    *   Emite luz desde un punto en todas direcciones.
    *   Tiene una posición específica.
    *   La intensidad disminuye con la distancia (atenuación).
    *   Ideal para bombillas, velas, etc.

*   **Atenuación:** Se suele calcular con una función que incluye un término constante, uno lineal y uno cuadrático:
    `Atenuación = 1.0 / (Constante + Lineal * Distancia + Cuadrático * Distancia^2)`

*   **Cálculo en Shader:** Se necesita la posición de la luz y la posición del fragmento para calcular la dirección de la luz y la distancia, además de los factores de atenuación.

### 4. Luz de Foco (Spotlight)

Una luz de foco simula una fuente de luz que emite luz en una dirección específica dentro de un cono, como una linterna o un faro. Se caracteriza por tener una posición, una dirección y un ángulo de cono (interno y externo).

*   **Características:**
    *   Emite luz desde un punto en una dirección específica.
    *   Tiene una posición y una dirección.
    *   La luz se limita a un cono.
    *   Ideal para linternas, faros de coche, etc.

*   **Cálculo en Shader:** Además de la posición y dirección de la luz, se necesita el ángulo del cono para determinar si el fragmento está dentro del haz de luz y aplicar la atenuación.

### 5. Implementación en Shaders (GLSL)

Para manejar múltiples tipos de luces, es común definir estructuras en GLSL para cada tipo de luz y pasar sus propiedades como uniformes al shader.

#### Estructura de Luz Direccional:

```glsl
struct DirLight {
    vec3 direction;

    vec3 ambient;
    vec3 diffuse;
    vec3 specular;
};

uniform DirLight dirLight;
```

#### Estructura de Luz Puntual:

```glsl
struct PointLight {
    vec3 position;

    float constant;
    float linear;
    float quadratic;

    vec3 ambient;
    vec3 diffuse;
    vec3 specular;
};

uniform PointLight pointLights[NR_POINT_LIGHTS]; // Array para múltiples luces puntuales
```

#### Estructura de Luz de Foco:

```glsl
struct SpotLight {
    vec3 position;
    vec3 direction;
    float cutOff;
    float outerCutOff;

    float constant;
    float linear;
    float quadratic;

    vec3 ambient;
    vec3 diffuse;
    vec3 specular;
};

uniform SpotLight spotLight;
```

En el `main` del Fragment Shader, se calcularía la contribución de cada tipo de luz y se sumaría para obtener el color final.

### 6. Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la principal diferencia entre una luz direccional y una luz puntual?
    **Respuesta:** Una luz direccional no tiene posición y sus rayos son paralelos, simulando una fuente muy lejana como el sol. Una luz puntual tiene una posición específica y emite luz en todas direcciones, con intensidad que disminuye con la distancia.

2.  **Pregunta:** ¿Qué es la atenuación de la luz y por qué es importante para las luces puntuales y de foco?
    **Respuesta:** La atenuación es la disminución de la intensidad de la luz a medida que aumenta la distancia desde la fuente. Es importante para luces puntuales y de foco para simular un comportamiento realista de la luz en el mundo real.

3.  **Pregunta:** ¿Cómo se define el cono de una luz de foco en GLSL?
    **Respuesta:** Se define mediante dos ángulos: `cutOff` (ángulo interno) y `outerCutOff` (ángulo externo), que determinan la caída de la intensidad de la luz desde el centro del cono hacia los bordes.

4.  **Pregunta:** ¿Por qué una luz direccional no necesita un factor de atenuación?
    **Respuesta:** Porque simula una fuente de luz infinitamente distante, donde los rayos de luz son paralelos y su intensidad no se ve afectada por la distancia dentro de la escena.

### 7. Ejercicios

1.  **Ejercicio 1:** Implementa un shader que soporte una luz direccional. Dibuja un objeto y observa cómo la iluminación cambia al rotar la dirección de la luz.
2.  **Ejercicio 2:** Extiende el shader para incluir una luz puntual. Añade un objeto que represente la luz (por ejemplo, una pequeña esfera) y muévelo por la escena para observar cómo la iluminación afecta a otros objetos.
3.  **Ejercicio 3:** Implementa la atenuación para tu luz puntual. Experimenta con diferentes valores para los términos constante, lineal y cuadrático para ver cómo afectan la caída de la luz.
4.  **Ejercicio 4:** Añade una luz de foco a tu escena. Haz que la luz de foco siga la posición y dirección de la cámara para simular una linterna.
5.  **Ejercicio 5:** (Desafío) Implementa un sistema que permita tener múltiples luces puntuales en la escena, utilizando un array de estructuras en GLSL.

---

### Navegación

*   [Anterior: Clase 01 - Modelos de Iluminación (Phong, Gouraud)](Clase_01_Modelos_Iluminacion.md)
*   [Siguiente: Clase 03 - Materiales y Texturas Avanzadas](Clase_03_Materiales_Texturas_Avanzadas.md)