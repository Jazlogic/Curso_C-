# Módulo 08: Proyectos Prácticos

## Clase 03: Optimización y Despliegue

### Introducción

Una vez que nuestro juego o aplicación gráfica está funcional y hemos integrado los componentes principales, el siguiente paso crucial es optimizar su rendimiento y prepararlo para el despliegue. En esta clase, exploraremos técnicas avanzadas de optimización y las consideraciones clave para distribuir nuestra aplicación a los usuarios finales.

### 1. Optimización Avanzada

Aunque ya hemos cubierto la optimización en el Módulo 07, aquí nos enfocaremos en aspectos específicos del proyecto práctico.

#### 1.1. Optimización de Código C++

*   **Algoritmos y Estructuras de Datos:** Elegir los algoritmos y estructuras de datos más eficientes para cada tarea (ej. `std::vector` vs. `std::list`, `std::unordered_map` vs. `std::map`).
*   **Evitar Asignaciones Dinámicas Frecuentes:** Reducir el uso de `new` y `delete` en el bucle principal. Utilizar pools de objetos o asignadores personalizados.
*   **Cache Coherency:** Organizar los datos en memoria de forma que se aproveche la caché de la CPU (ej. Arrays of Structs vs. Structs of Arrays).
*   **Multithreading:** Utilizar hilos para tareas que pueden ejecutarse en paralelo (ej. carga de recursos, cálculos de IA, simulación de física).

#### 1.2. Optimización de Gráficos

*   **Nivel de Detalle (LOD):** Renderizar modelos con diferentes niveles de detalle según su distancia a la cámara.
*   **Oclusión Culling:** No renderizar objetos que están ocluidos por otros objetos.
*   **Frustum Culling:** No renderizar objetos que están fuera del campo de visión de la cámara.
*   **Instancing:** Renderizar múltiples copias del mismo objeto con una sola llamada de dibujo.
*   **Optimización de Shaders:** Reducir la complejidad de los shaders, usar precisión media cuando sea posible, evitar ramas dinámicas.
*   **Compresión de Texturas:** Utilizar formatos de textura comprimidos (ej. DXT, ASTC, ETC) para reducir el uso de VRAM y el ancho de banda.

#### 1.3. Perfilado Continuo

*   Integrar herramientas de perfilado (como ImGui para mostrar FPS y tiempos de frame) en el modo de depuración de la aplicación para monitorear el rendimiento en tiempo real.
*   Realizar pruebas de rendimiento en diferentes configuraciones de hardware.

### 2. Despliegue de la Aplicación

El despliegue implica empaquetar la aplicación y sus dependencias para que los usuarios puedan ejecutarla fácilmente.

#### 2.1. Dependencias

*   **Bibliotecas Dinámicas (DLLs en Windows, .so en Linux, .dylib en macOS):** Asegurarse de incluir todas las bibliotecas de terceros que la aplicación necesita (ej. GLFW, GLM, OpenAL, ImGui).
*   **Recursos:** Incluir todos los modelos 3D, texturas, sonidos, shaders y otros archivos de datos.

#### 2.2. Compilación para Despliegue

*   **Modo Release:** Compilar la aplicación en modo `Release` (o equivalente) para habilitar las optimizaciones del compilador y deshabilitar las aserciones de depuración.
*   **Enlazado Estático vs. Dinámico:** Decidir si enlazar las bibliotecas de forma estática (incluirlas directamente en el ejecutable) o dinámica (distribuirlas como archivos separados).
    *   **Estático:** Ejecutable más grande, pero menos dependencias externas.
    *   **Dinámico:** Ejecutable más pequeño, pero requiere que las DLLs/SOs estén presentes.

#### 2.3. Instaladores y Empaquetado

*   **Windows:** Crear un instalador (ej. con Inno Setup, NSIS) que copie los archivos necesarios y cree accesos directos.
*   **Linux:** Distribuir como un archivo `.tar.gz` o crear paquetes `.deb` / `.rpm`.
*   **macOS:** Distribuir como un archivo `.dmg`.

#### 2.4. Consideraciones de Plataforma

*   **OpenGL vs. DirectX:** Si la aplicación usa OpenGL, es generalmente más portable. Si usa DirectX, estará limitada a Windows.
*   **Drivers de GPU:** Informar a los usuarios sobre la necesidad de tener los drivers de su tarjeta gráfica actualizados.
*   **Requisitos del Sistema:** Especificar los requisitos mínimos de hardware y software.

### Preguntas y Respuestas

1.  **¿Cuál es la diferencia entre `Release` y `Debug` en la compilación?**
    *   El modo `Debug` incluye información de depuración y deshabilita optimizaciones para facilitar la depuración. El modo `Release` habilita todas las optimizaciones del compilador y elimina la información de depuración para producir un ejecutable más rápido y pequeño.
2.  **¿Qué es el `instancing` y cómo ayuda a la optimización?**
    *   `Instancing` es una técnica que permite renderizar múltiples copias del mismo objeto con una sola llamada de dibujo. Esto reduce drásticamente el número de draw calls, aliviando el cuello de botella de la CPU.
3.  **¿Por qué es importante comprimir las texturas para el despliegue?**
    *   La compresión de texturas reduce el tamaño de los archivos de textura en disco y en memoria (VRAM), lo que acelera los tiempos de carga y reduce el consumo de memoria de la GPU, mejorando el rendimiento general.

### Ejercicios

1.  Compila tu proyecto en modo `Release` y compara el tamaño del ejecutable y el rendimiento con la versión `Debug`.
2.  Implementa una forma básica de LOD para un modelo simple en tu proyecto.
3.  Añade `Frustum Culling` a tu renderizador para evitar dibujar objetos fuera del campo de visión de la cámara.
4.  Si tienes muchos objetos idénticos, implementa `Instancing` para renderizarlos de manera más eficiente.
5.  Investiga cómo se pueden comprimir las texturas en tu formato de imagen preferido y úsalas en tu proyecto.
6.  Crea un script simple para empaquetar tu aplicación con todas sus dependencias en una carpeta.
7.  Añade un archivo `README.txt` a tu paquete de despliegue con instrucciones de instalación y requisitos del sistema.
8.  Investiga una herramienta de creación de instaladores (ej. Inno Setup) y crea un instalador básico para tu aplicación.
9.  Optimiza un shader complejo en tu proyecto reduciendo el número de operaciones o utilizando precisión media.
10. Realiza pruebas de rendimiento en tu aplicación y documenta los FPS y el tiempo de frame en diferentes escenarios.

### Navegación

*   [Volver al Módulo 08](../Modulo_08_Proyectos_Practicos/README.md) (Este enlace se actualizará cuando se cree el README del módulo)
*   [Clase Anterior: Integración de componentes (UI, sonido)](Clase_02_Integracion_Componentes.md)