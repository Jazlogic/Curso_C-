# Módulo 02: Introducción a la Programación Gráfica

## Clase 02: Configuración del Entorno de Desarrollo Gráfico

### 1. Introducción a los Entornos de Desarrollo para Gráficos

Para empezar a programar gráficos, necesitamos configurar un entorno de desarrollo adecuado. Esto implica elegir un compilador, un IDE (Entorno de Desarrollo Integrado) y las bibliotecas gráficas necesarias. En esta clase, nos centraremos en la configuración básica para C++ y OpenGL/GLFW/GLM, que son opciones populares y multiplataforma.

### 2. Compiladores y IDEs

*   **Compilador:** Transforma el código fuente de C++ en código máquina ejecutable. Ejemplos comunes son GCC (GNU Compiler Collection), Clang y MSVC (Microsoft Visual C++).
*   **IDE (Integrated Development Environment):** Proporciona un conjunto de herramientas para facilitar la programación, incluyendo un editor de código, depurador, compilador integrado y herramientas de construcción. Ejemplos populares son Visual Studio, VS Code, CLion y Code::Blocks.

    *   **Recomendación:** Para este curso, se recomienda usar **Visual Studio Code** con las extensiones de C/C++ y un compilador como **MinGW-w64** (para Windows) o **GCC/Clang** (para Linux/macOS). Para usuarios de Windows que prefieran un IDE más completo, **Visual Studio Community** es una excelente opción.

### 3. Bibliotecas Gráficas Esenciales

Para la programación gráfica con OpenGL, necesitaremos varias bibliotecas:

*   **OpenGL (Open Graphics Library):** Es una API (Interfaz de Programación de Aplicaciones) multiplataforma para renderizar gráficos 2D y 3D. No es una biblioteca en sí misma, sino una especificación. Los controladores de tu tarjeta gráfica implementan esta especificación.
*   **GLFW (Graphics Library Framework):** Una biblioteca ligera y multiplataforma para crear ventanas, contextos OpenGL y manejar entradas (teclado, ratón). Es una alternativa a GLUT o SDL para tareas más específicas de OpenGL.
*   **GLAD (GL Loader Generator):** OpenGL es una API basada en estados y sus funciones varían entre versiones. GLAD es un cargador de funciones de OpenGL que nos permite acceder a las funciones de la versión de OpenGL que deseamos utilizar.
*   **GLM (OpenGL Mathematics):** Una biblioteca de matemáticas para gráficos que replica la funcionalidad de las matemáticas de GLSL (OpenGL Shading Language). Proporciona tipos de vectores, matrices y funciones para transformaciones, proyecciones, etc.

### 4. Pasos para la Configuración (Ejemplo con VS Code y MinGW-w64 en Windows)

#### 4.1. Instalar MinGW-w64 (Compilador GCC para Windows)

1.  Descarga el instalador de MinGW-w64 (por ejemplo, desde `https://mingw-w64.org/doku.php/download/mingw-builds`).
2.  Ejecuta el instalador y selecciona la arquitectura (x86_64) y la versión de GCC (por ejemplo, 8.1.0 o superior).
3.  Asegúrate de añadir la ruta al directorio `bin` de MinGW-w64 a la variable de entorno `PATH` de Windows. Esto permite que el sistema encuentre `g++` desde cualquier ubicación.

#### 4.2. Instalar Visual Studio Code y Extensiones

1.  Descarga e instala Visual Studio Code desde `https://code.visualstudio.com/`.
2.  Abre VS Code y ve a la sección de Extensiones (Ctrl+Shift+X).
3.  Instala la extensión "C/C++" de Microsoft.

#### 4.3. Descargar y Configurar GLFW, GLAD y GLM

1.  **GLFW:**
    *   Descarga los binarios precompilados para tu sistema desde `https://www.glfw.org/download.html`.
    *   Descomprime el archivo. Necesitarás los archivos de cabecera (`include/GLFW`) y las bibliotecas (`lib-vc2019` o `lib-mingw-w64`, dependiendo de tu compilador).

