# Clase 04: Integración con Gráficos (OpenGL/DirectX)

## 1. Introducción a la Integración GPGPU y Gráficos

La integración de la computación de propósito general en GPUs (GPGPU) con las APIs gráficas (como OpenGL o DirectX) es fundamental para muchas aplicaciones modernas, incluyendo juegos, simulaciones científicas y herramientas de visualización. Permite aprovechar la potencia de procesamiento paralelo de la GPU para realizar cálculos complejos y luego visualizar los resultados directamente en la misma GPU, minimizando las costosas transferencias de datos entre la CPU y la GPU.

### ¿Por qué Integrar?

*   **Rendimiento:** Evitar la transferencia de datos entre la memoria del sistema (CPU) y la memoria de video (GPU) para cada fotograma o cálculo. Los datos generados por un kernel GPGPU pueden ser consumidos directamente por el pipeline gráfico.
*   **Flexibilidad:** Realizar cálculos complejos (físicas, IA, simulaciones) en la GPU y usar los resultados para renderizar gráficos.
*   **Efectos Visuales Avanzados:** Implementar técnicas de renderizado que requieren computación intensiva, como la simulación de fluidos, la dispersión de la luz o el trazado de rayos híbrido.

## 2. Integración con OpenGL

OpenGL es una API gráfica multiplataforma que ha evolucionado para soportar la integración con GPGPU a través de varias extensiones y características.

### 2.1. Interoperabilidad CUDA-OpenGL

NVIDIA proporciona una API de interoperabilidad CUDA-OpenGL que permite a los kernels CUDA leer y escribir directamente en los objetos de memoria de OpenGL (buffers de vértices, buffers de píxeles, texturas).

**Conceptos Clave:**

*   **Registro de Recursos:** Los objetos de OpenGL deben ser registrados con CUDA antes de que un kernel CUDA pueda acceder a ellos. Esto se hace con `cudaGraphicsGLRegisterBuffer()` o `cudaGraphicsGLRegisterImage()`.
*   **Mapeo/Desmapeo:** Antes de que un kernel CUDA acceda a un recurso de OpenGL, debe ser mapeado (`cudaGraphicsMapResources()`). Después de que el kernel ha terminado, debe ser desmapeado (`cudaGraphicsUnmapResources()`). Esto asegura la sincronización y el acceso exclusivo.

```cpp
// Ejemplo de interoperabilidad CUDA-OpenGL (pseudocódigo)

// 1. Crear un VBO (Vertex Buffer Object) en OpenGL
GLuint vbo;
glGenBuffers(1, &vbo);
glBindBuffer(GL_ARRAY_BUFFER, vbo);
glBufferData(GL_ARRAY_BUFFER, size, NULL, GL_DYNAMIC_DRAW);

// 2. Registrar el VBO con CUDA
cudaGraphicsResource* cuda_vbo_resource;
cudaGraphicsGLRegisterBuffer(&cuda_vbo_resource, vbo, cudaGraphicsMapFlagsWriteDiscard);

// Bucle de renderizado
void renderLoop() {
    // 3. Mapear el recurso OpenGL a CUDA
    float* d_ptr;
    size_t num_bytes;
    cudaGraphicsMapResources(1, &cuda_vbo_resource, 0);
    cudaGraphicsResourceGetMappedPointer(&d_ptr, &num_bytes, cuda_vbo_resource);

    // 4. Ejecutar un kernel CUDA para escribir en d_ptr (el VBO)
    myCudaKernel<<<grid, block>>>(d_ptr, ...);

    // 5. Desmapear el recurso CUDA
    cudaGraphicsUnmapResources(1, &cuda_vbo_resource, 0);

    // 6. Usar el VBO actualizado en OpenGL para renderizar
    glBindBuffer(GL_ARRAY_BUFFER, vbo);
    // ... dibujar ...
}

// Al finalizar
cudaGraphicsUnregisterResource(cuda_vbo_resource);
```

### 2.2. Compute Shaders (OpenGL 4.3+)

Los Compute Shaders son una característica de OpenGL 4.3 y posteriores que permite realizar computación de propósito general directamente dentro del pipeline de OpenGL, sin necesidad de APIs de interoperabilidad externas como CUDA o OpenCL. Son programas GLSL que se ejecutan en la GPU y pueden leer/escribir en buffers y texturas.

**Ventajas:**

*   **Integración Nativa:** No se requiere una API de interoperabilidad separada.
*   **Multiplataforma:** Parte del estándar OpenGL, funciona en cualquier hardware que lo soporte.
*   **Control Fino:** Permite un control detallado sobre el acceso a la memoria y la ejecución.

