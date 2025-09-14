# Clase 03: Optimización de Kernels y Memoria

## 1. Optimización de Kernels

### 1.1. Reducción de la Divergencia de Warps/Wavefronts

La divergencia de warps/wavefronts ocurre cuando los hilos dentro de un mismo warp (CUDA) o wavefront (OpenCL) toman diferentes caminos de ejecución debido a sentencias condicionales (`if/else`, `switch`). Esto reduce el paralelismo efectivo, ya que la GPU debe ejecutar todos los caminos de ejecución de forma serializada para ese warp/wavefront.

**Estrategias de Optimización:**

*   **Reestructuración de Código:** Intentar eliminar o minimizar las sentencias condicionales dentro de los kernels. Si es posible, mover las condiciones fuera del kernel o agrupar hilos que sigan el mismo camino.
*   **Predicación:** En lugar de bifurcaciones, usar operaciones predicadas donde ambos lados de la condición se calculan, pero solo el resultado del camino verdadero se escribe. Esto puede ser más rápido si la divergencia es muy frecuente y los caminos son cortos.
*   **Alineación de Datos:** Asegurarse de que los accesos a datos estén alineados para que los hilos de un warp/wavefront accedan a datos contiguos, lo que puede reducir la necesidad de bifurcaciones.

### 1.2. Optimización del Uso de Registros

Los registros son la forma más rápida de memoria en la GPU, pero su número es limitado. Un uso excesivo de registros puede llevar a:

*   **Spilling:** Cuando no hay suficientes registros disponibles, el compilador debe almacenar temporalmente los datos en la memoria local (más lenta), lo que reduce el rendimiento.
*   **Menos Ocupación:** Un mayor uso de registros por hilo reduce el número de hilos que pueden residir simultáneamente en un Streaming Multiprocessor (SM), lo que puede disminuir la ocupación y ocultar menos latencia.

**Estrategias de Optimización:**

*   **Minimizar Variables:** Reducir el número de variables utilizadas en el kernel.
*   **Reutilización de Variables:** Reutilizar variables cuando sea posible en lugar de declarar nuevas.
*   **Compilación con Opciones de Optimización:** Usar flags del compilador para controlar el uso de registros (ej. `-maxrregcount` en CUDA).

### 1.3. Balanceo de Carga

Asegurarse de que el trabajo se distribuya de manera uniforme entre todos los hilos y bloques para evitar que algunos hilos terminen mucho antes que otros, dejando recursos de la GPU inactivos.

**Estrategias de Optimización:**

*   **Distribución Uniforme:** Diseñar el kernel para que cada hilo realice una cantidad de trabajo similar.
*   **Manejo de Bordes:** En problemas como el procesamiento de imágenes, los píxeles en los bordes pueden requerir un manejo especial. Asegurarse de que este manejo no cause desequilibrios significativos.
*   **Granularidad Adecuada:** Elegir un tamaño de bloque y grid que maximice la ocupación y el paralelismo.

## 2. Optimización del Uso de Memoria

### 2.1. Acceso a Memoria Coalesced

El acceso a memoria coalesced ocurre cuando los hilos de un warp/wavefront acceden a ubicaciones de memoria global contiguas y alineadas. Esto permite que la GPU combine múltiples solicitudes de memoria en una sola transacción de bus, maximizando el ancho de banda de la memoria.

**Estrategias de Optimización:**

*   **Diseño de Datos:** Organizar los datos en memoria de manera que los accesos secuenciales de los hilos sean contiguos. Por ejemplo, si los hilos acceden a elementos de un array, el hilo `i` debe acceder a `array[i]`, el hilo `i+1` a `array[i+1]`, y así sucesivamente.
*   **Transposición de Matrices:** Si un algoritmo requiere accesos por columna, a menudo es más eficiente transponer la matriz para permitir accesos coalesced por fila.

### 2.2. Uso de Memoria Compartida (Shared Memory / Local Memory)

