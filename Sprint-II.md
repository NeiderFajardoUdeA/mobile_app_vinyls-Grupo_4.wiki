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

Se incluyen las clases **Artista **y **Coleccionista ** dentro del modelo lógico de la aplicación, Así como su implementación lógica en la capa repositorio con las clases ArtistRepository y CollectorRepository.

## Diagrama de componentes
![Arquitectura-Componentes drawio](https://github.com/user-attachments/assets/83877398-90de-4910-be53-013f3074a916)

## Implementación de la arquitectura con Android Studio

Para desarrollar la aplicación en Android Studio se seguirá la estructura base para aplicaciones compuestas de la aplicación.

Dicha estructura tiene un directorio `src/main/java/com/moviles/vinilos` que fue creado para ingresar ordenadamente los componentes descritos en la arquitectura. Las carpetas son `model`, `ui` y `viewmodel`.

![image](https://github.com/user-attachments/assets/944ce7c2-c816-4c81-ae83-1467078a6fde)


# Estrategia de pruebas

La estrategia de pruebas está en el siguiente documento: [estrategia_pruebas.pdf](https://github.com/user-attachments/files/19931325/estrategia_pruebas.pdf)

# Resultados Estrategia de pruebas
Para la suite de pruebas desarrollada, el objetivo principal fue validar la funcionalidad de las historias de usuario Consultar catálogo de álbumes y Consultar información detallada de un álbum. En particular, se buscó verificar el comportamiento de los botones, la lógica de la aplicación y la correcta obtención de información desde el backend.

Para las pruebas manuales, la aplicación se desplegó localmente y se ejecutaron los escenarios completos de forma manual. En cuanto a las pruebas automatizadas, se utilizó JUnit junto con Espresso, siguiendo los patrones de diseño **_Page Object_** y la estructura **_Given-When-Then_**.

**Pruebas Manuales**

En el siguiente [enlace](https://uniandes-my.sharepoint.com/:f:/r/personal/d_andrades_uniandes_edu_co/Documents/moviles/sprint_II/[pruebas_manuales](https://uniandes-my.sharepoint.com/:f:/r/personal/d_andrades_uniandes_edu_co/Documents/moviles/sprint_II/pruebas_manuales?csf=1&web=1&e=Yjgcbh)?csf=1&web=1&e=Yjgcbh) se encuentran los videos de las pruebas manuales. Para este Sprint se manejaron los escenarios de prueba 9 hasta el 21.

**Pruebas Automatizadas**

Para las pruebas automatizadas se presentan dos videos que muestran la ejecución de dichas pruebas desde la versión del aplicativo en desarrollo. 
Las pruebas automatizadas cubren los escenarios de pruebas 9 a 24. 

[Pruebas 9 a 16](https://uniandes-my.sharepoint.com/:v:/r/personal/d_andrades_uniandes_edu_co/Documents/moviles/sprint_II/[E0009-E00016.mp4](https://uniandes-my.sharepoint.com/:v:/r/personal/d_andrades_uniandes_edu_co/Documents/moviles/sprint_II/E0009-E00016.mp4?csf=1&web=1&e=FQFFcB&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)?csf=1&web=1&e=FQFFcB&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D).
[Pruebas 17 a 24](https://uniandes-my.sharepoint.com/:v:/r/personal/d_andrades_uniandes_edu_co/Documents/moviles/sprint_II/[E0017-E0024.mp4](https://uniandes-my.sharepoint.com/:v:/r/personal/d_andrades_uniandes_edu_co/Documents/moviles/sprint_II/E0017-E0024.mp4?csf=1&web=1&e=dliccc&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)?csf=1&web=1&e=dliccc&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D).

Como se evidenció en los videos, tanto las pruebas manuales como las automatizadas fueron completamente exitosas. No se detectaron errores en las historias de usuario desarrolladas y todos los componentes creados funciones ya que redirigen y se comportan como lo esperado. Si bien en algunas pruebas se utilizaron tiempos de espera, estos fueron breves, lo que demuestra que la aplicación responde de manera eficiente al presentar y renderizar la información al cliente.

# Archivo APK
A continuación, se adjunta el enlace para descargar el APK de la aplicación: [APK](https://uniandes-my.sharepoint.com/:u:/g/personal/d_andrades_uniandes_edu_co/EZlP45JB8KREvHfkZtUdDT4Bj-djwnwib9fmL_zXa2MKAQ)