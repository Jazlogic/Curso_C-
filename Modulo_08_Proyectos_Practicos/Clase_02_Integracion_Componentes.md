# Módulo 08: Proyectos Prácticos

## Clase 02: Integración de Componentes (UI, Sonido)

### Introducción

En esta clase, nos enfocaremos en integrar componentes adicionales a nuestro proyecto, como interfaces de usuario (UI) y sonido, para crear una experiencia más completa y profesional. Estos elementos son fundamentales para mejorar la usabilidad y la inmersión en cualquier juego o aplicación gráfica.

### 1. Interfaces de Usuario (UI)

#### 1.1. Tipos de UI en Juegos/Aplicaciones

*   **UI de Menús:** Pantallas de inicio, pausa, configuración, etc.
*   **UI en Juego:** Barras de salud, puntuación, inventario, etc.
*   **UI de Depuración:** Información técnica para desarrolladores (FPS, tiempo de renderizado, etc.).

#### 1.2. Bibliotecas para UI

*   **Dear ImGui:** Una biblioteca ligera y rápida para crear interfaces de usuario en tiempo real. Es ideal para herramientas de desarrollo y depuración.
*   **CEGUI:** Una biblioteca más completa para interfaces de usuario en juegos.
*   **HTML/JS en Aplicaciones Nativas:** Para proyectos más complejos que requieren UI avanzada.

#### 1.3. Implementación con Dear ImGui

```cpp
// Pseudocódigo para integrar ImGui
#include "imgui.h"
#include "imgui_impl_glfw.h"
#include "imgui_impl_opengl3.h"

void InitUI() {
    // Inicializar ImGui
    IMGUI_CHECKVERSION();
    ImGui::CreateContext();
    ImGui_ImplGlfw_InitForOpenGL(window, true);
    ImGui_ImplOpenGL3_Init("#version 330");
}

void RenderUI() {
    // Nuevo frame de ImGui
    ImGui_ImplOpenGL3_NewFrame();
    ImGui_ImplGlfw_NewFrame();
    ImGui::NewFrame();

    // Crear ventana de UI
    ImGui::Begin("Configuración");
    ImGui::Text("FPS: %.1f", ImGui::GetIO().Framerate);
    ImGui::SliderFloat("Volumen", &volume, 0.0f, 1.0f);
    if (ImGui::Button("Salir")) {
        shouldExit = true;
    }
    ImGui::End();

    // Renderizar UI
    ImGui::Render();
    ImGui_ImplOpenGL3_RenderDrawData(ImGui::GetDrawData());
}
```

### 2. Sistema de Sonido

#### 2.1. Formatos de Audio

*   **WAV:** Sin compresión, alta calidad, gran tamaño.
*   **OGG:** Compresión con pérdida, buena calidad, tamaño reducido.
*   **MP3:** Compresión con pérdida, ampliamente compatible.

#### 2.2. Bibliotecas para Audio

*   **OpenAL:** Una API de audio multiplataforma y de bajo nivel.
*   **FMOD:** Una biblioteca avanzada con muchas características (efectos, mezcla, etc.).
*   **SDL_mixer:** Una biblioteca simple para reproducción básica de audio.

#### 2.3. Implementación con OpenAL

```cpp
// Pseudocódigo para integrar OpenAL
#include <AL/al.h>
#include <AL/alc.h>

ALuint buffer, source;

void InitAudio() {
    // Inicializar dispositivo y contexto
    ALCdevice* device = alcOpenDevice(NULL);
    ALCcontext* context = alcCreateContext(device, NULL);
    alcMakeContextCurrent(context);

    // Generar buffer y fuente
    alGenBuffers(1, &buffer);
    alGenSources(1, &source);

    // Cargar archivo de audio (ej. WAV)
    // ... (código para cargar datos de audio)
    alBufferData(buffer, AL_FORMAT_MONO16, audioData, audioSize, sampleRate);

    // Configurar fuente
    alSourcei(source, AL_BUFFER, buffer);
    alSourcef(source, AL_GAIN, volume);
}

void PlaySound() {
    alSourcePlay(source);
}
```

### 3. Integración con el Proyecto Existente

#### 3.1. Arquitectura Modular

*   **Clase `UIManager`:** Encapsula toda la lógica relacionada con ImGui.
*   **Clase `AudioManager`:** Maneja la inicialización y reproducción de sonidos.
*   **Integración con `Game`:** Estas clases deben ser accesibles desde la clase principal del juego.

#### 3.2. Ejemplo de Flujo

1.  Inicializar UI y audio en el método `Init` del juego.
2.  Actualizar la UI en el método `Update`.
3.  Renderizar la UI después del renderizado 3D.
4.  Reproducir sonidos en respuesta a eventos del juego.

### Preguntas y Respuestas

1.  **¿Por qué usar ImGui en lugar de una solución más tradicional como Qt?**
    *   ImGui está diseñado específicamente para aplicaciones en tiempo real (como juegos) donde la UI debe renderizarse cada frame. Es más ligero y rápido que soluciones tradicionales.
2.  **¿Cómo se manejan los sonidos 3D (posición y distancia) en OpenAL?**
    *   OpenAL permite configurar la posición de la fuente de sonido y del oyente. El volumen y la dirección del sonido se calculan automáticamente en función de la distancia y la orientación.
3.  **¿Es posible mezclar ImGui con otros sistemas de UI?**
    *   Sí, pero requiere cuidado. ImGui renderiza directamente en OpenGL, por lo que debe ser el último elemento en renderizarse para evitar problemas de profundidad.

### Ejercicios

1.  Integra ImGui en tu proyecto y crea una ventana simple que muestre los FPS y permita ajustar el volumen.
2.  Implementa un sistema de menús básico (inicio, pausa) usando ImGui.
3.  Configura OpenAL en tu proyecto y carga un archivo de sonido WAV.
4.  Crea una función que reproduzca un sonido cuando el jugador recoge un objeto.
5.  Implementa un sistema de sonido 3D donde el volumen de un sonido disminuya con la distancia.
6.  Añade una barra de salud en la esquina de la pantalla usando ImGui.
7.  Crea un menú de configuración que permita ajustar el volumen de música y efectos por separado.
8.  Implementa un sistema de subtítulos que muestre texto en pantalla cuando se reproduce un sonido.
9.  Diseña una pantalla de créditos con ImGui que muestre los nombres de los desarrolladores.
10. Crea un sistema de log de eventos que muestre mensajes en pantalla (ej. "Objeto recogido", "Enemigo derrotado").

### Navegación

*   [Volver al Módulo 08](../Modulo_08_Proyectos_Practicos/README.md) (Este enlace se actualizará cuando se cree el README del módulo)
*   [Clase Anterior: Desarrollo de un pequeño juego o aplicación gráfica](Clase_01_Desarrollo_Juego_Aplicacion_Grafica.md)
*   [Clase Siguiente: Optimización y despliegue](Clase_03_Optimizacion_Despliegue.md)