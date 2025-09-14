# Módulo 02: Introducción a la Programación Gráfica

## Clase 08: Iluminación Básica

### 1. El Modelo de Iluminación de Phong

El modelo de iluminación de Phong es un modelo de iluminación local que simula cómo la luz interactúa con las superficies de los objetos. Combina tres componentes principales:

*   **Ambiente (Ambient):** Representa la luz indirecta que proviene de todas las direcciones, iluminando uniformemente el objeto. Evita que las áreas en sombra sean completamente negras.
*   **Difuso (Diffuse):** Simula la luz que se dispersa uniformemente en todas direcciones cuando golpea una superficie. Depende del ángulo entre la normal de la superficie y la dirección de la luz.
*   **Especular (Specular):** Representa los brillos o reflejos de la luz en superficies brillantes. Depende del ángulo entre la dirección de la vista y la dirección de reflexión de la luz.

La ecuación de Phong se puede expresar como:

`ColorFinal = ColorAmbiente + ColorDifuso + ColorEspecular`

### 2. Componente Ambiente

La componente ambiente es la más simple. Se calcula multiplicando el color de la luz ambiente por el color ambiente del material del objeto.

`ColorAmbiente = LuzAmbiente.color * Material.colorAmbiente`

En los shaders, esto se traduce en:

```glsl
vec3 ambient = light.ambient * material.ambient;
```

### 3. Componente Difuso

La componente difusa simula cómo la luz se dispersa sobre una superficie. Es más intensa cuando la luz incide directamente sobre la superficie y disminuye a medida que el ángulo de incidencia se vuelve más oblicuo. Se calcula usando el producto punto entre el vector normal de la superficie y el vector de dirección de la luz.

`ColorDifuso = LuzDifusa.color * Material.colorDifuso * max(dot(Normal, DireccionLuz), 0.0)`

En los shaders, esto se traduce en:

```glsl
vec3 norm = normalize(Normal);
vec3 lightDir = normalize(light.position - FragPos);
float diff = max(dot(norm, lightDir), 0.0);
vec3 diffuse = light.diffuse * (diff * material.diffuse);
```

### 4. Componente Especular

La componente especular crea los brillos en las superficies. Depende de la dirección de la luz, la dirección de la vista y la reflectividad del material (shininess). Se calcula usando el producto punto entre el vector de dirección de la vista y el vector de reflexión de la luz.

`ColorEspecular = LuzEspecular.color * Material.colorEspecular * pow(max(dot(DireccionVista, ReflexionLuz), 0.0), Material.brillo)`

En los shaders, esto se traduce en:

```glsl
vec3 viewDir = normalize(viewPos - FragPos);
vec3 reflectDir = reflect(-lightDir, norm);
float spec = pow(max(dot(viewDir, reflectDir), 0.0), material.shininess);
vec3 specular = light.specular * (spec * material.specular);
```

### 5. Estructuras de Luz y Material en Shaders

Para organizar los datos de luz y material, es común usar estructuras (`struct`) en GLSL. Esto permite agrupar propiedades relacionadas y pasarlas como `uniforms` al shader.

```glsl
struct Material {
    vec3 ambient;
    vec3 diffuse;
    vec3 specular;
    float shininess;
};
uniform Material material;

struct Light {
    vec3 position;
    vec3 ambient;
    vec3 diffuse;
    vec3 specular;
};
uniform Light light;
```

### 6. Tipos de Fuentes de Luz

Aunque el modelo de Phong es local, podemos aplicarlo a diferentes tipos de fuentes de luz:

*   **Luz Direccional (Directional Light):** Simula una fuente de luz infinitamente lejana (como el sol), donde todos los rayos de luz son paralelos. No tiene posición, solo dirección.
*   **Luz de Punto (Point Light):** Emite luz desde una posición específica en todas direcciones, disminuyendo su intensidad con la distancia (atenuación).
*   **Foco (Spotlight):** Una luz de punto que emite luz en una dirección específica dentro de un cono, con un ángulo de corte.

### 7. Implementación en el Fragment Shader

El cálculo de la iluminación se realiza principalmente en el fragment shader, ya que necesitamos el color final para cada píxel. Necesitaremos las siguientes entradas:

*   `FragPos`: La posición del fragmento en el espacio del mundo.
*   `Normal`: El vector normal de la superficie en la posición del fragmento.
*   `viewPos`: La posición de la cámara (observador) en el espacio del mundo.
*   `light.position`: La posición de la fuente de luz.
*   `light.ambient`, `light.diffuse`, `light.specular`: Colores de la luz.
*   `material.ambient`, `material.diffuse`, `material.specular`, `material.shininess`: Propiedades del material.

