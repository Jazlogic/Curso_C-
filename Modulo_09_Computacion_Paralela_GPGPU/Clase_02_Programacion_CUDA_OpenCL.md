# Clase 02: Programación con CUDA/OpenCL

## 1. Introducción a CUDA

### Conceptos Fundamentales de CUDA

CUDA (Compute Unified Device Architecture) es una plataforma de computación paralela y un modelo de programación desarrollado por NVIDIA para sus GPUs. Permite a los desarrolladores utilizar el lenguaje de programación C++ con extensiones para CUDA para escribir programas que se ejecutan en la GPU.

*   **Host:** La CPU y su memoria (memoria del sistema).
*   **Device:** La GPU y su memoria (memoria de video).
*   **Kernel:** Una función C++ que se ejecuta en la GPU. Se invoca desde el host y se ejecuta en paralelo por muchos hilos en el device.

### Jerarquía de Hilos en CUDA

CUDA organiza los hilos en una jerarquía que se mapea eficientemente a la arquitectura de la GPU:

*   **Hilos (Threads):** La unidad de ejecución más básica. Cada hilo ejecuta una instancia del kernel.
*   **Bloques de Hilos (Thread Blocks):** Grupos de hilos que pueden cooperar entre sí a través de la memoria compartida y la sincronización. Todos los hilos dentro de un bloque se ejecutan en el mismo Streaming Multiprocessor (SM).
*   **Grids:** Una colección de bloques de hilos que ejecutan el mismo kernel. Un grid puede tener una o dos dimensiones de bloques, y cada bloque puede tener una, dos o tres dimensiones de hilos.

```cpp
// Ejemplo de invocación de un kernel CUDA
__global__ void myKernel(float* a, float* b, float* c, int N) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx < N) {
        c[idx] = a[idx] + b[idx];
    }
}

void main() {
    // ... inicialización de datos en el host ...

    // Configuración de la ejecución del kernel
    int blockSize = 256; // Hilos por bloque
    int numBlocks = (N + blockSize - 1) / blockSize; // Bloques en el grid

    // Invocación del kernel
    myKernel<<<numBlocks, blockSize>>>(d_a, d_b, d_c, N);

    // ... copia de resultados de vuelta al host ...
}
```

### Gestión de Memoria en CUDA

La gestión de memoria es crucial para el rendimiento en CUDA. Los datos deben transferirse explícitamente entre la memoria del host y la memoria del device.

*   **`cudaMalloc`:** Asigna memoria en el device.
*   **`cudaMemcpy`:** Copia datos entre host y device (y viceversa).
*   **`cudaFree`:** Libera memoria en el device.

```cpp
// Ejemplo de gestión de memoria en CUDA
float* h_a, *h_b, *h_c; // Punteros en el host
float* d_a, *d_b, *d_c; // Punteros en el device

// Asignar memoria en el host
h_a = (float*)malloc(N * sizeof(float));
// ... inicializar h_a ...

// Asignar memoria en el device
cudaMalloc((void**)&d_a, N * sizeof(float));
cudaMalloc((void**)&d_b, N * sizeof(float));
cudaMalloc((void**)&d_c, N * sizeof(float));

// Copiar datos del host al device
cudaMemcpy(d_a, h_a, N * sizeof(float), cudaMemcpyHostToDevice);
cudaMemcpy(d_b, h_b, N * sizeof(float), cudaMemcpyHostToDevice);

// Lanzar kernel
// myKernel<<<numBlocks, blockSize>>>(d_a, d_b, d_c, N);

// Copiar resultados del device al host
cudaMemcpy(h_c, d_c, N * sizeof(float), cudaMemcpyDeviceToHost);

// Liberar memoria del device
cudaFree(d_a);
cudaFree(d_b);
cudaFree(d_c);

// Liberar memoria del host
free(h_a);
free(h_b);
free(h_c);
```

## 2. Introducción a OpenCL

### Conceptos Fundamentales de OpenCL

OpenCL (Open Computing Language) es un framework para escribir programas que se ejecutan en plataformas heterogéneas que consisten en CPUs, GPUs y otros procesadores. Es un estándar abierto, lo que significa que no está ligado a un fabricante específico.

