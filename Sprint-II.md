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

# Micro-optimizaciones aplicadas en la aplicación móvil

Durante el desarrollo y mantenimiento de nuestra aplicación móvil nativa, se realizaron diversas micro-optimizaciones enfocadas en mejorar el rendimiento, reducir el consumo de recursos y mantener una base de código limpia y eficiente. A continuación, se detallan las principales mejoras implementadas:

---

## 1. Optimización de `RecyclerView` con `DiffUtil`

En los adaptadores de las entidades **Álbum**, **Artista** y **Coleccionista**, se detectó el uso ineficiente de `notifyDataSetChanged()`, lo que provocaba el redibujado completo de la lista sin ningún tipo de discriminación. Esto afectaba negativamente el rendimiento, especialmente en listas con gran volumen de datos.

Para solucionarlo, se implementó una clase personalizada utilizando `DiffUtil.Callback`, permitiendo detectar con precisión los elementos que realmente cambiaron. Esta lógica fue integrada directamente en el *setter* de la lista, logrando así actualizaciones más eficientes y fluidas.

```kotlin
var albums: List<Album> = emptyList()
    set(value) {
        val diffCallback = AlbumDiffCallback(field, value)
        val diffResult = DiffUtil.calculateDiff(diffCallback)
        field = value
        diffResult.dispatchUpdatesTo(this)
    }
```

Clase auxiliar `DiffUtil.Callback`:

```
class AlbumDiffCallback(
    private val oldList: List<Album>,
    private val newList: List<Album>
) : DiffUtil.Callback() {

    override fun getOldListSize(): Int = oldList.size

    override fun getNewListSize(): Int = newList.size

    override fun areItemsTheSame(oldItemPosition: Int, newItemPosition: Int): Boolean {
        return oldList[oldItemPosition].albumId == newList[newItemPosition].albumId
    }

    override fun areContentsTheSame(oldItemPosition: Int, newItemPosition: Int): Boolean {
        return oldList[oldItemPosition] == newList[newItemPosition]
    }
}
```

---

## 2. Reducción de *Overdraw*

Se identificó un problema de *overdraw* en el archivo `home_fragment.xml`, donde se estaban pintando múltiples capas del mismo color de fondo, forzando el uso innecesario de GPU y batería.

Se eliminó el atributo:

```
android:background="#F4F4F3"
```

Y se reemplazó agregando lo siguiente en el archivo `themes.xml`:

```
<item name="android:windowBackground">#F4F4F3</item>
```

---

## 3. Simplificación del árbol de vistas

En los fragmentos de Álbumes, Artistas y Coleccionistas, se eliminó un `FrameLayout` innecesario que encapsulaba un `LinearLayout`. Esta simplificación redujo la complejidad del renderizado y mejoró el rendimiento visual. Se cambió esto:

```
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    tools:context=".ui.AlbumFragment"
    android:padding="16dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"
        android:padding="20dp">

        <RelativeLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content">
```
Por lo siguiente:

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="20dp"
    tools:context=".ui.AlbumFragment">

    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">
```
---

## 4. Eliminación de recursos no utilizados

Usando Android Lint, se eliminaron recursos innecesarios como imágenes, archivos XML y cadenas sin referencias. Además, se removieron importaciones y variables declaradas pero no utilizadas, incluyendo aquellas escritas dentro de ciclos. Esto contribuyó a reducir el tamaño del APK y mejorar la mantenibilidad.

![imagen](https://github.com/user-attachments/assets/b290b208-35f0-4163-8d79-71e03b6a7a1f)


---

## 5. Manejo de caché local con Room

Se implementó una estrategia de almacenamiento en caché utilizando **Room** y **SQLite**, lo que permite operar sin conexión y disminuir el uso de red innecesario.

Ejemplo de entidad `Album`:

```
@Entity(tableName = "albums_table")
data class Album(
    @PrimaryKey val albumId: Int,
    val name: String,
    val cover: String,
    val releaseDate: String,
    val description: String,
    val genre: String,
    val recordLabel: String
)
```

Interfaz DAO:

```
@Dao
interface ArtistsDao {
    @Query("SELECT * FROM artists_table")
    fun getArtists(): List<Artist>

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insert(artist: Artist)

    @Query("DELETE FROM artists_table")
    suspend fun deleteAll(): Int
}
```

Lógica en el *repository* para gestionar datos remotos y locales:

```
class AlbumRepository(val application: Application, private val albumsDao: AlbumsDao) {
    suspend fun refreshData(): List<Album> {
        val cm = application.baseContext.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager

        return if (cm.activeNetworkInfo?.isConnected == true) {
            try {
                val remoteAlbums = AlbumServiceAdapter.getInstance(application).getAlbums()
                remoteAlbums.forEach { album -> albumsDao.insert(album) }
                remoteAlbums
            } catch (e: Exception) {
                albumsDao.getAlbums()
            }
        } else {
            albumsDao.getAlbums()
        }
    }
}
```

# Archivo APK
A continuación, se adjunta el enlace para descargar el APK de la aplicación: [APK](https://uniandes-my.sharepoint.com/:u:/g/personal/d_andrades_uniandes_edu_co/EZlP45JB8KREvHfkZtUdDT4Bj-djwnwib9fmL_zXa2MKAQ)