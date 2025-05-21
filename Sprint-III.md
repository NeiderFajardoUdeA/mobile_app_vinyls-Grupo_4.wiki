# Arquitectura de la aplicación

## Modelo de Datos
Acá se presenta el diagrama de datos:
![Arquitectura-Clases drawio](https://github.com/user-attachments/assets/1b3af1fb-7603-41e8-9c16-43e1d5fb5333)

## Diagramas de paquetes

Se propone una arquitectura por capas siguiendo el patrón MVVM, como se muestra en el siguiente diagrama: 

![Arquitectura-Paquetes drawio](https://github.com/user-attachments/assets/77703df4-0622-4a46-a0b5-80f5259df71e)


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

# Micro-optimizaciones aplicadas en la aplicación móvil

Durante el desarrollo y mantenimiento de nuestra aplicación móvil nativa, se realizaron diversas micro-optimizaciones enfocadas en mejorar el rendimiento, reducir el consumo de recursos y mantener una base de código limpia y eficiente. A continuación, se detallan las principales mejoras implementadas:

---

# Perfilamiento de la app 

# Archivo APK
A continuación, se adjunta el enlace para descargar el APK de la aplicación: [APK]()

# Velocidad y Estimación Sprint II
A continuación, se muestra la gráfica de velocidad de la iteración II. Se asume que 1PHU = 1 Hora de trabajo:

![imagen](https://github.com/user-attachments/assets/cf294bc5-365b-48ea-9c5c-43cf01c83335)


Al inicio del sprint, se evidenció un ritmo de trabajo más lento de lo esperado, debido a la necesidad de migrar múltiples funciones desarrolladas en el Sprint I, incorporando corrutinas para permitir la ejecución de tareas en hilos en segundo plano y mejorar así el consumo de memoria. Este proceso implicó una revisión exhaustiva del código existente, incluyendo optimizaciones en bucles y estructuras de control, lo que contribuyó a un arranque pausado. Sin embargo, una vez completada esta fase técnica, el equipo logró acelerar significativamente su rendimiento a partir de la segunda semana. La experiencia acumulada en la implementación de historias de usuario del Sprint I facilitó el desarrollo de funcionalidades en este sprint, permitiendo incluso adelantar tareas planificadas para el Sprint III, como la funcionalidad de detallado de coleccionistas. A pesar de que el análisis de perfilamiento y la aplicación de micro-optimizaciones representaban un reto nuevo para el equipo, estos fueron abordados con eficacia, manteniendo una buena velocidad de desarrollo, lo cual se ve reflejado en la finalización exitosa del sprint.


