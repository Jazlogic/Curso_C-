# Módulo 03: Gráficos 3D y Transformaciones

## Clase 01: Conceptos de Gráficos 3D

### 1. Introducción a los Gráficos 3D

Los gráficos 3D son la representación de objetos y escenas en un espacio tridimensional. A diferencia de los gráficos 2D, que se limitan a un plano, los gráficos 3D añaden la dimensión de profundidad, permitiendo crear entornos más realistas e inmersivos. Para lograr esto, se utilizan una serie de conceptos y técnicas fundamentales que exploraremos en este módulo.

### 2. El Espacio 3D y Sistemas de Coordenadas

En gráficos 3D, trabajamos con un sistema de coordenadas cartesianas tridimensional. Esto significa que cada punto en el espacio se define por tres valores: X, Y y Z.

*   **Eje X:** Generalmente representa la dirección horizontal (izquierda/derecha).
*   **Eje Y:** Generalmente representa la dirección vertical (arriba/abajo).
*   **Eje Z:** Generalmente representa la profundidad (adelante/atrás).

Existen dos convenciones principales para la orientación de los ejes:

*   **Sistema de Coordenadas de Mano Derecha:** Si apuntas el pulgar de tu mano derecha en la dirección del eje X positivo, el índice en la dirección del eje Y positivo, entonces tu dedo medio apuntará en la dirección del eje Z positivo. OpenGL utiliza este sistema.
*   **Sistema de Coordenadas de Mano Izquierda:** Similar al anterior, pero con la mano izquierda. DirectX utiliza este sistema.

Es crucial entender qué sistema de coordenadas se está utilizando para evitar confusiones al modelar y renderizar.

### 3. Vértices, Aristas y Caras (Mallas)

Los objetos 3D se construyen a partir de componentes básicos:

*   **Vértice (Vertex):** Un punto en el espacio 3D, definido por sus coordenadas (x, y, z). Los vértices son los bloques de construcción fundamentales de cualquier modelo 3D.
*   **Arista (Edge):** Una línea que conecta dos vértices. Las aristas forman el esqueleto de un objeto.
*   **Cara (Face):** Una superficie plana definida por tres o más vértices conectados por aristas. En gráficos 3D en tiempo real, las caras suelen ser **triángulos** debido a su simplicidad y a que siempre son planas, lo que facilita los cálculos de renderizado.

Una colección de vértices, aristas y caras que definen la forma de un objeto se conoce como **malla (mesh)**.

### 4. Normales de Vértice y Cara

Las **normales** son vectores que indican la orientación de una superficie. Son fundamentales para los cálculos de iluminación, ya que determinan cómo la luz incide sobre un objeto.

*   **Normal de Cara:** Un vector perpendicular a la superficie de una cara. Se utiliza para iluminación de caras planas.
*   **Normal de Vértice:** Un vector que se calcula promediando las normales de las caras adyacentes a un vértice. Permite una iluminación suave a través de las superficies, haciendo que los objetos parezcan curvos aunque estén compuestos por caras planas.

Las normales deben estar **normalizadas** (tener una longitud de 1) para que los cálculos de iluminación sean correctos.

### 5. El Pipeline Gráfico (Repaso y Expansión)

El pipeline gráfico es una serie de etapas por las que pasan los datos 3D para ser transformados en una imagen 2D en la pantalla. Ya hemos visto algunas etapas, pero ahora las veremos en el contexto 3D:

1.  **Datos de Vértice:** Los vértices del modelo se envían a la GPU.
2.  **Vertex Shader:** Procesa cada vértice individualmente, aplicando transformaciones (modelo, vista, proyección) y calculando atributos como la posición final, normales transformadas y coordenadas de textura.
3.  **Ensamblaje de Primitivas:** Los vértices se agrupan para formar primitivas (triángulos, líneas, puntos).
4.  **Rasterización:** Las primitivas se convierten en fragmentos (posibles píxeles) en la pantalla. Se realiza la interpolación de atributos de vértice (color, normales, UVs) a través de la superficie de la primitiva.
5.  **Fragment Shader:** Procesa cada fragmento, calculando su color final. Aquí es donde se aplica la iluminación, el texturizado y otros efectos visuales.
6.  **Pruebas y Mezcla:** Se realizan pruebas de profundidad (Z-buffer), de stencil y de mezcla (blending) para determinar si el fragmento debe ser dibujado y cómo se combina con los píxeles existentes.
7.  **Framebuffer:** El fragmento final se escribe en el framebuffer, que es la memoria de la pantalla.

### 6. Espacios de Coordenadas en el Pipeline 3D

Los vértices pasan por varias transformaciones a través de diferentes espacios de coordenadas:

*   **Espacio Local (Object Space):** Las coordenadas del modelo tal como fue creado en el software de modelado. El origen está en el centro del modelo.
*   **Espacio del Mundo (World Space):** Las coordenadas del modelo después de aplicar la **matriz de modelo (model matrix)**, que lo posiciona, rota y escala en la escena global.
*   **Espacio de Vista (View Space / Camera Space):** Las coordenadas del modelo vistas desde la perspectiva de la cámara, después de aplicar la **matriz de vista (view matrix)**.
*   **Espacio de Clip (Clip Space):** Las coordenadas del modelo después de aplicar la **matriz de proyección (projection matrix)**. En este espacio, las coordenadas están en el rango [-1, 1] para X, Y y Z. Cualquier cosa fuera de este rango es "recortada" (clipped).
*   **Espacio Normalizado de Dispositivo (Normalized Device Coordinates - NDC):** Después de la división por W (perspectiva), las coordenadas están en el rango [-1, 1] para X, Y y Z. Este es el espacio final antes de la rasterización.
*   **Espacio de Pantalla (Screen Space / Window Space):** Las coordenadas finales en píxeles en la pantalla, después de aplicar la transformación de viewport.

