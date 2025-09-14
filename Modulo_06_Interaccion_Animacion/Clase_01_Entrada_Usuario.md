# Módulo 06: Interacción y Animación

## Clase 01: Entrada del Usuario (Teclado, Ratón)

### Introducción

En esta clase, exploraremos cómo manejar la entrada del usuario, específicamente a través del teclado y el ratón, en aplicaciones gráficas. La interacción del usuario es fundamental para cualquier aplicación interactiva, permitiendo al usuario controlar la cámara, mover objetos, activar acciones y mucho más.

### 1. Entrada del Teclado

#### 1.1. Detección de Teclas

La mayoría de las bibliotecas gráficas (como GLFW para OpenGL) proporcionan mecanismos para detectar el estado de las teclas (presionada, liberada, mantenida). Esto se suele hacer a través de callbacks o consultando el estado de las teclas en cada frame.

**Ejemplo (Pseudocódigo GLFW):**

```cpp
void key_callback(GLFWwindow* window, int key, int scancode, int action, int mods)
{
    if (key == GLFW_KEY_ESCAPE && action == GLFW_PRESS)
        glfwSetWindowShouldClose(window, true);
}

// En el bucle de renderizado
void processInput(GLFWwindow *window)
{
    if (glfwGetKey(window, GLFW_KEY_W) == GLFW_PRESS)
        // Mover cámara hacia adelante
        ;
}
```

#### 1.2. Eventos de Teclado

Algunas bibliotecas también manejan eventos de teclado, que se disparan cuando una tecla es presionada o liberada. Esto es útil para acciones que deben ocurrir una sola vez por pulsación.

### 2. Entrada del Ratón

#### 2.1. Posición del Ratón

Obtener la posición actual del cursor del ratón es crucial para la interacción. Esto se utiliza para rotar la cámara, seleccionar objetos, etc.

**Ejemplo (Pseudocódigo GLFW):**

```cpp
void mouse_callback(GLFWwindow* window, double xpos, double ypos)
{
    // Calcular desplazamiento del ratón para rotación de cámara
    ;
}
```

#### 2.2. Botones del Ratón

Al igual que con el teclado, se puede detectar el estado de los botones del ratón (izquierdo, derecho, central).

**Ejemplo (Pseudocódigo GLFW):**

```cpp
void mouse_button_callback(GLFWwindow* window, int button, int action, int mods)
{
    if (button == GLFW_MOUSE_BUTTON_LEFT && action == GLFW_PRESS)
        // Realizar acción de clic izquierdo
        ;
}
```

#### 2.3. Scroll Wheel

La rueda de desplazamiento del ratón se utiliza comúnmente para hacer zoom o ajustar parámetros.

**Ejemplo (Pseudocódigo GLFW):**

```cpp
void scroll_callback(GLFWwindow* window, double xoffset, double yoffset)
{
    // Ajustar zoom de cámara
    ;
}
```

### 3. Implementación en OpenGL con C++ y GLFW

Para una implementación práctica, se suele configurar callbacks para los eventos de teclado y ratón, y luego procesar la entrada en el bucle principal del juego o aplicación.

**Pasos clave:**

1.  **Inicializar GLFW y crear una ventana.**
2.  **Registrar funciones de callback** para teclado, ratón (posición, botones, scroll).
3.  **Implementar la lógica de procesamiento de entrada** dentro de estas funciones o en el bucle principal.
4.  **Considerar la sensibilidad del ratón** y la normalización de las coordenadas.

### Preguntas y Respuestas

1.  **¿Cuál es la diferencia entre `glfwGetKey` y un callback de teclado?**
    *   `glfwGetKey` consulta el estado actual de una tecla, útil para acciones continuas (mover). Un callback se dispara solo cuando el estado de la tecla cambia (presionar/soltar), útil para acciones puntuales.
2.  **¿Cómo se evita que el ratón se salga de la ventana?**
    *   Se puede "capturar" el cursor del ratón usando `glfwSetInputMode(window, GLFW_CURSOR, GLFW_CURSOR_DISABLED);`.
3.  **¿Cómo se maneja la delta de movimiento del ratón para la cámara?**
    *   Se guarda la última posición del ratón y se calcula la diferencia con la posición actual. Esta diferencia (`deltaX`, `deltaY`) se usa para rotar la cámara.

### Ejercicios

1.  Implementa un sistema de cámara en primera persona que se mueva con las teclas W, A, S, D y rote con el ratón.
2.  Añade la funcionalidad de zoom a la cámara usando la rueda del ratón.
3.  Haz que al presionar la tecla 'F', se alterne entre el modo de cursor normal y el modo de cursor capturado/deshabilitado.
4.  Crea un objeto en la escena que cambie de color cuando se haga clic izquierdo sobre él.
5.  Implementa un sistema donde al mantener presionado el botón derecho del ratón, se pueda arrastrar un objeto en la pantalla.
6.  Añade una función para que al presionar 'R', la cámara se reinicie a su posición y orientación inicial.
7.  Detecta la pulsación de la tecla 'Espacio' para hacer "saltar" un objeto (simplemente muévelo hacia arriba y luego hacia abajo).
8.  Crea un menú simple que se active/desactive al presionar la tecla 'M'. Cuando el menú esté activo, el ratón debe ser visible y no capturado.
9.  Implementa un control de velocidad de movimiento de la cámara que se pueda ajustar con las teclas '+' y '-'.
10. Haz que al presionar la tecla 'P', se imprima la posición actual de la cámara y su dirección en la consola.

### Navegación

*   [Volver al Módulo 06](../Modulo_06_Interaccion_Animacion/README.md) (Este enlace se actualizará cuando se cree el README del módulo)
*   [Siguiente Clase: Animación de Objetos](Clase_02_Animacion_Objetos.md)