*   **Plataforma (Platform):** Representa un conjunto de dispositivos OpenCL disponibles en el sistema (ej. NVIDIA, AMD, Intel).
*   **Dispositivo (Device):** Una unidad de computación (ej. CPU, GPU, FPGA).
*   **Contexto (Context):** Un entorno de ejecución para uno o más dispositivos OpenCL.
*   **Cola de Comandos (Command Queue):** Un mecanismo para enviar comandos (ej. ejecución de kernels, transferencias de memoria) a un dispositivo.
*   **Programa (Program):** Contiene el código fuente del kernel OpenCL.
*   **Kernel:** Una función que se ejecuta en un dispositivo OpenCL.

### Jerarquía de Hilos en OpenCL

OpenCL utiliza una jerarquía similar a CUDA, pero con diferente terminología:

*   **Elementos de Trabajo (Work-Items):** Equivalente a los hilos en CUDA. Cada work-item ejecuta una instancia del kernel.
*   **Grupos de Trabajo (Work-Groups):** Equivalente a los bloques de hilos en CUDA. Grupos de work-items que pueden cooperar y compartir memoria local.
*   **Dominio de Índice Global (Global Work-Size):** El número total de work-items que se ejecutarán para un kernel.
*   **Dominio de Índice Local (Local Work-Size):** El número de work-items en cada work-group.

```c
// Ejemplo de invocación de un kernel OpenCL
// (El código del kernel se escribe en un archivo .cl o como string)

// Dentro del kernel OpenCL (ej. my_kernel.cl)
__kernel void my_kernel(__global float* a, __global float* b, __global float* c, int N) {
    int gid = get_global_id(0);
    if (gid < N) {
        c[gid] = a[gid] + b[gid];
    }
}

// En el código C/C++ del host
// ... inicialización de OpenCL (plataforma, dispositivo, contexto, cola) ...

// Crear y construir el programa OpenCL
cl_program program = clCreateProgramWithSource(context, 1, (const char**)&kernel_source, NULL, &err);
clBuildProgram(program, 1, &device, NULL, NULL, NULL);

// Crear el kernel
cl_kernel kernel = clCreateKernel(program, "my_kernel", &err);

// Establecer argumentos del kernel
clSetKernelArg(kernel, 0, sizeof(cl_mem), &d_a);
clSetKernelArg(kernel, 1, sizeof(cl_mem), &d_b);
clSetKernelArg(kernel, 2, sizeof(cl_mem), &d_c);
clSetKernelArg(kernel, 3, sizeof(int), &N);

// Definir el tamaño global y local
size_t global_work_size = N;
size_t local_work_size = 256; // O un valor apropiado

// Encolar el kernel para ejecución
clEnqueueNDRangeKernel(command_queue, kernel, 1, NULL, &global_work_size, &local_work_size, 0, NULL, NULL);

// ... leer resultados, liberar recursos ...
```

### Gestión de Memoria en OpenCL

OpenCL utiliza objetos de memoria (`cl_mem`) para gestionar los datos en el device.

*   **`clCreateBuffer`:** Crea un buffer de memoria en el device.
*   **`clEnqueueWriteBuffer`:** Copia datos del host al device.
*   **`clEnqueueReadBuffer`:** Copia datos del device al host.
*   **`clReleaseMemObject`:** Libera memoria en el device.

```c
// Ejemplo de gestión de memoria en OpenCL
cl_mem d_a, d_b, d_c; // Objetos de memoria en el device

// Crear buffers en el device
d_a = clCreateBuffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR, N * sizeof(float), h_a, &err);
d_b = clCreateBuffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR, N * sizeof(float), h_b, &err);
d_c = clCreateBuffer(context, CL_MEM_WRITE_ONLY, N * sizeof(float), NULL, &err);

// ... encolar kernel ...

// Leer resultados del device al host
clEnqueueReadBuffer(command_queue, d_c, CL_TRUE, 0, N * sizeof(float), h_c, 0, NULL, NULL);

// Liberar objetos de memoria
clReleaseMemObject(d_a);
clReleaseMemObject(d_b);
clReleaseMemObject(d_c);
```

