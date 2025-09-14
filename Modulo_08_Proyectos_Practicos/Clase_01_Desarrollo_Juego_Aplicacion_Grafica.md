# Módulo 08: Proyectos Prácticos

## Clase 01: Desarrollo de un pequeño juego o aplicación gráfica

### Introducción

Después de haber cubierto los fundamentos de C++, la programación gráfica, las transformaciones 3D, la iluminación, las técnicas avanzadas de renderizado, la interacción, la animación y la optimización, es hora de aplicar todo ese conocimiento en un proyecto práctico. En esta clase, nos embarcaremos en el desarrollo de un pequeño juego o aplicación gráfica desde cero, integrando los conceptos aprendidos y enfrentándonos a los desafíos del desarrollo real.

### 1. Planificación del Proyecto

Antes de escribir una sola línea de código, es crucial planificar nuestro proyecto. Esto incluye:

*   **Idea del Juego/Aplicación:** Definir qué tipo de juego o aplicación queremos crear. Para esta clase, optaremos por algo simple, como un juego de naves espaciales 2D o un visualizador 3D interactivo.
*   **Características Principales:** Listar las funcionalidades esenciales (ej. movimiento del jugador, disparo, detección de colisiones, puntuación, carga de modelos, iluminación básica).
*   **Alcance:** Mantener el alcance pequeño y manejable para asegurar que el proyecto sea completable dentro de un tiempo razonable.
*   **Tecnologías a Utilizar:** C++, OpenGL (o DirectX si se prefiere), bibliotecas auxiliares (ej. GLFW para manejo de ventanas/input, GLM para matemáticas, SOIL/stb_image para carga de imágenes).

### 2. Estructura del Proyecto

Una buena estructura de proyecto es fundamental para la organización y escalabilidad. Consideraremos una estructura modular:

*   **`main.cpp`:** Punto de entrada de la aplicación, inicialización del sistema, bucle principal.
*   **`Game.h/.cpp`:** Clase principal del juego/aplicación, gestiona el estado del juego, la lógica de actualización y el renderizado.
*   **`Renderer.h/.cpp`:** Encapsula la lógica de renderizado (shaders, VBOs, VAOs, etc.).
*   **`GameObject.h/.cpp`:** Clase base para todos los objetos en la escena (jugador, enemigos, proyectiles).
*   **`Shader.h/.cpp`:** Clase para cargar, compilar y usar shaders.
*   **`Texture.h/.cpp`:** Clase para cargar y gestionar texturas.
*   **`Camera.h/.cpp`:** Clase para gestionar la cámara.
*   **`Input.h/.cpp`:** Clase para manejar la entrada del usuario.

### 3. El Bucle Principal del Juego/Aplicación

El corazón de cualquier juego o aplicación interactiva es su bucle principal. Este bucle se ejecuta continuamente y generalmente consta de tres fases:

1.  **Inicialización:** Configuración inicial de OpenGL, carga de recursos, creación de objetos.
2.  **Actualización (Update):** Lógica del juego (movimiento de objetos, detección de colisiones, IA, etc.). Se suele calcular en función del tiempo transcurrido (delta time) para asegurar que la lógica sea independiente de la velocidad de fotogramas.
3.  **Renderizado (Render):** Dibujar todos los objetos en la pantalla. Esto incluye limpiar el framebuffer, activar shaders, enlazar texturas, dibujar geometría.

```cpp
// Pseudocódigo del Bucle Principal
int main()
{
    // 1. Inicialización
    // Inicializar GLFW, crear ventana, configurar OpenGL
    // Cargar shaders, texturas, modelos
    // Crear objetos del juego (jugador, enemigos, etc.)

    double lastFrameTime = glfwGetTime();

    while (!glfwWindowShouldClose(window))
    {
        double currentFrameTime = glfwGetTime();
        double deltaTime = currentFrameTime - lastFrameTime;
        lastFrameTime = currentFrameTime;

        // 2. Actualización
        // Procesar entrada del usuario
        // Actualizar la lógica del juego (movimiento, colisiones, etc.)
        game.Update(deltaTime);

        // 3. Renderizado
        // Limpiar buffers de color y profundidad
        // Renderizar la escena
        game.Render();

        // Intercambiar buffers y procesar eventos
        glfwSwapBuffers(window);
        glfwPollEvents();
    }

    // Limpieza de recursos
    return 0;
}
```

