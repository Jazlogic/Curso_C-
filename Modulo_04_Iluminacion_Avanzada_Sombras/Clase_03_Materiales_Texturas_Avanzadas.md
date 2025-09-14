# Módulo 04: Iluminación Avanzada y Sombras

## Clase 03: Materiales y Texturas Avanzadas

### 1. Introducción a Materiales y Texturas

Los materiales y las texturas son componentes esenciales para definir la apariencia visual de los objetos en una escena 3D. Mientras que los materiales describen cómo una superficie reacciona a la luz (color, brillo, rugosidad), las texturas añaden detalles visuales y variaciones a la superficie de un objeto. En esta clase, profundizaremos en cómo se definen y utilizan los materiales y exploraremos técnicas avanzadas de texturizado.

### 2. Propiedades del Material

En el contexto de los modelos de iluminación como Phong, un material se define por sus propiedades de respuesta a los diferentes componentes de la luz:

*   **Color Ambiental (Ambient Color):** El color que el material refleja de la luz ambiental. Generalmente es un color oscuro que da un tono base al objeto.
*   **Color Difuso (Diffuse Color):** El color principal del objeto, que refleja la luz de manera uniforme en todas las direcciones. Es el color que vemos bajo iluminación directa.
*   **Color Especular (Specular Color):** El color del brillo especular. Suele ser blanco o gris para metales, o el color del objeto para plásticos.
*   **Brillo (Shininess / Specular Exponent):** Un valor flotante que controla el tamaño y la intensidad del brillo especular. Valores más altos resultan en brillos más pequeños y más intensos (superficies más pulidas).

Estas propiedades se pasan al shader como uniformes y se multiplican por los componentes de luz correspondientes.

### 3. Texturas como Propiedades del Material

En lugar de usar un color constante para las propiedades del material, podemos usar texturas para variar estas propiedades a lo largo de la superficie del objeto. Esto permite crear superficies con detalles complejos y realistas.

*   **Textura Difusa (Diffuse Map):** Una imagen que define el color difuso de cada punto de la superficie. Es la textura más común y a menudo se refiere simplemente como "la textura" del objeto.
*   **Textura Especular (Specular Map):** Una imagen que define el color y la intensidad del brillo especular en cada punto. Las áreas blancas en esta textura tendrán un brillo fuerte, mientras que las negras no tendrán brillo.
*   **Textura Ambiental (Ambient Map):** Similar a la difusa, pero para el componente ambiental. Menos común, ya que la luz ambiental suele ser uniforme.

### 4. Mapeo de Normales (Normal Mapping / Bump Mapping)

El mapeo de normales es una técnica avanzada que permite simular detalles de superficie (como golpes, arrugas o relieves) sin añadir geometría real al modelo. En lugar de modificar la geometría, el mapeo de normales altera la dirección de la normal de la superficie en cada píxel antes de calcular la iluminación.

*   **¿Cómo funciona?** Se utiliza una "mapa de normales" (normal map), que es una textura especial donde cada píxel almacena un vector normal (codificado como un color RGB, donde R=X, G=Y, B=Z). Estos vectores normales se interpretan en el espacio tangente (Tangent Space) del modelo.
*   **Ventajas:** Permite añadir un nivel de detalle visual increíblemente alto a modelos de baja poligonización, mejorando el rendimiento.
*   **Requisitos:** Para usar mapeo de normales, además de las coordenadas de posición y UV, los vértices deben tener atributos de **tangente (tangent)** y **bitangente (bitangent)**, que definen el sistema de coordenadas local (espacio tangente) en cada vértice.

### 5. Mapeo de Desplazamiento (Displacement Mapping)

A diferencia del mapeo de normales, que solo simula detalles, el mapeo de desplazamiento realmente modifica la geometría del modelo. Utiliza un "mapa de altura" (height map) para desplazar los vértices de la malla a lo largo de sus normales. Esto requiere una malla con suficiente resolución para que el desplazamiento sea visible.

*   **Ventajas:** Crea detalles geométricos reales, lo que puede ser útil para sombras precisas y siluetas detalladas.
*   **Desventajas:** Requiere modelos con alta poligonización o técnicas como la teselación para añadir geometría en tiempo de ejecución, lo que es computacionalmente más costoso que el mapeo de normales.

### 6. Mapeo de Oclusión Ambiental (Ambient Occlusion Mapping)

El mapeo de oclusión ambiental (AO) es una técnica que simula cómo las áreas de un objeto que están más ocluidas (es decir, rodeadas por otras partes del objeto) reciben menos luz ambiental. Esto añade profundidad y realismo al renderizado, especialmente en las uniones y grietas de los modelos.

