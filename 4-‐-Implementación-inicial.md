En esta página se describen las decisiones tomadas para la implemenación de la aplicación, cómo ha sido el proceso y cuál ha sido su resultado _**antes de la refactorización del código**_. Se recomienda visitar las páginas [5 - Refactorización](https://github.com/xFranMe/moviecheck/wiki/5-%E2%80%90-Refactorizaci%C3%B3n) y [6 - Implementación (tras refactorización)](https://github.com/xFranMe/moviecheck/wiki/6-%E2%80%90-Implementaci%C3%B3n-(tras-refactorizaci%C3%B3n)) para compronder los cambios realizados sobre la base aquí expuesta.

# Decisiones tomadas

## Obtención y gestión de los datos

Los datos de las obras audiovisuales que se utilizan y muestran en la aplicación desarrollada son obtenidos a través de la API [The Movie Database](https://developers.themoviedb.org/3/getting-started/introduction). Esta API ha sido seleccionada ya que permite recuperar la mayor parte de la información básica buscada sobre las películas, como el título, la fecha de estreno, su sinopisis o el propio póster artístico, entre otros.

En cuanto al uso de la anterior fuente de datos, se ha decidido realizar únicamente una petición a la API, concretamente cuando la aplicación es ejecutada por primera vez en el dispositivo en el que sea instalada. El motivo de esta decisión es evitar tener que realizar constantemente peticiones y gestionar la información obtenida de forma local a través de Room. Se ha considerado que esta práctica simplificaría el trabajo de los integrantes del grupo durante el proceso de desarrollo para centrar mayores esfuerzos en conceptos propios del desarrollo de aplicaciones en Android. Siguiendo esta misma lógica, se ha decidido emplear únicamente una consulta a la API que devuelve la primera página de películas populares, con un total de 20 elementos. Este aspecto puede ser modificado con gran facilidad especificando más páginas a la hora de realizar dicha petición, pero se ha considerado suficiente para implementar la funcionalidad buscada.

No obstante, una vez realizada toda la lógica, se han contemplado varias ideas relacionadas con este tema para terminar consiguiendo un producto más cercano a lo que sería una "app comercial". Esto se refleja en el apartado de Futuras ampliaciones.

En Detalles de la implementación se aborda con mayor produndidad cómo se ha trabajado con la API.

## Gestión de usuarios

A pesar de tratarse de una aplicación que solo funciona a nivel local, es decir, toda la gestión de datos se realiza en el almacenamiento del dispositivo y no se emplea de forma compartida, como por ejemplo a través de la nube, se ha visto interesante implementar el concepto de perfil. Es decir, para utilizar la aplicación se debe iniciar sesión con una credenciales válidas previamente registradas. Así, cada usuario visualizará y podrá interactuar únicamente con los datos que le correspondan. Por ejemplo, cada usuario tendrá sus propias películas favoritas o pendientes, valoraciones y comentarios. Esto no quita que, por ejemplo, los comentarios de otros usuarios sí que se muestren a todo el público. De esta forma, un usuario concreto podrá ver todos los comentarios publicados para una película, pero solo podrá eliminar los que haya publicado él.

## Orientación de pantalla

Tal y como se indicó en la propuesta inicial, se ha optado por permitir el uso de la aplicación únicamente en modo retrato. Al igual que ocurre con otras aplicaciones actuales, tales como Instagram o Reddit, se ha considerado que el modo retrato es el más óptimo para interactuar con el contenido que se pone a disposición del usuario.

# Detalles de la implementación

A continuación, se exponen detalles considerados importantes e interesantes para comprender adecuadamente cómo ha sido el proceso de implementación, las bases que la sustentan y cómo se han conseguido los distintos casos de uso.

## Esquema de datos

La lógica con la que se ha trabajado en la aplicación se representa a través del siguiente diagrama UML:

![Esquema de datos](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/implementation/MovieCheck_DataSchema_Implemented.jpg)

En el anterior esquema se encuentran los principales tipos de datos con los que se trabaja en la aplicación:

* **Film**: contiene la información que se almacena de cada una de las películas.
  * **filmID**: identificador de la película. Este identificador también se recupera de la API.
  * **title**: título de la película.
  * **poster**: imagen del cartel promocional de la película.
  * **overview**: sinopsis de la trama de la película.
  * **releaseDate**: fecha de estreno de la película.
  * **voteAverage**: valoración media de la película en The Movie Database (TMDB).
  * **totalVotesovieCheck**: número total de votos que la película ha recibido dentro de la aplicación.
  * **totalRatingMovieCheck**: valoración total acumulada que la película ha recibido dentro de la aplicación.
* **User**: contiene la información de cada usuario registrado en la aplicación.
  * **username**: nombre e identificador de usuario. No puede haber dos usuarios con el mismo nombre.
  * **email**: email con el que se registra el usuario. Tampoco puede ser repetido.
  * **password**: contraseña con la que se registra el usuario.
* **Genre**: información de los géneros recuperados de la API.
  * **genreID**: identificador del género.
  * **name**: nombre del género.
* **Rating**: almacena la nota añadida por los usuarios a las películas. Un usuario concreto solo puede valorar una misma película una sola vez. Así, un usuario puede valorar ninguna o muchas películas, y una película puede no ser valorada por ningún usuario o por muchos de ellos.
  * **filmID**: identificador de la película valorada.
  * **username**: nombre del usuario que ha valorado la película.
  * **rating**: nota añadida por el usuario a la película.
* **Favorites**: alamacena las películas marcadas como favoritas por los usuarios. Un usuario puede marcar como favorita ninguna o muchas películas, mientras que una película puede ser marcada como favorita por ninguno o muchos usuarios.
  * **username**: nombre del usuario que ha marcado como favorita la película.
  * **filmID**: identificador de la película marcada como favorita por el usuario.
* **Pendings**: almacena las películas marcadas como pendientes por los usuarios. Un usuario puede marcar como pendiente ninguna o muchas películas, mientras que una película puede ser marcada como pendiente por ninguno o muchos usuarios.
  * **username**: nombre del usuario que ha marcado la película como pendiente.
  * **filmID**: identificador de la película marcada como pendiente por el usuario.
* **Comments**: almacena los comentarios realizados por los usuarios en las películas. Un usuario puede comentar ninguna o muchas películas, mientras que una película puede ser comentada por ninguno o muchos usuarios.
  * **commentID**: identificador del comentario. Este es generado automáticamente a través de Room.
  * **username**: nombre del usuario que ha realizado el comentario.
  * **filmID**: identificador de la película en la que se ha publicado el comentario.
  * **text**: cuerpo del comentario.
* **GenresList**: contiene los géneros asociados a cada una de las películas. Una película tiene asignado uno o más géneros, mientras que un género puede no estar asignado a ninguna película o puede estarlo a muchas.
  * **filmID**: identificador de la película que contiene el género.
  * **genreID**: identificado del género asociado a la película.

## Organización del contenido

A continuación se muestra la organización del contenido del proyecto desde la vista de Android:

![Organización del contenido](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/implementation/archive_folders.png)

* **manifests**: contiene el archivo de manifiesto que describe los componentes de la aplicación.
* **activities**: paquete que contiene las actividades implementadas.
* **adapters**: adaptadores que se han implementado para el contenido de la aplicación.
* **API**: contiene la interfaz necesaria para interactuar con la API de The Movie Database.
* **fragments**: incluye los fragmentos que se emplean en las actividades a excepción de los fragmentos que se utilizan en cada una de las secciones hermanas enlazadas a través de la Bottom Navigation Bar. Estos fragmentos se encuentran dentro de cada paquete localizado en ui. Esta organización venía por defecto con la plantilla de Android Studio que ya incluye la Bottom Navigation Bar.
* **model**: contiene las clases POJO que definen los objetos de la lógica implementada.
* **room**: incluye la clase que define la base de datos y los DAO que permiten la interacción con la misma.
* **sharedInterfaces**: almacena las interfaces java que son empleadas por más de una clase.
* **support**: contiene clases empleadas con fines más específicos. Se tiene lo siguiente:
  * **AppExecutors.java**: clase que permite el uso de hilos en la aplicación.
  * **LevenshteinSearch.java**: clase que define un método cuya misión es calcular la distancia entre dos cadenas, es decir, número de cambios necesarios para transformar una cadena en otra. Este es especialmente útil para implementar la búsqueda por título de las películas.
* **ui**: contiene cuatro paquetes, cada uno de ellos asociado a una de las cuatro secciones que enlaza la Bottom Navigation Bar. Estos incluyen un ViewModel que no ha sido utilizado en el proyecto por el momento.
* **drawable**: incluye todos los iconos que han sido utilizados en la IU de la aplicación. También contiene los selectores que modifican los anteriores iconos en función de detrminadas acciones. Por ejemplo, ic_change_color.xml define el cambio de color de un icono cuando es seleccionado, mientras que ic_favorites.xml cambia un icono de corazón vacío por otro relleno cuando es seleccionado. Esto ha sido especialmente útil para la personalización de la Bottom Navigation Bar a través de los estilos definidos en el archivo _styles.xml_.
* **layout**: contiene todos los layouts definidos para las actividades y los fragmentos de la aplicación.
* **values**: este paquete contiene diversos archivos y paquetes. Los de mayor interés son los siguientes:
  * **colors.xml**: colores definidos para usarlos en la aplicación.
  * **strings**: contiene cuatro archivos XML en los que se definen las cadenas de texto empleadas en la aplicación. Cada uno de ellos se corresponde con un idioma concreto. Así se tiene inglés, español, francés y portugués. De esta forma, en función del idioma del sistema, la aplicación se mostrará en un idioma u otro.
  * **themes**: incluye dos archivos XML, uno para el tema claro de la aplicación y otro para el tema oscuro. De este modo, en función de la configuración del dispositivo en el que se ejecute la app, esta se mostrará en con un tema u otro.

## API & Room

### API

Para la realización de la aplicación se optó por utilizar una de las muchas APIs sobre películas, en concreto la API de [The Movie Database](https://developers.themoviedb.org/3/getting-started/introduction), perteneciente a la página [The Movie DB](https://www.themoviedb.org/).

Sobre dicha API se decidió obtener una colección de películas sobre las cuales se trabajará sobre dentro de la aplicación, en concreto se obtendrán las películas populares del momento, las cuales se pueden ver en la página de [películas populares](https://www.themoviedb.org/movie). Cómo se tratan de películas populares del momento el listado de las mismas puede verse afectado dependiendo de la fecha en la que se acceda a dicha página.

Para el desarrollo y creación de la API se ha utilizado la librería de [retrofit](https://square.github.io/retrofit/). Dicha librería perteneciente al grupo squareup permite realizar consultas HTTP de una forma mucho más sencilla y automática.

Para la utilización de dicha librería ha sido necesario incluir un par de dependencias sobre el Gradle del módulo de la aplicación:

implementation 'com.squareup.retrofit2:retrofit:2.9.0'
implementation 'com.squareup.retrofit2:converter-gson:2.9.0'

La primera de las dependencias es la encargada de reconocer las funciones y atributos de la librería de retrofit.

La segunda de ellas permitirá convertir el JSON obtenido en la consulta a la API al formato GSON con el que se trabajará posteriormente.

Tras incluir las dependencias el siguiente paso ha sido la creación de una interfaz donde se definirán las diferentes operaciones para obtener los datos desde la API.

Dichas operaciones serán de tipo GET ya que únicamente se utilizará la API para obtener datos de ellas y no mandar respuesta alguna.

Se realizarán dos operaciones para la recopilación de datos de la API, la primera de estas será encargada de obtener el listado de películas populares mencionado anteriormente, la segunda de las operaciones se encargará de obtener un listado con toda la información de los géneros de películas.

Dentro de la aplicación dichas operaciones serán llamadas la primera vez que se inicie la aplicación, siempre y cuando la base de datos se encuentre sin información.
Se tomó esta decisión para reducir las operaciones de obtención de datos remotos, además de añadir un nivel de simplicidad a la aplicación ya que así únicamente se trabajará con un listado fijo de películas las cuales serán almacenadas de forma local dentro de una base de datos.

### Room

Toda la información obtenida a través de las operaciones de retrofit se añadirá a una base de datos local que será gestionada mediante [Room](https://developer.android.com/training/data-storage/room?hl=es-419).

Room se trata de una librería de persistencias encargada de ofrecer una pequeña capa de abstracción entre la aplicación de una base de datos local de tipo SQLite, lo que reducirá en gran medida el acceso y trabajo con los datos locales que se almacenan mediante la aplicación, como serán los usuarios, las películas o los comentarios y valoraciones sobre películas que brinden dichos usuarios.

Para la utilización de Room será necesario añadir una serie de dependencias que permitan importar y reconocer las operaciones soportadas por la librería:

implementation "androidx.room:room-runtime:2.4.3"
annotationProcessor "androidx.room:room-compiler:2.4.3"

En este caso room ofrece un sistema de capas que realizará todo el trabajo de datos:

![Room](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/implementation/room.png)

En la capa superior se encuentra la base de datos donde se almacenará toda la información local de la aplicación.

En la segunda capa se encuentran los conocidos DAOs que se tratan de unas interfaces donde se definirán todas las operaciones que permitirán trabajar con los datos que se almacenarán dentro de la base de datos.

En la tercera capa se encuentran las entidades, que se tratan de clases Java donde se definirán los atributos y métodos de los elementos de la aplicación, como pueden ser los usuarios o las películas.

Para la definición de la base de datos se creará una clase de tipo Java donde se incluirán las entidades que formarán las tablas de la base de datos.

Dicha clase será de tipo abstracta y seguirá el patrón de diseño Singleton, el cual permitirá crear una única instancia de la base de datos, para evitar posibles problemas en la integridad de la información local de la aplicación.

Además de ello se deberán definir una clase de tipo abstracta por cada patrón DAO definido en la aplicación, estas funciones permitirán utilizar las operaciones DAO que se definan sobre cada una de las entidades de la aplicación.

Como se mencionó anteriormente un [DAO ](https://developer.android.com/training/data-storage/room/accessing-data?hl=es-419)es una interfaz donde se definen las diferentes operaciones que se realizarán sobre la base de datos.

Para declarar las operaciones es necesario utilizar las etiquetas @Insert, @Update, @Delete, que se corresponden con las operaciones de inserción, actualización y borrado de tuplas de la base de datos.

Además de las etiquetas anteriores, se puede utilizar la etiqueta @Query que permite realizar cualquier tipo de consulta definida como un String en la cabecera de la etiqueta. Este tipo de etiqueta también permite utilizar parámetros que permitirán realizar operaciones con filtrados.

Posteriormente todas las operaciones definidas dentro de las interfaces del DAO podrán ser llamadas a través de una instancia la base de datos, para realizar la consulta que se requiera.

## Diagrama de módulos

![Diagrama de módulos](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/implementation/Diagrama%20de%20componentes%20ASEE.png)

## Aspectos de interés de la implementación de los módulos

A continuación, de forma breve se indican los aspectos más interesantes y destacables de la implementación de la aplicación. Posteriormente, se pasará a describir cómo se ha abordado cada caso de uso.

### Inicio de sesión y Registro

A través de las actividades LoginActivity y RegisterActivity se permite el acceso de los usuarios de la aplicación. La aplicación ha sido configurada para que LoginActivity sea la actividad principal, por lo que cada vez que es lanzada se deberá pasar a través del login. Sin embargo, se ha implementado un inicio de sesión automático, es decir, una vez el usuario inicia sesión, su nombre de usuario es guardado como una preferencia compartida (SharedPreference). Esta mantien la "sesión" del usuario. Así, cuando se cierra sesión o se elimina la cuenta, dicha preferencia es eliminada. De esta forma, cada vez que se lanza la app, se ejecuta la actividad LoginActivity y esta se encarga de comprobar el estado de dicha preferencia. En caso de ue encuntre un valor para el nombre de usuario, la aplicación iniciará sesión automáticamente y pasará a HomeActivity, permitiendo interactuar ya con el contenido principal de la aplicación. En caso de no encontrar valor alguno en las preferenciias, no se pasará a HomeActivity y el usuario deberá introducir sus credenciales o registrarse.

Por otro lado, la comprobación de credenciales, tanto en el inicio de sesión como en el registro, no se realiza contra la base de datos. Concretamente, se realiza una única consulta que devuelve una lista con todos los usuarios dados de alta en el sistema. Esta lista se vuelca sobre dos mapas Hash, uno con el nombre de usuario como clave y otro con el email como clave. Así, cualquier comprobación se realiza sobre los mapas a la hora de introducir las credenciales. Estos mapas son serializados para poder compartirlos con la actividad de registro a través de un Intent.

### Información viva del usuario

Para evitar realizar constantemente consultas a la base de datos para recuperar información y en función de ella realizar una u otra acción, se ha decidido crear una clase JAVA, UserFilmsData, que implemente el patrón Singleton para mantener una única instancia de la información útil relacionada con el usuario que ha iniciado sesión. Esta clase contiene dos mapas Hash, uno para las películas marcadas como favoritas por el usuario y otro para las marcadas como pendiente. Adicionalmente se incluye un conjunto que contiene el identificador de la películas que el usuario ya ha valorado (y que, por tanto, ya no puede valorar). Estas tres estructuras son cargadas al lanzar la aplicación una vez se llega a HomeActivity tras el login o el registro. De esta forma, estas estructuras son las consultadas para mostrar las películas favoritas, las pendientes y para habilitar o no el botón de añadir valoración.

Otro aspecto importante es que estas estructuras se actualizan a la par que la base de datos, es decir, si el usuario marca una película como favorita o pendiente, esta se añade al mapa Hash correspondiente y también se actualiza la base de datos. Lo mismo ocurre, por ejemplo, al desmarcar una obra ya sea como favorita o pendiente y con las valoraciones. Se evita así una actualización final de la base de datos que podría suponer un problema de rendimiento en ciertas ocasiones.

### Carga inicial de datos

Para evitar realizar la petición de obtención de las películas a la API y guardar la información en la base de datos cada vez que se ejecuta la aplicación, se ha realizado una comprobación inicial del estado de la base de datos. La idea básica es recuperar de la base de datos una lista con todas las películas almacenadas. Si esta lista está vacía, quiere decir que es la primera vez que se ejecuta la aplicación, por lo que se procederá con la petición a la API y la carga de la base de datos. En caso contrario, si la lista no está vacía no se hace nada.

En un inicio esta carga se decidió hacer en HomeActivity, ralentizando la primera ejecución de la aplicación al tardar en aparecer las películas en la IU. Para solventar esto, se ha considerado buena idea llevar todo el proceso comentado anteriormente a la actividad de LoginActivity. Esto se debe a que la actividad de login es la primera que se ejecuta, por lo que la recuperación de los datos, en caso de ser necesario, comienza a realizarse desde el primer momento. Además, si se trata de la primera ejecución, el usuario está obligado a introducir todas sus credenciales en el registro, por lo que se dispone del tiempo suficiente para cargar toda la información sin que esto influya en la experiencia de usuario.

### Reutilización de adaptador

Debido a que la IU de la sección de Favoritos y Pendientes muestra la misma información, se ha decidido emplear un único adaptador para las RecyclerViews empleadas en cada una de las pantallas (FavoritesFragment y PendingsFragment). Esto ha supuesto que los elementos de la IU definidos en los archivos XML de layout pertinentes deban presentar los mismos identificadores. Se ha conseguido así un adaptador reutilizable que debe tomar como parámetro el layout sobre el que se aplica.