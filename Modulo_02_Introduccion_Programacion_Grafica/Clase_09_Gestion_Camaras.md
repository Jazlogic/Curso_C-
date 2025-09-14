# Módulo 02: Introducción a la Programación Gráfica

## Clase 09: Gestión de Cámaras

### 1. El Concepto de Cámara en Gráficos 3D

En gráficos 3D, no existe una "cámara" física como tal. En su lugar, simulamos la perspectiva de un observador manipulando la **matriz de vista (view matrix)**. Esta matriz transforma las coordenadas del mundo a las coordenadas de la cámara, es decir, mueve y rota la escena de tal manera que parece que la cámara se mueve y rota.

La matriz de vista es esencialmente la inversa de la matriz de transformación del objeto de la cámara. Si queremos mover la cámara hacia atrás, movemos toda la escena hacia adelante.

### 2. La Matriz de Vista (View Matrix)

La matriz de vista se construye típicamente usando tres vectores clave:

*   **Posición de la Cámara (Camera Position):** El punto en el espacio del mundo donde se encuentra la cámara.
*   **Punto de Interés (Look-at Point):** El punto en el espacio del mundo hacia donde está mirando la cámara.
*   **Vector "Arriba" (Up Vector):** Un vector que indica la dirección "hacia arriba" de la cámara (generalmente `(0, 1, 0)` en el espacio del mundo).

Con estos tres vectores, podemos construir la matriz de vista utilizando la función `glm::lookAt()` de GLM:

```cpp
glm::mat4 view;
view = glm::lookAt(cameraPos, cameraPos + cameraFront, cameraUp);
```

Donde:
*   `cameraPos`: La posición actual de la cámara.
*   `cameraFront`: Un vector que apunta desde la posición de la cámara hacia el frente (la dirección en la que mira la cámara).
*   `cameraUp`: El vector "arriba" de la cámara.

### 3. Movimiento de la Cámara

Para mover la cámara, necesitamos actualizar su posición (`cameraPos`) y, en consecuencia, el vector `cameraFront` y `cameraUp` si la cámara también rota. El movimiento básico de la cámara se puede implementar de varias maneras:

#### a. Movimiento de Vuelo (Fly Camera)

En una cámara de vuelo, el movimiento se basa en la dirección actual de la cámara. Podemos movernos hacia adelante/atrás, hacia la izquierda/derecha (strafe) y hacia arriba/abajo.

*   **Adelante/Atrás:** `cameraPos += cameraSpeed * cameraFront;` o `cameraPos -= cameraSpeed * cameraFront;`
*   **Izquierda/Derecha (Strafe):** `cameraPos += cameraSpeed * glm::normalize(glm::cross(cameraFront, cameraUp));` o `cameraPos -= cameraSpeed * glm::normalize(glm::cross(cameraFront, cameraUp));`
*   **Arriba/Abajo:** `cameraPos += cameraSpeed * cameraUp;` o `cameraPos -= cameraSpeed * cameraUp;`

#### b. Movimiento de Órbita (Orbit Camera)

Una cámara de órbita gira alrededor de un punto de interés fijo. Esto se logra generalmente usando coordenadas esféricas para calcular la posición de la cámara.

### 4. Rotación de la Cámara (Look-around)

La rotación de la cámara se logra actualizando el vector `cameraFront` basándose en los movimientos del ratón (o joystick). Esto implica calcular los ángulos de **yaw (guiñada)** y **pitch (cabeceo)**.

*   **Yaw:** Rotación alrededor del eje Y (horizontal).
*   **Pitch:** Rotación alrededor del eje X (vertical).

```cpp
// Pseudocódigo para rotación de cámara con el ratón
float xoffset = xpos - lastX;
float yoffset = lastY - ypos; // Invertido para que mover el ratón hacia arriba baje el pitch
lastX = xpos;
lastY = ypos;

float sensitivity = 0.1f;
xoffset *= sensitivity;
yoffset *= sensitivity;

yaw   += xoffset;
pitch += yoffset;

// Restringir el pitch para evitar voltear la cámara
if (pitch > 89.0f)
    pitch = 89.0f;
if (pitch < -89.0f)
    pitch = -89.0f;

glm::vec3 front;
front.x = cos(glm::radians(yaw)) * cos(glm::radians(pitch));
front.y = sin(glm::radians(pitch));
front.z = sin(glm::radians(yaw)) * cos(glm::radians(pitch));
cameraFront = glm::normalize(front);
```

