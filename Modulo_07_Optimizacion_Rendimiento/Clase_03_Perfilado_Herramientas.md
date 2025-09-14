# Módulo 07: Optimización y Rendimiento

## Clase 03: Perfilado y Herramientas

### Introducción

El perfilado es una técnica esencial en el desarrollo de gráficos para identificar cuellos de botella de rendimiento y optimizar la aplicación. Permite medir el tiempo que tardan diferentes partes del código en ejecutarse, tanto en la CPU como en la GPU. En esta clase, exploraremos las herramientas y metodologías para perfilar aplicaciones gráficas, lo que nos permitirá tomar decisiones informadas para mejorar el rendimiento.

### 1. ¿Qué es el Perfilado?

El perfilado es el proceso de analizar el comportamiento de un programa para medir su rendimiento, identificar las secciones de código que consumen más recursos (tiempo de CPU, tiempo de GPU, memoria, etc.) y comprender cómo se utilizan esos recursos. El objetivo es encontrar los "cuellos de botella" que limitan la velocidad de ejecución de la aplicación.

### 2. Métricas Clave de Rendimiento

*   **FPS (Frames Per Second):** El número de cuadros que la aplicación puede renderizar por segundo. Un FPS bajo indica un problema de rendimiento.
*   **Tiempo de Frame:** El tiempo que tarda en renderizarse un solo cuadro (1000 ms / FPS). Un tiempo de frame alto significa un FPS bajo.
*   **Tiempo de CPU:** El tiempo que la CPU tarda en preparar los datos y comandos para la GPU.
*   **Tiempo de GPU:** El tiempo que la GPU tarda en procesar los comandos de renderizado.
*   **Uso de Memoria:** Cantidad de memoria RAM y VRAM utilizada por la aplicación.
*   **Draw Calls:** Número de llamadas de dibujo enviadas a la GPU. Un número excesivo puede indicar un cuello de botella en la CPU.
*   **Triángulos/Vértices:** Cantidad de geometría procesada. Un número excesivo puede indicar un cuello de botella en la GPU.

### 3. Herramientas de Perfilado

Existen herramientas específicas para perfilar tanto la CPU como la GPU:

#### 3.1. Herramientas de Perfilado de CPU

*   **Visual Studio Profiler (Windows):** Integrado en Visual Studio, permite perfilar el uso de CPU, memoria y concurrencia. Es útil para identificar funciones que consumen mucho tiempo en el código de la aplicación.
*   **Intel VTune Amplifier:** Una herramienta de perfilado de rendimiento avanzada que proporciona análisis detallado del uso de CPU, GPU, memoria y E/S.
*   **perf (Linux):** Una herramienta de línea de comandos para perfilar el rendimiento del sistema y de las aplicaciones en Linux.
*   **Xcode Instruments (macOS):** Un conjunto de herramientas de perfilado y análisis de rendimiento para aplicaciones de macOS e iOS.

#### 3.2. Herramientas de Perfilado de GPU

Estas herramientas son cruciales para entender el rendimiento del lado de la GPU y a menudo se superponen con las herramientas de depuración de GPU:

*   **RenderDoc:** Además de la depuración, RenderDoc permite ver el tiempo de cada draw call y el uso de recursos, lo que ayuda a identificar los draw calls más costosos.
*   **NVIDIA Nsight Graphics:** Ofrece un análisis de rendimiento muy detallado para GPUs NVIDIA, incluyendo el tiempo de ejecución de shaders, el uso de ancho de banda de memoria, y el rendimiento de las unidades de ejecución de la GPU.
*   **AMD Radeon GPU Analyzer (RGA):** Permite analizar el rendimiento de los shaders y el uso de recursos en GPUs AMD.
*   **Intel GPA (Graphics Performance Analyzers):** Herramientas para analizar y optimizar el rendimiento de gráficos en plataformas Intel.

### 4. Metodología de Perfilado

