# Clase 02: Desarrollo con Motores de RV/RA (Unity/Unreal)

## 1. Introducción a Unity y Unreal Engine

Unity y Unreal Engine son los dos motores más utilizados para el desarrollo de aplicaciones de Realidad Virtual (RV) y Realidad Aumentada (RA). Ambos ofrecen herramientas poderosas para crear experiencias inmersivas, pero tienen diferencias clave:

- **Unity:**
  - Ideal para proyectos multiplataforma.
  - Curva de aprendizaje más suave.
  - Amplia comunidad y recursos.
- **Unreal Engine:**
  - Gráficos de alta calidad.
  - Potente para proyectos AAA.
  - Uso de Blueprints para programación visual.

## 2. Configuración del Entorno

### Unity:
1. **Descarga e Instalación:**
   - Descarga Unity Hub desde [unity.com](https://unity.com/).
   - Instala la versión más reciente de Unity con los módulos de RV/RA.
2. **Configuración de Proyecto:**
   - Crea un nuevo proyecto 3D.
   - Instala los paquetes necesarios (XR Plugin Management, AR Foundation).

### Unreal Engine:
1. **Descarga e Instalación:**
   - Descarga el Epic Games Launcher desde [unrealengine.com](https://www.unrealengine.com/).
   - Instala la versión más reciente de Unreal Engine.
2. **Configuración de Proyecto:**
   - Crea un nuevo proyecto "Blank" o "VR Template".
   - Configura los plugins de RV/RA en "Edit > Plugins".

## 3. Primeros Pasos en Unity

### Crear una Escena Básica de RV:
1. **Importar Assets:**
   - Añade modelos 3D y texturas a tu proyecto.
2. **Configurar Cámara VR:**
   - Agrega el componente "XR Origin" a la cámara principal.
3. **Interacción Básica:**
   - Usa el paquete "XR Interaction Toolkit" para añadir controles de mano.

```csharp
// Ejemplo de script en C# para interacción básica en Unity
using UnityEngine;
using UnityEngine.XR.Interaction.Toolkit;

public class GrabObject : XRGrabInteractable
{
    protected override void OnSelectEntered(XRBaseInteractor interactor)
    {
        base.OnSelectEntered(interactor);
        Debug.Log("Objeto agarrado!");
    }
}
```

### Crear una Escena Básica de RA:
1. **Configurar AR Session:**
   - Agrega un "AR Session" y "AR Session Origin" a la escena.
2. **Detección de Planos:**
   - Usa "AR Plane Manager" para detectar superficies planas.
3. **Colocar Objetos Virtuales:**
   - Usa "AR Anchor" para anclar objetos al mundo real.

## 4. Primeros Pasos en Unreal Engine

### Crear una Escena Básica de RV:
1. **Configurar VR Pawn:**
   - Crea un Blueprint de "Pawn" con componentes de movimiento VR.
2. **Interacción Básica:**
   - Usa "Motion Controller" y "Grab Component" para interactuar con objetos.

```cpp
// Ejemplo de Blueprint en Unreal para interacción básica
// (Usando nodos de "Grab" y "Release" en el Blueprint)
```

### Crear una Escena Básica de RA:
1. **Configurar AR Session:**
   - Usa el plugin "ARCore" o "ARKit" dependiendo de la plataforma.
2. **Detección de Planos:**
   - Añade un "AR Plane Component" para detectar superficies.
3. **Colocar Objetos Virtuales:**
   - Usa "AR Pin" para anclar objetos al mundo real.

## 5. Comparación entre Unity y Unreal

| Característica          | Unity                            | Unreal Engine                    |
|--------------------------|----------------------------------|----------------------------------|
| **Lenguaje de Scripting** | C#                               | Blueprints / C++                |
| **Gráficos**             | Bueno (requiere ajustes)         | Excelente (out-of-the-box)       |
| **Rendimiento**         | Optimizado para móviles          | Ideal para PC/Consolas           |
| **Comunidad**           | Amplia y diversa                 | Enfocada en juegos AAA           |

## 6. Preguntas y Respuestas (Q&A)

1. **¿Cuál es mejor para principiantes, Unity o Unreal?**
   - **Respuesta:** Unity es más accesible debido a su curva de aprendizaje más suave y documentación extensa.

2. **¿Puedo desarrollar para Oculus Quest con Unreal Engine?**
   - **Respuesta:** Sí, Unreal Engine soporta Oculus Quest, pero requiere más configuración que Unity.

3. **¿Qué motor es mejor para aplicaciones de RA en móviles?**
   - **Respuesta:** Unity es más popular para RA en móviles debido a su soporte integrado para ARCore y ARKit.

## 7. Ejercicios

1. **Ejercicio Básico:** Crea una escena simple en Unity o Unreal donde un objeto siga el movimiento del controlador VR.
2. **Ejercicio Intermedio:** Desarrolla una aplicación de RA que coloque un objeto virtual en una superficie plana detectada.
3. **Ejercicio Avanzado:** Compara el rendimiento de una misma escena en Unity y Unreal Engine.

## 8. Navegación

- [Volver al README.md](../../README.md)
- [Módulo 10: Realidad Virtual y Aumentada](../Modulo_10_Realidad_Virtual_Aumentada/README.md)
- [Clase 01: Introducción a la Realidad Virtual y Aumentada](Clase_01_Introduccion_Realidad_Virtual_Aumentada.md)