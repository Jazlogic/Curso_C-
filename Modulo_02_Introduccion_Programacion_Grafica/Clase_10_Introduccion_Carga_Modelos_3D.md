# Módulo 02: Introducción a la Programación Gráfica

## Clase 10: Introducción a la Carga de Modelos 3D

### 1. ¿Por qué Cargar Modelos 3D?

Hasta ahora, hemos trabajado con geometrías simples como triángulos y cubos definidos directamente en el código. Sin embargo, para crear escenas complejas y realistas, necesitamos importar modelos 3D creados en software de modelado (Blender, Maya, 3ds Max, etc.). Estos modelos suelen contener no solo datos de vértices, sino también normales, coordenadas de textura, materiales, animaciones y más.

### 2. Formatos de Archivo de Modelos 3D

Existen numerosos formatos para almacenar modelos 3D, cada uno con sus propias características. Algunos de los más comunes son:

*   **OBJ (.obj):** Uno de los formatos más simples y ampliamente soportados. Almacena geometría (vértices, normales, UVs) y referencias a archivos de material (.mtl).
*   **FBX (.fbx):** Un formato propietario de Autodesk, muy completo, que soporta geometría, materiales, texturas, animaciones, esqueletos, etc. Es muy utilizado en la industria de los videojuegos y el cine.
*   **glTF (.gltf, .glb):** Un formato moderno, abierto y eficiente, diseñado para la transmisión de modelos 3D en la web y aplicaciones en tiempo real. Se está convirtiendo en un estándar de la industria.
*   **DAE (Collada .dae):** Un formato XML para intercambio de activos 3D.

OpenGL no tiene funciones integradas para cargar estos formatos directamente. Necesitamos bibliotecas externas.

### 3. Bibliotecas para Carga de Modelos 3D

La carga de modelos 3D es una tarea compleja debido a la variedad de formatos y la cantidad de datos que pueden contener. Afortunadamente, existen bibliotecas que simplifican este proceso:

*   **Assimp (Open Asset Import Library):** Una biblioteca muy popular y potente que puede cargar una gran cantidad de formatos de archivo 3D (OBJ, FBX, DAE, glTF, etc.) y los convierte a una estructura de datos genérica que podemos usar en nuestra aplicación. Es multiplataforma y de código abierto.
*   **tinyobjloader:** Una biblioteca más ligera para cargar archivos OBJ.
*   **cgltf:** Una biblioteca ligera para cargar archivos glTF.

En esta clase, nos centraremos en **Assimp** debido a su versatilidad y amplio soporte.

### 4. Estructura de Datos de Assimp

Cuando Assimp carga un modelo, lo organiza en una estructura jerárquica. Los componentes clave son:

*   **`aiScene`:** El objeto raíz que contiene todos los datos del modelo. Puede contener múltiples mallas, materiales, texturas, nodos, etc.
*   **`aiMesh`:** Representa una malla individual dentro del modelo. Contiene vértices, normales, coordenadas de textura, caras (índices), etc.
*   **`aiMaterial`:** Contiene las propiedades del material de una malla (colores, texturas, shininess).
*   **`aiNode`:** Representa la jerarquía de la escena (transformaciones de objetos, relaciones padre-hijo).

### 5. Proceso General de Carga de Modelos con Assimp

El proceso típico para cargar y renderizar un modelo 3D con Assimp es el siguiente:

1.  **Inicializar Assimp:** Crear un objeto `Assimp::Importer`.
2.  **Cargar el archivo:** Usar `importer.ReadFile()` para cargar el modelo. Esto devuelve un puntero a un objeto `aiScene`.
3.  **Procesar la escena:** Recorrer recursivamente los nodos de la escena (`aiNode`) para aplicar transformaciones y encontrar las mallas.
4.  **Procesar mallas:** Para cada `aiMesh`:
    *   Extraer datos de vértices (posiciones, normales, UVs).
    *   Extraer índices de caras.
    *   Extraer información del material (si existe).
    *   Crear VBO, VAO y EBO para la malla y subir los datos a la GPU.
5.  **Procesar materiales:** Para cada `aiMaterial`:
    *   Cargar texturas (difusas, especulares, normales) referenciadas por el material.
6.  **Renderizar:** En el bucle de renderizado, para cada malla:
    *   Activar el shader.
    *   Pasar las matrices de modelo, vista y proyección.
    *   Pasar las propiedades del material y las texturas.
    *   Dibujar la malla usando `glDrawElements()`.

### 6. Ejemplo de Código (Esquema)

