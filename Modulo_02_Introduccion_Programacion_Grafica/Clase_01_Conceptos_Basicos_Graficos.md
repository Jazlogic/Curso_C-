# Módulo 02: Introducción a la Programación Gráfica

## Clase 01: Conceptos Básicos de Gráficos por Computadora

### 1. ¿Qué son los Gráficos por Computadora?

Los gráficos por computadora son un campo de la informática que se ocupa de la generación de imágenes visuales sintéticas a partir de modelos de datos. Esto incluye la creación, manipulación y visualización de imágenes y animaciones. Desde videojuegos y películas de animación hasta simulaciones científicas y diseño asistido por computadora (CAD), los gráficos por computadora son omnipresentes en el mundo moderno.

### 2. Pipeline Gráfico (Graphics Pipeline)

El pipeline gráfico es una serie de pasos que los datos 3D deben seguir para ser transformados en una imagen 2D que se muestra en la pantalla. Comprender este proceso es fundamental para cualquier programador gráfico.

Los pasos principales incluyen:

*   **Modelado:** Creación de objetos 3D (vértices, aristas, caras).
*   **Transformación de Vértices:** Posicionamiento, rotación y escalado de objetos en el mundo 3D.
*   **Ensamblaje de Primitivas:** Agrupación de vértices en formas geométricas (puntos, líneas, triángulos).
*   **Rasterización:** Conversión de las primitivas geométricas en píxeles en la pantalla.
*   **Fragment Shading:** Cálculo del color final de cada píxel, incluyendo iluminación, texturas, etc.
*   **Pruebas y Mezcla:** Aplicación de pruebas de profundidad, mezcla de colores y otras operaciones finales antes de mostrar la imagen.

### 3. Píxeles y Resolución

*   **Píxel (Picture Element):** Es la unidad más pequeña de una imagen digital. Cada píxel tiene un color y una intensidad determinados.
*   **Resolución:** Se refiere al número de píxeles que componen una imagen o una pantalla. Se expresa comúnmente como ancho x alto (ej. 1920x1080 píxeles).

### 4. Modelos de Color (RGB, RGBA)

*   **RGB (Red, Green, Blue):** Es un modelo de color aditivo donde los colores se crean mezclando diferentes intensidades de luz roja, verde y azul. Cada componente suele representarse con un valor entre 0 y 255 (o 0.0 y 1.0).
*   **RGBA (Red, Green, Blue, Alpha):** Extiende el modelo RGB añadiendo un canal alfa, que representa la opacidad o transparencia del color. Un valor alfa de 0.0 significa completamente transparente, y 1.0 significa completamente opaco.

### 5. Coordenadas y Sistemas de Coordenadas

En gráficos por computadora, se utilizan varios sistemas de coordenadas para definir la posición y orientación de los objetos.

*   **Coordenadas de Objeto/Local:** Relativas al propio objeto. El origen (0,0,0) suele estar en el centro o en un punto de pivote del objeto.
*   **Coordenadas de Mundo:** Un sistema de coordenadas global que define la posición de todos los objetos en la escena.
*   **Coordenadas de Cámara/Vista:** Relativas a la posición y orientación de la cámara (observador).
*   **Coordenadas de Proyección/Clip:** Transformación de las coordenadas 3D a un espacio 2D para la proyección.
*   **Coordenadas de Pantalla/Dispositivo:** Coordenadas finales en píxeles que se utilizan para dibujar en la pantalla.

### 6. Vectores y Matrices (Introducción)

*   **Vectores:** Representan dirección y magnitud. Son fundamentales para describir posiciones, direcciones de luz, normales de superficie, etc.
*   **Matrices:** Se utilizan para realizar transformaciones (traslación, rotación, escalado) de manera eficiente en el espacio 3D. Multiplicar un vector por una matriz permite aplicar estas transformaciones.

### 7. Renderizado

El renderizado es el proceso de generar una imagen a partir de un modelo 3D. Puede ser en tiempo real (para videojuegos) o pre-renderizado (para películas).

