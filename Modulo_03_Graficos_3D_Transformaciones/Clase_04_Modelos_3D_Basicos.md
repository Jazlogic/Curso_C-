# Módulo 03: Gráficos 3D y Transformaciones

## Clase 04: Modelos 3D Básicos

### 1. Introducción a los Modelos 3D Básicos

En gráficos 3D, los modelos son representaciones matemáticas de objetos tridimensionales. Aunque los modelos complejos suelen importarse de software de modelado 3D, es fundamental entender cómo construir y manipular modelos 3D básicos directamente en código. Esto nos permite comprender los principios subyacentes y crear formas simples para pruebas o prototipos.

### 2. Definición de Vértices y Atributos

Un modelo 3D se define por una colección de vértices. Cada vértice no solo tiene una posición (x, y, z), sino que también puede tener otros atributos que son cruciales para el renderizado:

-   **Posición (Position):** Las coordenadas (x, y, z) del vértice en el espacio local del modelo.
-   **Normal (Normal):** Un vector que indica la dirección de la superficie en ese vértice, esencial para cálculos de iluminación.
-   **Coordenadas de Textura (Texture Coordinates / UVs):** Coordenadas (u, v) que mapean una imagen 2D (textura) a la superficie del modelo.
-   **Color (Color):** Un color asociado directamente al vértice.

Estos atributos se almacenan en arreglos de datos que se envían a la GPU.

### 3. Índices (Element Buffer Objects - EBO/IBO)

Para evitar la duplicación de vértices cuando varias caras comparten los mismos puntos (por ejemplo, en un cubo, cada vértice se comparte por tres caras), se utilizan **índices**. Un Element Buffer Object (EBO) o Index Buffer Object (IBO) almacena una lista de índices que hacen referencia a los vértices en el Vertex Buffer Object (VBO). Esto reduce la cantidad de datos a enviar a la GPU y optimiza el rendimiento.

**Sin índices:**

```
Triángulo 1: V1, V2, V3
Triángulo 2: V1, V3, V4
```
(V1 y V3 se repiten)

**Con índices:**

```
Vertices: V1, V2, V3, V4
Índices: 0, 1, 2, 0, 2, 3
```
(V1 y V3 se referencian por sus índices 0 y 2)

### 4. Creación de Formas Básicas

#### a) Cubo

Un cubo es una de las formas 3D más fundamentales. Se compone de 8 vértices y 6 caras (cada una formada por dos triángulos). Para definir un cubo, necesitaríamos especificar las posiciones de sus 8 vértices y luego los índices que forman sus 12 triángulos (6 caras * 2 triángulos/cara).

#### b) Plano

Un plano simple puede ser representado por dos triángulos que comparten una arista, formando un cuadrado o un rectángulo. Necesitaría 4 vértices y 6 índices.

#### c) Pirámide

Una pirámide de base cuadrada tiene 5 vértices (uno en el ápice y cuatro en la base) y 5 caras (cuatro triangulares y una cuadrada en la base).

### 5. Configuración en OpenGL (VAO, VBO, EBO)

Para renderizar modelos 3D en OpenGL, se utilizan los siguientes objetos:

-   **Vertex Array Object (VAO):** Almacena la configuración de los atributos de vértice y las asociaciones entre VBOs y atributos de shader. Es un "contenedor" para la configuración de renderizado de un objeto.
-   **Vertex Buffer Object (VBO):** Almacena los datos de los vértices (posiciones, normales, UVs, colores) en la memoria de la GPU.
-   **Element Buffer Object (EBO/IBO):** Almacena los índices de los vértices en la memoria de la GPU.

El flujo general para dibujar un modelo es:

1.  Generar y enlazar un VAO.
2.  Generar y enlazar un VBO.
3.  Copiar los datos de los vértices al VBO.
4.  Configurar los punteros de los atributos de vértice (usando `glVertexAttribPointer`).
5.  Generar y enlazar un EBO.
6.  Copiar los datos de los índices al EBO.
7.  Desenlazar el VAO.

Para dibujar, simplemente se enlaza el VAO y se llama a `glDrawElements`.

### 6. Ejemplo de Código (Esquema)

```cpp
// Definición de vértices y índices para un cubo
float vertices[] = { /* ... */ };
unsigned int indices[] = { /* ... */ };

unsigned int VAO, VBO, EBO;
glGenVertexArrays(1, &VAO);
glGenBuffers(1, &VBO);
glGenBuffers(1, &EBO);

glBindVertexArray(VAO);

glBindBuffer(GL_ARRAY_BUFFER, VBO);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);

glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, EBO);
glBufferData(GL_ELEMENT_ARRAY_BUFFER, sizeof(indices), indices, GL_STATIC_DRAW);

// Configuración de atributos de vértice (posición, normal, UVs, etc.)
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 8 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);
// ... otros atributos

glBindVertexArray(0); // Desenlazar VAO

// En el bucle de renderizado:
glBindVertexArray(VAO);
glDrawElements(GL_TRIANGLES, sizeof(indices) / sizeof(unsigned int), GL_UNSIGNED_INT, 0);
glBindVertexArray(0);
```

### 7. Preguntas y Respuestas

1.  **Pregunta:** ¿Cuál es la ventaja principal de usar índices (EBOs) al definir modelos 3D?
    **Respuesta:** Reduce la duplicación de datos de vértices, lo que ahorra memoria en la GPU y mejora el rendimiento al reducir la cantidad de datos a transferir y procesar.

2.  **Pregunta:** ¿Qué es un VAO y por qué es útil?
    **Respuesta:** Un VAO (Vertex Array Object) es un objeto que almacena la configuración de los atributos de vértice y las asociaciones entre VBOs y atributos de shader. Es útil porque permite cambiar rápidamente entre diferentes configuraciones de objetos sin tener que reconfigurar todos los atributos cada vez.

3.  **Pregunta:** Si un cubo tiene 8 vértices, ¿cuántos triángulos se necesitan para representarlo y cuántos índices serían necesarios si cada vértice se define una sola vez?
    **Respuesta:** Un cubo tiene 6 caras, y cada cara se compone de 2 triángulos, por lo que se necesitan 12 triángulos. Si cada vértice se define una sola vez, se necesitarían 36 índices (12 triángulos * 3 vértices/triángulo).

### 8. Ejercicios

1.  **Ejercicio 1:** Define los vértices y los índices para un plano simple (un cuadrado) y renderízalo usando VAO, VBO y EBO.
2.  **Ejercicio 2:** Extiende el ejercicio anterior para dibujar un cubo completo, definiendo todos sus vértices y los índices correctos.
3.  **Ejercicio 3:** Añade atributos de color a los vértices de tu cubo y haz que cada cara tenga un color diferente.
4.  **Ejercicio 4:** Investiga cómo se pueden definir normales para un cubo y añádelas a tus datos de vértice. Modifica tu shader para usar estas normales en un cálculo de iluminación básico.
5.  **Ejercicio 5:** (Desafío) Crea una función o clase `Mesh` que encapsule la creación y el renderizado de modelos 3D básicos (cubo, plano, pirámide).

---

### Navegación

*   [Anterior: Clase 03 - Proyecciones (Ortográfica y Perspectiva)](Clase_03_Proyecciones.md)
*   [Siguiente: Módulo 04 - Iluminación Avanzada y Sombras](Modulo_04_Iluminacion_Avanzada_Sombras.md)