*   **¿Cómo funciona?** Se utiliza un "mapa de oclusión ambiental" (AO map), que es una textura en escala de grises. Las áreas más oscuras en el mapa indican mayor oclusión (menos luz ambiental), y las áreas más claras indican menos oclusión (más luz ambiental).
*   **Cálculo en Shader:** El valor del AO map se multiplica por el componente ambiental de la iluminación.

### 7. Implementación en Shaders (GLSL)

Para utilizar estas texturas avanzadas, se declaran como `sampler2D` uniformes en el Fragment Shader y se accede a ellas utilizando las coordenadas de textura del vértice.

```glsl
#version 330 core

in vec2 TexCoords;
in vec3 Normal;
in vec3 FragPos;
in mat3 TBN; // Matriz Tangente-Bitangente-Normal para Normal Mapping

uniform sampler2D diffuseMap;
uniform sampler2D specularMap;
uniform sampler2D normalMap;
uniform sampler2D aoMap;

// ... (definiciones de luz y otras variables)

void main()
{
    // Obtener normales del mapa de normales (si se usa)
    vec3 norm = texture(normalMap, TexCoords).rgb;
    norm = normalize(norm * 2.0 - 1.0); // Convertir de [0,1] a [-1,1]
    norm = normalize(TBN * norm); // Transformar a World Space

    // Componente Ambiental
    vec3 ambient = light.ambient * texture(diffuseMap, TexCoords).rgb;
    ambient *= texture(aoMap, TexCoords).r; // Aplicar oclusión ambiental

    // Componente Difuso
    vec3 diffuse = light.diffuse * texture(diffuseMap, TexCoords).rgb;

    // Componente Especular
    vec3 specular = light.specular * texture(specularMap, TexCoords).rgb;

    // ... (cálculos de iluminación con las normales y colores de textura)

    FragColor = vec4(result, 1.0);
}
```

### 8. Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la diferencia fundamental entre un mapa difuso y un mapa especular?
    **Respuesta:** Un mapa difuso define el color base del objeto, mientras que un mapa especular define dónde y con qué intensidad aparecerán los brillos especulares en la superficie.

2.  **Pregunta:** ¿Por qué el mapeo de normales es más eficiente que el mapeo de desplazamiento para añadir detalles finos?
    **Respuesta:** El mapeo de normales solo simula detalles alterando las normales para el cálculo de iluminación, sin añadir geometría real. El mapeo de desplazamiento modifica la geometría, lo que es mucho más costoso computacionalmente.

3.  **Pregunta:** ¿Qué es el espacio tangente y por qué es necesario para el mapeo de normales?
    **Respuesta:** El espacio tangente es un sistema de coordenadas local a la superficie de un modelo en cada vértice. Es necesario para el mapeo de normales porque los vectores normales en un mapa de normales se almacenan en este espacio, lo que permite que la textura se aplique correctamente independientemente de la orientación del modelo en el mundo.

4.  **Pregunta:** ¿Qué efecto visual añade el mapeo de oclusión ambiental a una escena?
    **Respuesta:** Añade profundidad y realismo al simular cómo las áreas ocluidas de un objeto reciben menos luz ambiental, haciendo que las grietas y uniones parezcan más oscuras y definidas.

### 9. Ejercicios

1.  **Ejercicio 1:** Carga una textura difusa y aplícala a un cubo. Asegúrate de que las coordenadas UV estén correctamente mapeadas.
2.  **Ejercicio 2:** Encuentra o crea un mapa especular para tu textura difusa y úsalo en tu shader para controlar los brillos. Observa cómo algunas partes del objeto brillan más que otras.
3.  **Ejercicio 3:** Implementa el mapeo de normales. Necesitarás calcular los vectores tangente y bitangente para tu modelo. Carga un mapa de normales y observa cómo los detalles de la superficie parecen tener relieve sin añadir geometría.
4.  **Ejercicio 4:** Carga un mapa de oclusión ambiental y aplícalo a tu shader. Compara el aspecto del objeto con y sin el AO map.
5.  **Ejercicio 5:** (Desafío) Investiga y experimenta con el mapeo de desplazamiento. Considera cómo podrías implementarlo con teselación en OpenGL.

---

### Navegación

*   [Anterior: Clase 02 - Fuentes de Luz (Direccional, Puntual, Foco)](Clase_02_Fuentes_Luz.md)
*   [Siguiente: Clase 04 - Shaders Avanzados (GLSL)](Clase_04_Shaders_Avanzados.md)