# Módulo 02: Introducción a la Programación Gráfica

## Clase 03: Primeros Pasos con OpenGL/DirectX (Introducción)

### 1. Introducción a las APIs Gráficas: OpenGL y DirectX

Para interactuar con la tarjeta gráfica y renderizar gráficos, necesitamos utilizar una API (Interfaz de Programación de Aplicaciones) gráfica. Las dos APIs más prominentes en el desarrollo de gráficos son OpenGL y DirectX.

*   **OpenGL (Open Graphics Library):** Es una API multiplataforma y de código abierto, mantenida por el Khronos Group. Es ampliamente utilizada en diversas industrias, incluyendo CAD, visualización científica y desarrollo de juegos (especialmente en plataformas no Windows).
*   **DirectX:** Es una colección de APIs desarrolladas por Microsoft, exclusiva para plataformas Windows y Xbox. DirectX incluye Direct3D (para gráficos 3D), Direct2D (para gráficos 2D), DirectInput (para entrada), DirectSound (para audio), entre otros. Es la API dominante en el desarrollo de juegos para Windows.

Aunque este curso se centrará principalmente en OpenGL por su naturaleza multiplataforma, es crucial entender que ambos tienen el mismo objetivo: proporcionar una interfaz para que los programadores controlen el hardware gráfico.

### 2. El Concepto de Contexto Gráfico

Antes de poder dibujar algo, necesitamos un "contexto gráfico". Un contexto gráfico es un entorno de estado que contiene toda la información necesaria para que la GPU (Unidad de Procesamiento Gráfico) realice operaciones de renderizado. Esto incluye:

*   El estado de la máquina de estados de OpenGL/DirectX (buffers, texturas, shaders, etc.).
*   La configuración de la ventana donde se dibujará.
*   Punteros a las funciones de la API.

Bibliotecas como GLFW (para OpenGL) o las funciones de creación de dispositivos de DirectX se encargan de la creación y gestión de este contexto.

### 3. El Bucle de Renderizado (Game Loop/Render Loop)

Todas las aplicaciones gráficas interactivas operan en un bucle continuo, a menudo llamado "bucle de renderizado" o "game loop". Este bucle se encarga de:

1.  **Procesar Entradas:** Leer eventos del teclado, ratón, joystick, etc.
2.  **Actualizar el Estado del Juego/Aplicación:** Mover objetos, calcular físicas, actualizar animaciones.
3.  **Renderizar:** Dibujar la escena actual en la pantalla.

Este bucle se ejecuta tan rápido como sea posible para mantener una alta tasa de fotogramas (FPS - Frames Per Second), creando la ilusión de movimiento fluido.

```cpp
// Pseudocódigo de un bucle de renderizado básico

while (ventana_abierta) {
    // 1. Procesar entradas (eventos del usuario)
    procesar_eventos();

    // 2. Actualizar el estado de la aplicación/juego
    actualizar_logica_juego();

    // 3. Renderizar la escena
    limpiar_buffers(); // Limpiar la pantalla de la imagen anterior
    dibujar_objetos(); // Dibujar todos los objetos de la escena
    intercambiar_buffers(); // Mostrar la imagen renderizada en pantalla
}
```

### 4. Buffers de Dibujo (Framebuffers y Double Buffering)

Cuando dibujamos en la pantalla, no dibujamos directamente en lo que el usuario ve. En su lugar, utilizamos "buffers de dibujo":

*   **Framebuffer:** Es una colección de buffers de memoria que almacenan la información de una imagen. El más común es el "color buffer", que almacena los valores de color de cada píxel.
*   **Double Buffering:** Para evitar el "tearing" (desgarro de la imagen) y el parpadeo, se utiliza una técnica llamada doble buffering. Se tienen dos buffers de color:
    *   **Front Buffer:** El buffer que se está mostrando actualmente en la pantalla.
    *   **Back Buffer:** El buffer donde se está dibujando la siguiente imagen.

Una vez que la imagen en el back buffer está completa, los buffers se "intercambian" (swap buffers), y el back buffer se convierte en el front buffer, mostrando la nueva imagen de forma instantánea y fluida.

### 5. El Viewport

El viewport define la región rectangular de la ventana donde OpenGL/DirectX realizará el renderizado. Se especifica en coordenadas de píxeles de la ventana. Es común que el viewport ocupe toda la ventana, pero se puede ajustar para renderizar en una subsección de la misma (por ejemplo, para una pantalla dividida).