```glsl
#version 330 core
out vec4 FragColor;

in vec3 Normal;
in vec3 FragPos;

uniform vec3 viewPos;

struct Material {
    vec3 ambient;
    vec3 diffuse;
    vec3 specular;
    float shininess;
};
uniform Material material;

struct Light {
    vec3 position;
    vec3 ambient;
    vec3 diffuse;
    vec3 specular;
};
uniform Light light;

void main()
{
    // Componente Ambiente
    vec3 ambient = light.ambient * material.ambient;

    // Componente Difuso
    vec3 norm = normalize(Normal);
    vec3 lightDir = normalize(light.position - FragPos);
    float diff = max(dot(norm, lightDir), 0.0);
    vec3 diffuse = light.diffuse * (diff * material.diffuse);

    // Componente Especular
    vec3 viewDir = normalize(viewPos - FragPos);
    vec3 reflectDir = reflect(-lightDir, norm);
    float spec = pow(max(dot(viewDir, reflectDir), 0.0), material.shininess);
    vec3 specular = light.specular * (spec * material.specular);

    vec3 result = ambient + diffuse + specular;
    FragColor = vec4(result, 1.0);
}
```

### Preguntas y Respuestas

1.  **Pregunta:** ¿Cuáles son los tres componentes principales del modelo de iluminación de Phong y qué representa cada uno?
    **Respuesta:** Los tres componentes son: Ambiente (luz indirecta general), Difuso (dispersión de luz en la superficie) y Especular (brillos y reflejos).

2.  **Pregunta:** ¿Cómo se calcula la componente difusa de la iluminación?
    **Respuesta:** Se calcula usando el producto punto entre el vector normal de la superficie y el vector de dirección de la luz, multiplicado por los colores difusos de la luz y el material.

3.  **Pregunta:** ¿Qué papel juega el vector de dirección de la vista (`viewDir`) en el cálculo de la iluminación?
    **Respuesta:** El `viewDir` es crucial para calcular la componente especular, ya que determina el ángulo desde el cual el observador ve el brillo reflejado de la luz.

4.  **Pregunta:** ¿Por qué es útil usar estructuras (`struct`) en GLSL para representar la luz y el material?
    **Respuesta:** Las estructuras permiten organizar y agrupar propiedades relacionadas de la luz y el material, haciendo el código más legible y fácil de mantener, además de facilitar el paso de estos datos como `uniforms` desde la aplicación.

5.  **Pregunta:** Explica la diferencia entre una luz direccional y una luz de punto.
    **Respuesta:** Una luz direccional simula una fuente de luz infinitamente lejana con rayos paralelos (como el sol), sin posición. Una luz de punto emite luz desde una posición específica en todas direcciones, y su intensidad disminuye con la distancia.

### Ejercicios

1.  **Ejercicio 1:** Modifica tu programa anterior para incluir un cubo simple. Implementa el modelo de iluminación de Phong en el fragment shader para iluminar el cubo. Define las propiedades de luz (posición, colores ambiente, difuso, especular) y las propiedades del material del cubo.

2.  **Ejercicio 2:** Haz que la posición de la luz sea un `uniform` y permítele moverse en la escena (por ejemplo, en un círculo alrededor del cubo) para observar cómo cambia la iluminación.

3.  **Ejercicio 3:** Experimenta con diferentes valores para las propiedades `ambient`, `diffuse`, `specular` y `shininess` del material. Observa cómo afectan la apariencia del cubo.

4.  **Ejercicio 4:** Implementa una luz direccional en lugar de una luz de punto. Para ello, solo necesitarás la dirección de la luz, no su posición.

5.  **Ejercicio 5:** (Desafío) Implementa la atenuación de la luz para la luz de punto, de modo que su intensidad disminuya con la distancia. Esto requiere añadir coeficientes de atenuación (constante, lineal, cuadrático) a la estructura `Light` y aplicarlos en el cálculo de la iluminación.

6.  **Ejercicio 6:** (Desafío) Implementa un foco (spotlight). Esto requerirá añadir una dirección de foco y un ángulo de corte a la estructura `Light`, y modificar el cálculo de la iluminación para que solo afecte a los fragmentos dentro del cono del foco.

7.  **Ejercicio 7:** (Desafío) Investiga y aplica el modelo de iluminación de Blinn-Phong, que es una variación del modelo de Phong que a menudo produce resultados más suaves para los brillos especulares.

8.  **Ejercicio 8:** (Desafío) Crea un segundo objeto en la escena (por ejemplo, una esfera) y aplica diferentes propiedades de material a cada objeto para que reaccionen de manera distinta a la misma fuente de luz.

9.  **Ejercicio 9:** (Desafío) Implementa múltiples fuentes de luz en la escena (por ejemplo, dos luces de punto). Suma las contribuciones de cada luz para obtener el color final del fragmento.

10. **Ejercicio 10:** (Desafío) Investiga cómo se pueden usar mapas de normales (normal maps) para añadir detalle de iluminación a una superficie sin aumentar la complejidad geométrica del modelo.

---

### Navegación

*   [Anterior: Clase 07 - Manejo de Texturas](Clase_07_Manejo_Texturas.md)
*   [Siguiente: Clase 09 - Gestión de Cámaras](Clase_09_Gestion_Camaras.md)