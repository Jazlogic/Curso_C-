# Módulo 04: Iluminación Avanzada y Sombras

## Clase 01: Modelos de Iluminación (Phong, Gouraud)

### 1. Introducción a la Iluminación en 3D

La iluminación es fundamental para dar realismo a las escenas 3D. Sin ella, los objetos aparecerían planos y sin volumen. Los modelos de iluminación son algoritmos que simulan cómo la luz interactúa con las superficies de los objetos, calculando el color final de cada píxel. En esta clase, exploraremos dos de los modelos de iluminación más influyentes: Phong y Gouraud.

### 2. El Modelo de Iluminación de Phong

El modelo de iluminación de Phong es un modelo de iluminación local que calcula la intensidad de la luz en cada píxel (o fragmento) de un objeto. Combina tres componentes principales para determinar el color final:

#### a) Componente Ambiental (Ambient Component)

Representa la luz indirecta que proviene de todas las direcciones, simulando la luz que ha rebotado múltiples veces en la escena. Es una luz de fondo constante que asegura que ninguna parte del objeto esté completamente oscura.

*   **Cálculo:** `Color_Ambiental = Luz_Ambiental * Material_Ambiental`

#### b) Componente Difuso (Diffuse Component)

Representa la luz que se dispersa uniformemente en todas las direcciones desde la superficie del objeto. Su intensidad depende del ángulo entre la normal de la superficie y la dirección de la luz. Cuanto más perpendicular sea la luz a la superficie, más brillante será el componente difuso.

*   **Cálculo:** `Color_Difuso = Luz_Difusa * Material_Difuso * max(dot(Normal, Direccion_Luz), 0.0)`

#### c) Componente Especular (Specular Component)

Representa los "brillos" o "reflejos" que aparecen en superficies brillantes. Su intensidad depende del ángulo entre el vector de vista (dirección desde el ojo a la superficie) y el vector de reflexión de la luz. También se ve afectado por la "brillantez" (shininess) del material.

*   **Cálculo:** `Color_Especular = Luz_Especular * Material_Especular * pow(max(dot(Vector_Vista, Vector_Reflexion), 0.0), Brillo)`

#### d) Color Final de Phong

El color final de un fragmento se obtiene sumando los tres componentes:

`Color_Final = Color_Ambiental + Color_Difuso + Color_Especular`

El modelo de Phong se calcula por píxel, lo que produce resultados muy suaves y realistas, pero es computacionalmente más costoso.

### 3. El Modelo de Iluminación de Gouraud

El modelo de iluminación de Gouraud es una alternativa al modelo de Phong que busca reducir el costo computacional. En lugar de calcular la iluminación por píxel, el modelo de Gouraud calcula la iluminación en cada **vértice** de la malla y luego interpola estos colores a través de la superficie del triángulo durante la rasterización.

#### a) Cálculo de Gouraud

1.  Para cada vértice, se calcula el color de iluminación (usando el modelo de Phong o uno similar).
2.  Durante la rasterización, los colores de los vértices se interpolan linealmente a través de la cara del triángulo para determinar el color de cada píxel.

#### b) Ventajas y Desventajas

*   **Ventajas:** Es computacionalmente más rápido que Phong, ya que los cálculos de iluminación complejos se realizan solo en los vértices.
*   **Desventajas:** Puede producir artefactos visuales, especialmente en superficies curvas o con brillos especulares pequeños y pronunciados, ya que la interpolación lineal no captura bien los cambios rápidos de intensidad de luz.

### 4. Implementación en Shaders (GLSL)

Ambos modelos se implementan típicamente en el Fragment Shader. Para Phong, todos los cálculos se realizan en el Fragment Shader. Para Gouraud, los cálculos de iluminación se realizan en el Vertex Shader y el resultado (color) se pasa al Fragment Shader para la interpolación.

#### Ejemplo (Esquema de Phong en Fragment Shader):

```glsl
#version 330 core

in vec3 Normal;
in vec3 FragPos;

uniform vec3 lightPos;
uniform vec3 viewPos;
uniform vec3 lightColor;
uniform vec3 objectColor;

out vec4 FragColor;

void main()
{
    // Componente Ambiental
    float ambientStrength = 0.1;
    vec3 ambient = ambientStrength * lightColor;

    // Componente Difuso
    vec3 norm = normalize(Normal);
    vec3 lightDir = normalize(lightPos - FragPos);
    float diff = max(dot(norm, lightDir), 0.0);
    vec3 diffuse = diff * lightColor;

    // Componente Especular
    float specularStrength = 0.5;
    vec3 viewDir = normalize(viewPos - FragPos);
    vec3 reflectDir = reflect(-lightDir, norm);
    float spec = pow(max(dot(viewDir, reflectDir), 0.0), 32); // 32 es el brillo (shininess)
    vec3 specular = specularStrength * spec * lightColor;

    vec3 result = (ambient + diffuse + specular) * objectColor;
    FragColor = vec4(result, 1.0);
}
```

### 5. Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la principal diferencia entre el modelo de iluminación de Phong y el de Gouraud en términos de dónde se realizan los cálculos?
    **Respuesta:** El modelo de Phong realiza los cálculos de iluminación por píxel (en el Fragment Shader), mientras que el modelo de Gouraud los realiza por vértice (en el Vertex Shader) y luego interpola los colores.

2.  **Pregunta:** ¿Qué componente del modelo de Phong es responsable de los "brillos" en las superficies?
    **Respuesta:** El componente especular.

3.  **Pregunta:** ¿Por qué el modelo de Gouraud puede producir un aspecto menos realista en ciertas situaciones?
    **Respuesta:** Debido a la interpolación lineal de los colores de los vértices, que puede no capturar adecuadamente los cambios rápidos de intensidad de luz, especialmente en brillos especulares o superficies muy curvas.

4.  **Pregunta:** ¿Qué es el "shininess" en el componente especular y cómo afecta el resultado?
    **Respuesta:** El "shininess" (brillo) es un exponente que controla el tamaño y la intensidad del brillo especular. Un valor más alto resulta en un brillo más pequeño y más intenso, simulando una superficie más pulida.

### 6. Ejercicios

1.  **Ejercicio 1:** Implementa un shader que utilice el modelo de iluminación de Phong para un cubo. Experimenta con diferentes valores para los componentes ambiental, difuso y especular.
2.  **Ejercicio 2:** Modifica el shader del ejercicio anterior para implementar el modelo de iluminación de Gouraud. Compara visualmente los resultados entre Phong y Gouraud, prestando atención a los brillos.
3.  **Ejercicio 3:** Añade un control (por ejemplo, una variable uniforme) para ajustar el valor de "shininess" en tu shader de Phong y observa cómo cambia el brillo especular.
4.  **Ejercicio 4:** Crea una esfera (o un objeto con una superficie más curva que un cubo) y aplica ambos modelos de iluminación para apreciar mejor las diferencias.
5.  **Ejercicio 5:** (Desafío) Investiga y explica cómo se calcularía el vector de reflexión (`reflectDir`) si no tuvieras la función `reflect` disponible en GLSL.

---

### Navegación

*   [Anterior: Módulo 03 - Gráficos 3D y Transformaciones](Modulo_03_Graficos_3D_Transformaciones/Clase_04_Modelos_3D_Basicos.md)
*   [Siguiente: Clase 02 - Fuentes de Luz (Direccional, Puntual, Foco)](Clase_02_Fuentes_Luz.md)