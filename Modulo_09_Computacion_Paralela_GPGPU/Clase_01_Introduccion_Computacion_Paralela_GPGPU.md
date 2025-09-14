# Clase 01: Introducción a la Computación Paralela y GPGPU

## 1. Introducción a la Computación Paralela

### ¿Qué es la Computación Paralela?

La computación paralela es un paradigma de programación en el que múltiples cálculos se realizan simultáneamente. Se basa en el principio de dividir un problema grande en problemas más pequeños que pueden resolverse de forma concurrente, lo que permite reducir el tiempo total de ejecución.

### ¿Por qué es Importante en Gráficos?

En la programación gráfica, la computación paralela es fundamental debido a la naturaleza inherentemente paralela de muchas operaciones. Por ejemplo, el renderizado de una escena 3D implica el cálculo de millones de píxeles y vértices de forma independiente, lo que se presta perfectamente a la ejecución en paralelo. Esto permite alcanzar altas tasas de fotogramas y renderizar escenas complejas en tiempo real.

### Tipos de Paralelismo

*   **Paralelismo a nivel de bit:** Aumento del tamaño de la palabra del procesador.
*   **Paralelismo a nivel de instrucción (ILP):** Ejecución de múltiples instrucciones en paralelo dentro de un mismo procesador (pipelines, superescalar).
*   **Paralelismo a nivel de datos (SIMD):** Aplicación de la misma operación a múltiples elementos de datos simultáneamente (ej. SSE, AVX).
*   **Paralelismo a nivel de tarea (MIMD):** Ejecución de diferentes tareas en diferentes procesadores (multiprocesamiento, multithreading).

## 2. Introducción a GPGPU (General-Purpose computing on Graphics Processing Units)

### ¿Qué es GPGPU?

GPGPU es el uso de una unidad de procesamiento gráfico (GPU), que normalmente maneja cálculos para gráficos por computadora, para realizar cálculos en aplicaciones tradicionalmente manejadas por la unidad central de procesamiento (CPU).

### Arquitectura de la GPU vs. CPU

| Característica | CPU (Central Processing Unit) | GPU (Graphics Processing Unit) |
| :------------- | :---------------------------- | :----------------------------- |
| **Núcleos**    | Pocos (4-64), potentes        | Muchos (cientos a miles), simples |
| **Latencia**   | Baja                         | Alta                           |
| **Throughput** | Bajo                         | Alto                           |
| **Memoria**    | Cache grande, baja latencia   | Cache pequeña, alta latencia, gran ancho de banda |
| **Diseño**     | Optimizado para tareas secuenciales y complejas | Optimizado para tareas paralelas y repetitivas |

### Ventajas de GPGPU en Gráficos

*   **Aceleración de Renderizado:** Procesamiento masivo de vértices y píxeles.
*   **Simulaciones Físicas:** Cálculos complejos de partículas, fluidos, etc.
*   **Post-Procesado:** Aplicación de efectos visuales a toda la imagen.
*   **Inteligencia Artificial:** Entrenamiento y ejecución de redes neuronales (ej. DLSS, FSR).

## 3. Modelos de Programación Paralela

### CUDA (Compute Unified Device Architecture)

*   **Desarrollador:** NVIDIA
*   **Descripción:** Plataforma y modelo de programación paralela para GPUs NVIDIA. Permite a los desarrolladores utilizar el lenguaje de programación C++ con extensiones para CUDA.
*   **Ventajas:** Ecosistema maduro, alto rendimiento, amplia documentación y herramientas.
*   **Desventajas:** Exclusivo para GPUs NVIDIA.

### OpenCL (Open Computing Language)

*   **Desarrollador:** Khronos Group
*   **Descripción:** Estándar abierto para la programación paralela de plataformas heterogéneas (CPUs, GPUs, DSPs, FPGAs). Permite escribir programas que se ejecutan en diferentes tipos de hardware.
*   **Ventajas:** Portabilidad entre diferentes fabricantes de hardware.
*   **Desventajas:** Curva de aprendizaje más pronunciada, rendimiento variable entre implementaciones.

### Vulkan Compute Shaders

*   **Desarrollador:** Khronos Group
*   **Descripción:** Parte de la API gráfica Vulkan que permite realizar computación de propósito general en la GPU. Ofrece un control de bajo nivel sobre el hardware.
*   **Ventajas:** Control granular, alto rendimiento, parte de una API gráfica moderna.
*   **Desventajas:** Complejidad, curva de aprendizaje muy pronunciada.

## 4. Conceptos Clave en GPGPU

### Kernels

*   **Definición:** Funciones que se ejecutan en la GPU. Son el equivalente a los "shaders" en el contexto de la computación.
*   **Características:** Se ejecutan en paralelo por miles de hilos (threads).

### Hilos (Threads) y Bloques de Hilos (Thread Blocks)

