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

La estrategia de pruebas está en el siguiente documento: [estrategia_pruebas.pdf]()

# Resultados Estrategia de pruebas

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

# Perfilamiento de la app 

# Archivo APK
A continuación, se adjunta el enlace para descargar el APK de la aplicación: [APK]()