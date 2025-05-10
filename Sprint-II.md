# Arquitectura de la aplicación

## Modelo de Datos
Acá se presenta el diagrama de datos:
![Arquitectura-Clases drawio](https://github.com/user-attachments/assets/f480027b-ada0-4d25-b6c3-61b27e6a2557)

## Diagramas de paquetes

Se propone una arquitectura por capas siguiendo el patrón MVVM, como se muestra en el siguiente diagrama: 

![Arquitectura-Paquetes drawio (1)](https://github.com/user-attachments/assets/08a7129b-e268-4d1b-b9d8-5ce09c57ed31)

### Capa de Vistas

Siguiendo la lógica de arquitectura propuesta durante el sprint I, se replicó el patrón de componentes Activity ListaAlbum y Fragments AlbumList y AlbumDetail. Tanto para el listado de artistas como para el de coleccionistas, como se muestra en el diagrama anterior. 

En ese orden de ideas, los componentes construidos durante este sprint son: 

- Activity ListArtist
- Fragment ArtistList
- Fragment ArtistDetail
- Activity ListCollectors
- Fragment CollectorsList
- Fragment CollectorDetail

*Nota: la funcionalidad Detalle Coleccionista corresponde al Sprint III sin embargo, teniendo en cuenta la estructura de paquetes que se está manejando, el Fragment correspondiente se incluyó dentro de este sprint.* 

### Capa Vista-Modelo

Durante este Sprint se construyen los componentes ArtistViewModel y CollectorViewmodel, siguiendo la misma lógica vista-modelo que se trabajó para la construcción de la funcionalidad de álbumes en el sprint I.

### Capa Modelo

Se incluyen las clases Artista y Coleccionista dentro del modelo lógico de la aplicación, Así como su implementación lógica en la capa repositorio con las clases ArtistRepository y CollectorRepository.

## Diagrama de componentes
![Arquitectura-Componentes drawio](https://github.com/user-attachments/assets/83877398-90de-4910-be53-013f3074a916)

## Implementación de la arquitectura con Android Studio

Para desarrollar la aplicación en Android Studio se seguirá la estructura base para aplicaciones compuestas de la aplicación.

Dicha estructura tiene un directorio `src/main/java/com/moviles/vinilos` que fue creado para ingresar ordenadamente los componentes descritos en la arquitectura. Las carpetas son `model`, `ui` y `viewmodel`.

![image](https://github.com/user-attachments/assets/944ce7c2-c816-4c81-ae83-1467078a6fde)


# Estrategia de pruebas

La estrategia de pruebas está en el siguiente documento: [estrategia_pruebas.pdf]()

# Resultados Estrategia de pruebas
Para las pruebas manuales, la aplicación se desplegó localmente y se ejecutaron los escenarios completos de forma manual. En cuanto a las pruebas automatizadas, se utilizó JUnit junto con Espresso, siguiendo los patrones de diseño Page Object y la estructura Given-When-Then.

Para la suite de pruebas desarrollada, el objetivo principal fue validar la funcionalidad de las historias de usuario Consultar catálogo de álbumes/artistas/coleccionistas y Consultar información detallada de un álbum/artistas/coleccionista. En particular, se buscó verificar el comportamiento de los botones, la lógica de la aplicación y la correcta obtención de información desde el backend.

**Pruebas Manuales**

En el siguiente [enlace](https://uniandes-my.sharepoint.com/:f:/g/personal/d_andrades_uniandes_edu_co/EqEJchpVD1NIlRMmGgYa6LQBDSa9XdyRnBlMx50KovYW8g) se encuentran los videos de las pruebas manuales para la semana dos que corresponden a los escenarios E0001 – E0008.

En el siguiente [enlace](https://uniandes-my.sharepoint.com/:f:/g/personal/d_andrades_uniandes_edu_co/EjRcf9YLbUtEjrbME0vhcg8BaK_cLWNo4OqXDjcPcenSRg) se encuentran los videos de las pruebas manuales para la semana tres que corresponden a los escenarios E0009 – E00024.

**Pruebas Automatizadas**

En el siguiente [enlace](https://uniandes-my.sharepoint.com/:v:/g/personal/d_andrades_uniandes_edu_co/EaMR0E4bwsBBmh7yLWxXeucBumPsT8623Y-DcztzipS7bw) se encuentra el video de las pruebas automatizadas para la semana dos que corresponden a los escenarios E0001 – E0008.

En el siguiente [enlace](https://uniandes-my.sharepoint.com/:v:/g/personal/d_andrades_uniandes_edu_co/EZWZqu8snRRDvjIRU7f1LnIB4nZvgRNSq45Kf1vsJ37ynA) se encuentran los videos de las pruebas automatizadas para la semana tres que corresponden a los escenarios E0009 – E00016.

En el siguiente [enlace](https://uniandes-my.sharepoint.com/:v:/g/personal/d_andrades_uniandes_edu_co/EeVmkOKLboxPhXrnJY0rtOUBefQbQglM1aYQ5-0i7i65zQ) se encuentran los videos de las pruebas automatizadas para la semana cuatro que corresponden a los escenarios E00017 – E00024.

Como se evidenció en los videos, tanto las pruebas manuales como las automatizadas fueron completamente exitosas. No se detectaron errores en las historias de usuario desarrolladas y todos los componentes creados funciones ya que redirigen y se comportan como lo esperado. Si bien en algunas pruebas se utilizaron tiempos de espera, estos fueron breves, lo que demuestra que la aplicación responde de manera eficiente al presentar y renderizar la información al cliente.

# Archivo APK
A continuación, se adjunta el enlace para descargar el APK de la aplicación: [APK](https://uniandes-my.sharepoint.com/:u:/g/personal/d_andrades_uniandes_edu_co/EZlP45JB8KREvHfkZtUdDT4Bj-djwnwib9fmL_zXa2MKAQ)