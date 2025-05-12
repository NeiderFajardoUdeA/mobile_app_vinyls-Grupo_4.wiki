# Arquitectura de la aplicación

## Modelo de Datos
Acá se presenta el diagrama de datos:
![Arquitectura-Clases drawio](https://github.com/user-attachments/assets/1b3af1fb-7603-41e8-9c16-43e1d5fb5333)

## Diagramas de paquetes

Se propone una arquitectura por capas siguiendo el patrón MVVM, como se muestra en el siguiente diagrama: 

![Arquitectura-Paquetes drawio](https://github.com/user-attachments/assets/e2c18e6d-ca1b-4ce7-82d0-d02fad6f0e33)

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

La estrategia de pruebas está en el siguiente documento: [estrategia_pruebas.pdf](https://github.com/user-attachments/files/20153045/estrategia_pruebas.pdf)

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

# Perfilamiento de la app 

## Información del ejercicio:

Para el ejercicio de perfilamiento en el sprint 2 se utilizaron 3 dispositivos: 
•	Huawei Nova Y91 sistema operativo EMUI 14.2.0
•	Galaxy A35 5G con sistema operativo Android V14
•	Huawei Y9 Prime 2019 sistema operativo EMUI 12.0

En cada dispositivo se ejecutaron los siguientes pasos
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

## Resultados Del Perfilamiento:

### Dispositivo 1.  Huawei Nova Y91 sistema operativo EMUI 14.2.0

**Uso de CPU y memoria:**
Se observa un uso de memoria promedio de 180 MB y un uso de CPU promedio del 10%. Con picos cercanos al 20% de la aplicación. Los picos de procesamiento se dan durante actividades de espera entre las interacciones del usuario (es decir cuando se espera que se pinten los elementos de las vistas tanto de la lista álbum como del detalle). Se observan 2 eventos de garbage colection durante la ejecución

![image](https://github.com/user-attachments/assets/18ea1960-aedf-4ca5-a720-251df03bf15f)

**Uso de Red:**
Se observa un uso de red de máximo 1 kb/s. Con tres momentos de tráfico. El tráfico corresponde al despliegue del listado de álbumes. No hay tráfico de red al desplegar la vista principal lo cual es lógico porque los recursos están almacenados localmente. Tampoco hay tráfico de red al momento de desplegar la vista detalle de un álbum lo cual también es consistente con la arquitectura pues al momento de desplegar el detalle del objeto la información del mismo ya se encuentra en la memoria local (fue consultada a través del repositorio para desplegar el listado) 

![image](https://github.com/user-attachments/assets/b6d42b35-0fdb-4053-8910-0493d9fd51b9)

### Dispositivo 2. Galaxy A35 5G con sistema operativo Android V14

**Uso de CPU y memoria:**
Se observa un uso de memoria promedio de 120 MB y un uso de CPU promedio del 5%. Con picos cercanos al 10% de la aplicación. Estos resultados difieren del dispositivo 1 al parecer por una mayor capacidad y eficiencia del dispositivo pues la franja azul del uso de memoria (funciones nativas) es de apenas 30 MB en promedio mientras en el primer dispositivo es de casi 60 mb.
Al igual que con el dispositivo 1 los picos de procesamiento se dan durante actividades de espera entre las interacciones del usuario. En este caso se observan 3 eventos de garbage colection durante la ejecución

![image](https://github.com/user-attachments/assets/955647ed-4dff-4fc7-b711-27692ff3baa6)

**Uso de Red:**
Sigue el mismo patrón de tres momentos de consumo de red que coinciden con el acceso al listado de álbumes, se observa un uso de red de máximo 2,5 kb/s. En este caso con la particularidad de que el primer acceso al listado presenta el pico más alto de tráfico y los dos accesos posteriores presentan un tráfico menor.

![image](https://github.com/user-attachments/assets/77be1045-8d5e-48d3-9c79-e41ed53f6778)

### Dispositivo 3. Huawei Y9 Prime 2019 sistema operativo EMUI 12.0

**Uso de CPU y memoria:**
Este dispositivo parece ser el más eficiente de los 3 de la prueba, Se observa un uso de memoria promedio alrededor de 50 MB también explicado por la poca capacidad demandada por la capa nativa del dispositivo. En cuanto al % de CPU utilizada se asimila al caso del dispositivo 2. Se observan 3 eventos de garbage colection durante la ejecución

![image](https://github.com/user-attachments/assets/935eeb52-fc16-4cbe-95fa-9c2dc0d8c03a)

**Uso de Red:**
Sigue el mismo patrón identificado en los casos anteriores, pero con picos de consumo más elevados (8kb/s)

![image](https://github.com/user-attachments/assets/1b87a178-c721-4ae9-be88-7343ba7bc9ff)


### Nota: Uso de Batería: 
La versión utilizada de Android Studio refleja la información de batería más que uso de energía de la aplicación. En la información se muestra: La capacidad (% disponible), la carga (velocidad de carga) y la variación medida en microamperios. 
Como todos los ejercicios de perfilamiento se realizaron con el dispositivo conectado a carga (vía USB) no es posible sacar conclusiones del consumo de la aplicación de forma individual. Sin embargo se dejan las evidencias del ejercicio.
 
![image](https://github.com/user-attachments/assets/6ed45147-44ab-4065-9e7b-916d04ce935f)
![image](https://github.com/user-attachments/assets/e313ca07-609e-4da0-9d05-d042e1ded00f)
![image](https://github.com/user-attachments/assets/22772698-b598-4b72-aa91-6a89ed48f6f3)



# Archivo APK
A continuación, se adjunta el enlace para descargar el APK de la aplicación: [APK](https://uniandes-my.sharepoint.com/:u:/g/personal/d_andrades_uniandes_edu_co/EZlP45JB8KREvHfkZtUdDT4Bj-djwnwib9fmL_zXa2MKAQ)