2.  **GLAD:**
    *   Ve a `https://glad.dav1d.de/`.
    *   Selecciona la versión de OpenGL (por ejemplo, 3.3 o 4.6 Core), el perfil (Core) y el lenguaje (C/C++).
    *   Genera y descarga el paquete. Descomprime el archivo. Necesitarás los archivos de cabecera (`include/glad`) y el archivo fuente `src/glad.c`.

3.  **GLM:**
    *   Descarga la última versión desde `https://github.com/g-truc/glm/releases`.
    *   Descomprime el archivo. GLM es una biblioteca "header-only", lo que significa que solo necesitas los archivos de cabecera (`glm/`).

#### 4.4. Estructura del Proyecto y Archivos de Configuración

Se recomienda una estructura de proyecto como la siguiente:

```
mi_proyecto_graficos/
├── src/
│   └── main.cpp
├── include/
│   ├── GLFW/
│   ├── glad/
│   └── glm/
├── lib/
│   └── glfw3.lib (o .a para MinGW)
├── build/
└── CMakeLists.txt (o Makefile)
```

*   **`main.cpp`:** Contendrá tu código principal.
*   **`include/`:** Aquí colocarás los directorios `GLFW`, `glad` y `glm` que contienen los archivos de cabecera.
*   **`lib/`:** Aquí colocarás el archivo de biblioteca de GLFW (`glfw3.lib` para MSVC o `libglfw3.a` para MinGW).
*   **`glad.c`:** Este archivo fuente de GLAD debe compilarse junto con tu `main.cpp`.

#### 4.5. Configuración de `tasks.json` y `c_cpp_properties.json` en VS Code

Para compilar tu proyecto en VS Code, necesitarás configurar `tasks.json` (para las tareas de compilación) y `c_cpp_properties.json` (para que el IntelliSense de C/C++ encuentre las cabeceras).

**Ejemplo de `tasks.json` (para MinGW-w64):**

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build graphics project",
            "type": "shell",
            "command": "g++",
            "args": [
                "src/main.cpp",
                "src/glad.c",
                "-o", "build/output.exe",
                "-Iinclude",
                "-Llib",
                "-lglfw3",
                "-lgdi32",
                "-lopengl32",
                "-std=c++17",
                "-Wall"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "problemMatcher": [
                "$gcc"
            ]
        }
    ]
}
```

**Ejemplo de `c_cpp_properties.json`:**

```json
{
    "configurations": [
        {
            "name": "Win32",
            "includePath": [
                "${workspaceFolder}/**",
                "${workspaceFolder}/include"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE"
            ],
            "windowsSdkVersion": "10.0.19041.0",
            "compilerPath": "C:/MinGW/bin/g++.exe", // Ajusta esta ruta a tu instalación de MinGW
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "windows-gcc-x64"
        }
    ],
    "version": 4
}
```

### 5. Verificación de la Configuración (Código de Prueba Simple)

Para verificar que todo está correctamente configurado, puedes usar un `main.cpp` simple que inicialice GLFW y cree una ventana básica:

```cpp
#include <iostream>
#include <glad/glad.h>
#include <GLFW/glfw3.h>

void framebuffer_size_callback(GLFWwindow* window, int width, int height)
{
    glViewport(0, 0, width, height);
}