## 3. Comparación CUDA vs. OpenCL

| Característica | CUDA                                  | OpenCL                                |
| :------------- | :------------------------------------ | :------------------------------------ |
| **Fabricante** | NVIDIA (propietario)                  | Khronos Group (estándar abierto)      |
| **Portabilidad** | Solo GPUs NVIDIA                      | Multi-fabricante (NVIDIA, AMD, Intel, etc.) |
| **Facilidad de Uso** | Generalmente más fácil de aprender y usar | Curva de aprendizaje más pronunciada  |
| **Rendimiento** | Optimizado para GPUs NVIDIA, a menudo ligeramente superior en NVIDIA | Variable, depende de la implementación del controlador |
| **Ecosistema** | Herramientas de depuración y perfilado robustas, librerías (cuBLAS, cuFFT) | Menos herramientas y librerías estandarizadas |

## 4. Preguntas y Respuestas (Q&A)

1.  **¿Cuál es la principal ventaja de OpenCL sobre CUDA?**
    *   **Respuesta:** La principal ventaja de OpenCL es su portabilidad. Permite escribir código que se ejecuta en una amplia variedad de hardware (GPUs de diferentes fabricantes, CPUs, FPGAs), mientras que CUDA está limitado a las GPUs de NVIDIA.

2.  **Explica la jerarquía de hilos en CUDA y cómo se relaciona con la arquitectura de la GPU.**
    *   **Respuesta:** En CUDA, los hilos se agrupan en bloques de hilos, y los bloques de hilos se agrupan en grids. Cada bloque de hilos se ejecuta en un Streaming Multiprocessor (SM) de la GPU, y los hilos dentro de un bloque pueden cooperar y compartir memoria. Los grids permiten escalar la ejecución a toda la GPU.

3.  **¿Por qué es importante la gestión explícita de la memoria en CUDA y OpenCL?**
    *   **Respuesta:** La gestión explícita de la memoria es crucial porque la CPU (host) y la GPU (device) tienen espacios de memoria separados. Los datos deben transferirse explícitamente entre estas memorias para que la GPU pueda acceder a ellos y para que la CPU pueda recuperar los resultados. Las transferencias de memoria son un cuello de botella significativo, por lo que minimizarlas es clave para el rendimiento.

4.  **¿Qué es un kernel en el contexto de CUDA y OpenCL?**
    *   **Respuesta:** Un kernel es una función que se escribe para ser ejecutada en paralelo en el dispositivo (GPU). Es el código que realiza la computación intensiva y es invocado desde el código del host.

5.  **¿En qué escenarios preferirías usar CUDA y en cuáles OpenCL?**
    *   **Respuesta:** Preferirías CUDA si tu aplicación se ejecutará exclusivamente en hardware NVIDIA y buscas el máximo rendimiento, un ecosistema maduro y herramientas robustas. Preferirías OpenCL si necesitas portabilidad a través de diferentes fabricantes de hardware o si estás desarrollando para un entorno heterogéneo que incluye CPUs y GPUs de diferentes marcas.

## 5. Ejercicios

1.  **Ejercicio Básico: Suma de Vectores en CUDA (Teórico/Pseudocódigo)**
    *   **Descripción:** Escribe el pseudocódigo o describe los pasos necesarios para implementar la suma de dos vectores grandes utilizando CUDA. Incluye la asignación de memoria, la copia de datos, la invocación del kernel y la liberación de recursos.
    *   **Pistas:** Define el kernel `__global__ void addVectors(...)`, y en el `main` del host, configura los tamaños de bloque y grid, y usa `cudaMalloc`, `cudaMemcpy`, y `cudaFree`.

2.  **Ejercicio Básico: Suma de Vectores en OpenCL (Teórico/Pseudocódigo)**
    *   **Descripción:** Escribe el pseudocódigo o describe los pasos necesarios para implementar la suma de dos vectores grandes utilizando OpenCL. Considera la creación del contexto, la cola de comandos, el programa, el kernel, la gestión de buffers y la ejecución.
    *   **Pistas:** Necesitarás un string para el código del kernel. Usa `clCreateBuffer`, `clEnqueueWriteBuffer`, `clEnqueueNDRangeKernel`, y `clEnqueueReadBuffer`.

