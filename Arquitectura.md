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

**Detalle VM:** Obtiene del modelo un objeto de la clase album, artista o coleccionista y lo envía al componente Vista Detalle para su representación gráfica.

**Crear VM:** Obtiene de la vista un objeto de la clase album y track y lo envía al modelo para su persistencia.

### Capa Modelo

**Modelos:** Contiene la declaración de las clases a trabajar en la estructura del Kotlin

**Repository:** Contiene la lógica de las consultas remitidas al backend para retornar listados u objetos al viewmodel

**Service Adapter:** Contiene la lógica de la conexión de la app con el backend

## Implementación de la arquitectura con Android Studio

Para desarrollar la aplicación en Android Studio se seguirá la estructura base para aplicaciones compuestas de la aplicación.

Dicha estructura tiene un directorio `src/main/java/com/moviles/vinilos` que fue creado para ingresar ordenadamente los componentes descritos en la arquitectura. Las carpetas son `model`, `ui` y `viewmodel`.

![image](https://github.com/user-attachments/assets/944ce7c2-c816-4c81-ae83-1467078a6fde)


## Implementación de los componentes de arquitectura en las Historias de Usuario

A continuación se relacionan la funcionalidades esperadas de cada componente al finalizar cada una de las historias de usuario de acuerdo a la planeación del proyecto

### Sprint 1

|Componente| HU01 | HU02 | 
|-------|-----|----|
| Home | Contiene un botón de navegación llamado "álbumes" que navega a la vista listado | |
| Vista Listado | Despliega el listado de álbumes | |
| Vista Detalle | | Despliega el detalle del objeto álbum |
| Vista Crear  | | | 
| Listado VM | Obtiene un arreglo de álbumes del modelo y lo remite a la vista | | 
| Detalle VM | | | 
| Crear VM | | | 
| Modelos | Contiene la clase álbum | | 
| Repositorio | Contiene la lógica de consulta de álbumes | | 
| Service Adapter | Contiene la lógica de conexión con el backend | | 

### Sprint 2

|Componente| HU01 | HU02 | HU03 | HU04 | HU05 | HU06 | HU07 | HU08 |
|-------|-----|----|---|---|--|--|--|--|
| Home | | | | | | | 
| Vista Listado |  | | | | | | 
| Vista Detalle | | | | | | | 
| Vista Crear  | | | | | | | 
| Listado VM |  | | | | | | 
| Detalle VM | | | | | | | 
| Crear VM | | | | | | | 
| Modelos | | | | | | | 
| Repositorio | | | | | | | 
| Service Adapter | | | | | | | 

### Sprint 3

|Componente| HU01 | HU02 | HU03 | HU04 | HU05 | HU06 | HU07 | HU08 |
|-------|-----|----|---|---|--|--|--|--|
| Home |  | | | | | | 
| Vista Listado |  | | | | | | 
| Vista Detalle | | | | | | | 
| Vista Crear  | | | | | | | 
| Listado VM |  | | | | | | 
| Detalle VM | | | | | | | 
| Crear VM | | | | | | | 
| Modelos | | | | | | | 
| Repositorio | | | | | | | 
| Service Adapter | | | | | | | 