### 4. Integración de Gráficos

*   **Modelos y Texturas:** Cargar modelos 3D (o 2D) y sus texturas asociadas. Utilizaremos las clases `Shader` y `Texture` que hemos desarrollado en módulos anteriores.
*   **Shaders:** Implementar shaders para renderizar los objetos con iluminación, texturas y efectos visuales.
*   **Cámara:** Utilizar la clase `Camera` para controlar la vista del jugador o la perspectiva de la escena.

### 5. Entrada del Usuario e Interacción

*   **Teclado y Ratón:** Utilizar GLFW para capturar eventos de teclado y ratón. La clase `Input` centralizará esta lógica.
*   **Movimiento del Jugador:** Implementar el movimiento del jugador basándose en la entrada del usuario.

### 6. Gestión del Estado del Juego

Para un juego, es importante gestionar diferentes estados (menú principal, jugando, pausa, fin del juego). Esto se puede hacer con una máquina de estados simple o un enfoque basado en clases.

### Preguntas y Respuestas

1.  **¿Por qué es importante usar `deltaTime` en la función `Update`?**
    *   `deltaTime` asegura que la lógica del juego (movimiento, animaciones) se ejecute a una velocidad constante, independientemente de la velocidad de fotogramas de la aplicación. Esto evita que el juego se acelere o ralentice en máquinas con diferente rendimiento.
2.  **¿Qué bibliotecas auxiliares son comúnmente utilizadas en el desarrollo de juegos con C++ y OpenGL?**
    *   GLFW (manejo de ventanas, entrada), GLM (matemáticas), SOIL/stb_image (carga de imágenes), Assimp (carga de modelos 3D), ImGui (interfaces de usuario de depuración).
3.  **¿Cuál es el propósito de `glfwSwapBuffers` y `glfwPollEvents` en el bucle principal?**
    *   `glfwSwapBuffers` intercambia los buffers de la ventana, mostrando el frame renderizado en la pantalla. `glfwPollEvents` procesa todos los eventos pendientes (entrada del usuario, redimensionamiento de ventana, etc.) desde el último frame.

### Ejercicios

1.  Configura un proyecto básico de C++ con GLFW y OpenGL, creando una ventana y un bucle principal vacío.
2.  Implementa una clase `Shader` que pueda cargar, compilar y enlazar shaders desde archivos.
3.  Crea una clase `Texture` que pueda cargar una imagen (ej. usando `stb_image`) y crear una textura de OpenGL.
4.  Desarrolla una clase `Camera` que permita mover la cámara con el teclado y rotarla con el ratón.
5.  Crea una clase `GameObject` base con propiedades como posición, rotación, escala y un método `Draw()` virtual.
6.  Implementa una clase `Player` que herede de `GameObject` y permita el movimiento del jugador usando la entrada del teclado.
7.  Añade un objeto simple (ej. un cubo o un plano) a la escena y renderízalo usando tus clases `Shader` y `Texture`.
8.  Implementa la lógica de `deltaTime` en tu bucle principal para asegurar un movimiento suave e independiente de los fotogramas.
9.  Crea una clase `Input` que centralice el manejo de eventos de teclado y ratón de GLFW.
10. Diseña una pequeña escena con varios `GameObject`s y haz que la cámara pueda navegar por ella.

### Navegación

*   [Volver al Módulo 08](../Modulo_08_Proyectos_Practicos/README.md) (Este enlace se actualizará cuando se cree el README del módulo)
*   [Clase Siguiente: Integración de componentes (UI, sonido)](Clase_02_Integracion_Componentes.md)