1.  **Establecer un Objetivo:** ¿Qué métrica quieres mejorar? (ej. aumentar FPS, reducir tiempo de carga).
2.  **Medir el Rendimiento Base:** Obtén datos de rendimiento iniciales para tener una referencia.
3.  **Identificar Cuellos de Botella:** Utiliza las herramientas de perfilado para encontrar las secciones de código o los draw calls que consumen más tiempo.
4.  **Optimizar:** Implementa cambios en el código para abordar los cuellos de botella identificados.
5.  **Medir y Comparar:** Vuelve a perfilar la aplicación para ver si las optimizaciones tuvieron el efecto deseado. Repite el proceso.

### 5. Cuellos de Botella Comunes y Cómo Identificarlos

*   **Cuello de Botella de CPU (CPU Bound):** La CPU no puede enviar comandos a la GPU lo suficientemente rápido. Indicadores: alto número de draw calls, lógica de juego compleja, simulación de física pesada. Solución: reducir draw calls (batching, instancing), optimizar lógica de CPU.
*   **Cuello de Botella de GPU (GPU Bound):** La GPU no puede procesar los comandos lo suficientemente rápido. Indicadores: alto número de triángulos, shaders complejos, exceso de overdraw, uso intensivo de texturas. Solución: reducir geometría, simplificar shaders, optimizar texturas, culling.
*   **Cuello de Botella de Memoria:** Acceso lento a la memoria o ancho de banda limitado. Indicadores: tiempos de carga de texturas/modelos altos, stuttering. Solución: optimizar formatos de datos, compresión de texturas, streaming de recursos.

### Preguntas y Respuestas

1.  **¿Cuál es la diferencia entre un cuello de botella de CPU y uno de GPU?**
    *   Un cuello de botella de CPU ocurre cuando la CPU es el factor limitante en el rendimiento, generalmente debido a la preparación de datos o un exceso de draw calls. Un cuello de botella de GPU ocurre cuando la GPU es el factor limitante, a menudo por la complejidad de los shaders, el número de triángulos o el overdraw.
2.  **¿Por qué es importante perfilar tanto la CPU como la GPU?**
    *   Porque el rendimiento de una aplicación gráfica es el resultado de la interacción entre ambos. Un problema en uno puede afectar al otro, y sin perfilar ambos, es difícil identificar la causa raíz de un cuello de botella.
3.  **¿Cómo puede el "batching" ayudar a resolver un cuello de botella de CPU?**
    *   El batching (agrupamiento) reduce el número de draw calls al combinar múltiples objetos pequeños en un solo buffer de geometría, lo que disminuye la sobrecarga de la CPU al enviar comandos a la GPU.

### Ejercicios

1.  Utiliza una herramienta de perfilado de CPU (como Visual Studio Profiler) para identificar la función más costosa en un bucle de actualización de tu aplicación.
2.  Abre una aplicación gráfica existente en RenderDoc y analiza el tiempo de cada draw call. Identifica los draw calls más lentos.
3.  Modifica un shader para que sea intencionalmente más complejo (ej. añadiendo más cálculos o texturas) y observa cómo afecta el tiempo de GPU utilizando una herramienta de perfilado de GPU.
4.  Implementa un contador de FPS simple en tu aplicación y úsalo para medir el impacto de diferentes optimizaciones (ej. culling, LOD).
5.  Crea una escena con muchos objetos pequeños y observa cómo el número de draw calls afecta el rendimiento. Luego, implementa una forma básica de batching para ver la mejora.
6.  Investiga cómo se puede usar el "occlusion culling" para reducir el número de triángulos renderizados y cómo esto se reflejaría en las métricas de perfilado.
7.  Analiza el uso de memoria de tu aplicación gráfica utilizando una herramienta de perfilado de memoria. Identifica posibles fugas o usos ineficientes.
8.  Describe cómo usarías una herramienta de perfilado para determinar si tu aplicación está limitada por la CPU o por la GPU.
9.  Crea un pequeño programa que genere un gran número de triángulos y utiliza una herramienta de perfilado de GPU para ver el impacto en el rendimiento.
10. Explica cómo el "overdraw" puede ser un cuello de botella de GPU y cómo lo identificarías con una herramienta de perfilado.

### Navegación

*   [Volver al Módulo 07](../Modulo_07_Optimizacion_Rendimiento/README.md) (Este enlace se actualizará cuando se cree el README del módulo)
*   [Clase Anterior: Depuración de Gráficos](Clase_02_Depuracion_Graficos.md)