```glsl
// Ejemplo de Compute Shader (GLSL)
#version 430

layout (local_size_x = 16, local_size_y = 16) in; // Tamaño del grupo de trabajo

layout (binding = 0, rgba32f) uniform image2D inputImage; // Textura de entrada
layout (binding = 1, rgba32f) uniform image2D outputImage; // Textura de salida

void main() {
    ivec2 texelCoord = ivec2(gl_GlobalInvocationID.xy);
    vec4 pixel = imageLoad(inputImage, texelCoord);

    // Ejemplo: Invertir colores
    pixel.rgb = 1.0 - pixel.rgb;

    imageStore(outputImage, texelCoord, pixel);
}
```

```cpp
// Ejemplo de uso de Compute Shader en C++ (pseudocódigo)

// 1. Crear y compilar el Compute Shader
GLuint computeShader = glCreateShader(GL_COMPUTE_SHADER);
glShaderSource(computeShader, 1, &computeShaderSource, NULL);
glCompileShader(computeShader);

// 2. Crear el programa de shader
GLuint computeProgram = glCreateProgram();
glAttachShader(computeProgram, computeShader);
glLinkProgram(computeProgram);

// 3. Crear texturas de entrada y salida
GLuint inputTexture, outputTexture;
// ... configurar texturas ...

// 4. Enlazar texturas a unidades de imagen
glBindImageTexture(0, inputTexture, 0, GL_FALSE, 0, GL_READ_ONLY, GL_RGBA32F);
glBindImageTexture(1, outputTexture, 0, GL_FALSE, 0, GL_WRITE_ONLY, GL_RGBA32F);

// 5. Usar el programa de compute shader
glUseProgram(computeProgram);

// 6. Despachar el compute shader
glDispatchCompute(num_groups_x, num_groups_y, 1);

// 7. Asegurar que el shader ha terminado antes de usar los resultados
glMemoryBarrier(GL_SHADER_IMAGE_ACCESS_BARRIER_BIT);

// 8. Usar outputTexture para renderizar o leer de vuelta a la CPU
```

## 3. Integración con DirectX

DirectX, la API gráfica de Microsoft para Windows, también ofrece capacidades robustas para la integración de GPGPU, principalmente a través de Compute Shaders.

### 3.1. Compute Shaders (DirectX 10/11/12)

Los Compute Shaders son una parte integral de DirectX desde la versión 10 (con limitaciones) y son completamente funcionales en DirectX 11 y 12. Permiten realizar computación de propósito general en la GPU utilizando HLSL (High-Level Shading Language).

**Conceptos Clave:**

*   **Recursos de Vista No Ordenada (UAVs - Unordered Access Views):** Permiten que los shaders lean y escriban en recursos de memoria (buffers, texturas) sin restricciones de orden, lo que es esencial para la computación de propósito general.
*   **Grupos de Hilos (Thread Groups):** Similar a los bloques de hilos en CUDA/OpenCL, los hilos se organizan en grupos para la ejecución paralela.
*   **`Dispatch()`:** La llamada para lanzar la ejecución de un Compute Shader.

```hlsl
// Ejemplo de Compute Shader (HLSL)
RWTexture2D<float4> InputImage : register(u0); // Textura de entrada (RW = Read/Write)
RWTexture2D<float4> OutputImage : register(u1); // Textura de salida

[numthreads(16, 16, 1)] // Tamaño del grupo de hilos
void main(uint3 DTid : SV_DispatchThreadID) {
    // DTid es el ID global del hilo
    float4 pixel = InputImage[DTid.xy];

    // Ejemplo: Invertir colores
    pixel.rgb = 1.0 - pixel.rgb;

    OutputImage[DTid.xy] = pixel;
}
```

```cpp
// Ejemplo de uso de Compute Shader en C++ (DirectX 11 pseudocódigo)

// 1. Crear el dispositivo y el contexto de DirectX
// 2. Crear el Compute Shader (desde un archivo .cso compilado)
ID3D11ComputeShader* pComputeShader;
// ... cargar shader ...

// 3. Crear texturas/buffers para entrada y salida
ID3D11Texture2D* pInputTexture, *pOutputTexture;
// ... configurar texturas ...

// 4. Crear UAVs para las texturas de salida
ID3D11UnorderedAccessView* pOutputUAV;
// ... crear UAV ...

// 5. Enlazar recursos al pipeline de computación
pDeviceContext->CSSetShader(pComputeShader, NULL, 0);
pDeviceContext->CSSetUnorderedAccessViews(0, 1, &pOutputUAV, NULL);
// ... CSSetShaderResources para texturas de entrada ...

// 6. Despachar el Compute Shader
pDeviceContext->Dispatch(num_groups_x, num_groups_y, 1);

// 7. Desenlazar recursos para evitar dependencias de datos
pDeviceContext->CSSetUnorderedAccessViews(0, 0, NULL, NULL);

// 8. Usar pOutputTexture para renderizar o leer de vuelta a la CPU
```