```cpp
#include <assimp/Importer.hpp>
#include <assimp/scene.h>
#include <assimp/postprocess.h>

// ... (clase Mesh, clase Model, etc.)

class Model
{
public:
    Model(std::string const &path)
    {
        loadModel(path);
    }
    void Draw(Shader &shader)
    {
        for (unsigned int i = 0; i < meshes.size(); i++)
            meshes[i].Draw(shader);
    }
private:
    // model data
    std::vector<Mesh> meshes;
    std::string directory;
    std::vector<Texture> textures_loaded;

    void loadModel(std::string const &path)
    {
        Assimp::Importer importer;
        const aiScene* scene = importer.ReadFile(path, aiProcess_Triangulate | aiProcess_FlipUVs | aiProcess_GenNormals);

        if(!scene || scene->mFlags & AI_SCENE_FLAGS_INCOMPLETE || !scene->mRootNode)
        {
            std::cout << "ERROR::ASSIMP::" << importer.GetErrorString() << std::endl;
            return;
        }
        directory = path.substr(0, path.find_last_of('/'));

        processNode(scene->mRootNode, scene);
    }

    void processNode(aiNode *node, const aiScene *scene)
    {
        // process all the node's meshes (if any)
        for (unsigned int i = 0; i < node->mNumMeshes; i++)
        {
            aiMesh *mesh = scene->mMeshes[node->mMeshes[i]];
            meshes.push_back(processMesh(mesh, scene));
        }
        // then do the same for its children
        for (unsigned int i = 0; i < node->mNumChildren; i++)
        {
            processNode(node->mChildren[i], scene);
        }
    }

    Mesh processMesh(aiMesh *mesh, const aiScene *scene)
    {
        std::vector<Vertex> vertices;
        std::vector<unsigned int> indices;
        std::vector<Texture> textures;

        // process vertices
        for (unsigned int i = 0; i < mesh->mNumVertices; i++)
        {
            Vertex vertex;
            glm::vec3 vector;
            // positions
            vector.x = mesh->mVertices[i].x;
            vector.y = mesh->mVertices[i].y;
            vector.z = mesh->mVertices[i].z;
            vertex.Position = vector;
            // normals
            if (mesh->HasNormals())
            {
                vector.x = mesh->mNormals[i].x;
                vector.y = mesh->mNormals[i].y;
                vector.z = mesh->mNormals[i].z;
                vertex.Normal = vector;
            }
            // texture coordinates
            if (mesh->mTextureCoords[0]) // does the mesh contain texture coordinates?
            {
                glm::vec2 vec;
                vec.x = mesh->mTextureCoords[0][i].x;
                vec.y = mesh->mTextureCoords[0][i].y;
                vertex.TexCoords = vec;
            }
            else
                vertex.TexCoords = glm::vec2(0.0f, 0.0f);

            vertices.push_back(vertex);
        }
        // process indices
        for (unsigned int i = 0; i < mesh->mNumFaces; i++)
        {
            aiFace face = mesh->mFaces[i];
            for (unsigned int j = 0; j < face.mNumIndices; j++)
                indices.push_back(face.mIndices[j]);
        }
        // process material
        if(mesh->mMaterialIndex >= 0)
        {
            aiMaterial* material = scene->mMaterials[mesh->mMaterialIndex];
            std::vector<Texture> diffuseMaps = loadMaterialTextures(material, aiTextureType_DIFFUSE, "texture_diffuse");
            textures.insert(textures.end(), diffuseMaps.begin(), diffuseMaps.end());
            std::vector<Texture> specularMaps = loadMaterialTextures(material, aiTextureType_SPECULAR, "texture_specular");
            textures.insert(textures.end(), specularMaps.begin(), specularMaps.end());
        }

        return Mesh(vertices, indices, textures);
    }

    std::vector<Texture> loadMaterialTextures(aiMaterial *mat, aiTextureType type, std::string typeName)
    {
        std::vector<Texture> textures;
        for(unsigned int i = 0; i < mat->GetTextureCount(type); i++)
        {
            aiString str;
            mat->GetTexture(type, i, &str);
            bool skip = false;
            for(unsigned int j = 0; j < textures_loaded.size(); j++)
            {
                if(std::strcmp(textures_loaded[j].path.data(), str.C_Str()) == 0)
                {
                    textures.push_back(textures_loaded[j]);
                    skip = true;
                    break;
                }
            }
            if(!skip)
            {
                Texture texture;
                texture.id = TextureFromFile(str.C_Str(), this->directory);
                texture.type = typeName;
                texture.path = str.C_Str();
                textures.push_back(texture);
                textures_loaded.push_back(texture);
            }
        }
        return textures;
    }
};
```

### 7. Post-procesamiento de Assimp

Assimp ofrece varias opciones de post-procesamiento que se pueden aplicar durante la carga del modelo para optimizarlo o prepararlo para el renderizado. Algunas opciones útiles son:

*   `aiProcess_Triangulate`: Convierte todas las caras a triángulos (OpenGL solo renderiza triángulos).
*   `aiProcess_GenNormals`: Genera normales si el modelo no las tiene.
*   `aiProcess_FlipUVs`: Invierte las coordenadas V de las texturas (útil si el sistema de coordenadas UV del modelo es diferente al de OpenGL).
*   `aiProcess_CalcTangentSpace`: Calcula el espacio tangente para normal mapping.

### 8. Renderizado de Modelos

Una vez que los datos del modelo están cargados en la GPU (VAOs, VBOs, EBOs, texturas), el renderizado es similar al de cualquier otra geometría. La clave es asegurarse de que el shader reciba correctamente las matrices de transformación (modelo, vista, proyección), las propiedades del material y las texturas.

### Preguntas y Respuestas

1.  **Pregunta:** ¿Por qué no podemos cargar modelos 3D directamente en OpenGL?
    **Respuesta:** OpenGL es una API de bajo nivel que se encarga de la rasterización y el renderizado de primitivas. No incluye funcionalidades para leer e interpretar los complejos formatos de archivo de modelos 3D, que contienen una gran variedad de datos además de la geometría.

2.  **Pregunta:** Menciona al menos tres formatos de archivo de modelos 3D comunes y una característica clave de cada uno.
    **Respuesta:** OBJ (simple, geometría y materiales), FBX (completo, propietario, animaciones), glTF (moderno, eficiente, web).

3.  **Pregunta:** ¿Qué biblioteca es comúnmente utilizada para cargar modelos 3D en aplicaciones OpenGL y por qué?
    **Respuesta:** Assimp (Open Asset Import Library) es muy popular por su versatilidad, amplio soporte de formatos y la forma en que organiza los datos en una estructura genérica.

4.  **Pregunta:** ¿Cuáles son los componentes principales de la estructura de datos que Assimp utiliza para representar un modelo cargado?
    **Respuesta:** `aiScene` (raíz), `aiMesh` (mallas individuales), `aiMaterial` (propiedades del material), `aiNode` (jerarquía de la escena).

5.  **Pregunta:** ¿Qué opciones de post-procesamiento de Assimp son útiles para preparar un modelo para OpenGL y por qué?
    **Respuesta:** `aiProcess_Triangulate` (convierte a triángulos), `aiProcess_GenNormals` (genera normales), `aiProcess_FlipUVs` (ajusta coordenadas UV).

### Ejercicios

1.  **Ejercicio 1:** Descarga un modelo 3D simple en formato `.obj` (por ejemplo, desde Sketchfab o Poly Haven). Configura tu proyecto para usar Assimp.

2.  **Ejercicio 2:** Implementa una clase `Mesh` que contenga los datos de vértices, índices y texturas, y que tenga un método `Draw()` para renderizar la malla.

3.  **Ejercicio 3:** Implementa una clase `Model` que use Assimp para cargar un archivo de modelo 3D. Esta clase debe procesar la escena, las mallas y los materiales, y almacenar las mallas en una lista.

4.  **Ejercicio 4:** Modifica tu programa principal para cargar y renderizar el modelo 3D descargado. Asegúrate de que las texturas se carguen y apliquen correctamente.

5.  **Ejercicio 5:** Añade iluminación al modelo 3D utilizando el modelo de Phong que implementaste en la Clase 08. Asegúrate de que las normales del modelo se utilicen correctamente.

6.  **Ejercicio 6:** (Desafío) Implementa la carga de múltiples texturas para un material (por ejemplo, difusa y especular) y úsalas en tu shader.

7.  **Ejercicio 7:** (Desafío) Investiga cómo Assimp maneja los materiales y cómo puedes extraer diferentes propiedades (colores, shininess) para pasarlas a tu shader.

8.  **Ejercicio 8:** (Desafío) Implementa la carga de modelos con jerarquía de nodos. Esto implica aplicar las transformaciones de cada `aiNode` a las mallas hijas.

9.  **Ejercicio 9:** (Desafío) Investiga cómo cargar y renderizar modelos en formato glTF usando Assimp o una biblioteca específica como `cgltf`.

10. **Ejercicio 10:** (Desafío) Implementa un sistema de selección de objetos (picking) para que puedas interactuar con los modelos 3D en tu escena (por ejemplo, hacer clic en un modelo para resaltarlo).

---

### Navegación

*   [Anterior: Clase 09 - Gestión de Cámaras](Clase_09_Gestion_Camaras.md)
*   [Siguiente: Módulo 03 - Conceptos Avanzados de Renderizado](Modulo_03_Conceptos_Avanzados_Renderizado.md)