La memoria compartida (CUDA) o memoria local (OpenCL) es una memoria on-chip muy rápida que es compartida por los hilos dentro de un mismo bloque/grupo de trabajo. Es mucho más rápida que la memoria global y se puede utilizar para reutilizar datos y reducir el tráfico a la memoria global.

**Estrategias de Optimización:**

*   **Carga de Datos:** Cargar datos de la memoria global a la memoria compartida una vez, y luego que todos los hilos del bloque accedan a esos datos desde la memoria compartida.
*   **Reducciones:** Utilizar la memoria compartida para realizar operaciones de reducción (suma, máximo, mínimo) dentro de un bloque de hilos.
*   **Caché Manual:** Actuar como una caché manual para patrones de acceso a datos que no se benefician de la caché L1/L2 automática.

```cpp
// Ejemplo de uso de memoria compartida en CUDA para suma de elementos
__global__ void sumReduce(int* g_idata, int* g_odata) {
    extern __shared__ int sdata[]; // Declaración dinámica de memoria compartida

    // Cada hilo carga un elemento de la memoria global a la compartida
    unsigned int tid = threadIdx.x;
    unsigned int i = blockIdx.x * blockDim.x + threadIdx.x;
    sdata[tid] = g_idata[i];

    __syncthreads(); // Sincronizar para asegurar que todos los datos estén en shared memory

    // Reducción en memoria compartida
    for (unsigned int s = blockDim.x / 2; s > 0; s /= 2) {
        if (tid < s) {
            sdata[tid] += sdata[tid + s];
        }
        __syncthreads(); // Sincronizar después de cada etapa de reducción
    }

    // El primer hilo del bloque escribe el resultado a la memoria global
    if (tid == 0) {
        g_odata[blockIdx.x] = sdata[0];
    }
}
```

### 2.3. Uso de Memoria Constante y de Textura

*   **Memoria Constante:** Ideal para datos que no cambian durante la ejecución del kernel y son accedidos por todos los hilos. Es una caché global de solo lectura.
*   **Memoria de Textura:** Optimizada para patrones de acceso 2D espacialmente coherentes (ej. procesamiento de imágenes). Ofrece interpolación y modos de direccionamiento.

**Estrategias de Optimización:**

*   **Datos Inmutables:** Almacenar tablas de búsqueda, parámetros de configuración o datos de solo lectura en memoria constante.
*   **Procesamiento de Imágenes:** Utilizar la memoria de textura para acceder a los píxeles de la imagen, aprovechando su caché y características de filtrado.

## 3. Optimización de Transferencias de Datos Host-Device

La transferencia de datos entre la CPU (host) y la GPU (device) es un cuello de botella significativo. Minimizar estas transferencias es crucial.

**Estrategias de Optimización:**

*   **Minimizar Transferencias:** Solo transferir los datos estrictamente necesarios. Si los datos se van a usar varias veces en la GPU, mantenerlos en la memoria del device.
*   **Transferencias Asíncronas (Streams):** Utilizar streams (CUDA) o colas de comandos fuera de orden (OpenCL) para superponer las transferencias de datos con la ejecución del kernel. Esto permite que la CPU y la GPU trabajen simultáneamente.
*   **Memoria Pinned/Host-Mapped:** Utilizar memoria host-mapped (CUDA) o pinned memory (OpenCL) para las transferencias. Esta memoria no es paginable y permite transferencias más rápidas.

## 4. Herramientas de Perfilado

*   **NVIDIA Nsight (Compute/Systems):** Herramientas de perfilado para CUDA que proporcionan métricas detalladas sobre la ejecución del kernel, el uso de memoria, la ocupación y los cuellos de botella.
*   **AMD CodeXL / Radeon GPU Profiler:** Herramientas similares para GPUs AMD y OpenCL.
*   **Intel VTune Amplifier:** Para perfilado de CPU y GPU (incluyendo OpenCL) en sistemas Intel.