```cpp
// Ejemplo de configuración de viewport en OpenGL
glViewport(0, 0, ancho_ventana, alto_ventana);
// Los primeros dos parámetros son las coordenadas x e y de la esquina inferior izquierda del viewport.
// Los últimos dos parámetros son el ancho y el alto del viewport.
```

### 6. Conceptos Básicos de Dibujo: Vértices y Primitivas

En gráficos 3D, todo se construye a partir de formas geométricas básicas llamadas "primitivas". Las primitivas más comunes son:

*   **Puntos:** Un solo vértice.
*   **Líneas:** Dos vértices conectados.
*   **Triángulos:** Tres vértices conectados, formando una superficie plana. Los triángulos son la primitiva fundamental en gráficos 3D porque son siempre planos y fáciles de rasterizar.

Para dibujar estas primitivas, necesitamos especificar sus vértices. Un vértice es una colección de atributos (posición, color, coordenadas de textura, normal, etc.) que definen un punto en el espacio 3D.

### Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la principal diferencia entre OpenGL y DirectX?
    **Respuesta:** OpenGL es una API multiplataforma y de código abierto, mientras que DirectX es una colección de APIs propietarias de Microsoft, exclusiva para plataformas Windows y Xbox.

2.  **Pregunta:** ¿Qué es un contexto gráfico y por qué es necesario?
    **Respuesta:** Un contexto gráfico es un entorno de estado que contiene toda la información necesaria para que la GPU realice operaciones de renderizado. Es necesario porque la GPU necesita saber cómo y dónde dibujar, y qué recursos utilizar.

3.  **Pregunta:** Describe los tres pasos principales de un bucle de renderizado.
    **Respuesta:** Los tres pasos principales son: procesar entradas (eventos del usuario), actualizar el estado de la aplicación/juego (lógica, física, animaciones) y renderizar la escena (dibujar en pantalla).

4.  **Pregunta:** ¿Para qué se utiliza la técnica de "double buffering"?
    **Respuesta:** Se utiliza para evitar el "tearing" (desgarro de la imagen) y el parpadeo. Se dibuja la siguiente imagen en un buffer trasero mientras el buffer frontal se muestra, y luego se intercambian para una visualización fluida.

5.  **Pregunta:** ¿Por qué los triángulos son la primitiva geométrica más utilizada en gráficos 3D?
    **Respuesta:** Los triángulos son la primitiva fundamental porque son siempre planos (no pueden ser cóncavos o convexos como los cuadriláteros) y son fáciles de rasterizar por el hardware gráfico.

### Ejercicios

1.  **Ejercicio 1:** Investiga y compara las ventajas y desventajas de OpenGL y DirectX para el desarrollo de videojuegos.

2.  **Ejercicio 2:** Explica con tus propias palabras el concepto de "máquina de estados" en el contexto de OpenGL.

3.  **Ejercicio 3:** Dibuja un diagrama de flujo que represente un bucle de renderizado más detallado, incluyendo la gestión del tiempo (delta time) para una actualización de lógica independiente de los fotogramas.

4.  **Ejercicio 4:** Investiga qué otros tipos de buffers existen en un framebuffer además del color buffer (por ejemplo, depth buffer, stencil buffer) y cuál es su función.

5.  **Ejercicio 5:** Si tienes una ventana de 1280x720 píxeles y quieres renderizar tu escena en la mitad superior izquierda de la ventana, ¿qué parámetros usarías para `glViewport`?

6.  **Ejercicio 6:** Explica la diferencia entre "vértice" y "fragmento" en el pipeline gráfico.

7.  **Ejercicio 7:** Investiga qué es un "Vertex Buffer Object" (VBO) en OpenGL y por qué es importante para el rendimiento.

8.  **Ejercicio 8:** ¿Qué es la "normalización de coordenadas de dispositivo" (NDC - Normalized Device Coordinates) y cómo se relaciona con el viewport?

9.  **Ejercicio 9:** (Desafío) Investiga cómo se maneja la entrada del usuario (teclado/ratón) en OpenGL utilizando GLFW. Escribe un pequeño fragmento de código que imprima un mensaje cuando se presione una tecla específica.

10. **Ejercicio 10:** (Desafío) Investiga el concepto de "Vertex Array Object" (VAO) en OpenGL y cómo se utiliza junto con los VBOs para organizar los datos de los vértices.

---

### Navegación

*   [Anterior: Clase 02 - Configuración del Entorno de Desarrollo Gráfico](Clase_02_Configuracion_Entorno_Grafico.md)
*   [Siguiente: Clase 04 - Dibujo de Primitivas (Puntos, Líneas, Triángulos)](Clase_04_Dibujo_Primitivas.md)