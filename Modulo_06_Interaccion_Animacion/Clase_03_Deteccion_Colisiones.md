# Módulo 06: Interacción y Animación

## Clase 03: Detección de Colisiones

### Introducción

La detección de colisiones es un aspecto fundamental en la programación gráfica interactiva, especialmente en juegos y simulaciones. Permite determinar cuándo dos o más objetos en una escena 3D se intersecan o entran en contacto, lo que es crucial para la física, la interacción del jugador y la lógica del juego. En esta clase, exploraremos los conceptos básicos y las técnicas comunes para implementar la detección de colisiones.

### 1. Conceptos Básicos

#### 1.1. Hit Testing vs. Collision Detection

*   **Hit Testing:** Determinar si un punto (como la posición del ratón) interseca con un objeto. Comúnmente usado para selección de objetos.
*   **Collision Detection:** Determinar si dos objetos 3D se intersecan entre sí. Es más complejo y requiere considerar las formas y volúmenes de los objetos.

#### 1.2. Fases de la Detección de Colisiones

La detección de colisiones a menudo se divide en dos fases:

1.  **Broad Phase (Fase Amplia):** Se identifican rápidamente los pares de objetos que *potencialmente* podrían colisionar. Esto reduce el número de pares a verificar en detalle. Técnicas comunes incluyen: bounding volume hierarchies (BVH), octrees, k-d trees.
2.  **Narrow Phase (Fase Estrecha):** Se realiza una verificación precisa de colisión entre los pares de objetos identificados en la fase amplia. Aquí se utilizan algoritmos más complejos que consideran la geometría exacta de los objetos.

### 2. Volúmenes Delimitadores (Bounding Volumes)

Para la fase amplia y, a veces, para la fase estrecha (en casos simples), se utilizan volúmenes delimitadores que son formas geométricas simples que encierran a los objetos complejos. Son fáciles de probar para la intersección.

#### 2.1. Esferas Delimitadoras (Bounding Spheres)

*   **Ventajas:** Muy simples de implementar y probar para la intersección (distancia entre centros < suma de radios).
*   **Desventajas:** No se ajustan bien a objetos alargados o complejos, lo que puede llevar a muchas falsas colisiones.

#### 2.2. Cajas Delimitadoras Alineadas a los Ejes (Axis-Aligned Bounding Boxes - AABB)

*   **Ventajas:** Relativamente simples de implementar y probar. Se ajustan mejor que las esferas a objetos con forma de caja.
*   **Desventajas:** No rotan con el objeto, lo que significa que una AABB puede ser mucho más grande que el objeto real si este rota significativamente.

#### 2.3. Cajas Delimitadoras Orientadas (Oriented Bounding Boxes - OBB)

*   **Ventajas:** Se ajustan mejor a los objetos que las AABB, ya que pueden rotar con ellos, reduciendo las falsas colisiones.
*   **Desventajas:** Más complejas de implementar y probar para la intersección que las AABB o esferas.

### 3. Algoritmos de Detección de Colisiones (Narrow Phase)

#### 3.1. Separating Axis Theorem (SAT)

*   Un algoritmo potente y versátil para detectar colisiones entre objetos convexos (polígonos 2D, poliedros 3D). Se basa en la idea de que dos objetos convexos no se intersecan si existe un eje sobre el cual sus proyecciones no se superponen.

#### 3.2. GJK (Gilbert-Johnson-Keerthi) Algorithm

*   Un algoritmo eficiente para determinar la distancia mínima entre dos objetos convexos. Si la distancia es cero o negativa, los objetos están colisionando. Es muy utilizado en motores de física.

#### 3.3. Detección de Colisiones Basada en Mallas (Mesh-based Collision Detection)

*   Para objetos no convexos o muy detallados, se puede realizar la detección de colisiones directamente sobre las mallas de triángulos. Esto es computacionalmente costoso y a menudo se combina con volúmenes delimitadores para optimización.

### 4. Implementación en OpenGL con C++

La implementación de la detección de colisiones implica:

1.  **Representar los volúmenes delimitadores** para cada objeto.
2.  **Implementar funciones de prueba de intersección** para los tipos de volúmenes elegidos (ej. `intersects(sphereA, sphereB)`, `intersects(AABB_A, AABB_B)`).
3.  **Integrar la fase amplia y estrecha** en el bucle de actualización del juego.
4.  **Manejar la respuesta a la colisión** (ej. detener el movimiento, rebotar, aplicar daño).

**Consideraciones:**

*   **Colisiones Estáticas vs. Dinámicas:** Objetos que no se mueven vs. objetos en movimiento.
*   **Colisiones Continuas vs. Discretas:** Prevenir que objetos rápidos "atraviesen" otros objetos entre frames.

### Preguntas y Respuestas

1.  **¿Por qué es importante la fase amplia en la detección de colisiones?**
    *   La fase amplia reduce drásticamente el número de pares de objetos que necesitan una verificación de colisión detallada, mejorando significativamente el rendimiento al evitar cálculos costosos para objetos que están lejos entre sí.
2.  **¿Cuándo usar AABB vs. OBB?**
    *   Las AABB son más rápidas de probar y son adecuadas para objetos que no rotan o cuya rotación es insignificante. Las OBB son mejores para objetos que rotan y tienen formas alargadas, ya que se ajustan mejor y reducen las falsas colisiones, aunque son más costosas de calcular.
3.  **¿Qué es un "trigger" en el contexto de detección de colisiones?**
    *   Un trigger es un volumen de colisión que detecta la entrada y salida de otros objetos, pero no impide su movimiento. Se usa para activar eventos (ej. recoger un ítem, entrar en una zona).

### Ejercicios

1.  Implementa la detección de colisiones entre dos esferas delimitadoras. Haz que cambien de color cuando colisionen.
2.  Crea un sistema de detección de colisiones entre una AABB y un punto. Usa el ratón para seleccionar objetos.
3.  Implementa la detección de colisiones entre dos AABB. Haz que un objeto no pueda atravesar al otro.
4.  Extiende el ejercicio 3 para que los objetos reboten al colisionar.
5.  Investiga y describe cómo se podría implementar el Separating Axis Theorem (SAT) para la detección de colisiones entre dos rectángulos 2D.
6.  Crea una escena con varios objetos y utiliza una estructura de datos simple (como una cuadrícula espacial) para la fase amplia de detección de colisiones.
7.  Implementa un "trigger" que, al ser atravesado por el jugador, imprima un mensaje en la consola.
8.  Haz que un objeto se "rompa" (desaparezca) al colisionar con otro objeto con una velocidad mínima.
9.  Investiga cómo se manejan las colisiones entre un rayo y un triángulo (ray-casting) y describe su aplicación en la selección de objetos.
10. Implementa un sistema de detección de colisiones para un juego simple de "Pong", donde la pelota rebota en las paletas y las paredes.

### Navegación

*   [Volver al Módulo 06](../Modulo_06_Interaccion_Animacion/README.md) (Este enlace se actualizará cuando se cree el README del módulo)
*   [Clase Anterior: Animación de Objetos](Clase_02_Animacion_Objetos.md)