**Uso de Herramientas de Perfilado:**

1.  **Identificar Cuellos de Botella:** Ejecutar el perfilador para identificar dónde se gasta la mayor parte del tiempo (transferencias de datos, ejecución de kernels, etc.).
2.  **Analizar Métricas:** Examinar métricas como la ocupación, el rendimiento de la memoria, la divergencia de warps para entender la causa raíz del cuello de botella.
3.  **Iterar y Optimizar:** Realizar cambios en el código basados en el análisis del perfilador y repetir el proceso hasta alcanzar el rendimiento deseado.

## 5. Preguntas y Respuestas (Q&A)

1.  **¿Qué es la divergencia de warps/wavefronts y cómo afecta al rendimiento?**
    *   **Respuesta:** La divergencia ocurre cuando los hilos dentro de un warp/wavefront toman diferentes caminos de ejecución debido a sentencias condicionales. Esto serializa la ejecución de esos hilos, reduciendo el paralelismo efectivo y, por lo tanto, el rendimiento.

2.  **¿Por qué es importante el acceso a memoria coalesced en GPGPU?**
    *   **Respuesta:** El acceso a memoria coalesced permite que la GPU combine múltiples solicitudes de memoria de los hilos de un warp/wavefront en una sola transacción de bus. Esto maximiza el ancho de banda de la memoria global y es crucial para el rendimiento, ya que la memoria global es relativamente lenta.

3.  **¿Cuándo deberías usar memoria compartida (shared memory) en un kernel CUDA/OpenCL?**
    *   **Respuesta:** La memoria compartida debe usarse cuando los hilos dentro de un bloque/grupo de trabajo necesitan acceder repetidamente a los mismos datos o a datos cercanos. Es ideal para reutilizar datos cargados de la memoria global, para operaciones de reducción o para implementar cachés manuales, ya que es mucho más rápida que la memoria global.

4.  **¿Qué estrategias se pueden emplear para minimizar el impacto de las transferencias de datos entre la CPU y la GPU?**
    *   **Respuesta:** Las estrategias incluyen minimizar la cantidad de datos transferidos, utilizar transferencias asíncronas (streams) para superponer las transferencias con la ejecución del kernel, y emplear memoria pinned/host-mapped para acelerar las transferencias.

5.  **¿Cómo te ayudarían las herramientas de perfilado en el proceso de optimización de un kernel GPGPU?**
    *   **Respuesta:** Las herramientas de perfilado (como NVIDIA Nsight) son esenciales para identificar cuellos de botella, analizar métricas de rendimiento (ocupación, rendimiento de memoria, divergencia) y entender la causa raíz de los problemas de rendimiento. Permiten a los desarrolladores tomar decisiones informadas sobre dónde enfocar sus esfuerzos de optimización.

## 6. Ejercicios

1.  **Ejercicio Básico: Identificación de Divergencia (Teórico)**
    *   **Descripción:** Dado un fragmento de código de kernel con una sentencia `if/else`, describe un escenario en el que esta sentencia causaría divergencia de warps/wavefronts. ¿Cómo podrías reestructurar el código para reducir o eliminar esta divergencia?
    *   **Pistas:** Piensa en un array donde algunos elementos cumplen la condición y otros no.

2.  **Ejercicio Intermedio: Optimización de Acceso a Memoria (Teórico)**
    *   **Descripción:** Tienes un kernel que procesa una matriz 2D. Actualmente, los hilos acceden a los elementos de la matriz de forma que no es coalesced. Describe cómo reorganizarías el acceso a los datos o la estructura de la matriz para lograr un acceso a memoria coalesced.
    *   **Pistas:** Considera si los hilos acceden por fila o por columna y cómo se almacenan los datos.