*   **Renderizado en Tiempo Real:** Se genera la imagen lo suficientemente rápido como para crear la ilusión de movimiento interactivo (ej. 30-60 fotogramas por segundo).
*   **Renderizado Offline/Pre-renderizado:** Se genera la imagen con mayor calidad y complejidad, pero el proceso puede llevar mucho tiempo (minutos, horas o días por fotograma).

### Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es el propósito principal del pipeline gráfico?
    **Respuesta:** El pipeline gráfico es una secuencia de pasos que transforma datos 3D (modelos) en una imagen 2D que puede ser mostrada en una pantalla, manejando desde la geometría hasta el color final de cada píxel.

2.  **Pregunta:** ¿Qué significa la resolución 1920x1080?
    **Respuesta:** Significa que la imagen o pantalla tiene 1920 píxeles de ancho y 1080 píxeles de alto, lo que resulta en un total de 2,073,600 píxeles.

3.  **Pregunta:** ¿Para qué se utiliza el canal alfa en el modelo de color RGBA?
    **Respuesta:** El canal alfa se utiliza para controlar la opacidad o transparencia de un color. Un valor de 0.0 (o 0) indica total transparencia, mientras que 1.0 (o 255) indica total opacidad.

4.  **Pregunta:** Nombra al menos tres sistemas de coordenadas diferentes utilizados en gráficos por computadora.
    **Respuesta:** Coordenadas de Objeto/Local, Coordenadas de Mundo, Coordenadas de Cámara/Vista, Coordenadas de Proyección/Clip, Coordenadas de Pantalla/Dispositivo.

5.  **Pregunta:** ¿Cuál es la diferencia fundamental entre renderizado en tiempo real y renderizado offline?
    **Respuesta:** El renderizado en tiempo real se enfoca en la velocidad para generar imágenes interactivas (ej. videojuegos), sacrificando a veces la calidad. El renderizado offline prioriza la máxima calidad y complejidad visual, sin preocuparse por el tiempo de generación (ej. películas de animación).

### Ejercicios

1.  **Ejercicio 1:** Investiga y describe brevemente la historia de los gráficos por computadora, mencionando al menos tres hitos importantes.

2.  **Ejercicio 2:** Explica con tus propias palabras cada una de las etapas principales del pipeline gráfico (modelado, transformación de vértices, ensamblaje de primitivas, rasterización, fragment shading, pruebas y mezcla).

3.  **Ejercicio 3:** Calcula el número total de píxeles para una pantalla con una resolución de 2560x1440. Si cada píxel usa 4 bytes (RGBA), ¿cuánta memoria (en MB) se necesitaría para almacenar una imagen sin comprimir de esa resolución?

4.  **Ejercicio 4:** Dado un color RGB (255, 0, 0) y un color RGB (0, 255, 0), ¿qué color resultaría de mezclarlos aditivamente en partes iguales? (Piensa en cómo se combinan los componentes).

5.  **Ejercicio 5:** Dibuja un diagrama simple que muestre la relación entre los sistemas de coordenadas de objeto, mundo y cámara. Indica cómo un objeto se movería de un sistema a otro.

6.  **Ejercicio 6:** Investiga qué es un "frame buffer" en gráficos por computadora y cuál es su función principal.

7.  **Ejercicio 7:** Explica por qué los triángulos son la primitiva geométrica más común utilizada en gráficos 3D.

8.  **Ejercicio 8:** Busca un ejemplo de un videojuego o una película de animación y describe cómo crees que se utilizaron los gráficos por computadora en su desarrollo, mencionando al menos dos conceptos aprendidos en esta clase.

9.  **Ejercicio 9:** ¿Qué es el "aliasing" en gráficos por computadora y cómo se manifiesta visualmente? Investiga una técnica común para reducirlo.

10. **Ejercicio 10:** (Desafío) Investiga qué es un "shader" en el contexto de gráficos por computadora y cómo se relaciona con el "Fragment Shading" que vimos en el pipeline gráfico. ¿Qué tipos de shaders existen?

---

### Navegación

*   [Anterior: Clase 06 - Gestión de Memoria](..\Modulo_01_Fundamentos_C++\Clase_06_Gestion_Memoria.md)
*   [Siguiente: Clase 02 - Configuración del Entorno de Desarrollo Gráfico](Clase_02_Configuracion_Entorno_Grafico.md)