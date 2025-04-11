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

La estrategia de pruebas está en el siguiente documento: 