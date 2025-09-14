# Módulo 07: Optimización y Rendimiento

## Clase 01: Técnicas de Optimización Gráfica

### Introducción

La optimización gráfica es crucial para desarrollar aplicaciones y juegos que funcionen de manera fluida y eficiente en una amplia gama de hardware. En esta clase, exploraremos diversas técnicas para mejorar el rendimiento de nuestras aplicaciones gráficas, centrándonos en cómo reducir la carga de trabajo de la CPU y la GPU.

### 1. Optimización de la CPU

La CPU es responsable de preparar los datos para la GPU, gestionar la lógica del juego, la física, la IA, etc. Una CPU sobrecargada puede causar cuellos de botella, incluso si la GPU no está a plena capacidad.

#### 1.1. Culling (Descarte)

*   **Frustum Culling:** Descartar objetos que están fuera del campo de visión de la cámara. Esto reduce la cantidad de datos enviados a la GPU.
*   **Occlusion Culling:** Descartar objetos que están ocultos detrás de otros objetos más cercanos a la cámara. Requiere algoritmos más complejos (ej. oclusión por hardware, portales).
*   **Back-face Culling:** Descartar las caras de los modelos que no son visibles para la cámara (ej. la parte trasera de un cubo). Esto se suele configurar en el pipeline de renderizado.

#### 1.2. Batching (Agrupación)

*   **Static Batching:** Combinar múltiples objetos estáticos (que no se mueven) en una sola malla grande para reducir el número de llamadas de dibujo (draw calls).
*   **Dynamic Batching:** Combinar pequeños objetos que se mueven en una sola llamada de dibujo. Esto es más complejo y tiene limitaciones.

#### 1.3. Instancing

*   Renderizar múltiples copias del mismo objeto (con diferentes transformaciones) en una sola llamada de dibujo. Ideal para árboles, hierba, partículas, etc.

### 2. Optimización de la GPU

La GPU es responsable de renderizar los píxeles. Una GPU sobrecargada puede llevar a bajas tasas de fotogramas.

#### 2.1. Overdraw

*   El overdraw ocurre cuando los píxeles se dibujan varias veces en la misma ubicación en la pantalla. Esto es ineficiente. Técnicas para reducirlo incluyen ordenar los objetos de adelante hacia atrás (para objetos opacos) y usar Z-prepass.

#### 2.2. Reducción de la Complejidad de los Shaders

*   Los shaders complejos con muchas operaciones matemáticas, texturas o ramas condicionales pueden ser lentos. Simplificar los shaders o usar niveles de detalle (LOD) para shaders puede mejorar el rendimiento.

#### 2.3. Optimización de Texturas

*   **Compresión de Texturas:** Reducir el tamaño de las texturas en memoria de la GPU y el ancho de banda necesario para acceder a ellas.
*   **MIP-mapping:** Usar versiones de menor resolución de las texturas para objetos distantes, reduciendo el muestreo de texturas y el aliasing.
*   **Atlas de Texturas:** Combinar múltiples texturas pequeñas en una sola textura grande para reducir los cambios de estado de la GPU.

### 3. Niveles de Detalle (Level of Detail - LOD)

*   Renderizar versiones simplificadas de los modelos 3D a medida que se alejan de la cámara. Esto reduce la cantidad de vértices y triángulos procesados por la GPU.

### 4. Perfilado y Herramientas

*   **Perfilado:** Medir el rendimiento de la aplicación para identificar cuellos de botella (CPU o GPU). Herramientas como RenderDoc, NVIDIA Nsight, o AMD GPUView son esenciales.
*   **Contadores de Rendimiento:** Utilizar contadores de rendimiento de la GPU para entender qué etapas del pipeline son las más costosas.

### Preguntas y Respuestas

1.  **¿Cuál es la diferencia principal entre Frustum Culling y Occlusion Culling?**
    *   Frustum Culling descarta objetos fuera del volumen de visión de la cámara. Occlusion Culling descarta objetos que están dentro del volumen de visión pero ocultos por otros objetos más cercanos.
2.  **¿Por qué el número de draw calls es importante para el rendimiento de la CPU?**
    *   Cada draw call implica una comunicación entre la CPU y la GPU, lo que tiene una sobrecarga. Reducir el número de draw calls (mediante batching o instancing) disminuye la carga de trabajo de la CPU.
3.  **¿Qué es el Z-prepass y cómo ayuda a reducir el overdraw?**
    *   El Z-prepass es una técnica donde se renderiza la escena una primera vez solo para llenar el Z-buffer (buffer de profundidad) sin escribir color. Luego, en el renderizado real, los fragmentos que fallan la prueba de profundidad se descartan temprano, reduciendo el overdraw.

### Ejercicios

1.  Implementa Frustum Culling básico para un conjunto de objetos en tu escena.
2.  Crea un sistema de instancing para renderizar 1000 cubos con una sola llamada de dibujo.
3.  Investiga cómo implementar un sistema de LOD simple para un modelo 3D, cambiando entre dos versiones del modelo (alta y baja poli) según la distancia a la cámara.
4.  Simula el overdraw en una escena y mide su impacto en el rendimiento (si tienes herramientas de perfilado).
5.  Implementa un sistema de batching estático para combinar varios objetos pequeños en una sola malla.
6.  Explica cómo los atlas de texturas pueden mejorar el rendimiento y crea un ejemplo conceptual.
7.  Investiga y describe cómo se utilizan los quadtrees o octrees para la optimización espacial en la detección de colisiones o culling.
8.  Modifica un shader existente para reducir su complejidad y observa el impacto en el rendimiento (si es posible).
9.  Implementa MIP-mapping para una textura y observa la mejora visual y de rendimiento en objetos distantes.
10. Describe un flujo de trabajo típico para perfilar una aplicación gráfica e identificar cuellos de botella.

### Navegación

*   [Volver al Módulo 07](../Modulo_07_Optimizacion_Rendimiento/README.md) (Este enlace se actualizará cuando se cree el README del módulo)
*   [Siguiente Clase: Depuración de Gráficos](Clase_02_Depuracion_Graficos.md)