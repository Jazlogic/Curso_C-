# Módulo 03: Gráficos 3D y Transformaciones

## Clase 03: Proyecciones (Ortográfica y Perspectiva)

### 1. Introducción a las Proyecciones

Las proyecciones son técnicas utilizadas para representar objetos 3D en una superficie 2D, como una pantalla. Existen dos tipos principales de proyecciones en gráficos por computadora:

- **Proyección Ortográfica:** Mantiene el paralelismo de las líneas, sin tener en cuenta la profundidad. Es útil para aplicaciones como CAD o planos arquitectónicos.
- **Proyección Perspectiva:** Simula cómo el ojo humano percibe la profundidad, haciendo que los objetos más lejanos aparezcan más pequeños. Es esencial para gráficos realistas.

### 2. Proyección Ortográfica

La proyección ortográfica "aplana" los objetos en un espacio 3D sin distorsionar sus proporciones. Se define mediante un volumen de vista (view volume) en forma de caja rectangular. La matriz de proyección ortográfica se calcula como:

```
[ 2/(r-l)   0         0       -(r+l)/(r-l) ]
[ 0         2/(t-b)    0       -(t+b)/(t-b) ]
[ 0         0         -2/(f-n) -(f+n)/(f-n) ]
[ 0         0         0        1            ]
```
Donde:
- `l, r`: Límites izquierdo y derecho del volumen de vista.
- `b, t`: Límites inferior y superior.
- `n, f`: Planos cercano y lejano (near, far).

### 3. Proyección Perspectiva

La proyección perspectiva simula la percepción humana de la profundidad. La matriz de proyección perspectiva se calcula como:

```
[ (2n)/(r-l)   0          (r+l)/(r-l)     0         ]
[ 0            (2n)/(t-b)  (t+b)/(t-b)     0         ]
[ 0            0          -(f+n)/(f-n)    -(2fn)/(f-n) ]
[ 0            0          -1              0         ]
```

Alternativamente, en OpenGL, se usa `glFrustum` o `gluPerspective` para simplificar la configuración.

### 4. Implementación en OpenGL

#### a) Proyección Ortográfica
```cpp
glMatrixMode(GL_PROJECTION);
glLoadIdentity();
glOrtho(left, right, bottom, top, near, far); // Define el volumen de vista ortográfico
```

#### b) Proyección Perspectiva
```cpp
glMatrixMode(GL_PROJECTION);
glLoadIdentity();
gluPerspective(fovy, aspect, near, far); // fovy: ángulo de visión vertical, aspect: relación de aspecto
```

### 5. Comparación entre Proyecciones

| Característica          | Ortográfica                          | Perspectiva                          |
|-------------------------|-------------------------------------|-------------------------------------|
| Paralelismo             | Conservado                          | Distorsionado (convergencia)        |
| Uso típico              | CAD, planos                         | Videojuegos, simulaciones          |
| Sensación de profundidad| No                                  | Sí                                   |

### 6. Preguntas y Respuestas

1. **Pregunta:** ¿Por qué la proyección perspectiva es más común en videojuegos?
   **Respuesta:** Porque simula la percepción humana de la profundidad, creando una experiencia más inmersiva y realista.

2. **Pregunta:** ¿Qué parámetros definen el volumen de vista en una proyección ortográfica?
   **Respuesta:** Los límites izquierdo (`l`), derecho (`r`), inferior (`b`), superior (`t`), cercano (`n`) y lejano (`f`).

3. **Pregunta:** ¿Cómo afecta el ángulo de visión (`fovy`) en la proyección perspectiva?
   **Respuesta:** Un ángulo mayor amplía el campo de visión (efecto "ojo de pez"), mientras que uno menor lo reduce (efecto "zoom").

### 7. Ejercicios

1. **Ejercicio 1:** Implementa una proyección ortográfica y dibuja un cubo. Observa cómo no hay distorsión por profundidad.
2. **Ejercicio 2:** Cambia a una proyección perspectiva y compara los resultados.
3. **Ejercicio 3:** Experimenta con diferentes valores de `fovy` y `aspect` en `gluPerspective`.
4. **Ejercicio 4:** Crea una escena simple con objetos a diferentes distancias y observa cómo se comportan en ambas proyecciones.
5. **Ejercicio 5:** (Desafío) Implementa una cámara que pueda alternar entre proyecciones ortográfica y perspectiva.

---

### Navegación

*   [Anterior: Clase 02 - Matrices y Transformaciones 3D](Clase_02_Matrices_Transformaciones_3D.md)
*   [Siguiente: Clase 04 - Modelos 3D Básicos](Clase_04_Modelos_3D_Basicos.md)