### 5. Zoom (Field of View - FOV)

El zoom se controla ajustando el **campo de visión (Field of View - FOV)** de la matriz de proyección. Un FOV más pequeño produce un efecto de zoom, mientras que un FOV más grande crea un efecto de "ojo de pez".

```cpp
// En el callback de scroll del ratón
void scroll_callback(GLFWwindow* window, double xoffset, double yoffset)
{
    if (fov >= 1.0f && fov <= 45.0f)
        fov -= yoffset;
    if (fov <= 1.0f)
        fov = 1.0f;
    if (fov >= 45.0f)
        fov = 45.0f;
}

// Al crear la matriz de proyección
glm::mat4 projection = glm::perspective(glm::radians(fov), (float)SCR_WIDTH / (float)SCR_HEIGHT, 0.1f, 100.0f);
```

### 6. Clase de Cámara (Camera Class)

Para una mejor organización y reutilización, es común encapsular toda la lógica de la cámara en una clase. Esta clase contendría:

*   Variables de estado: `cameraPos`, `cameraFront`, `cameraUp`, `cameraRight`, `WorldUp`, `Yaw`, `Pitch`, `MovementSpeed`, `MouseSensitivity`, `Zoom (FOV)`.
*   Métodos para procesar la entrada del teclado (`processKeyboard`) y del ratón (`processMouseMovement`, `processMouseScroll`).
*   Un método para obtener la matriz de vista (`getViewMatrix`).

```cpp
// Ejemplo de estructura de una clase Camera
class Camera {
public:
    // Atributos de la cámara
    glm::vec3 Position;
    glm::vec3 Front;
    glm::vec3 Up;
    glm::vec3 Right;
    glm::vec3 WorldUp;
    // Ángulos Euler
    float Yaw;
    float Pitch;
    // Opciones de la cámara
    float MovementSpeed;
    float MouseSensitivity;
    float Zoom;

    Camera(glm::vec3 position = glm::vec3(0.0f, 0.0f, 0.0f), glm::vec3 up = glm::vec3(0.0f, 1.0f, 0.0f), float yaw = YAW, float pitch = PITCH)
        : Front(glm::vec3(0.0f, 0.0f, -1.0f)), MovementSpeed(SPEED), MouseSensitivity(SENSITIVITY), Zoom(ZOOM)
    {
        Position = position;
        WorldUp = up;
        Yaw = yaw;
        Pitch = pitch;
        updateCameraVectors();
    }

    glm::mat4 GetViewMatrix()
    {
        return glm::lookAt(Position, Position + Front, Up);
    }

    void ProcessKeyboard(Camera_Movement direction, float deltaTime)
    {
        float velocity = MovementSpeed * deltaTime;
        if (direction == FORWARD)
            Position += Front * velocity;
        if (direction == BACKWARD)
            Position -= Front * velocity;
        if (direction == LEFT)
            Position -= Right * velocity;
        if (direction == RIGHT)
            Position += Right * velocity;
    }

    void ProcessMouseMovement(float xoffset, float yoffset, GLboolean constrainPitch = true)
    {
        xoffset *= MouseSensitivity;
        yoffset *= MouseSensitivity;

        Yaw   += xoffset;
        Pitch += yoffset;

        if (constrainPitch)
        {
            if (Pitch > 89.0f)
                Pitch = 89.0f;
            if (Pitch < -89.0f)
                Pitch = -89.0f;
        }

        updateCameraVectors();
    }

    void ProcessMouseScroll(float yoffset)
    {
        Zoom -= (float)yoffset;
        if (Zoom < 1.0f)
            Zoom = 1.0f;
        if (Zoom > 45.0f)
            Zoom = 45.0f;
    }

private:
    void updateCameraVectors()
    {
        // Calculate the new Front vector
        glm::vec3 front;
        front.x = cos(glm::radians(Yaw)) * cos(glm::radians(Pitch));
        front.y = sin(glm::radians(Pitch));
        front.z = sin(glm::radians(Yaw)) * cos(glm::radians(Pitch));
        Front = glm::normalize(front);
        // Also re-calculate the Right and Up vector
        Right = glm::normalize(glm::cross(Front, WorldUp));  // Normalize the vectors, because their length gets closer to 0 the more you look up or down which results in slower movement.
        Up    = glm::normalize(glm::cross(Right, Front));
    }
};
```