3.  **Ejercicio Avanzado: Reducción con Memoria Compartida (Teórico/Pseudocódigo)**
    *   **Descripción:** Escribe el pseudocódigo para un kernel CUDA o OpenCL que realice una reducción (por ejemplo, suma) de un array grande utilizando memoria compartida. Asegúrate de incluir las barreras de sincronización necesarias.
    *   **Pistas:** La reducción se realiza en múltiples etapas, dividiendo el trabajo entre los hilos del bloque y luego combinando los resultados.

4.  **Ejercicio de Perfilado: Interpretación de Métricas (Teórico)**
    *   **Descripción:** Estás perfilando un kernel y observas una baja ocupación y un alto porcentaje de tiempo en la memoria global. ¿Qué posibles causas podrías inferir de estas métricas y qué estrategias de optimización considerarías?
    *   **Pistas:** Baja ocupación puede indicar uso excesivo de registros o pocos hilos. Alto tiempo en memoria global sugiere accesos no coalesced o falta de uso de memoria compartida.

5.  **Ejercicio de Diseño: Kernel con Memoria Constante (Teórico)**
    *   **Descripción:** Diseña un kernel que necesite acceder a una tabla de valores precalculados que no cambian durante la ejecución. Explica cómo utilizarías la memoria constante para almacenar esta tabla y por qué sería beneficioso.
    *   **Pistas:** Piensa en una tabla de senos/cosenos o una tabla de pesos para un filtro.

6.  **Ejercicio de Transferencias Asíncronas (Teórico)**
    *   **Descripción:** Describe cómo implementarías transferencias de datos asíncronas (utilizando streams en CUDA o colas de comandos fuera de orden en OpenCL) para superponer la copia de datos con la ejecución del kernel. Proporciona un ejemplo de un flujo de trabajo.
    *   **Pistas:** Necesitarás múltiples streams/colas y llamadas no bloqueantes para `cudaMemcpyAsync` o `clEnqueueWriteBuffer`.

7.  **Ejercicio de Optimización de Registros (Teórico)**
    *   **Descripción:** Si un kernel está experimentando spilling de registros, ¿qué cambios podrías hacer en el código para reducir el uso de registros y mejorar el rendimiento?
    *   **Pistas:** Reutilización de variables, reducción de la complejidad del kernel, uso de memoria compartida para datos temporales.

8.  **Ejercicio de Balanceo de Carga (Teórico)**
    *   **Descripción:** En un problema donde el trabajo por hilo puede variar (ej. ray tracing con objetos de diferente complejidad), ¿cómo podrías intentar balancear la carga entre los hilos para maximizar la utilización de la GPU?
    *   **Pistas:** Asignación dinámica de tareas, uso de colas de trabajo.

9.  **Ejercicio de Comparación de Memorias (Teórico)**
    *   **Descripción:** Compara las características (velocidad, tamaño, alcance) de la memoria global, compartida/local y de registros en una GPU. ¿Cuándo usarías cada tipo de memoria?
    *   **Pistas:** Piensa en la jerarquía de memoria y el propósito de cada nivel.

10. **Ejercicio de Flujo de Trabajo de Optimización (Teórico)**
    *   **Descripción:** Describe un flujo de trabajo paso a paso para optimizar un kernel GPGPU, desde la identificación inicial del problema hasta la verificación de la mejora del rendimiento.
    *   **Pistas:** Incluye perfilado, análisis de métricas, implementación de optimizaciones y verificación.

## 7. Navegación

*   [Volver al README.md](../../README.md)
*   [Módulo 09: Computación Paralela y GPGPU](../Modulo_09_Computacion_Paralela_GPGPU/README.md)
*   [Clase 01: Introducción a la Computación Paralela y GPGPU](Clase_01_Introduccion_Computacion_Paralela_GPGPU.md)
*   [Clase 02: Programación con CUDA/OpenCL](Clase_02_Programacion_CUDA_OpenCL.md)
*   [Clase 04: Integración con Gráficos (OpenGL/DirectX)](Clase_04_Integracion_Graficos.md)