int main()
{
    glfwInit();
    glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
    glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);

    GLFWwindow* window = glfwCreateWindow(800, 600, "LearnOpenGL", NULL, NULL);
    if (window == NULL)
    {
        std::cout << "Failed to create GLFW window" << std::endl;
        glfwTerminate();
        return -1;
    }
    glfwMakeContextCurrent(window);
    glfwSetFramebufferSizeCallback(window, framebuffer_size_callback);

    if (!gladLoadGLLoader((GLADloadproc)glfwGetProcAddress))
    {
        std::cout << "Failed to initialize GLAD" << std::endl;
        return -1;
    }

    while (!glfwWindowShouldClose(window))
    {
        glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
        glClear(GL_COLOR_BUFFER_BIT);

        glfwSwapBuffers(window);
        glfwPollEvents();
    }

    glfwTerminate();
    return 0;
}
```

### Preguntas y Respuestas

1.  **Pregunta:** ¿Qué papel juega GLFW en la configuración de un proyecto OpenGL?
    **Respuesta:** GLFW es una biblioteca que facilita la creación de ventanas, la gestión de contextos OpenGL y el manejo de eventos de entrada (teclado, ratón), lo cual es fundamental para cualquier aplicación gráfica interactiva.

2.  **Pregunta:** ¿Por qué es necesario GLAD en un proyecto OpenGL moderno?
    **Respuesta:** GLAD es un cargador de funciones de OpenGL. OpenGL es una especificación, y sus funciones varían entre versiones. GLAD nos permite cargar y acceder a las funciones específicas de la versión de OpenGL que estamos utilizando en nuestro proyecto.

3.  **Pregunta:** ¿Qué es GLM y cuál es su utilidad?
    **Respuesta:** GLM (OpenGL Mathematics) es una biblioteca de matemáticas para gráficos que proporciona tipos de vectores, matrices y funciones para realizar transformaciones (traslación, rotación, escalado) y proyecciones, replicando la funcionalidad de GLSL.

4.  **Pregunta:** Si estás en Windows y usas VS Code, ¿qué compilador se recomienda y por qué?
    **Respuesta:** Se recomienda MinGW-w64, ya que proporciona el compilador GCC para Windows, lo que permite una mayor compatibilidad con proyectos multiplataforma y es bien soportado por VS Code.

5.  **Pregunta:** ¿Qué archivos de configuración de VS Code son cruciales para compilar y que el IntelliSense funcione correctamente en un proyecto C++?
    **Respuesta:** `tasks.json` es crucial para definir las tareas de compilación, y `c_cpp_properties.json` es esencial para que el IntelliSense encuentre las rutas de inclusión y las definiciones del compilador.

### Ejercicios

1.  **Ejercicio 1:** Instala MinGW-w64 (o el compilador equivalente para tu sistema operativo) y Visual Studio Code con la extensión C/C++.

2.  **Ejercicio 2:** Descarga y descomprime GLFW, GLAD y GLM. Organiza los archivos en una estructura de proyecto como la recomendada en la clase.

3.  **Ejercicio 3:** Crea un archivo `main.cpp` con el código de prueba simple proporcionado. Configura `tasks.json` y `c_cpp_properties.json` en VS Code para compilar y ejecutar este código.

4.  **Ejercicio 4:** Modifica el código de prueba para cambiar el color de fondo de la ventana a un color diferente (por ejemplo, azul o verde) cuando se ejecuta.

5.  **Ejercicio 5:** Investiga cómo se podría usar CMake para gestionar la compilación de un proyecto OpenGL con GLFW, GLAD y GLM, en lugar de `tasks.json` y `g++` directamente. Escribe un `CMakeLists.txt` básico para el proyecto de prueba.

6.  **Ejercicio 6:** Explora la documentación de GLFW y añade una función de callback para detectar cuando se presiona la tecla 'Escape' y cerrar la ventana.

7.  **Ejercicio 7:** Investiga qué es un "contexto OpenGL" y por qué es importante crearlo antes de usar cualquier función de OpenGL.

8.  **Ejercicio 8:** ¿Qué es un "viewport" en OpenGL? Modifica la función `framebuffer_size_callback` para que el viewport siempre sea un cuadrado de 400x400 píxeles centrado en la ventana, independientemente del tamaño de la ventana.

9.  **Ejercicio 9:** (Desafío) Investiga cómo se podría integrar SDL2 en lugar de GLFW para la creación de ventanas y manejo de eventos. ¿Cuáles serían las principales diferencias en la configuración?

10. **Ejercicio 10:** (Desafío) Crea un pequeño programa que dibuje un punto en el centro de la ventana usando OpenGL. (Esto requerirá un shader muy básico, investiga cómo hacerlo).

---

### Navegación

*   [Anterior: Clase 01 - Conceptos Básicos de Gráficos por Computadora](Clase_01_Conceptos_Basicos_Graficos.md)
*   [Siguiente: Clase 03 - Primeros Pasos con OpenGL/DirectX (Introducción)](Clase_03_Primeros_Pasos_OpenGL_DirectX.md)