En este apartado se aborda con mayor nivel de detalle la implementación de los patrones arquitectónicos introducidos en el apartado de [Diseño Arquitectónico](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#dise%C3%B1o-arquitect%C3%B3nico).

#  Modelo de datos

El modelo de datos sobre el que se ha trabajado se trata de un modelo relacional, es decir, una forma de representar los datos a través de tablas con tuplas y columnas. Como ya se ha indicado anteriormente, para esta tarea se ha hecho uso de Room. Además, anteriormente ya se ha reflejado el esquema de datos que ha sido volcado sobre las tablas pertinentes. Esto último se puede encontrar en el apartado [Esquema de datos](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#esquema-de-datos). 

#  Implementación de patrones arquitectónicos

## Implementación del Patrón Repository

Para la implementación de este patrón se han añadido dos nuevos fichero JAVA, **UsersRepository.java** y **Repository.java**. Cada uno de estos ficheros implementa la idea de repositorio ya introducida en el apartado de [Patrón Repository](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#patr%C3%B3n-repository).

* **UsersRepository.java**: implementa el repositorio empleado para los usuarios. Este tiene como única dependencia Room, ya que solamente hace uso de UserDAO para el acceso a la información de los usuarios almacenada de forma local. Concretamente, este repositorio mantiene a lo largo de la ejecución de la aplicación dos HashMap que almacenan los distintos usuarios, uno con el nombre de usuario y otro con el email como claves. Ambas estructuras son inicializadas y cargadas con la instanciación del repositorio. Así, las consultas de existencia de credenciales se realizan sobre dichas estructuras con una complejidad de O(1). En el caso de inserciones o borrados, los mapas se actualizan a la par que la información en la base de datos. Por otro lado, como se puede ver en el [Diagrama de componentes](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#diagrama-de-componentes), los ViewModels que hacen uso de este repositorio son:
  * **LoginActivityViewModel**: para la obtención de la lista de usuarios registrados y chequeo de credenciales (nombre de usuario y email) en el inicio de sesión.
  * **RegisterActivityViewModel**: para la obtención de la lista de usuarios registrados y chequeo de credenciales ya existentes que no pueden ser repetidas.
  * **DeleteAccountViewModel**: para la eliminación de un usuario.
  * **ProfileFragmentViewModel**: para obtener la información del usuario actual (el usuario que tiene la sesión iniciada).
* **Repository.java**: implementa el repositorio empleado para la información relativa a las películas y los géneros. Este cuenta con dos dependencias, una a Room y otra a la fuente de datos remota, **FilmsNetworkDataSource.java**.
  * **FilmsNetworkDataSource**: este fichero, localizado en el paquete **API**, implementa la interacción con la API empleada. Esta interacción se basa en la recuperación de las películas populares a través de **FilmsNetworkLoaderRunnable.java**, y en la recuperación de los géneros a través de **GenresNetworkLoaderRunnable.java**. Para el almacenamiento de los datos recuperados se emplean dos **MutableLiveData**, _downloadedFilms_ y _downloadedGenres_.
Así, en la inicialización del repositorio, este se pone a observar los **LiveData** retornados por FilmsNetworkDataSource. De esta forma, cada vez que se devuelven nuevas películas, se insertan en la base de datos siguiendo una política de conflicto por clave única de reemplazo (_REPLACE_). Sin embargo, en la base de datos debe persistir la información de aquellas películas que hayan sido valoradas por, al menos, un usuario. Por esta razón, antes de almacenar la lista de películas devueltas por la API, se eliminan de dicha lista aquellas películas ya almacenadas que hayan sido valoradas. Se evita así perder la información respecto a las valoraciones recibidas.

Por otro lado, de forma similar a cómo se procedía con el UsersRepository, en este nuevo repositorio también se mantienen dos HashMap, uno para las películas favoritas del usuario y otro para las pendientes. Adicionalmente, se tiene un conjunto (_set_) de los identificadores de aquellas películas que ya hayan sido valoradas por el usuario. De nuevo, el objetivo de estas estructuras es realizar consultas con una complejidad de O(1) en lugar de realizar constantemente pequeñas consultas a la base de datos. Respecto a esto, se ha tenido en cuenta que el repositorio se instancia una vez por ejecución de la aplicación. De este modo, como en una misma ejecución de la aplicación se puede iniciar sesión y cerrarla para volver a ingresar con otras credenciales, las estructuras mencionadas deben "resetearse" para almacenar en cada momento las información de las películas asociadas al usuario que ha iniciado la sesión. Para ello, se hace uso del método getUserFilmData() localizado en el propio repositorio. Este último se encarga de limpiar las tres estructuras y cargarlas con la información de las películas pertinentes.

Por último, este repositorio hace uso de dos nuevos **MutableLiveData**, _**genreFilterLiveData**_ y _**titleFilterLiveData**_:
  * **genreFilterLiveData**: LiveData que cambia en función del género que seleccione el usuario a través de los _chip filters_ localizados en _ExploreFragment_. Para ello se han utilizado transformaciones (métodos _setGenre()_ y _getFilmsByGenre()_).
  * **titleFilterLiveData**: LiveData que cambia con la introducción de caracteres en la barra de búsqueda que se encuentra en _ExploreFragment_.

## Implementación del Patrón ViewModel

Para la implementación de este nuevo patrón, se ha comenzado incluyendo los ficheros **AppContainer.java** y **MyApplication.java**:

* **AppContainer.java**: define todas las "dependencias" de la aplicación y su instanciación. Así, se tienen las siguientes dependencias:
  * **FilmsDatabase**: base de datos que incluye todos los DAO con los que interactuar a través de Room.
  * **FilmsNetworkDataSource**: fuente de datos remota basada en la API The Movie Database.
  * **Repository**: repositorio para la información de películas y géneros.
  * **UsersRepository**: repositorio para la información de usuarios.
  * **ViewModelFactory**: patrón _factory_ para la instanciación y retorno de ViewModels.
* **MyApplication.java**: esta clase es la que se ejecuta en primer lugar. Su única misión es instanciar la clase AppContainer.java. La instanciación de esta última supone la instanciación de todas las dependencias ya comentadas.

Hecho lo anterior, se ha definido el fichero **ViewModelFactory.java**, cuya instancia se inicializa en AppContainer.java, como se acaba de comentar. En este fichero ViewModelFactory.java simplemente se ha definido un método que devuelve una nueva instancia del ViewModel pertinente en función de la clase desde la que se invoque. Por ejemplo, para obtener el ViewModel asociado a la actividad HomeActivity, se emplea las dos siguientes sentencias:

`AppContainer appContainer = ((MyApplication) getApplication()).appContainer;`
`homeActivityViewModel = new ViewModelProvider(this, (ViewModelProvider.Factory) appContainer.factory).get(HomeActivityViewModel.class);`

En resumen, se trata de la implementación de un patrón _Factory_ para recuperar instancias de ViewModels.

Por último, tras todo lo anterior, el siguiente paso ha sido el de crear cada uno de los ViewModels necesarios. Concretamente, se ha creado un ViewModel por cada actividad o fragmento, a excepción de AppInfoActivity, ya que esta actividad muestra únicamente información estática acerca de la aplicación desarrollada. A modo de resumen, en los ViewModels creados se han delegado las tareas de acceder a los datos almacenados en Room o la API a través de los repositorios. Es decir, las llamadas a los repositorios se realizan desde estos ViewModels, mientras que las actividades y fragmentos se limitan únicamente a solicitar la información que precisan a dichos ViewModels. Antes de finalizar, cabe destacar los siguientes ViewModels:

* **ExploreFragmentViewModel**: declara 4 LiveData que obtiene desde el repositorio Repository y que son observados desde el fragmento ExploreFragment. Estos 4 LiveData se corresponden con las películas que devuelve la API (_**currentFilms**_), los géneros que devuelve la API (_**currentGenres**_), las películas filtradas por género (_**filmsByGenre**_) y las películas filtradas por título (_**filmsByTitle**_).
* **ItemDetailSocialFragment**: declara un LiveData que obtiene desde el repositorio Repository y que es observado desde el fragmento ItemDetailSocialFragment. Este LiveData se corresponde con los comentarios de la película seleccionada (_**comments**_). En Repository se encuentra el método _getFilmComments()_, encargado de devolver el LiveData en cuestión.

Todo esto aparece reflejado en el [Diagrama de componentes](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#diagrama-de-componentes).

#  Detalles de implementación

En cuanto a otros detalles de implementación a tener en cuenta durante la refactorización, se encuentran los siguientes:

* Previo a la refactorización, todo el código relativo a la interacción con la API se encontraba definido en la actividad LoginActivity. Esto se debía a que únicamente se consultaba a la API en la primera ejecución de la aplicación. En esta primera ejecución se aprovechaba a realizar la carga inicial de datos, que consistía simplemente en obtener la información de la primera página de películas populares y de los géneros. Se decidió incluir esta carga inicial en la actividad de inicio de sesión para aprovechar el tiempo que el usuario empleaba registrándose para recuperar mientras tanto toda la información de la fuente remota y no interferir en su experiencia de usuario una vez iniciada la sesión. Así, con la refactorización se decidió modularizar adecuadamente el código y se volcó esta interacción con la API a los ficheros FilmsNetworkLoaderRunnable.java (para la obtención de las películas) y GenresNetworkLoaderRunnable.java (para la obtención de los géneros), localizados en el paquete **API**. El trabajo con estos dos ficheros se centraliza en **FilmsNetworkDataSource.java**, tal y como se ha explicado anteriormente dentro de la implementación de Repository.java.
* Antes de la refactorización el botón de Reset que se encuentra en ExploreFragment únicamente volvía a mostrar por pantalla las películas ya almacenadas en Room. De esta forma, si se filtraba por título, se podía volver a contemplar la lista completa presionando dicho botón. Tras la refactorización, el comportamiento de este botón difiere ligeramente. Ahora, en vez de mostrar simplemente las películas que ya se tienen almacenadas, se realiza también una petición a la API en busca de posibles nuevas películas populares. Por tanto, este botón se ha asociado al LiveData que mantiene las películas actuales (_currentFilms_) y que es observada desde Repository.