*   **Hilos:** Unidades de ejecución individuales que ejecutan el kernel.
*   **Bloques de Hilos:** Grupos de hilos que pueden comunicarse y sincronizarse entre sí. Se ejecutan en un mismo Streaming Multiprocessor (SM) en NVIDIA o Compute Unit (CU) en AMD.

### Grids y Warps/Wavefronts

*   **Grid:** Colección de bloques de hilos que ejecutan el mismo kernel.
*   **Warp (CUDA) / Wavefront (OpenCL):** Grupo de hilos que se ejecutan de forma síncrona en la misma unidad de ejecución. Son la unidad básica de programación paralela en la GPU.

### Memoria en la GPU

*   **Memoria Global:** Accesible por todos los hilos, lenta, gran capacidad.
*   **Memoria Compartida (Shared Memory):** Accesible por hilos dentro del mismo bloque, rápida, pequeña capacidad.
*   **Memoria Local/Registro:** Privada para cada hilo, muy rápida, muy pequeña capacidad.
*   **Memoria de Textura/Constante:** Optimizada para ciertos patrones de acceso, solo lectura.

## 5. Metodología de Desarrollo GPGPU

1.  **Identificación de Paralelismo:** Encontrar partes del algoritmo que pueden ejecutarse en paralelo.
2.  **Diseño del Kernel:** Escribir la función que se ejecutará en la GPU.
3.  **Gestión de Datos:** Transferir datos entre la CPU (host) y la GPU (device).
4.  **Lanzamiento del Kernel:** Configurar el grid y los bloques de hilos para ejecutar el kernel.
5.  **Sincronización:** Asegurar que los resultados de la GPU estén disponibles para la CPU.
6.  **Optimización:** Ajustar el kernel y el acceso a la memoria para maximizar el rendimiento.

## 6. Cuellos de Botella Comunes en GPGPU

*   **Transferencia de Datos Host-Device:** La comunicación entre CPU y GPU es lenta. Minimizar las transferencias.
*   **Divergencia de Warps/Wavefronts:** Cuando los hilos dentro de un warp/wavefront toman diferentes caminos de ejecución (if/else), se reduce el paralelismo.
*   **Acceso a Memoria No Coalesced:** Accesos a memoria global que no son contiguos, lo que resulta en múltiples transacciones de memoria.
*   **Falta de Recursos:** No hay suficientes registros o memoria compartida para ejecutar el kernel de manera eficiente.

## 7. Preguntas y Respuestas (Q&A)

1.  **¿Cuál es la principal diferencia entre la arquitectura de una CPU y una GPU en el contexto de la computación paralela?**
    *   **Respuesta:** Las CPUs tienen pocos núcleos potentes optimizados para tareas secuenciales y complejas con baja latencia, mientras que las GPUs tienen muchos núcleos simples optimizados para tareas paralelas y repetitivas con alto throughput.

2.  **¿Qué es un kernel en el contexto de GPGPU?**
    *   **Respuesta:** Un kernel es una función que se ejecuta en la GPU, diseñada para ser ejecutada en paralelo por miles de hilos.

3.  **¿Qué ventajas ofrece CUDA sobre OpenCL para la programación GPGPU?**
    *   **Respuesta:** CUDA ofrece un ecosistema más maduro, alto rendimiento y una amplia documentación y herramientas, aunque está limitado a GPUs NVIDIA. OpenCL es más portable pero puede tener una curva de aprendizaje más pronunciada y rendimiento variable.

4.  **¿Por qué es importante minimizar la transferencia de datos entre la CPU y la GPU?**
    *   **Respuesta:** La transferencia de datos entre la CPU (host) y la GPU (device) es un cuello de botella significativo debido a su alta latencia. Minimizar estas transferencias es crucial para el rendimiento general de las aplicaciones GPGPU.

5.  **Explica el concepto de "divergencia de warps/wavefronts" y por qué es un problema.**
    *   **Respuesta:** La divergencia de warps/wavefronts ocurre cuando los hilos dentro de un mismo warp (CUDA) o wavefront (OpenCL) toman diferentes caminos de ejecución (por ejemplo, debido a sentencias `if/else`). Esto es un problema porque la GPU ejecuta estos hilos de forma síncrona, lo que significa que todos los caminos deben ejecutarse, serializando efectivamente el procesamiento y reduciendo el paralelismo.

## 8. Ejercicios

1.  **Ejercicio Básico: Suma de Vectores en Paralelo (Teórico)**
    *   **Descripción:** Imagina que tienes dos vectores muy grandes, `A` y `B`, y quieres calcular un vector `C` donde `C[i] = A[i] + B[i]`. Describe cómo podrías paralelizar esta operación utilizando el concepto de hilos y bloques de hilos en una GPU. ¿Cuántos hilos necesitarías idealmente?
    *   **Pistas:** Cada elemento de `C` se puede calcular independientemente. Piensa en cómo asignarías la tarea a cada hilo.