### Preguntas y Respuestas

1.  **Pregunta:** ¿Qué es la matriz de vista y cómo se relaciona con la cámara en gráficos 3D?
    **Respuesta:** La matriz de vista es una transformación que mueve y rota la escena para simular la perspectiva de un observador. No hay una cámara física, sino que se manipula la escena para que parezca que la cámara se mueve.

2.  **Pregunta:** ¿Cuáles son los tres vectores principales que se utilizan para construir la matriz de vista con `glm::lookAt()`?
    **Respuesta:** La posición de la cámara (`cameraPos`), el punto de interés (`look-at point` o `cameraPos + cameraFront`) y el vector "arriba" (`cameraUp`).

3.  **Pregunta:** Explica cómo se implementa el movimiento de "strafe" (desplazamiento lateral) en una cámara de vuelo.
    **Respuesta:** El movimiento de strafe se implementa moviendo la cámara a lo largo de su vector "derecha" (`cameraRight`), que se calcula como el producto cruzado normalizado del vector `cameraFront` y `cameraUp`.

4.  **Pregunta:** ¿Qué son los ángulos de yaw y pitch y cómo se utilizan para la rotación de la cámara?
    **Respuesta:** Yaw es la rotación horizontal (alrededor del eje Y) y Pitch es la rotación vertical (alrededor del eje X). Se actualizan en función del movimiento del ratón para calcular un nuevo vector `cameraFront`.

5.  **Pregunta:** ¿Cómo se controla el zoom de la cámara en gráficos 3D?
    **Respuesta:** El zoom se controla ajustando el campo de visión (FOV) de la matriz de proyección. Un FOV más pequeño produce un efecto de zoom, y un FOV más grande un efecto de "ojo de pez".

### Ejercicios

1.  **Ejercicio 1:** Crea una clase `Camera` básica que contenga la posición, el frente y el vector "arriba" de la cámara. Implementa un método `GetViewMatrix()` que devuelva la matriz de vista usando `glm::lookAt()`.

2.  **Ejercicio 2:** Integra tu clase `Camera` en tu programa principal. Pasa la matriz de vista al shader como un `uniform`.

3.  **Ejercicio 3:** Implementa el movimiento de la cámara con el teclado (adelante, atrás, izquierda, derecha) utilizando la clase `Camera`. Asegúrate de manejar el `deltaTime` para un movimiento suave e independiente de la velocidad de fotogramas.

4.  **Ejercicio 4:** Implementa la rotación de la cámara con el ratón. Necesitarás un callback para el movimiento del ratón y actualizar los ángulos de yaw y pitch de la cámara.

5.  **Ejercicio 5:** Añade la funcionalidad de zoom a tu cámara utilizando el scroll del ratón, ajustando el FOV de la matriz de proyección.

6.  **Ejercicio 6:** (Desafío) Implementa una cámara de órbita que gire alrededor de un punto central. Esto implicará calcular la posición de la cámara usando coordenadas esféricas.

7.  **Ejercicio 7:** (Desafío) Añade la capacidad de "volar" hacia arriba y hacia abajo a tu cámara de vuelo, utilizando el vector `cameraUp`.

8.  **Ejercicio 8:** (Desafío) Implementa un sistema de colisión simple para la cámara, evitando que atraviese objetos en la escena.

9.  **Ejercicio 9:** (Desafío) Investiga y aplica técnicas de "frustum culling" para optimizar el renderizado, basándose en la cámara.

10. **Ejercicio 10:** (Desafío) Crea una interfaz de usuario simple (por ejemplo, con ImGui) para controlar los parámetros de la cámara (velocidad de movimiento, sensibilidad del ratón, FOV) en tiempo de ejecución.

---

### Navegación

*   [Anterior: Clase 08 - Iluminación Básica](Clase_08_Iluminacion_Basica.md)
*   [Siguiente: Clase 10 - Introducción a la Carga de Modelos 3D](Clase_10_Introduccion_Carga_Modelos_3D.md)