## 4. Casos de Uso Comunes

*   **Simulaciones Físicas:** Fluidos, partículas, ropa, cabello.
*   **Procesamiento de Imágenes:** Filtros, post-procesado, reconocimiento de patrones.
*   **Generación de Terreno:** Creación de paisajes complejos en tiempo real.
*   **Trazado de Rayos Híbrido:** Combinar rasterización con trazado de rayos para iluminación global o reflejos.
*   **Inteligencia Artificial:** Ejecución de redes neuronales para efectos visuales (ej. DLSS, FSR).
*   **Culling y LOD:** Optimización de la geometría visible.

## 5. Preguntas y Respuestas (Q&A)

1.  **¿Cuál es la principal ventaja de integrar GPGPU con APIs gráficas?**
    *   **Respuesta:** La principal ventaja es la eliminación de costosas transferencias de datos entre la CPU y la GPU. Los datos procesados por un kernel GPGPU pueden ser consumidos directamente por el pipeline gráfico en la misma GPU, lo que mejora significativamente el rendimiento.

2.  **Explica la diferencia entre la interoperabilidad CUDA-OpenGL y los Compute Shaders de OpenGL.**
    *   **Respuesta:** La interoperabilidad CUDA-OpenGL es una API específica de NVIDIA que permite a los kernels CUDA acceder directamente a los objetos de memoria de OpenGL. Los Compute Shaders de OpenGL (disponibles desde OpenGL 4.3) son una característica nativa de OpenGL que permite realizar computación de propósito general usando GLSL, sin necesidad de una API de interoperabilidad externa.

3.  **¿Qué son los UAVs en DirectX y por qué son importantes para los Compute Shaders?**
    *   **Respuesta:** Los UAVs (Unordered Access Views) en DirectX son vistas de recursos que permiten a los shaders leer y escribir en la memoria sin restricciones de orden. Son cruciales para los Compute Shaders porque la computación de propósito general a menudo requiere que múltiples hilos escriban en la misma ubicación o en ubicaciones arbitrarias, lo cual no es posible con las vistas de renderizado o de shader estándar.

4.  **Menciona al menos tres casos de uso donde la integración GPGPU-gráficos sería beneficiosa.**
    *   **Respuesta:** Simulaciones físicas (fluidos, partículas), procesamiento de imágenes (filtros, post-procesado), generación de terreno, trazado de rayos híbrido, inteligencia artificial para efectos visuales, y culling/LOD.

5.  **¿Qué consideraciones de sincronización son importantes al integrar GPGPU y gráficos?**
    *   **Respuesta:** Es fundamental asegurar que las operaciones de GPGPU hayan terminado antes de que los resultados sean consumidos por el pipeline gráfico, y viceversa. Esto se logra mediante barreras de memoria (ej. `glMemoryBarrier` en OpenGL, o barreras implícitas/explícitas en DirectX) y mapeo/desmapeo de recursos (en interoperabilidad CUDA-OpenGL).

## 6. Ejercicios

1.  **Ejercicio Básico: Flujo de Trabajo de Interoperabilidad (Teórico)**
    *   **Descripción:** Describe el flujo de trabajo paso a paso para usar un kernel CUDA para modificar los datos de un VBO de OpenGL y luego renderizar esos datos. Incluye las llamadas clave a las funciones de CUDA y OpenGL.
    *   **Pistas:** Piensa en el registro, mapeo, ejecución del kernel, desmapeo y renderizado.

2.  **Ejercicio Intermedio: Compute Shader para Efecto de Post-Procesado (Teórico)**
    *   **Descripción:** Diseña un Compute Shader (en GLSL o HLSL) que aplique un efecto de escala de grises a una textura de color. Explica cómo se enlazarían las texturas de entrada y salida al shader y cómo se despacharía.
    *   **Pistas:** Necesitarás `imageLoad` y `imageStore` (OpenGL) o `RWTexture2D` (DirectX).

