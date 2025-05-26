# Arquitectura de la aplicación

## Modelo de Datos
Acá se presenta el diagrama de datos:
![Arquitectura-Clases drawio](https://github.com/user-attachments/assets/1b3af1fb-7603-41e8-9c16-43e1d5fb5333)

## Diagramas de paquetes

Se propone una arquitectura por capas siguiendo el patrón MVVM, como se muestra en el siguiente diagrama: 

![Arquitectura-Paquetes drawio](https://github.com/user-attachments/assets/77703df4-0622-4a46-a0b5-80f5259df71e)

### Capa de Vistas

Siguiendo la lógica de arquitectura propuesta durante el sprint II, se añadieron los fragmentos y actividades para la creación de un álbum, tracks de un álbum y creación de un track.

En ese orden de ideas, los componentes construidos durante este sprint son: 

- Activity CreateAlbum
- Fragment CreateAlbum
- Activity AlbumsTracks
- Fragment AlbumsTracks
- Activity CreateTrack
- Fragment CreateTrack

### Capa Vista-Modelo

Durante este Sprint la capa de Vista-Modelo no presenta cambios dado que las existentes son suficientes para seguir conectando la Vista con el Modelo.

### Capa Modelo

En la capa Modelo, los repositorios ya creados siguen siendo útiles, no hubo necesidad de crear nada nuevo, y en los existentes se añadió la lógica necesaria para la implementación de CreateAlbum, AlbumsTracks y CreateTrack.

## Diagrama de componentes
![Arquitectura-Componentes drawio](https://github.com/user-attachments/assets/83877398-90de-4910-be53-013f3074a916)

## Implementación de la arquitectura con Android Studio

Para desarrollar la aplicación en Android Studio se seguirá la estructura base para aplicaciones compuestas de la aplicación.

Dicha estructura tiene un directorio `src/main/java/com/moviles/vinilos` que fue creado para ingresar ordenadamente los componentes descritos en la arquitectura. Las carpetas son `model`, `ui` y `viewmodel`.

![image](https://github.com/user-attachments/assets/944ce7c2-c816-4c81-ae83-1467078a6fde)

# Estrategia de pruebas

La estrategia de pruebas está en el siguiente documento: [estrategia_pruebas.pdf](https://github.com/user-attachments/files/20439865/estrategia_pruebas.pdf)

# Resultados Pruebas E2E – Manuales y Automatizadas

Para las pruebas manuales, la aplicación se desplegó localmente y se ejecutaron los escenarios completos de forma manual. En cuanto a las pruebas automatizadas, se utilizó JUnit junto con Espresso, siguiendo los patrones de diseño Page Object y la estructura Given-When-Then.

Para la suite de pruebas desarrollada, el objetivo principal fue validar la funcionalidad de las historias de usuario Consultar catálogo de álbumes/artistas/coleccionistas, Consultar información detallada de un álbum/artistas/coleccionista, Crear un álbum y Asociar tracks con un álbum. En particular, se buscó verificar el comportamiento de los botones, la lógica de la aplicación y la correcta obtención de información desde el backend.

**Pruebas Manuales**

- En el siguiente [enlace](https://uniandes-my.sharepoint.com/:f:/g/personal/d_andrades_uniandes_edu_co/EqEJchpVD1NIlRMmGgYa6LQBDSa9XdyRnBlMx50KovYW8g) se encuentran los videos de las pruebas manuales para la semana dos que corresponden a los escenarios E0001 – E0008.

- En el siguiente [enlace](https://uniandes-my.sharepoint.com/:f:/g/personal/d_andrades_uniandes_edu_co/EjRcf9YLbUtEjrbME0vhcg8BaK_cLWNo4OqXDjcPcenSRg) se encuentran los videos de las pruebas manuales para la semana tres que corresponden a los escenarios E0009 – E00024.

- En el siguiente [enlace](https://uniandes-my.sharepoint.com/:f:/g/personal/d_andrades_uniandes_edu_co/EpvgAZivZvlGmVbqwH_kYIQB8tBKhHc9Au44aW601rNtcw) se encuentran los videos de las pruebas manuales para la semana cinco que corresponden a los escenarios E00025 – E00033.

**Pruebas Automatizadas**

- En el siguiente [enlace](https://uniandes-my.sharepoint.com/:v:/g/personal/d_andrades_uniandes_edu_co/EaMR0E4bwsBBmh7yLWxXeucBumPsT8623Y-DcztzipS7bw) se encuentra el video de las pruebas automatizadas para la semana dos que corresponden a los escenarios E0001 – E0008.

- En el siguiente [enlace](https://uniandes-my.sharepoint.com/:v:/g/personal/d_andrades_uniandes_edu_co/EZWZqu8snRRDvjIRU7f1LnIB4nZvgRNSq45Kf1vsJ37ynA) se encuentran los videos de las pruebas automatizadas para la semana tres que corresponden a los escenarios E0009 – E00016.

- En el siguiente [enlace](https://uniandes-my.sharepoint.com/:v:/g/personal/d_andrades_uniandes_edu_co/EeVmkOKLboxPhXrnJY0rtOUBefQbQglM1aYQ5-0i7i65zQ) se encuentran los videos de las pruebas automatizadas para la semana tres que corresponden a los escenarios E00017 – E00024.

- En el siguiente [enlace](https://uniandes-my.sharepoint.com/:v:/g/personal/d_andrades_uniandes_edu_co/EQEUtC35vglGq1xT4nQueV8BhyCPJBBAjMF09Rwz_6Xtcg) se encuentran los videos de las pruebas automatizadas para la semana cuatro que corresponden a los escenarios E00025 – E00029.

- En el siguiente [enlace](https://uniandes-my.sharepoint.com/:v:/g/personal/d_andrades_uniandes_edu_co/EWYjsXm0CcxFmArV2pAqTpMBy0gfOBVy4DWHVa7x9sKm5A) se encuentran los videos de las pruebas automatizadas para la semana cuatro que corresponden a los escenarios E00030 – E00033.

Como se evidenció en los videos, tanto las pruebas manuales como las automatizadas fueron completamente exitosas. No se detectaron errores en las historias de usuario desarrolladas y todos los componentes creados funciones ya que redirigen y se comportan como lo esperado. Si bien en algunas pruebas se utilizaron tiempos de espera, estos fueron breves, lo que demuestra que la aplicación responde de manera eficiente al presentar y renderizar la información al cliente.

# Resultados pruebas de reconocimiento (Aleatorias y Exploración Sistemática)

## 1. Análisis de ejecución de Monkey sobre la app com.moviles.vinilos

Para la ejecución del Monkey sobre la app, el comando ejecutado fue: **_adb shell monkey_** el cual se utilizó para realizar una prueba de eventos aleatorios sobre la aplicación com.moviles.vinilos. A continuación, se detallan los parámetros utilizados:

| Parámetro | Descripción |
| --- | --- |
| `-p` | Restringe Monkey a una sola app específica, en este caso com.moviles.vinilos. |
| `--ignore-crashes` | Si la app crashea, el Monkey no se detiene y sigue generando eventos. |
| `--ignore-timeouts` | Si la app se presenta ANR (Application Not Responding), el Monkey no se detiene y sigue generando eventos. |
| `--monitor-native-crashes` | El Monkey detecta y reporta fallos nativos (por ejemplo, errores en código C/C++ con JNI), además de los crashes normales de Java/Kotlin. |
| `--throttle` | Se definió un throttle de 300 ms para que la ejecución sea más visible y realista. |
| `-v -v` | Controla el nivel de verbosidad para mostrar más detalles de los eventos individuales enviados. Nivel de verbosidad 2. |
| Cantidad de eventos | La cantidad usada fue de 10.000 para correr el Monkey por un tiempo de aproximadamente 20 minutos. |

Durante la ejecución, Monkey generó una amplia variedad de eventos, incluyendo toques táctiles, pulsaciones de teclas, movimientos de trackball y acciones como rotaciones de pantalla. La aplicación respondió de forma adecuada a todos estos estímulos a lo largo de la sesión, sin presentar interrupciones significativas. Además, Monkey interactuó con todas las opciones disponibles en la aplicación nativa, como el botón del menú, las secciones _CrearTrack_, _VerTracks_ y _CrearÁlbumes_, la navegación por los detalles de Álbumes, Artistas y Coleccionistas, así como con las barras de búsqueda de cada componente.

Cabe destacar que Monkey respetó correctamente la restricción de ejecución impuesta, limitándose al paquete especificado (com.moviles.vinilos) sin desviar la interacción hacia otras aplicaciones del sistema. Aunque se detectaron intentos de lanzar apps externas como YouTube, Calendario o Gmail, todos fueron bloqueados exitosamente, lo que confirma el comportamiento esperado y el correcto aislamiento de la prueba sobre la aplicación objetivo. Esto se evidencia en el siguiente mensaje del log incluido en el reporte: `Rejecting start of Intent ... com.google.android.youtube`.

En cuanto a los errores detectados, se identificaron principalmente dos tipos: permisos denegados y fallos nativos (_tombstones_). El primero se manifestó con el siguiente mensaje de error: `Got IOException performing flip java.io.FileNotFoundException: /dev/input/event0: open failed: EACCES (Permission denied).` Este tipo de error es común en entornos de emulación, ya que ciertas operaciones —como la simulación de teclado físico o el volteo de pantalla (_flip screen_)— están restringidas por permisos del sistema.

El segundo error correspondió a un fallo nativo, evidenciado por el mensaje: `New tombstone found: /data/tombstones/tombstone_00`. Este tipo de error indica que el proceso experimentó fallos graves relacionados con código nativo (C/C++ o JNI), los cuales no son visibles en el _stacktrace_ de Java. Tales fallos pueden afectar negativamente la estabilidad general de la aplicación.

La prueba de Monkey reveló que la aplicación com.moviles.vinilos es capaz de mantenerse activa ante una carga considerable de eventos aleatorios, aproximadamente 10,000, lo que indica una buena resistencia general. No obstante, durante la prueba se detectaron fallos a nivel nativo, lo que sugiere la presencia de errores en componentes desarrollados con código JNI o NDK, los cuales deben ser analizados con mayor profundidad. A pesar de estos incidentes, el flujo de navegación de la aplicación se mantuvo estable, respondiendo adecuadamente a los estímulos simulados por Monkey. Esto sugiere que, aunque la interfaz y la lógica de alto nivel presentan un comportamiento confiable, es necesario revisar con atención los módulos que interactúan con código nativo para garantizar la robustez del sistema completo.

Por último, en el siguiente [enlace](https://uniandes-my.sharepoint.com/:v:/g/personal/d_andrades_uniandes_edu_co/EZsOUWgpyRtEk-Tc5hwqeOMBFzd9xaL3tSoOkAp1zWsRKQ) se encuentra el video de Monkey y en el siguiente [enlace](https://uniandes-my.sharepoint.com/:t:/g/personal/d_andrades_uniandes_edu_co/EZLJElv-uKNGtGTk5ZIeYpwBkqcnVBIcQNpVmfN20vlB7Q) se encuentran los logs arrojados por la prueba.

## 2. Análisis de ejecución de prueba de exploración sistemática sobre la app com.moviles.vinilos

Para la ejecución de la prueba de exploración sistemática, se cargó en Firebase el mismo archivo APK utilizado previamente en la prueba con Monkey. La prueba se ejecutó sobre un dispositivo virtual Pixel 5, con nivel de API 30.

A continuación, se detallan los principales problemas detectados durante esta prueba:

| **Interfaz/Clase y Método** | **Descripción** |
|-----------------------------|------------------|
| `Lcom/android/org/conscrypt/ConscryptEngineSocket;->setUseSessionTickets(Z)V` | Establece si se deben usar tickets de sesión TLS. No forma parte del SDK oficial. |
| `Lcom/android/org/conscrypt/OpenSSLSocketImpl;->setHostname(Ljava/lang/String;)V` | Asocia un nombre de host con el socket TLS para SNI (Server Name Indication). |
| `Lcom/android/org/conscrypt/OpenSSLSocketImpl;->getAlpnSelectedProtocol()[B` | Recupera el protocolo negociado usando ALPN (Application-Layer Protocol Negotiation). |
| `Lcom/android/org/conscrypt/OpenSSLSocketImpl;->setUseSessionTickets(Z)V` | Activa/desactiva el uso de session tickets para TLS. Similar al primero, pero en otra clase. |
| `Lcom/android/org/conscrypt/AbstractConscryptSocket;->getAlpnSelectedProtocol()[B` | Versión abstracta del método que recupera el protocolo ALPN negociado. |
| `Lcom/android/org/conscrypt/OpenSSLSocketImpl;->setAlpnProtocols([B)V` | Establece los protocolos compatibles para negociación ALPN. |
| `Lcom/android/org/conscrypt/ConscryptEngineSocket;->setHostname(Ljava/lang/String;)V` | Similar a `setHostname` en `OpenSSLSocketImpl`, pero en un socket basado en `SSLEngine`. |
| `Lcom/android/org/conscrypt/AbstractConscryptSocket;->setUseSessionTickets(Z)V` | Método abstracto para habilitar session tickets TLS. |
| `Ldalvik/system/CloseGuard;->open(Ljava/lang/String;)V` | Método usado para rastrear recursos que deben cerrarse. Interno de Android, no parte del SDK. |
| `Ldalvik/system/CloseGuard;->warnIfOpen()V` | Muestra una advertencia si un recurso no se ha cerrado correctamente. |
| `Lcom/android/org/conscrypt/AbstractConscryptSocket;->setAlpnProtocols([B)V` | Método abstracto para establecer protocolos ALPN. |
| `Ldalvik/system/CloseGuard;->get()Ldalvik/system/CloseGuard;` | Obtiene una instancia de `CloseGuard`, clase interna para depuración de fugas de recursos. |
| `Lcom/android/org/conscrypt/AbstractConscryptSocket;->setHostname(Ljava/lang/String;)V` | Método abstracto para asignar el hostname a un socket TLS. |

La prueba Robo realizada en Firebase Test Lab detectó el uso de 13 interfaces internas del sistema Android que no forman parte del SDK oficial, muchas de las cuales están relacionadas con la biblioteca Conscrypt para manejo de conexiones TLS seguras y CloseGuard para manejo interno de recursos. Estas interfaces se consideran no seguras ni compatibles con versiones recientes de Android (desde Android P en adelante), lo que podría causar fallas de compatibilidad, errores de ejecución, o rechazo en Google Play. Se recomienda reemplazar estas dependencias por alternativas públicas del SDK oficial o revisar la biblioteca que está incluyendo Conscrypt de manera directa o transitiva.

Dentro de la prueba, también se realizó un análisis de rendimiento donde se midió consumo de CPU, Memoria y Red como se detalla a continuación:

![imagen](https://github.com/user-attachments/assets/570184c5-8220-42d5-8e0f-b74f7dd6bdcc)

Durante la prueba automatizada realizada en Firebase Test Lab, se observó que la aplicación presentó un comportamiento estable en términos de consumo de recursos. El uso de CPU se mantuvo mayormente por debajo del 10%, con algunos picos temporales al inicio, lo cual es normal durante la inicialización y exploración automática del flujo de la app. En cuanto al uso de memoria, la aplicación mostró un crecimiento progresivo hasta alcanzar aproximadamente 200 MB, con algunas caídas controladas que indican la ejecución adecuada del recolector de basura. Al finalizar la prueba, el consumo de memoria cae abruptamente a cero, reflejando el cierre del entorno de ejecución. No se detectó tráfico de red significativo durante la prueba. En conjunto, los resultados indican que la app se comporta de manera eficiente durante su ejecución.

Por último, se presentan las capturas de pantalla realizadas por Test Lab, el gráfico de rastreo y el video de la prueba en el siguiente [enlace](https://uniandes-my.sharepoint.com/:f:/g/personal/d_andrades_uniandes_edu_co/Eirgfxa_GeNFvaGPhnDU5hEBE8MFQrbzjtW3oFpi4g8CXQ).

# Perfilamiento de la app 

## Información del ejercicio:

Para el ejercicio de perfilamiento en el sprint 3 se utilizaron 3 dispositivos:

- Huawei Nova Y91 sistema operativo EMUI 14.2.0
- Galaxy A35 5G con sistema operativo Android V14
- Huawei Y9 Prime 2019 sistema operativo EMUI 12.0

En cada dispositivo se ejecutaron los siguientes pasos.
1.	Espera al despliegue del home
2.	Presionar el botón Albumes
3.	Buscar un álbum (con la barra de búsqueda)
4.	Presionar en el álbum encontrado
5.	Esperar el despliegue del detalle del álbum
6.	Volver al listado de álbumes con el ícono volver (parte superior)
7.	Abrir un segundo álbum (el primero que aparezca en el listado después de volver)
8.	Esperar que se despliegue el detalle del segundo álbum
9.	Desplazarse hacia el botón volver (parte inferior)
10.	Presionar el botón volver 
11.	Presionar el icono volver para regresar al Home

**Nota:** el sprint 3 habilita nuevas funcionalidades para el usuario, sin embargo se optó por seguir el mismo patrón de actividades elegido para el perfilamiento de la app en el sprint2, para poder apreciar las diferencias en el rendimiento de la app.

## Resultados Del Perfilamiento:

### Tiempo de Instalación.

Lo primero que hay que destacar es que durante este ejercicio de perfilamiento, el tiempo de instalación de la app en los dispositivos de prueba fue significativamente menor (entre 20 y 36 segundos) que durante el sprint 2 (entre 1:10 y 2:00 minutos) 

![image](https://github.com/user-attachments/assets/a7783d47-e2dc-4a50-8697-aa2cddb0349e)


### Dispositivo 1.  Huawei Nova Y91 sistema operativo EMUI 14.2.0

**Uso de CPU y memoria:**
Se observa un uso de memoria promedio de 160 MB y un uso de CPU promedio del 10%. En este dispositivo se pudo apreciar la mayor ganancia de eficiencia en uso de memoria con respecto al sprint 2. Pues en promedio se utilizan 20MB menos durante las pruebas.

![image](https://github.com/user-attachments/assets/5ee2be1f-8262-4961-83a6-f8a6f7e6287a)


**Uso de Red:**
Se observa un uso de red de máximo 1 kb/s. Con tres momentos de tráfico. El tráfico corresponde al despliegue del listado de álbumes. Este es exactamente el mismo patrón identificado durante el sprint 2 lo cual es consistente pues no hubo cambios en la arquitectura relacionados con la consulta de la base.

![image](https://github.com/user-attachments/assets/26db95c9-b611-42af-8f83-811d7e135cad)

### Dispositivo 2. Galaxy A35 5G con sistema operativo Android V14

**Uso de CPU y memoria:**
Se observa un uso de memoria promedio de 120 MB y un uso de CPU promedio del 5%. Este patrón es muy similar al identificado durante el sprint 2. Este equipo, al ser más eficiente desde un principio presenta ganancias más moderadas de eficiencia con el ejercicio de optimización. Se dan picos de uso de memoria más notables durante las iteraciones del usuario. 

![image](https://github.com/user-attachments/assets/cb86fa5c-db5a-4f4d-aea5-6fb5b11e5cc5)

**Uso de Red:**
En términos generales se observa el mismo patrón, pero se observa en esta ocasión un pico de consumo más moderado (1,5kb contra 2,5kb en el sprint 2)

![image](https://github.com/user-attachments/assets/69abbc22-b943-427e-9990-4c2f44f0e71b)

### Dispositivo 3. Huawei Y9 Prime 2019 sistema operativo EMUI 12.0

**Uso de CPU y memoria:**
Este equipo (es el más antiguo de los 3) presenta un pequeño incremento en el uso de memoria con respecto al ejercicio en el sprint 2. Pasando de 50 MB de uso promedio a 60 MB de uso promedio. El uso de CPU se mantiene consistente.
![image](https://github.com/user-attachments/assets/40a82f66-891f-4642-ad2e-09d4b34526c4)

**Uso de Red:**
Para este sprint se normalizó el uso de red de este dispositivo que presentaba picos de 8kb/s, pasando a 1,5 kb/s al igual que los otros dispositivos utilizados para las pruebas. 

![image](https://github.com/user-attachments/assets/02a1e3fa-aa01-4394-9a73-0e654a7dfb3b)


### Nota: Uso de Batería: 
La versión utilizada de Android Studio refleja la información de batería más que uso de energía de la aplicación. En la información se muestra: La capacidad (% disponible), la carga (velocidad de carga) y la variación medida en microamperios. 
Como todos los ejercicios de perfilamiento se realizaron con el dispositivo conectado a carga (vía USB) no es posible sacar conclusiones del consumo de la aplicación de forma individual. Sin embargo, al igual que en sprint anterior, se dejan las evidencias del ejercicio.
 
![image](https://github.com/user-attachments/assets/5ea5c073-a8cb-4e51-b180-174ab3033e6b)
![image](https://github.com/user-attachments/assets/ed9b303d-8e42-4c8f-8800-1870ac0546e2)
![image](https://github.com/user-attachments/assets/ff954a60-a081-4b55-a2ed-e776be705341)


# Análisis accesibilidad de la app 

En la presente sección, se hará una revisión del análisis de accesibilidad realizado a las diferentes vistas de la aplicación desarrollada en el proyecto. 
Se hará mención de los ajustes realizados a las diferentes pantallas para cumplir con todas las recomendaciones de accesibilidad dadas por la aplicación **Prueba de accesibilidad**.

Todos los ajustes de accesibilidad se pueden ver en el siguiente PR: [Pull request de accesibilidad](https://github.com/NeiderFajardoUdeA/mobile_app_vinyls-Grupo_4/pull/72)

El objetivo general de los ajustes, es que al realizar un análisis de una de las vistas de la aplicación, se nos muestre el siguiente mensaje:

![image](https://github.com/user-attachments/assets/2bcc614f-0062-4bf2-813a-e7cbfaf2fba8)

En la anterior imagen, la aplicación de accesibilidad indica que no se encontró ninguna recomendación para mejorar la accesibilidad de la aplicación desarrollada.

- Mejorar el contraste entre los elementos de la aplicación: Se identificó como una recomendación clave la necesidad de incrementar el contraste entre los diferentes elementos de la interfaz. Esta medida facilita la interacción para personas con visión reducida, asegurando que los contenidos sean más legibles y accesibles para todos los usuarios. En la primera versión de la aplicación se tenía una paleta de colores que no favorecía el contraste, por lo que fue necesario escoger un nuevo color para favorecer el contraste.

![image](https://github.com/user-attachments/assets/ffcd29b9-c2f5-47dd-a858-e1093831ec0a)

Para lo anterior, se hizo el cambio de color de todos los elementos que no tenía un contraste suficiente, el cual es de 4.50:1:

![image](https://github.com/user-attachments/assets/235c5394-ea24-4ddf-bdce-680b974d0902)

- Agregar descripciones a las imágenes: Se añadió una descripción a todas las imágenes presentes en la aplicación, incluyendo aquellas que se cargan de forma dinámica desde el Backend. Esto permite que las imágenes sean identificadas y leídas correctamente por las aplicaciones de asistencia para accesibilidad, mejorando la experiencia para personas con discapacidad visual.

![image](https://github.com/user-attachments/assets/cceb1267-daf1-40b1-88cd-4229d46c6ffd)

- Evitar contenido fijo en contenedores de elementos con tamaño variable: Esta recomendación sugiere evitar asignar tamaños fijos a los contenedores que alojan elementos de tamaño variable. Esto se debe a que al aumentar el tamaño de los elementos en pantalla (por ejemplo, para mejorar la visibilidad), un tamaño fijo en el contenedor podría generar conflictos o limitar la correcta visualización del contenido.

![image](https://github.com/user-attachments/assets/e2143bb2-9ab0-4e8d-805f-608fcf1ba563)

- Aumentar el tamaño de los elementos cliqueables: Es necesario que los elementos con los que el usuario puede interactuar, tengan un tamaño mínimo que facilite a los usuarios la interacción, en este caso, esa recomendación es de 48dp.

![image](https://github.com/user-attachments/assets/6a20fe3a-7a5b-4feb-bfe0-e3067012ea6c)

# Velocidad y Estimación Sprint II
A continuación, se muestra la gráfica de velocidad de la iteración II. Se asume que 1PHU = 1 Hora de trabajo:

![imagen](https://github.com/user-attachments/assets/cf294bc5-365b-48ea-9c5c-43cf01c83335)


Al inicio del sprint, se evidenció un ritmo de trabajo más lento de lo esperado, debido a la necesidad de migrar múltiples funciones desarrolladas en el Sprint I, incorporando corrutinas para permitir la ejecución de tareas en hilos en segundo plano y mejorar así el consumo de memoria. Este proceso implicó una revisión exhaustiva del código existente, incluyendo optimizaciones en bucles y estructuras de control, lo que contribuyó a un arranque pausado. Sin embargo, una vez completada esta fase técnica, el equipo logró acelerar significativamente su rendimiento a partir de la segunda semana. La experiencia acumulada en la implementación de historias de usuario del Sprint I facilitó el desarrollo de funcionalidades en este sprint, permitiendo incluso adelantar tareas planificadas para el Sprint III, como la funcionalidad de detallado de coleccionistas. A pesar de que el análisis de perfilamiento y la aplicación de micro-optimizaciones representaban un reto nuevo para el equipo, estos fueron abordados con eficacia, manteniendo una buena velocidad de desarrollo, lo cual se ve reflejado en la finalización exitosa del sprint.

# Micro-optimizaciones aplicadas en la aplicación móvil

Durante el desarrollo y mantenimiento de nuestra aplicación móvil nativa, se realizaron diversas micro-optimizaciones enfocadas en mejorar el rendimiento, reducir el consumo de recursos y mantener una base de código limpia y eficiente en el Sprint III. A continuación, se detallan las principales mejoras implementadas luego de ejecutar el lint de Android:

![imagen](https://github.com/user-attachments/assets/ebb0050c-d9d1-42c3-9612-969ea7ddf608)

---
## 1. Reducción de *Overdraw*

Se identificó un problema de *overdraw* en los archivos `create_album.xml` y `create_track.xml`, donde se estaban pintando múltiples capas del mismo color de fondo, forzando el uso innecesario de GPU y batería.

Se eliminó el atributo:

```
android:background="#FAFAFA"
```

Y las vistas del `create_album` y `create_track` van a utilizar el Background definido en el archivo `themes.xml`:

```
<item name="android:windowBackground">#F4F4F3</item>
```

---
## 2. Eliminación de recursos no utilizados

Usando Android Lint, se eliminaron recursos innecesarios como imágenes, archivos XML y cadenas sin referencias. Además, se removieron importaciones y variables declaradas pero no utilizadas, incluyendo aquellas escritas dentro de ciclos. Esto contribuyó a reducir el tamaño del APK y mejorar la mantenibilidad.

![imagen](https://github.com/user-attachments/assets/240640d3-fc9d-46e9-a03d-4773bd968c0f)

---

# Prácticas para mejorar consumo de memoria

Para optimizar el consumo de memoria, se realizaron dos acciones fundamentales. La primera consistió en eliminar variables declaradas dentro de ciclos, y la segunda, en remover librerías importadas que no estaban siendo utilizadas.

## 1. Funciones sin variables internas en ciclos

En este caso las funciones de `getAlbums()`, `getArtists()` y `getCollectors()` fueron diseñadas de manera que no se declararan múltiples variables dentro de los ciclos. Esta práctica busca reducir la presión sobre el garbage collector, mejorando así la eficiencia en la gestión de memoria. A continuación, se presentan las funciones correspondientes:
```
suspend fun getAlbums() = suspendCoroutine<List<Album>>{ cont->
        requestQueue.add(getRequest("albums",
            { response ->
                val resp = JSONArray(response)
                val list = mutableListOf<Album>()
                for (i in 0 until resp.length()) {
                    val item = resp.getJSONObject(i)
                    val tracks = mutableListOf<Track>()
                    for (j in 0 until item.getJSONArray("tracks").length()) {
                        val track = item.getJSONArray("tracks").getJSONObject(j)
                        tracks.add(Track(id = track.getInt("id"), name = track.getString("name"), duration = track.getString("duration")))
                    }
                    list.add(i, Album(albumId = item.getInt("id"),name = item.getString("name"), cover = item.getString("cover"), recordLabel = item.getString("recordLabel"), releaseDate = item.getString("releaseDate"), genre = item.getString("genre"), description = item.getString("description"), tracks = tracks))
                }
                cont.resume(list)
            },
            {
                cont.resumeWithException(it)
            }))
    }
```
```
suspend fun getArtists() = suspendCoroutine<List<Artist>>{ cont->
        requestQueue.add(getRequest("musicians",
            { response ->
                val resp = JSONArray(response)
                val list = mutableListOf<Artist>()
                for (i in 0 until resp.length()) {
                    val item = resp.getJSONObject(i)
                    list.add(i, Artist(artistId = item.getInt("id"), name = item.getString("name"), image = item.getString("image"), description = item.getString("description"), birthDate = item.getString("birthDate")))
                }
                cont.resume(list)
            },
            {
                cont.resumeWithException(it)
            }))
    }
```
```
suspend fun getCollectors() = suspendCoroutine<List<Collector>>{ cont->
        requestQueue.add(getRequest("collectors",
            { response ->
                val resp = JSONArray(response)
                val list = mutableListOf<Collector>()
                for (i in 0 until resp.length()) {
                    val item = resp.getJSONObject(i)
                    list.add(i, Collector(collectorId = item.getInt("id"), name = item.getString("name"), email = item.getString("email"), telephone = item.getString("telephone")))
                }
                cont.resume(list)
            },
            {
                cont.resumeWithException(it as VolleyError)
            }))
    }
```
## 2. Eliminar de librerías no utilizadas

Se identificaron diversos scripts que importaban librerías que no estaban siendo utilizadas. Estas importaciones innecesarias fueron eliminadas con el fin de optimizar el consumo de memoria. Al reducir la carga de dependencias, el sistema puede utilizar los recursos de manera más eficiente, destinándolos únicamente a los componentes realmente necesarios en tiempo de ejecución.

![imagen](https://github.com/user-attachments/assets/24ea2afb-c4c3-40c7-94d0-d16fe8bf6e05)
![imagen](https://github.com/user-attachments/assets/39e6872e-e169-4734-96d5-bbfd95acedbc)
![imagen](https://github.com/user-attachments/assets/b9b87502-ba21-404a-9f14-f9e8cecf7ad5)
![imagen](https://github.com/user-attachments/assets/37e9c5b8-3c69-48fd-9ad2-bd9f53f5e8a3)

# Prácticas para evitar ARNs

Para los llamados de red en el service adapter de Álbumes, se implementaron nuevas funciones destinadas a enviar información al backend. En particular, se añadieron las funciones `createAlbum` y `addTrack`. Estas funciones fueron desarrolladas utilizando corrutinas, lo que permite realizar las llamadas al backend en hilos distintos al hilo principal (main thread), evitando así su bloqueo. De esta forma, se reduce el riesgo de errores del tipo ANR (Application Not Responding).

Adicionalmente, en el `ViewModel` se definió el constructor necesario para la ejecución de las corrutinas. A continuación, se presenta la función implementada junto con su correspondiente uso en el `ViewModel`, donde se evidencia la inclusión del constructor que habilita el manejo asincrónico de estas operaciones.

## 1. CreateAlbum Service Adapter
```
suspend fun createAlbum(body: JSONObject): JSONObject = suspendCoroutine { cont ->
        val request = postrequest(
            "albums",
            body,
            { response ->
                cont.resume(response)
            },
            { error ->
                cont.resumeWithException(error)
            }
        )
        requestQueue.add(request)
    }
```
## 1.1 CreateAlbum ViewModel
```
fun createAlbum(postParams: Map<String, String>) {
        viewModelScope.launch {
            try {
                val json = JSONObject(postParams)
                albumsRepository.createAlbum(json)
                _albumCreated.postValue(true)
            } catch (e: Exception) {
                _albumCreated.postValue(false)
            }
        }
    }
```
## 2. AddTrack Service Adapter
```
suspend fun addTrack(albumId: Int, track: Track) = suspendCoroutine<Unit> { cont ->
        val body = "{ \"name\": \"${track.name}\", \"duration\": \"${track.duration}\" }"
        try {
            requestQueue.add(
                postRequest("albums/$albumId/tracks", body,
                    { response ->
                        cont.resume(Unit)
                        Log.d("AlbumServiceAdapter", "addTrack: $response")
                    },
                    {
                        cont.resumeWithException(it)
                    })
            )
        } catch (e: Exception) {
            cont.resumeWithException(e)
            Log.e("AlbumServiceAdapter", "Error adding track: ${e.message}", e)
        }
    }
```
## 2.1 AddTrack ViewModel
```
// Function to add a new track to an album
    fun addTrackToAlbum(albumId: Int, trackName: String, trackDuration: String) {
        viewModelScope.launch(Dispatchers.IO) {
            val album = _albums.value?.find { it.albumId == albumId }
            if (album != null) {
                val newTrack = Track(name = trackName, duration = trackDuration)
                album.tracks.add(newTrack)
                albumsRepository.addTrackToAlbum(albumId, newTrack)
            }
        }
    }
```

# Retrospectiva Sprint II

A continuación, se adjunta el enlace de la retrospectiva del Sprint II: [Retrospectiva](https://miro.com/app/board/uXjVI7RbEo8=/?share_link_id=532354766486)


# Archivo APK
A continuación, se adjunta el enlace para descargar el APK de la aplicación: [APK](https://uniandes-my.sharepoint.com/:u:/g/personal/d_andrades_uniandes_edu_co/ETTB7mHvogtNo_apHCI6hNQBnlQyY7-OSRVvQQ7XjWsKTA)