### 7. Profundidad y Z-Buffer

Para que los objetos más cercanos ocluyan correctamente a los objetos más lejanos, se utiliza el **Z-buffer** (también conocido como depth buffer). Es una porción de memoria que almacena la información de profundidad de cada píxel renderizado.

*   Cuando se dibuja un píxel, su valor de profundidad se compara con el valor existente en el Z-buffer.
*   Si el nuevo píxel está más cerca de la cámara, se dibuja y su valor de profundidad se actualiza en el Z-buffer.
*   Si está más lejos, se descarta.

Esto asegura que solo los objetos visibles sean renderizados, resolviendo el problema de la oclusión.

### Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la diferencia fundamental entre gráficos 2D y 3D?
    **Respuesta:** Los gráficos 3D añaden la dimensión de profundidad (eje Z) a la representación de objetos y escenas, permitiendo entornos más realistas e inmersivos que los gráficos 2D, que se limitan a un plano.

2.  **Pregunta:** Explica la diferencia entre el sistema de coordenadas de mano derecha y mano izquierda.
    **Respuesta:** Ambos definen la orientación de los ejes X, Y y Z. En el sistema de mano derecha (usado por OpenGL), si el pulgar es X y el índice es Y, el dedo medio es Z positivo. En el sistema de mano izquierda (usado por DirectX), el dedo medio apuntaría en la dirección opuesta para Z positivo.

3.  **Pregunta:** ¿Qué es una malla (mesh) en gráficos 3D y cuáles son sus componentes básicos?
    **Respuesta:** Una malla es una colección de vértices, aristas y caras que definen la forma de un objeto 3D. Sus componentes básicos son vértices (puntos en el espacio), aristas (líneas que conectan vértices) y caras (superficies, generalmente triángulos).

4.  **Pregunta:** ¿Para qué se utilizan las normales en gráficos 3D?
    **Respuesta:** Las normales son vectores que indican la orientación de una superficie. Son cruciales para los cálculos de iluminación, ya que determinan cómo la luz incide sobre un objeto, permitiendo simular sombras y brillos.

5.  **Pregunta:** Describe brevemente las etapas principales del pipeline gráfico 3D.
    **Respuesta:** Las etapas principales incluyen el Vertex Shader (transforma vértices), Ensamblaje de Primitivas (forma triángulos), Rasterización (convierte a fragmentos), Fragment Shader (calcula color final), y Pruebas y Mezcla (maneja oclusión y transparencia).

6.  **Pregunta:** ¿Qué es el Z-buffer y cuál es su propósito?
    **Respuesta:** El Z-buffer (o depth buffer) es una porción de memoria que almacena la información de profundidad de cada píxel. Su propósito es asegurar que los objetos más cercanos a la cámara se dibujen por encima de los objetos más lejanos, resolviendo el problema de la oclusión.

### Ejercicios

1.  **Ejercicio 1:** Dibuja un cubo simple en OpenGL. Asegúrate de que las caras estén orientadas correctamente (front-facing) y que el culling de caras traseras esté habilitado.

2.  **Ejercicio 2:** Experimenta con diferentes orientaciones de los ejes en tu mente. Si el eje Y es "arriba" y el eje X es "derecha", ¿hacia dónde apunta el eje Z en un sistema de mano derecha y en uno de mano izquierda?

3.  **Ejercicio 3:** Modifica tu cubo para que cada vértice tenga una normal. Visualiza estas normales (por ejemplo, dibujando una pequeña línea desde cada vértice en la dirección de su normal) para entender su orientación.

4.  **Ejercicio 4:** Deshabilita el Z-buffer (`glDisable(GL_DEPTH_TEST);`) y observa cómo los objetos se dibujan sin tener en cuenta su profundidad. Vuelve a habilitarlo para ver la diferencia.

5.  **Ejercicio 5:** Dibuja dos cubos que se superpongan parcialmente. Observa cómo el Z-buffer maneja la oclusión. Intenta cambiar el orden en que se dibujan los cubos y verifica si el resultado visual cambia (no debería si el Z-buffer está funcionando correctamente).

6.  **Ejercicio 6:** Investiga el concepto de "back-face culling" y cómo se implementa en OpenGL para optimizar el renderizado.

7.  **Ejercicio 7:** Explica la diferencia entre el espacio de clip y el espacio normalizado de dispositivo (NDC).

8.  **Ejercicio 8:** (Desafío) Implementa un sistema de coordenadas local para un objeto y luego aplícale una matriz de modelo para posicionarlo en el espacio del mundo.

9.  **Ejercicio 9:** (Desafío) Investiga qué es el "stencil buffer" y cómo se puede utilizar en gráficos 3D (por ejemplo, para reflejos o sombras).

10. **Ejercicio 10:** (Desafío) Crea una pequeña aplicación que permita al usuario alternar entre un sistema de coordenadas de mano derecha y mano izquierda para visualizar cómo afecta la orientación de los objetos.

---

### Navegación

*   [Anterior: Módulo 02 - Introducción a la Programación Gráfica](Modulo_02_Introduccion_Programacion_Grafica/Clase_10_Introduccion_Carga_Modelos_3D.md)
*   [Siguiente: Clase 02 - Matrices y Transformaciones 3D (Traslación, Rotación, Escalado)](Clase_02_Matrices_Transformaciones_3D.md)