# Módulo 06: Interacción y Animación

## Clase 02: Animación de Objetos

### Introducción

La animación es un componente esencial en la programación gráfica, dando vida a los objetos estáticos y creando experiencias visuales dinámicas. En esta clase, exploraremos los principios fundamentales de la animación de objetos en 3D, desde las transformaciones básicas hasta técnicas más avanzadas.

### 1. Principios Básicos de Animación

La animación se basa en la rápida sucesión de imágenes (frames) que muestran pequeños cambios en la posición, rotación, escala o forma de un objeto, creando la ilusión de movimiento.

#### 1.1. Interpolación

La interpolación es clave para suavizar las transiciones entre diferentes estados de un objeto. Las técnicas comunes incluyen:

*   **Interpolación Lineal (Lerp):** Transición directa entre dos valores.
*   **Interpolación Cúbica (Splines):** Transiciones más suaves y naturales, a menudo usando curvas de Bézier o Catmull-Rom.

#### 1.2. Keyframes

Los keyframes son puntos específicos en el tiempo donde se define el estado de un objeto (posición, rotación, escala). El motor de animación interpola entre estos keyframes para generar los frames intermedios.

### 2. Tipos de Animación

#### 2.1. Animación Basada en Transformaciones

La forma más común de animación, donde se modifican las matrices de transformación (traslación, rotación, escala) de los objetos a lo largo del tiempo.

**Ejemplo (Pseudocódigo):**

```cpp
// En el bucle de renderizado
float time = glfwGetTime();
float rotationAngle = sin(time) * 45.0f; // Rotación oscilante

glm::mat4 model = glm::mat4(1.0f);
model = glm::translate(model, glm::vec3(0.0f, sin(time), 0.0f)); // Traslación vertical
model = glm::rotate(model, glm::radians(rotationAngle), glm::vec3(0.0f, 1.0f, 0.0f)); // Rotación en Y
// ... pasar 'model' al shader
```

#### 2.2. Animación de Esqueletos (Skeletal Animation)

Utilizada para animar personajes complejos. Un esqueleto (jerarquía de huesos) controla la deformación de una malla 3D. Cada vértice de la malla está "pesado" a uno o más huesos, y la animación se logra moviendo y rotando los huesos.

#### 2.3. Animación de Vértices (Vertex Animation)

Cada vértice de un modelo se anima individualmente. Es menos común para animaciones complejas debido a la gran cantidad de datos, pero útil para efectos específicos como deformaciones de líquidos o explosiones.

### 3. Implementación en OpenGL con C++

Para implementar animación, se requiere:

1.  **Gestión del tiempo:** Calcular el `deltaTime` entre frames para asegurar que la animación sea fluida e independiente de la velocidad de fotogramas.
2.  **Matrices de transformación:** Actualizar las matrices de modelo de los objetos en cada frame.
3.  **Shaders:** Los shaders reciben las matrices de transformación actualizadas para renderizar los objetos en su estado animado.

**Pasos clave:**

1.  **Definir el estado inicial y final** de la animación (keyframes).
2.  **Calcular el progreso de la animación** en función del tiempo.
3.  **Interpolar las transformaciones** (posición, rotación, escala) entre los keyframes.
4.  **Aplicar las transformaciones** al modelo antes de enviarlo al shader.

### Preguntas y Respuestas

1.  **¿Qué es `deltaTime` y por qué es importante en la animación?**
    *   `deltaTime` es el tiempo transcurrido entre el frame actual y el anterior. Es crucial para hacer que la animación sea independiente de la velocidad de fotogramas, asegurando que los objetos se muevan a la misma velocidad en cualquier máquina.
2.  **¿Cómo se manejan múltiples animaciones en un mismo objeto?**
    *   Se pueden usar capas de animación o blending (mezcla) entre diferentes animaciones, por ejemplo, para combinar una animación de caminar con una de disparar.
3.  **¿Cuál es la diferencia entre animación cinemática directa e inversa?**
    *   **Cinemática Directa (FK):** Se calculan las posiciones de los huesos hijos a partir de las transformaciones de los huesos padres. **Cinemática Inversa (IK):** Se calcula la pose de un esqueleto para que un hueso específico (por ejemplo, la mano) alcance una posición deseada.

### Ejercicios

1.  Anima un cubo para que se mueva de un lado a otro de la pantalla de forma continua.
2.  Haz que una esfera rote sobre su propio eje Y de forma constante.
3.  Implementa una animación de escala para un objeto, haciéndolo crecer y encogerse repetidamente.
4.  Combina las animaciones de traslación y rotación en un solo objeto.
5.  Crea una animación de "rebote" para un objeto, donde se mueva hacia arriba y hacia abajo, simulando la gravedad.
6.  Implementa un sistema de keyframes simple para la posición de un objeto, donde el objeto se mueva entre 3 puntos definidos en un ciclo.
7.  Añade un control de velocidad a la animación del ejercicio 1, permitiendo al usuario acelerar o ralentizar el movimiento con las teclas '+' y '-'.
8.  Crea una animación donde un objeto siga una trayectoria circular.
9.  Implementa una animación de rotación en 3 ejes (X, Y, Z) simultáneamente.
10. Haz que un objeto "mire" (apunte su frente) hacia la posición del ratón en la pantalla (proyectado en el plano del juego).

### Navegación

*   [Volver al Módulo 06](../Modulo_06_Interaccion_Animacion/README.md) (Este enlace se actualizará cuando se cree el README del módulo)
*   [Clase Anterior: Entrada del Usuario (Teclado, Ratón)](Clase_01_Entrada_Usuario.md)
*   [Siguiente Clase: Detección de Colisiones](Clase_03_Deteccion_Colisiones.md)