2.  **Ejercicio Intermedio: Multiplicación de Matrices (Teórico)**
    *   **Descripción:** Considera la multiplicación de dos matrices `A` (MxN) y `B` (NxP) para obtener una matriz `C` (MxP). Explica cómo podrías diseñar un kernel GPGPU para realizar esta operación de manera eficiente, considerando el uso de memoria compartida para optimizar el acceso a los datos.
    *   **Pistas:** Cada elemento `C[i][j]` es el producto punto de la fila `i` de `A` y la columna `j` de `B`. ¿Cómo podrías dividir el trabajo para que cada hilo calcule un elemento o un subconjunto de elementos?

3.  **Ejercicio Avanzado: Filtro de Imagen (Teórico)**
    *   **Descripción:** Quieres aplicar un filtro de convolución (por ejemplo, un filtro de desenfoque o detección de bordes) a una imagen. Describe cómo diseñarías un kernel GPGPU para esta tarea. ¿Qué consideraciones tendrías en cuenta para el acceso a la memoria y la divergencia de warps, especialmente en los bordes de la imagen?
    *   **Pistas:** Cada píxel de salida depende de un vecindario de píxeles de entrada. Piensa en cómo los hilos accederían a los datos de los píxeles vecinos y cómo manejarías los píxeles en los bordes de la imagen.

4.  **Ejercicio de Investigación: Comparación de Rendimiento (Teórico)**
    *   **Descripción:** Investiga y compara el rendimiento típico de una operación de suma de vectores en una CPU vs. una GPU para un tamaño de vector muy grande (por ejemplo, millones de elementos). Explica por qué la GPU es significativamente más rápida en este tipo de tareas.
    *   **Pistas:** Considera el número de núcleos, el modelo de ejecución y el ancho de banda de la memoria.

5.  **Ejercicio de Conceptos: Identificación de Cuellos de Botella (Teórico)**
    *   **Descripción:** Estás perfilando una aplicación GPGPU y observas que la mayor parte del tiempo se gasta en la transferencia de datos entre la CPU y la GPU. ¿Qué estrategias podrías emplear para mitigar este cuello de botella?
    *   **Pistas:** Piensa en cómo reducir la cantidad de datos transferidos o cómo superponer las transferencias con los cálculos.

6.  **Ejercicio de Diseño: Kernel para Reducción (Teórico)**
    *   **Descripción:** Diseña un kernel GPGPU para calcular la suma de todos los elementos en un array muy grande. Explica cómo manejarías la reducción en múltiples etapas para aprovechar la memoria compartida y evitar la divergencia.
    *   **Pistas:** La reducción es un patrón común en la computación paralela. Piensa en cómo los hilos pueden sumar subconjuntos de datos y luego combinar esos resultados.

7.  **Ejercicio de Aplicación: Ray Tracing Básico (Teórico)**
    *   **Descripción:** Explica cómo los principios de GPGPU podrían aplicarse para acelerar un algoritmo básico de Ray Tracing. ¿Qué partes del algoritmo se beneficiarían más de la paralelización en la GPU?
    *   **Pistas:** Cada rayo se puede procesar independientemente. Piensa en cómo los cálculos de intersección y sombreado se mapearían a los hilos de la GPU.

8.  **Ejercicio de Optimización: Coalesced Memory Access (Teórico)**
    *   **Descripción:** Describe qué es el acceso a memoria coalesced en GPGPU y por qué es crucial para el rendimiento. Proporciona un ejemplo de un patrón de acceso a memoria que sería coalesced y uno que no lo sería.
    *   **Pistas:** Piensa en cómo los hilos de un warp/wavefront acceden a la memoria global y cómo esto afecta el número de transacciones de memoria.

9.  **Ejercicio de Comparación: CUDA vs. OpenCL (Teórico)**
    *   **Descripción:** Si tuvieras que elegir entre CUDA y OpenCL para un nuevo proyecto de computación GPGPU, ¿qué factores considerarías para tomar tu decisión? ¿En qué escenarios sería preferible uno sobre el otro?
    *   **Pistas:** Piensa en la portabilidad, el rendimiento, la disponibilidad de herramientas y la base de usuarios.

10. **Ejercicio de Conceptos: Grids y Bloques de Hilos (Teórico)**
    *   **Descripción:** Explica la relación entre hilos, bloques de hilos y grids en el modelo de programación GPGPU. ¿Cómo se utilizan estos conceptos para organizar el trabajo en la GPU?
    *   **Pistas:** Piensa en la jerarquía de ejecución y cómo se mapea a la arquitectura de la GPU.

## 9. Navegación

*   [Volver al README.md](../../README.md)
*   [Módulo 09: Computación Paralela y GPGPU](../Modulo_09_Computacion_Paralela_GPGPU/README.md)
*   [Clase 02: Programación con CUDA/OpenCL](Clase_02_Programacion_CUDA_OpenCL.md)