3.  **Ejercicio Intermedio: Multiplicación de Matrices Pequeñas (Teórico)**
    *   **Descripción:** Diseña un kernel CUDA o OpenCL para multiplicar dos matrices cuadradas pequeñas (ej. 4x4). Explica cómo cada hilo calcularía un elemento de la matriz resultante. ¿Qué consideraciones de acceso a memoria tendrías?
    *   **Pistas:** Cada hilo puede calcular un elemento `C[row][col]`. Los datos de las matrices `A` y `B` se leerían de la memoria global.

4.  **Ejercicio de Optimización: Acceso Coalesced (Teórico)**
    *   **Descripción:** Dado un array de números en la memoria global de la GPU, describe un patrón de acceso a los elementos por parte de los hilos de un warp/wavefront que resultaría en un acceso a memoria coalesced. ¿Por qué es beneficioso?
    *   **Pistas:** Piensa en cómo los hilos acceden a datos contiguos en la memoria.

5.  **Ejercicio de Comparación: Diferencias de Sintaxis (Teórico)**
    *   **Descripción:** Compara la sintaxis para la invocación de un kernel en CUDA (`<<<...>>>`) con la forma en que se encola un kernel en OpenCL (`clEnqueueNDRangeKernel`). ¿Qué información se pasa en cada caso y cuál es su propósito?
    *   **Pistas:** Considera los parámetros relacionados con el número de bloques/grupos de trabajo y el número de hilos/elementos de trabajo.

6.  **Ejercicio de Conceptos: Memoria Compartida/Local (Teórico)**
    *   **Descripción:** Explica el propósito de la memoria compartida en CUDA (`__shared__`) o la memoria local en OpenCL (`__local`). ¿Cuándo y por qué la usarías en un kernel?
    *   **Pistas:** Piensa en la velocidad de acceso y la cooperación entre hilos dentro de un bloque/grupo de trabajo.

7.  **Ejercicio de Depuración: Errores Comunes (Teórico)**
    *   **Descripción:** Identifica al menos tres errores comunes que un desarrollador podría cometer al escribir código CUDA u OpenCL y explica cómo podrían manifestarse.
    *   **Pistas:** Piensa en errores de gestión de memoria, límites de hilos/índices, o problemas de sincronización.

8.  **Ejercicio de Diseño: Kernel para Inversión de Array (Teórico)**
    *   **Descripción:** Diseña un kernel CUDA o OpenCL para invertir un array de números. Es decir, el primer elemento se convierte en el último, el segundo en el penúltimo, y así sucesivamente.
    *   **Pistas:** Cada hilo podría intercambiar un par de elementos. Ten cuidado con los índices para evitar sobrescribir datos antes de que se usen.

9.  **Ejercicio de Investigación: Librerías GPGPU (Teórico)**
    *   **Descripción:** Investiga dos librerías populares construidas sobre CUDA (ej. cuBLAS, cuFFT, cuDNN) o OpenCL (ej. clBLAS, clFFT). Describe brevemente su propósito y cómo facilitan el desarrollo de aplicaciones GPGPU.
    *   **Pistas:** Piensa en operaciones matemáticas comunes o tareas de aprendizaje automático.

10. **Ejercicio de Conceptos: Sincronización (Teórico)**
    *   **Descripción:** ¿Por qué es necesaria la sincronización en la programación GPGPU (ej. `__syncthreads()` en CUDA o `clFinish()` en OpenCL)? Proporciona un ejemplo de un escenario donde la falta de sincronización podría llevar a resultados incorrectos.
    *   **Pistas:** Piensa en dependencias de datos entre hilos o entre el host y el device.

## 6. Navegación

*   [Volver al README.md](../../README.md)
*   [Módulo 09: Computación Paralela y GPGPU](../Modulo_09_Computacion_Paralela_GPGPU/README.md)
*   [Clase 01: Introducción a la Computación Paralela y GPGPU](Clase_01_Introduccion_Computacion_Paralela_GPGPU.md)
*   [Clase 03: Optimización de Kernels y Memoria](Clase_03_Optimizacion_Kernels_Memoria.md)