3.  **Ejercicio Avanzado: Simulación de Partículas (Teórico)**
    *   **Descripción:** Explica cómo podrías usar un Compute Shader (OpenGL o DirectX) para simular el movimiento de un gran número de partículas. ¿Cómo almacenarías la posición y velocidad de las partículas, y cómo las renderizarías después de la computación?
    *   **Pistas:** Usa buffers de almacenamiento (SSBO en OpenGL, StructuredBuffer/RWStructuredBuffer en DirectX) para los datos de las partículas. Renderiza las partículas como puntos o quads.

4.  **Ejercicio de Comparación: Ventajas y Desventajas (Teórico)**
    *   **Descripción:** Compara las ventajas y desventajas de usar la interoperabilidad CUDA-OpenGL frente a los Compute Shaders de OpenGL para una tarea de procesamiento de imágenes. ¿Cuándo elegirías uno sobre el otro?
    *   **Pistas:** Considera la portabilidad, el rendimiento, la facilidad de uso y la dependencia del fabricante.

5.  **Ejercicio de Sincronización (Teórico)**
    *   **Descripción:** En un escenario donde un Compute Shader escribe en una textura que luego es leída por un Fragment Shader, ¿qué tipo de barrera de memoria (OpenGL) o sincronización (DirectX) sería necesaria para asegurar la correcta ejecución?
    *   **Pistas:** Piensa en las dependencias de lectura/escritura entre diferentes etapas del pipeline.

6.  **Ejercicio de Diseño: Culling de Geometría (Teórico)**
    *   **Descripción:** Describe cómo un Compute Shader podría ser utilizado para realizar el culling de geometría (eliminar objetos que no son visibles) antes de la etapa de rasterización. ¿Qué información necesitaría el Compute Shader y cómo pasaría los resultados al pipeline gráfico?
    *   **Pistas:** El Compute Shader podría escribir los índices de los objetos visibles en un buffer que luego se usaría para un dibujo indirecto.

7.  **Ejercicio de Investigación: Trazado de Rayos Híbrido (Teórico)**
    *   **Descripción:** Investiga cómo las técnicas de trazado de rayos híbrido (combinando rasterización con trazado de rayos) utilizan la integración GPGPU-gráficos. ¿Qué partes del proceso se manejan con Compute Shaders y cuáles con el pipeline gráfico tradicional?
    *   **Pistas:** El trazado de rayos para iluminación global o reflejos se puede hacer en Compute Shaders, y los resultados se combinan con la escena rasterizada.

8.  **Ejercicio de Conceptos: Shared Memory en Compute Shaders (Teórico)**
    *   **Descripción:** Explica cómo se puede utilizar la memoria compartida (shared memory en GLSL, GroupShared en HLSL) dentro de un Compute Shader. Proporciona un ejemplo de un caso de uso donde sería beneficioso.
    *   **Pistas:** Piensa en algoritmos que requieren que los hilos de un grupo de trabajo compartan datos, como reducciones o filtros de convolución.

9.  **Ejercicio de Optimización: Reducción de Transferencias (Teórico)**
    *   **Descripción:** Si tienes una aplicación que realiza cálculos intensivos en la CPU y luego visualiza los resultados en la GPU, ¿cómo podrías refactorizarla para aprovechar la integración GPGPU-gráficos y reducir las transferencias de datos?
    *   **Pistas:** Mover los cálculos a la GPU usando Compute Shaders y pasar los resultados directamente a los shaders de renderizado.

10. **Ejercicio de Flujo de Trabajo: Depuración de Integración (Teórico)**
    *   **Descripción:** Describe un enfoque para depurar problemas en una aplicación que integra GPGPU y gráficos. ¿Qué herramientas o técnicas usarías para identificar si el problema está en la parte de computación o en la parte de renderizado?
    *   **Pistas:** Usar herramientas de depuración de gráficos (RenderDoc, Nsight Graphics) y perfiladores de GPGPU.

## 7. Navegación

*   [Volver al README.md](../../README.md)
*   [Módulo 09: Computación Paralela y GPGPU](../Modulo_09_Computacion_Paralela_GPGPU/README.md)
*   [Clase 01: Introducción a la Computación Paralela y GPGPU](Clase_01_Introduccion_Computacion_Paralela_GPGPU.md)
*   [Clase 02: Programación con CUDA/OpenCL](Clase_02_Programacion_CUDA_OpenCL.md)
*   [Clase 03: Optimización de Kernels y Memoria](Clase_03_Optimizacion_Kernels_Memoria.md)