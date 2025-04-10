# Arquitectura de la aplicación

## Modelo de Datos

## Arquitectura Funcional

Se propone una arquitectura por capas siguiendo el patrón MVVM, como se muestra en el siguiente diagrama: 

![Arquitectura drawio](https://github.com/user-attachments/assets/53734f67-c7c8-461b-b8b0-da9f18d02d09)

### Capa de Vistas

Esta capa incluye 4 componentes descritos a continuación: 

**Home:** Debe contener los elementos que componen la vista principal de la aplicación de acuerdo a lo planteado en el prototipo.

**Vista Listado:** Interfaz gráfica para mostrar un listado de objetos al usuario. Debe ser reutilizable para mostrar listas de objetos de clases distintas de acuerdo a lo definido en el modelo de datos: lista de artistas, lista de álbumes, lista de tracks o lista de coleccionistas.

**Vista Detalle:** Interfaz gráfica para mostrar detalles de un objeto bien sea de la clase album, artista o coleccionista. Debe ser adaptable dependiendo del objeto que esté mostrando.

**Vista Crear:** Interfaz gráfica para crear un objeto bien sea de la clase album o de la clase track.

### Capa Vista-Modelo

**Listado VM:** Dependiendo del parámetro que reciba de la Vista Listado, obtiene de la capa Modelo un arreglo de objetos que pueden de la clase Album, Artista, Coleccionista o Track y lo envía a la Vista Listado.

**Detalle VM:**

**Crear VM:**

### Capa Modelo

## Implementación de la arquitectura con Android Studio

## Implementación de los componentes de arquitectura en las Historias de Usuario

A continuación se relacionan la funcionalidades esperadas de cada componente al finalizar cada una de las historias de usuario de acuerdo a la planeación del proyecto

|Componente| HU01 | HU02 | HU03 | HU04 | HU05 | HU06 | HU07 | HU08 |
|-------|-----|----|---|---|--|--|--|--|
| Home | | | | | | | 
| Vista Listado | | | | | | | 
| Vista Detalle | | | | | | | 
| Vista Crear  | | | | | | | 
| Listado VM | | | | | | | 
| Detalle VM | | | | | | | 
| Crear VM | | | | | | | 
| Modelos | | | | | | | 
| Repositorio | | | | | | | 
| Service Adapter | | | | | | | 

# Estrategia de pruebas
| Estrategia de Pruebas |
| Documento |
| Estrategia de Pruebas

1. Aplicación Bajo Pruebas
    1. **Nombre Aplicación:** Vinilys
    2. **Versión:** 1.0.0
    3. **Descripción**:

Vinilos es una aplicación nativa para Android diseñada para que los usuarios puedan crear, consultar y gestionar álbumes, artistas y colecciones musicales. Además, permite asociar pistas a los álbumes, gestionar artistas favoritos y asignar premios a los artistas.

**Funcionalidades Core**:

- - 1. **Consultar catálogo de álbumes:** El usuario visitante tiene la posibilidad de navegar el catálogo de los álbumes para escoger aquellos que más interesen.
        2.  **Consultar información detallada de un álbum:** El usuario visitante tiene la posibilidad de consultar el detalle de un álbum para ampliar la información sobre él.

    1. **Diagrama de Arquitectura:**

Diagrama adjunto en la carpeta diagramas con el nombre **modelo_componentes.png**.

- 1. **Diagrama de Contexto:**

Diagrama adjunto en la carpeta diagramas con el nombre **diagrama_contexto.png**

- 1. **Modelo de Datos:**

Diagrama adjunto en la carpeta diagramas con el nombre **modelo_datos.png**

1. **Contexto de la estrategia de pruebas**
    1. **Objetivos:**
        1. **Evaluar la gestión de contenido por parte de usuarios visitantes:** Verificar que la aplicación permite a los usuarios visitantes navegar por el catálogo de álbumes disponibles.
        2. **Evaluar la consulta de contenido detallado por parte de usuarios visitantes:  
            **Verificar que la aplicación permite a los usuarios visitantes acceder a la información detallada de cualquier álbum del catálogo disponible.
        3. **Confirmar la funcionalidad del menú principal:** Verificar que las secciones disponibles en el menú principal redirijan correctamente a los componentes correspondientes de la aplicación.
    2. **Duración de la iteración de pruebas:**

La iteración tendrá una duración de 2 semanas, con 32 horas por semana de disponibilidad de los testers asignados al proyecto.

- 1. **Presupuesto de pruebas:**
        1. **Recursos Humanos**

Para la estrategia de pruebas se cuenta con 4 testers senior los cuales tienen 8 horas semanales cada uno para la implementación de pruebas E2E manuales y pruebas E2E automatizadas.

**Conocimientos:**

- - Diseñar e implementar pruebas con APIs de automatización, tales como: Kraken Mobile y Espresso.
    - Experiencia con estrategias de generación de datos.
    - Monitorear el rendimiento de las diferentes pruebas realizadas.

**Responsabilidades:**

- - Crear y mantener scripts de pruebas automatizadas.
    - Mantenimiento de scripts de las pruebas automatizadas que reflejen los cambios hechos en el software.
    - Ejecutar pruebas automatizadas para asegurar calidad y fiabilidad del software.
    - A través de la revisión y análisis de los resultados de las pruebas automatizadas, identificar y mostrar errores encontrados.
    - Trabajo en equipo con el grupo de desarrollo para asegurar la integración de pruebas durante los sprints de desarrollo.
        1. **Recursos Computacionales**

En primera instancia, cada ingeniero automatizador senior se le dará un computador con las siguientes referencias: Dell XPS 15: Intel Core i7, 16GB RAM, 512GB SSD. Esta máquina proporciona suficiente rendimiento para la ejecución de pruebas automatizadas y ara manejar múltiples herramientas de testing<sup>[\[1\]](#footnote-1)</sup>.

- 1. **TNT (Técnicas, Niveles y Tipos) de pruebas:**

| Nivel de Prueba | Tipo de Prueba | Técnica de Prueba | Objetivos |
| --- | --- | --- | --- |
| Sistema | Prueba exploratoria E2E -Funcional | Manual | 2.1.1, 2.1.2 y 2.1.3 |
| Sistema | Pruebas E2E - Funcional | API de Automatización (Espresso) | 2.1.1, 2.1.2 y 2.1.3 |

- 1. **Distribución de Esfuerzo**

| Semana | Actividades | Recursos |
| --- | --- | --- |
| Semana 1 | 1\. Configuración inicial de entornos de prueba en local.  <br><br/>2\. Configuración de repositorio de código. | \*Ingenieros Tester: 32 horas. |
| Semana 2 | 3\. Pruebas Manuales: Explorar la interfaz de la aplicación móvil, identificar bugs y creación de casos y escenarios de prueba.  <br><br/>4\. Creación de primeras pruebas con APIs de automatización: Espresso. | \*Ingenieros Tester: 32 horas. |

1. TripleTen (2024). Mejores computadoras para programar: Top características recomendadas. <https://tripleten.mx/blog/mejores-computadoras-para-programar-top-recomendadas/> [↑](#footnote-ref-1) |