# Módulo 07: Optimización y Rendimiento

## Clase 02: Depuración de Gráficos

### Introducción

La depuración de aplicaciones gráficas puede ser un desafío debido a la complejidad del pipeline de renderizado y la interacción entre la CPU y la GPU. En esta clase, exploraremos técnicas y herramientas para diagnosticar y resolver problemas comunes en el desarrollo gráfico, asegurando que nuestras aplicaciones funcionen como se espera.

### 1. Problemas Comunes en la Depuración Gráfica

*   **Errores de Shader:** Errores de compilación, lógica incorrecta, problemas de rendimiento.
*   **Errores de Estado de OpenGL/DirectX:** Configuración incorrecta de estados (blending, depth test, culling, etc.).
*   **Errores de Matriz/Transformación:** Objetos que aparecen en el lugar equivocado, rotaciones incorrectas, escalado anómalo.
*   **Problemas de Textura:** Texturas que no se cargan, se muestran incorrectamente, o tienen el formato equivocado.
*   **Fugas de Memoria:** No liberar recursos de la GPU (buffers, texturas, shaders).
*   **Artefactos Visuales:** Z-fighting, aliasing, problemas de iluminación.

### 2. Herramientas de Depuración

Existen varias herramientas especializadas que son indispensables para la depuración gráfica:

#### 2.1. Depuradores de GPU

*   **RenderDoc:** Una herramienta de código abierto y multiplataforma para la captura y análisis de frames. Permite inspeccionar cada draw call, el estado del pipeline, los recursos (texturas, buffers), y los resultados de los shaders. Es extremadamente útil para entender exactamente qué está haciendo la GPU.
*   **NVIDIA Nsight Graphics:** Para GPUs NVIDIA, ofrece capacidades avanzadas de perfilado y depuración, incluyendo análisis de rendimiento, depuración de shaders en tiempo real y visualización de la memoria de la GPU.
*   **AMD GPUView / Radeon GPU Analyzer:** Herramientas similares para GPUs AMD.

#### 2.2. Depuradores de CPU

*   **Visual Studio Debugger (Windows):** Para depurar el código C++ en la CPU, inspeccionar variables, seguir el flujo de ejecución y detectar errores lógicos.
*   **GDB (Linux/macOS):** Un depurador de línea de comandos para C/C++.

#### 2.3. Herramientas de Análisis de Memoria

*   **Valgrind (Linux/macOS):** Para detectar fugas de memoria y errores de acceso a memoria.
*   **Visual Leak Detector (Windows):** Una herramienta para Visual Studio que ayuda a detectar fugas de memoria.

### 3. Técnicas de Depuración

#### 3.1. Mensajes de Error y Logging

*   **OpenGL Debug Output:** Habilitar la extensión `GL_ARB_debug_output` (o `KHR_debug`) para recibir mensajes de error y advertencias directamente de OpenGL. Esto es invaluable para detectar configuraciones incorrectas o usos inválidos de la API.
*   **Logging Personalizado:** Imprimir mensajes en la consola en puntos clave del código para rastrear el flujo de ejecución y los valores de las variables.

#### 3.2. Inspección de Recursos

*   **RenderDoc:** Utilizar RenderDoc para inspeccionar el contenido de los buffers (VBOs, EBOs), texturas y framebuffers en cada etapa del renderizado. Esto ayuda a verificar si los datos se están enviando correctamente a la GPU.

#### 3.3. Depuración de Shaders

*   **RenderDoc/Nsight:** Permiten depurar shaders paso a paso, inspeccionar los valores de las variables de entrada y salida en cada etapa del shader, y ver cómo se calculan los colores y las posiciones.
*   **Visualización de Buffers Intermedios:** Renderizar el contenido de buffers intermedios (como el G-buffer en renderizado diferido o los mapas de sombras) a la pantalla para verificar si los cálculos son correctos.

#### 3.4. Renderizado por Partes

*   Deshabilitar temporalmente partes del renderizado (ej. iluminación, post-procesado) para aislar el problema. Renderizar solo la geometría, luego añadir texturas, luego iluminación, etc.

### 4. Consejos Prácticos

*   **Empieza Simple:** Cuando depures, intenta reducir el problema a su forma más simple. Elimina código no relacionado hasta que el error persista.
*   **Divide y Vencerás:** Si un frame no se ve bien, intenta renderizar solo una parte de él (ej. solo un objeto, o solo una etapa del pipeline).
*   **Usa Assertions:** Añade `assert` en tu código para verificar precondiciones y postcondiciones, detectando errores lógicos temprano.
*   **Control de Versiones:** Utiliza Git u otro sistema de control de versiones para poder revertir a versiones anteriores del código cuando introduces un error.

### Preguntas y Respuestas

1.  **¿Qué es un "draw call" y por qué es importante en la depuración?**
    *   Un draw call es una instrucción de la CPU a la GPU para dibujar algo. Inspeccionar los draw calls en un depurador de GPU permite ver el estado de la GPU en el momento de cada dibujo, lo que es crucial para identificar problemas relacionados con el orden de renderizado o la configuración de estados.
2.  **¿Cómo se puede detectar el Z-fighting usando un depurador de GPU?**
    *   El Z-fighting ocurre cuando dos superficies están tan cerca que el buffer de profundidad no puede distinguirlas. En un depurador de GPU, puedes inspeccionar el Z-buffer para ver si hay valores de profundidad muy similares para superficies que deberían estar separadas.
3.  **¿Qué información proporciona el OpenGL Debug Output y cómo se habilita?**
    *   Proporciona mensajes de error, advertencias, información de rendimiento y notificaciones sobre el uso de la API de OpenGL. Se habilita creando un contexto de depuración de OpenGL y registrando una función de callback para procesar los mensajes.

### Ejercicios

1.  Configura tu entorno de desarrollo para habilitar el OpenGL Debug Output y haz que imprima todos los mensajes de error y advertencia.
2.  Introduce intencionalmente un error de shader (ej. un tipo de variable incorrecto) y utiliza un depurador de GPU (como RenderDoc) para diagnosticar el problema.
3.  Carga una textura con un formato incorrecto y observa cómo se manifiesta el error. Luego, usa una herramienta de depuración para identificar la causa.
4.  Crea una escena con dos planos muy cercanos y observa el Z-fighting. Intenta resolverlo ajustando la profundidad del frustum o usando un offset de polígono.
5.  Utiliza un depurador de GPU para inspeccionar el contenido de un VBO y un EBO después de cargarlos, verificando que los datos sean correctos.
6.  Implementa un sistema de logging simple en tu aplicación para rastrear el tiempo de renderizado de cada frame.
7.  Crea una función que dibuje las normales de los vértices de un modelo y úsala para depurar problemas de iluminación.
8.  Investiga cómo usar un depurador de GPU para visualizar el G-buffer en una aplicación de renderizado diferido.
9.  Simula una fuga de memoria en tu aplicación (ej. no liberar un VBO) y utiliza una herramienta de análisis de memoria para detectarla.
10. Describe los pasos que seguirías para depurar un problema donde un objeto no se renderiza en la pantalla.

### Navegación

*   [Volver al Módulo 07](../Modulo_07_Optimizacion_Rendimiento/README.md) (Este enlace se actualizará cuando se cree el README del módulo)
*   [Clase Anterior: Técnicas de Optimización Gráfica](Clase_01_Tecnicas_Optimizacion_Grafica.md)