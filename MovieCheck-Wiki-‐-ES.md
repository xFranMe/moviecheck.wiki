# Introducción

Partiendo del marco básico de requisitos impuesto por el profesorado de las asignaturas mencionadas anteriormente, se ha decidido orientar el tema del proyecto a la gestión de preferencias del usuario en cuanto a obras cinematográficas.

Teniendo en cuenta la temática seleccionada, en las siguientes secciones se procede a detallar cómo ha sido la elaboración del proyecto y qué decisiones se han ido tomando a lo largo de la misma. Se parte así desde su etapa más temprana, en la que solo se tiene una simple idea, pasando posteriormente por el análisis de los casos de uso, la metodología seguida, el diseño de la interfaz de usuario y su implementación, entre otros. Todo ello hasta llegar a un producto final de forma ordenada, coherente y que aporte valor añadido al usuario final.

# Propuesta Inicial

La idea de partida es la construcción de una aplicación que permita al usuario consultar y organizar de forma sencilla listas formadas por sus películas y series favoritas y pendientes por ver. Además, se permitirá la interacción con el resto de usuarios a través de valoraciones y comentarios públicos integrados en la propia aplicación. Esta idea se aborda con mayor profundidad en los siguientes subapartados. 

## Motivación

Además del cine tradicional, a raíz de la muy reciente proliferación de plataformas digitales de contenido audiovisual y servicios en streaming, tales como Netflix, Disney+ o HBO, la persona de a pie cuenta cada vez con un mayor abanico de opciones a la hora de acceder a películas y series de televisión.

A partir de la anterior diversidad, se ha considerado de gran interés centralizar la gestión de este tipo de ocio en una única aplicación móvil que permita al usuario tratar con gran versatilidad sus preferencias en cuanto al contenido disponible, ya sea guardando sus obras favoritas, aquellas que tiene pendiente por ver o aportando sus propias valoraciones como referencia para el resto de usuarios.

##  Descripción de la idea

Por tanto, atendiendo a la motivación expuesta, el objetivo principal de este proyecto es la consecución de un sistema que sea capaz de ofrecer al usuario un servicio de creación de listas sobre el contenido audiovisual disponible (que será accedido a través de una fuente de datos remota), priorizando películas y series de televisión. De esta forma, además de poder consultar información básica sobre cada obra, el usuario podrá manejar dichas listas para organizar a través de ellas sus obras favoritas y cuáles tiene pendiente por ver. Adicionalmente, se busca que cada persona pueda compartir y expresar su opinión respecto a las obras contempladas, por lo que se podrá interactuar con un sistema de comentarios y valoraciones público para el resto de usuarios. Se quiere llegar así una herramienta simple, pero versátil, que facilite al usuario organizar el contenido disponible a lo largo de las múltiples plataformas digitales comentadas con anterioridad.

##  Funcionalidades principales

A continuación, se presentan con mayor detalle las funcionalidades principales de la aplicación. Al hacer uso del término “obra” se está haciendo referencia a películas y series indistintamente.  

* Consultar la información en detalle de una obra, como su título, año de publicación, director, reparto, sinopsis, etc.
* Buscar una obra concreta por título para acceder a su información directamente.
* Filtrar las obras listadas por género y otros atributos de interés, como valoración.
* Añadir una obra a la lista de “Favoritos”. Así, un usuario podrá mantener una colección con las obras que más le han gustado.
* Añadir una obra a la lista de “Pendientes”. Todo usuario podrá guardar aquellas obras que aún no ha visto, pero que le gustaría hacerlo en un futuro.
* Valorar una obra. La valoración de los usuarios (en una escala del 1 al 10) puede resultar de interés para que otros usuarios se fijen en obras no tan conocidas. 
* Añadir un comentario sobre una obra. Se podrá así compartir cualquier opinión con el resto de usuarios de la aplicación.

# Análisis

En esta ocasión se indican todos los casos de uso que conforman la aplicación introducida. Se presentan así dos tipos de casos de uso: los casos de uso estructurales, que son aquellos que implican la creación de una nueva estructura en el modelo de base de datos, y los casos de uso no estructurales. Adicionalmente, se abordan los requisitos funcionales y no funcionales que también han sido tenidos en consideración.

##  Casos de Uso Estructurales

* Crear usuario
* Marcar obra como “Favorita”
* Marcar obra como “Pendiente”
* Añadir comentario
* Añadir valoración
* Obtener datos procedentes de una API remota

##  Casos de Uso No-Estructurales

* Eliminar usuario
* Añadir pantalla de detalle de usuario (Consultar usuario)
* Eliminar comentario
* Añadir pantalla de detalle de una obra (Consultar obra)
* Añadir tabs para navegar dentro del detalle de una obra
* Desmarcar obra como "Favorita"
* Desmarcar obra como "Pendiente"
* Añadir pantalla de visualización de una lista (“Favoritos” y “Pendientes”)
* Añadir filtros de búsqueda por título y etiquetas.
* Añadir pantalla "Acerca de"

## Requisitos funcionales

En lo que respecta a requisitos funcionales, se tiene que un usuario deberá registrarse para poder contar con unas credenciales con las que acceder a la app. Además, en caso de que lo desee, también podrá eliminar toda la información de su perfil para tramitar así su baja del sistema.

Una vez dentro de la app, el usuario podrá consultar una lista con los últimos estrenos del momento. A través de esta lista, o buscando un título concreto, podrá consultar la información en detalle de las obras. Se incluye también la posibilidad de aplicar filtros para facilitar la tarea de búsqueda.

Adicionalmente, se podrán marcar obras como “Favoritas” y “Pendientes”. Se da lugar así a la creación de las dos listas pertinentes, las cuáles podrán ser visualizadas y editadas (desmarcar una obra como “Favorita” y/o “Pendiente”). A través de estas listas podrá consultarse también el detalle de las obras, desde el cuál se podrán otorgar las valoraciones y publicar los comentarios deseados.

## Requisitos no funcionales

Por su parte, los requisitos no funcionales definidos se engloban en los siguientes puntos:

* **Usabilidad**: la interacción con la interfaz de usuario debe ser simple e intuitiva para lograr gestionar el propósito de la misma con versatilidad.
* **Disponibilidad**: se pretende que la aplicación mantenga sus servicios operativos durante el mayor periodo de tiempo posible.
* **Tiempo de respuesta**: al recuperar datos a través de una API se debe tratar de dar una respuesta lo antes posible al usuario.
* **Integridad**: los datos mostrados en todo momento deben ser correctos y estar actualizados.
* **Rendimiento**: se busca una baja utilización de los recursos disponibles (por ejemplo, en el uso de la batería y memoria principal) al tratarse básicamente de una aplicación de gestión y consulta.

# Diseño de la Interfaz de Usuario - Propuesta Inicial

En este apartado se proporciona un primer vistazo a la organización y al posible diseño de las pantallas de la aplicación a desarrollar que se ha considerado como propuesta inicial.

##  Mapa de Navegación

### Pantallas

En un inicio, las pantallas consideradas han sido las listadas a continuación:

* **Inicio de sesión**: permite al usuario iniciar sesión con sus credenciales (nombre de usuario o correo electrónico, y contraseña). En caso de no disponer de una cuenta, se da la opción de acceder a la pantalla de registro.
* **Registro**: permite darse de alta en el sistema introduciendo un nombre de usuario no existente, una dirección de correo electrónico válida y no repetida, y una contraseña válida (que habrá que repetir para verificar que el usuario no se ha equivocado a la hora de introducirla).
* **Explorar (Home)**: muestra por defecto los últimos estrenos haciendo uso de una vista de cuadrícula. Desde esta pantalla se pueden aplicar filtros sobre etiquetas o buscar una obra concreta por título. Pulsando sobre cualquiera de los items en esta vista se puede acceder a su vista en detalle.
* **Favoritos**: muestra las obras marcadas como favoritas por el usuario. Para ello, se emplea una vista de lista desde la que se podrá acceder al detalle de cada uno de los items. Además, desde la propia lista se podrá desmarcar un item como favorito.
* **Pendientes**: de forma similar a la pantalla anterior, presenta una vista de lista con las obras marcadas como pendientes, pudiendo acceder al detalle de cada una de ellas pulsando sobre el item en cuestión. También permitirá desmarcar una obra como pendiente.
* **Detalle de obra**: esta pantalla cuenta con dos _tabs_. El primero de ellos (Tab Info), muestra la información básica de la obra (título, fecha de estreno, duración, valoración, etiquetas y sinopsis) junto a dos botones que permitirán al usuario marcar (o desmarcar) dicha obra como favorita o pendiente. Por otro lado, el segundo tab (Tab Social) contiene los comentarios realizados por los usuarios y su valoración media, permitiendo al usuario otorgar su propia valoración (si no lo había hecho ya).
* **Perfil de usuario**: permite consultar la información básica del usuario (nombre de usuario, dirección de correo electrónico y contraseña) y eliminar la cuenta del sistema.

### Componentes de diseño

En la aplicación se pretendían emplear dos componentes muy diferenciados. Por un lado, se quería emplear una **_Bottom Navigation Bar_** para que el usuario pudiese moverse entre las principales funcionalidades de la app. En este caso, se tendrían cuatro destinos: Explorar, Favoritos, Pendientes y Perfil de usuario.

Por otro lado, se quería incluir también algo similar a una **_App Bar_** con la que indicar en todo momento el nombre de la sección en la que se encuentra el usuario. Este componente también tendría incrustado una herramienta de búsqueda por título y etiqueta.

### Patrones

En la interfaz diseñada se incluyeron los siguientes patrones:

* **Botones**: empleados para confirmar acciones que requieren la introducción de datos y para marcar/desmarcar obras como favoritas y/o pendientes.
* **Listas**: como ya se ha comentado, se emplean dos vistas de lista para las pantallas de “Favoritos” y “Pendientes”. Esto se debe a que su objetivo es el de mostrar de forma simple una colección de items relacionados.
* **_Grid_ o Rejilla**: vista de cuadrícula, rejilla o _grid_ en la pantalla de “Explorar”. De nuevo, con el objetivo de mostrar una colección. Se decidió optar por este patrón en lugar de una lista ya que la vista de cuadrícula suele resultar más llamativa al usuario. Además, lo que interesa mostrar en esta pantalla es el póster (o cartel) y título de cada una de las obras, por lo que es una muy buena opción para resaltar estos elementos.
* **_Tabs_**: empleadas para navegar entre la información (Tab Info) y los comentarios de una obra dentro de su vista de detalle (Tab Social).

### Diagrama

Ignorando las pantallas de Inicio de sesión y Registro, el diagrama resultante de la propuesta inicial es el siguiente:

![Mapa de Navegación](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/initial_proposal/mapa_navegacion_inicial.png)

##  Mock-UP

El Mock-Up de la aplicación presentado en un inicio consiste en un prototipo interactivo realizado con la herramienta de Justinmind. En este [enlace](https://drive.google.com/file/d/12Tfz-K5kiAiWnUCHkIHOUEWBtA1l1GAm/view?usp=sharing) se puede acceder a la carpeta que contiene dicho prototipo. Para ejecutarlo es suficiente con abrir en un navegador el archivo _index.html_ una vez descargado y descomprimido el fichero enlazado.

Inicialmente, se pensó la aplicación para que fuese ejecutada únicamente en modo retrato (_portrait_), como podría ser el caso de aplicaciones como Instagram o Reddit. Además, quedó abierta la posibilidad de adaptarla a dispositivos con pantallas grandes. A continuación se ofrece la alternativa que se contempló para integra la pantalla Detalle de una obra con la vista de cuadrícula de la pantalla Explorar. De forma similar se procedería con las pantallas Favoritos y Pendientes.

![Pantallas Originales](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/initial_proposal/PantallasOriginales.png)

Como resultado de combinar las dos pantallas anteriores se tiene lo siguiente:

![Pantalla Grande](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/initial_proposal/PantallaGrande.png)

### Mock-UP + Navegación

En este apartado se muestra un diagrama que refleja cómo se realizaría la navegación entre las distintas pantallas presentadas en el Mock-Up. En él, las conexiones dibujadas en verde representan los cambios de pantalla, es decir, acciones realizadas sobre la interfaz que "cambian" al usuario de ubicación. El resto de colores representan acciones que afectan a la pantalla en la que se encuetra el usuario, como por ejemplo, añadir un comentario, eliminar una obra de favoritos, introducir una valoración, etc.

![MockUp + Navegación](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/initial_proposal/ASEE_GB01_Mockup_inicial.png)

# Diseño de la Interfaz de Usuario - Trabajo desarrollado

Partiendo de los aspectos considerados inicialmente que han sido expuestos a lo largo de la sección anterior y teniendo en cuenta la retroalimentación recibida por parte del profesorado de las asignaturas, a continuación se presenta el trabajo desarrollado relativo al diseño de la interfaz de usuario de la aplicación. Tras esto, se abordarán detalles más concretos de cómo ha sido la implementación.

##  Mapa de Navegación

### Pantallas

Las pantallas que se han incluido en la aplicación son las siguientes. La mayor parte de ellas coinciden con las pantallas consideradas inicialmente, presentando prácticamente la misma información y llevando a cabo las mismas funciones. En este sentido, la presentación visual de la aplicación deseada y su navegación se han alcanzado satisfactoriamente.

Dichas pantallas son las siguientes:

* **Inicio de sesión**: permite al usuario iniciar sesión con sus credenciales (nombre de usuario o correo electrónico, y contraseña). En caso de no disponer de una cuenta, se da la opción de acceder a la pantalla de registro.
* **Registro**: permite darse de alta en el sistema introduciendo un nombre de usuario no existente, una dirección de correo electrónico válida y no repetida, y una contraseña válida (que habrá que repetir para verificar que el usuario no se ha equivocado a la hora de introducirla).
* **Explorar (Home)**: muestra por defecto los estrenos más populares haciendo uso de una vista de cuadrícula. Pulsando sobre cualquiera de los items en esta vista se puede acceder a su vista en detalle. Desde esta pantalla se busca aplicar filtros sobre etiquetas o buscar una obra concreta por título.
* **Favoritos**: muestra las obras marcadas como favoritas por el usuario. Para ello, se emplea una vista de lista desde la que se podrá acceder al detalle de cada uno de los items. Además, desde la propia lista se puede desmarcar un item como favorito.
* **Pendientes**: de forma similar a la pantalla anterior, presenta una vista de lista con las obras marcadas como pendientes, pudiendo acceder al detalle de cada una de ellas pulsando sobre el item en cuestión. También permite desmarcar una obra como pendiente.
* **Detalle de obra**: esta pantalla cuenta con dos _tabs_. El primero de ellos (Tab Info), muestra la información básica de la obra (título, fecha de estreno, valoración global y valoración de usuarios de MovieCheck, etiquetas y sinopsis) junto a dos botones que permitirán al usuario marcar (o desmarcar) dicha obra como favorita o pendiente. Por otro lado, el segundo tab (Tab Social) contiene los comentarios realizados por los usuarios y su valoración media de MovieCheck, permitiendo al usuario otorgar su propia valoración (si no lo había hecho ya).
* **Perfil de usuario**: permite consultar la información básica del usuario (nombre de usuario, dirección de correo electrónico y contraseña) y eliminar la cuenta del sistema. A través de esta pantalla se ha habilitado la opción de consultar información básica acerca de la app.

### Componentes de diseño

Se han empleado los dos componentes considerados desde un inicio. Por un lado, se tiene una **_Bottom Navigation Bar_** para que el usuario pueda moverse entre las principales funcionalidades de la app, siendo los destinos los siguientes: Explora, Favoritos, Pendientes y Perfil de usuario.

Por otro lado, también se ha incluido una **_App Bar_** con la que indicar en todo momento el nombre de la sección en la que se encuentra el usuario.

### Patrones

Los patrones empleados coinciden exactamente con los propuestos anteriormente. A modo informativo, se vuelven a presentar a continuación:

* **Botones**: empleados para confirmar acciones que requieren la introducción de datos y para marcar/desmarcar obras como favoritas y/o pendientes.
* **Listas**: como ya se ha comentado, se emplean dos vistas de lista para las pantallas de “Favoritos” y “Pendientes”. Esto se debe a que su objetivo es el de mostrar de forma simple una colección de items relacionados.
* **_Grid_ o Rejilla**: vista de cuadrícula, rejilla o _grid_ en la pantalla de “Explorar”. De nuevo, con el objetivo de mostrar una colección. Se decidió optar por este patrón en lugar de una lista ya que la vista de cuadrícula suele resultar más llamativa al usuario. Además, lo que interesa mostrar en esta pantalla es el póster (o cartel) y título de cada una de las obras, por lo que es una muy buena opción para resaltar estos elementos.
* **_Tabs_**: empleadas para navegar entre la información (Tab Info) y los comentarios de una obra dentro de su vista de detalle (Tab Social).

### Diagrama

El diagrama resultante no ha variado, puesto que, como ya se ha comentado, se ha desarrollado la aplicación de forma fiel a la idea que se tenía en mente y que se ha presentado en la sección anterior. Por ello, aquí se vuelve a incluir el mismo diagrama: 

![Mapa de Navegación](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/initial_proposal/mapa_navegacion_inicial.png)

##  IU + Navegación

Anteriormente se presentó un Mock-Up de la aplicación para echar un primer vistazo a cómo sería su aspecto visual y la interacción con los distintos elementos de la IU permitiendo la navegación. En este caso no se incluye un nuevo Mock-Up, puesto que la aplicación ya está disponible en GitHub para su acceso. Es por ello que, a continuación, únicamente se incluye el diagrama que refleja cómo se realiza la navegación entre las distintas pantallas implementadas en la aplicación. 

![IU + Navegación](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/implementation/Mockup_IU.svg)

# Implementación

En esta sección se describen las decisiones tomadas para la implemenación de la aplicación, cómo ha sido el proceso y cuál ha sido su resultado. De forma adicional, se presentan posibles ampliaciones se ven con buenos ojos en vista a un futuro.

## Decisiones tomadas

### Obtención y gestión de los datos

Los datos de las obras audiovisuales que se utilizan y muestran en la aplicación desarrollada son obtenidos a través de la API [The Movie Database](https://developers.themoviedb.org/3/getting-started/introduction). Esta API ha sido seleccionada ya que permite recuperar la mayor parte de la información básica buscada sobre las películas, como el título, la fecha de estreno, su sinopisis o el propio póster artístico, entre otros.

En cuanto al uso de la anterior fuente de datos, se ha decidido realizar únicamente una petición a la API, concretamente cuando la aplicación es ejecutada por primera vez en el dispositivo en el que sea instalada. El motivo de esta decisión es evitar tener que realizar constantemente peticiones y gestionar la información obtenida de forma local a través de Room. Se ha considerado que esta práctica simplificaría el trabajo de los integrantes del grupo durante el proceso de desarrollo para centrar mayores esfuerzos en conceptos propios del desarrollo de aplicaciones en Android. Siguiendo esta misma lógica, se ha decidido emplear únicamente una consulta a la API que devuelve la primera página de películas populares, con un total de 20 elementos. Este aspecto puede ser modificado con gran facilidad especificando más páginas a la hora de realizar dicha petición, pero se ha considerado suficiente para implementar la funcionalidad buscada.

No obstante, una vez realizada toda la lógica, se han contemplado varias ideas relacionadas con este tema para terminar consiguiendo un producto más cercano a lo que sería una "app comercial". Esto se refleja en el apartado de Futuras ampliaciones.

En Detalles de la implementación se aborda con mayor produndidad cómo se ha trabajado con la API.

### Gestión de usuarios

A pesar de tratarse de una aplicación que solo funciona a nivel local, es decir, toda la gestión de datos se realiza en el almacenamiento del dispositivo y no se emplea de forma compartida, como por ejemplo a través de la nube, se ha visto interesante implementar el concepto de perfil. Es decir, para utilizar la aplicación se debe iniciar sesión con una credenciales válidas previamente registradas. Así, cada usuario visualizará y podrá interactuar únicamente con los datos que le correspondan. Por ejemplo, cada usuario tendrá sus propias películas favoritas o pendientes, valoraciones y comentarios. Esto no quita que, por ejemplo, los comentarios de otros usuarios sí que se muestren a todo el público. De esta forma, un usuario concreto podrá ver todos los comentarios publicados para una película, pero solo podrá eliminar los que haya publicado él.

### Orientación de pantalla

Tal y como se indicó en la propuesta inicial, se ha optado por permitir el uso de la aplicación únicamente en modo retrato. Al igual que ocurre con otras aplicaciones actuales, tales como Instagram o Reddit, se ha considerado que el modo retrato es el más óptimo para interactuar con el contenido que se pone a disposición del usuario.

## Detalles de la implementación

A continuación, se exponen detalles considerados importantes e interesantes para comprender adecuadamente cómo ha sido el proceso de implementación, las bases que la sustentan y cómo se han conseguido los distintos casos de uso.

### Esquema de datos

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

### Organización del contenido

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

### API & Room

#### API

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

#### Room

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

### Diagrama de módulos

![Diagrama de módulos](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/implementation/Diagrama%20de%20componentes%20ASEE.png)

### Aspectos de interés de la implementación de los módulos

A continuación, de forma breve se indican los aspectos más interesantes y destacables de la implementación de la aplicación. Posteriormente, se pasará a describir cómo se ha abordado cada caso de uso.

#### Inicio de sesión y Registro

A través de las actividades LoginActivity y RegisterActivity se permite el acceso de los usuarios de la aplicación. La aplicación ha sido configurada para que LoginActivity sea la actividad principal, por lo que cada vez que es lanzada se deberá pasar a través del login. Sin embargo, se ha implementado un inicio de sesión automático, es decir, una vez el usuario inicia sesión, su nombre de usuario es guardado como una preferencia compartida (SharedPreference). Esta mantien la "sesión" del usuario. Así, cuando se cierra sesión o se elimina la cuenta, dicha preferencia es eliminada. De esta forma, cada vez que se lanza la app, se ejecuta la actividad LoginActivity y esta se encarga de comprobar el estado de dicha preferencia. En caso de ue encuntre un valor para el nombre de usuario, la aplicación iniciará sesión automáticamente y pasará a HomeActivity, permitiendo interactuar ya con el contenido principal de la aplicación. En caso de no encontrar valor alguno en las preferenciias, no se pasará a HomeActivity y el usuario deberá introducir sus credenciales o registrarse.

Por otro lado, la comprobación de credenciales, tanto en el inicio de sesión como en el registro, no se realiza contra la base de datos. Concretamente, se realiza una única consulta que devuelve una lista con todos los usuarios dados de alta en el sistema. Esta lista se vuelca sobre dos mapas Hash, uno con el nombre de usuario como clave y otro con el email como clave. Así, cualquier comprobación se realiza sobre los mapas a la hora de introducir las credenciales. Estos mapas son serializados para poder compartirlos con la actividad de registro a través de un Intent.

#### Información viva del usuario

Para evitar realizar constantemente consultas a la base de datos para recuperar información y en función de ella realizar una u otra acción, se ha decidido crear una clase JAVA, UserFilmsData, que implemente el patrón Singleton para mantener una única instancia de la información útil relacionada con el usuario que ha iniciado sesión. Esta clase contiene dos mapas Hash, uno para las películas marcadas como favoritas por el usuario y otro para las marcadas como pendiente. Adicionalmente se incluye un conjunto que contiene el identificador de la películas que el usuario ya ha valorado (y que, por tanto, ya no puede valorar). Estas tres estructuras son cargadas al lanzar la aplicación una vez se llega a HomeActivity tras el login o el registro. De esta forma, estas estructuras son las consultadas para mostrar las películas favoritas, las pendientes y para habilitar o no el botón de añadir valoración.

Otro aspecto importante es que estas estructuras se actualizan a la par que la base de datos, es decir, si el usuario marca una película como favorita o pendiente, esta se añade al mapa Hash correspondiente y también se actualiza la base de datos. Lo mismo ocurre, por ejemplo, al desmarcar una obra ya sea como favorita o pendiente y con las valoraciones. Se evita así una actualización final de la base de datos que podría suponer un problema de rendimiento en ciertas ocasiones.

#### Carga inicial de datos

Para evitar realizar la petición de obtención de las películas a la API y guardar la información en la base de datos cada vez que se ejecuta la aplicación, se ha realizado una comprobación inicial del estado de la base de datos. La idea básica es recuperar de la base de datos una lista con todas las películas almacenadas. Si esta lista está vacía, quiere decir que es la primera vez que se ejecuta la aplicación, por lo que se procederá con la petición a la API y la carga de la base de datos. En caso contrario, si la lista no está vacía no se hace nada.

En un inicio esta carga se decidió hacer en HomeActivity, ralentizando la primera ejecución de la aplicación al tardar en aparecer las películas en la IU. Para solventar esto, se ha considerado buena idea llevar todo el proceso comentado anteriormente a la actividad de LoginActivity. Esto se debe a que la actividad de login es la primera que se ejecuta, por lo que la recuperación de los datos, en caso de ser necesario, comienza a realizarse desde el primer momento. Además, si se trata de la primera ejecución, el usuario está obligado a introducir todas sus credenciales en el registro, por lo que se dispone del tiempo suficiente para cargar toda la información sin que esto influya en la experiencia de usuario.

#### Reutilización de adaptador

Debido a que la IU de la sección de Favoritos y Pendientes muestra la misma información, se ha decidido emplear un único adaptador para las RecyclerViews empleadas en cada una de las pantallas (FavoritesFragment y PendingsFragment). Esto ha supuesto que los elementos de la IU definidos en los archivos XML de layout pertinentes deban presentar los mismos identificadores. Se ha conseguido así un adaptador reutilizable que debe tomar como parámetro el layout sobre el que se aplica.

### Implementación de casos de uso

#### CU01 - Crear usuario

La implementación de este caso de uso para por dos actividades, _LoginActivity_ y _RegisterActivity_. Como ya se ha comentado, al iniciar la aplicación se accede a _LoginActivity_, ya que se ha marcado como actividad principal. Así, la secuencia seguida para conseguir este primer caso de uso es la siguiente:

1. Se accede a _LoginActivity_, actividad que en su método _onCreate()_ realiza una consulta a través del método _getAllUsers()_ a la base de datos para recuperar todos los usuarios dados de alta en el sistema. Los usuarios recuperados son volcados a dos mapas Hash, uno por clave de nombre de usuario y otro por clave de dirección de email. Así, las consultas sobre credenciales se realizarán con una complejidad de O(1) en la mayor parte de los casos.
1. En _LoginActivity_ se declara un _listener_ de eventos _onClick_ para la cadena de texto que indica el registro. Al producirse dicho evento se ejecuta el método _startRegisterActivityForResult()_. Este método se encarga de iniciar la actividad de _RegisterActivity_ a la espera de un resultado y pasándole los dos mapas Hash obtenidos en el paso anterior. El resultado que se espera recibir, si todo ha ido bien, es el nombre de usuario de la cuenta creada para poder guaradar las preferencias que permitirán el login automático. Así, el estableciemiento de las preferencias únicamente es gestionado por la actividad de _LoginActivity_.
1. Lanzada la actividad de registro, el usuario deberá rellenar una serie de campos: nombre de usuario, email, contraseña y repetir contraseña. Al presionar el botón de "Registrarse", primero se comprobará en el método _registerUserIfValid()_ si las credenciales son correctas. De esto se encarga _checkFields()_. Concretamente se comprueba que los campos introducidos tengan el formato válido y que ni el nombre ni el email se encuentren ya registrados en la base de datos. En esto último entran en juego los mapas Hash pasados por _LoginActivity_. Las consultas se realizarán sobre ellos. Así, en cuanto una de las comprobaciones falle, se avisará al usuario del motivo correspondiente a través de una Snackbar.
1. En caso de ser todo correcto, _registerUserIfValid()_ inserta al usuario en la BD llamando a _insertUserInDB()_ y devuelve la respuesta al intent del login con el método _returnToLogin()_. Este último método devuelve el estado de la respuesta como RESULT_OK (el usuario se ha registrado) y devuelve el nombre del usuario en el bundle extra del intent.
1. En _LoginActivity_, _registerLauncher_ controla la respuesta recibida. Así, si se ha recibido un RESULT_OK, recupera el nombre de usuario, actualiza las preferencias e inicia la acttividad _HomeActivity_ (actividad que muestra ya la Bottom Navigation Bar con las secciones principales de la aplicación) con la nueva sesión. En caso de no recibir un RESULT_OK, por ejemplo, si se presiona Back en _RegisterActivity_, no se hace nada y se permanecerá en _LoginActivity_ a la espera de nuevas acciones por parte del usuario.

#### CU02 - Marcar obra como "Favorita"

Como ya se ha comentado en los anteriores detalles de la implementación, _LoginActivity_ es el punto en el que se realiza la carga inicial de los datos. Suponiendo que esto ya se ha realizado y que el usuario ha iniciado sesión, iniciando _HomeActivity_, se tiene lo siguiente:

1. En el método _onCreate()_ de _HomeActivity_ se carga la información viva del usuario, es decir, sus películas favoritas, pendientes y las que ha valorado.
1. Para poder marcar una obra como favorita se debe acceder al detalle de la obra. Esto se hace desde las películas mostradas en ExploreFragment. Este fragmento realiza una consulta a la base de datos (_loadExploreFilms()_) que se trae todas las películas y actualiza una lista con la que se alimenta el adaptador (_FilmAdapter_) de la RecyclerView incluida en su layout. Este adaptador establece para cada item un listener que lanza el método _onFilmSelected()_ de la interfaz _FilmListener_ implementado en HomeActivity. Este metodo inicia la actividad de detalle (_ItemDetailActivity_) pasándole el objeto película sobre el que se ha hecho click. Recalcar que todo el inicio de actividades que deben realizar los fragmentos correspondientes a las secciones que enlaza la Bottom Navigation Bar, se realiza a través de métodos de interfaces implementados en _HomeActivity_. Se ha preferido esto a iniciar actividades desde los propios fragmentos (_ExploreFragment_, _FavoritesFragment_, _PendingsFragment_ y _ProfileFragment_).
1. Dicho objeto película es el que se comparte con los fragmentos que implementan las dos pestañas empleadas (_ItemDetailInfoFragment_ e ItemDetailSocialFragment). Esta información se comparte a través del método _getFilmSelected()_ de la interfaz _ItemDetailInterface_.
1. Así, el fragmento de _ItemDetailInfoFragment_ recupera la información de la película que se debe mostrar.
1. Cuando el usuario hace click sobre el botón de "Añadir Favorito", se comprobará si la película ya estaba marcada como favorita. Para ello se consulta la información viva del usuario con el método _filmInFavorites()_ y no la base de datos. En caso de no ser así, se ejecuta el método _addFilmToFavorites()_, que actualiza la información viva del usuario y la base de datos al mismo tiempo.
1. Hecho lo anterior, se actualiza la IU y el botón de "Añadir Favoritos" pasa a mostrar "Eliminar Favoritos".

De la misma forma se procede con el **CU14 - Marcar obra como "Pendiente"**. En este caso se consulta y se actualiza la información viva del usuario correspondiente a sus obras pendientes (_userPendingsFilms_).

#### CU03 - Añadir comentario

La acción para añadir un comentario a una obra se encuentra en la actividad _ItemDetailActivity_, concretamente en el fragmento _ItemDetailSocialFragment_. Una vez accedido a la pestaña de Social en dicha actividad, como en el caso de uso anterior o a través de la sección de pendientes o favoritos (que utilizan el mismo método -_onFilmSelected()_- para el inicio de la actividad de detalle), se tiene lo siguiente:

1. En _ItemDetailActivity_ se tiene una lista de comentarios que es empleada para mostrar los comentarios que se van añadiendo o eliminando. Así, cuando se accede a la pestaña de social se recuperan los comentarios de la obra (referencia a la lista de comentarios de la actividad) con el método _getCommentList()_ y se vuelcan sobre otra lista local que tiene el fragmento para alimentar el adapter _CommentAdapter_ que se asocia a la RecyclerView de los comentarios.
1. Así, para añadir un nuevo comentario el usuario debe escribir texto en el elemento _EditText_ que se encuentra en la parte inferior de la pantalla y pulsar sobre el _ImageButton_ de envío que se encuentra a su derecha. Este último tiene un listener del evento _onClick()_ que comprueba si se ha escrito texto. En caso negativo, se muestra una Snackbar indicando que se debe escribir algo antes de publicar el comentario. En caso contrario, se llama al método _addComment()_ y, posteriormente, se elimina el texto escrito en el _EditText_ para proporcionar una experiencia de usuario agradable.
1. El método _addComment()_ añade un comentario a la lista local de comentarios y se la vuelve a pasar al adapter para la actualización de la IU. Como esta lista local es una referencia a la lista de comentarios de la actividad, ambas permanecen en el mismo estado.
1. Por esto último, la actividad _ItemDetailActivity_ es la encargada de actualizar la base de datos una vez pasa a segundo plano (método _onStop()_).

#### CU04 - Eliminar usuario

Para eliminar un usuario se ha incluido en _ProfileFragment_ un botón de "Eliminar cuenta". Su funcionamiento se describe a continuación:

1. Se ha definido un listener para el evento _onClick_ sobre el botón en cuestión. Dicho listener llama al método _onDeleteAccountButtonPressed()_ de la interfaz _ProfileListener_ que es implementado por la actividad del fragmento, _HomeActivity_. De nuevo, se insiste en que se han utilizado interfaces para comunicar fragmentos con sus actividades para no lanzar intents que inician actividades desde los propios fragmentos.
1. El anterior método, desde _HomeActivity_, inicia la actividad _DeleteAccountActivity_ a la espera de obtener un resultado. Este resultado es el de si el usuario ha decidido eliminar o no su cuenta.
1. Al inicarse la actividad para eliminar la cuenta, el usuario es informado sobre lo que supone eliminar sus datos. A partir de ahí, el usuario puede confirmar la eliminación presionando en el botón de "Eliminar definitivamente" o volver atrás presionando el botón de Back o un botón de "Cancelar".
1. Si se presiona Back o "Cancelar", se devuelve al intent de _HomeActivity_ un RESULT_CANCELED.
1. Si se presiona en "Eliminar definitivamente", dentro de _DeleteAccountActivity_ se llama al método _deleteAccount()_. Este método vacía la información viva del usuario, elimina las preferencias empleadas para el login automático y elimina el usuario de la BD. Tras esto, se devuelve al intent inicial de _HomeActivity_ un RESULT_OK.
1. Si la actividad _HomeActivity_ recibe un RESULT_CANCELED no hace nada. En caso de recibir un RESULT_OK, inicia la actividad de _LoginActivity_ y se destruye a sí misma. Así, como las preferencias se han eliminado en deleteAccount, ya no se inicia sesión de forma automática. Ademas, como también se ha borrado al usuario de la BD, ya no servirán sus credenciales. Por tanto, habría que iniciar sesión con otro usuario o registrarse con uno nuevo.

#### CU05 - Añadir pantalla de detalle de usuario

Para la creación de la pantalla de usuario se ha utilizado el archivo _fragment_profile.xml_.
Dentro del layout se definirá un ScrollView para poder hacer scroll sobre la pantalla en caso de que la aplicación se ejecute sobre dispositivos con la pantalla pequeña.
En el interior de esta vista se definirán los diferentes elementos que se mostrarán por pantalla.
El primero de los elementos será un _ImageView_ que se tratará de una imagen con el logo de la aplicación.
El segundo elemento se trata de un _TextView_ con el nombre de la aplicación.
Debajo de estos elementos el layout mostrará una serie de _TextView_ por cada uno de los campos con la información del usuario, es decir, un _TextView_ para el nombre de usuario, otro para el correo y otro para la password.
Debajo de la información de usuario se definirán dos botones, uno de color azul donde se podrá cerrar la sesión, y otro en color rojo para eliminar la cuenta creada.
El último de los elementos será de tipo _ImageView_ que será un pequeño botón que se localiza en la esquina superior izquierda, y que se encargará de llevar a la pantalla de “Acerca de…”
Dicho layout será llamado dentro del fragmento _ProfileFragment_ donde se definirá un método denominado _getViewsReferences()_ donde se obtendrán las referencias de los elementos del layout descritos, posteriormente esta función será llamada dentro del método _onCreateView()_ para así poder mostrar la interfaz de usuario definida. 

#### CU06 - Añadir pantalla de detalle de una obra

La pantalla de la obra se ha elaborado a través del _archivo activity_item_detail.xml_. En este layout se ha incluido un _TabLayout_ con dos _TabItems_. Dichos dos items o pestañas se corresponden con los fragmentos de _ItemDetailInfoFragment_ (Info tab) e _ItemDetailSocialFragment_ (Social tab). El cambio entre una pestaña y otra se ha gestionado a través de un adaptador, _TabsViewPagerAdapter_.
Este último proceso de configuración de las pestañas corresponde al trabajo realizado en el **CU09 - Añadir tabs para navegar dentro del detalle de una obra**.

El resto de la IU en el detalle de la obra se vuelca sobre los layouts de los dos fragmentos mencionados, _fragment_item_detail_info.xml_ para _ItemDetailInfoFragment_ y _fragment_item_detail_social.xml_ para _ItemDetailSocialFragment_.

#### CU07 - Desmarcar obra como "Favorita"

Ya se ha visto cómo marcar una obra como "Favorita", caso en el que se necesitaba acceder al detalle de la obra a través de _HomeActivity_ y _ExploreFragment_. Sin embargo, ahora la obra ya está marcada como favorita, por lo que también aparecerá en la sección de Favoritos de la app, en _FavoritesFragment_. Cada vez que el usuario se situa en este fragmento, se ejecuta su método _onCreateView()_. En este método se accede a la infomación viva del usuario para recuperar sus películas favoritas y pasárselas al adaptador _FilmListAdapter_. Este se encarga de actualizar la RecyclerView que muestra las películas en la IU y asignar al botón que aparece en el layout de cada item de la lista la acción de desmarcar como favorito, _onFavButtonPressed()_. Este método es implementado en _HomeActivity_, encargándose de eliminar la película de la información viva del usuario en cuanto a sus películas favoritas, y eliminándola también de la BD.

Sin embargo, esta acción de desmarcar también se puede realizar desde la pantalla de detalle de la obra, en _ItemDetailActivity_ dentro del fragmento _ItemDetailInfoFragment_. En este caso, al pulsar sobre el botón de "Eliminar Favorito" se realiza una llamada al método "_removeFilmFromFavorites()_". Su comportamiente es el mismo que _onFavButtonPressed()_, pero realizado desde otro ámbito. Con la refactorización del código se busca eliminar código repetido como en este caso.

La misma idea se ha aplicado al **CU15 - Desmarcar obra como "Pendiente"**. Es en esta situación en la que se reutiliza el adaptador _FilmListAdapter_.

#### CU08 - Obtener datos procedentes de una API remota

Para la implementación de este caso de uso será necesario crear una interfaz donde se definan los métodos para obtener los datos desde la API TheMoviedb, posteriormente dentro del HomeActivity se llamarán a dichos métodos para realizar la carga inicial de datos, donde se obtendrán los datos de la API para almacenarlos posteriormente sobre la base de datos local.

1. En primer lugar se deberá realizar un registro de la aplicación sobre la API mencionada anteriormente, para así poder obtener un token denominado API_Key que permitirá a la aplicación realizar consultas remotas sobre las base de datos del sistema de The Movie db.

2. Para realizar las llamadas sobre la API se utilizará la librería de retrofit que proporcionará las herramientas necesarias para facilitar el acceso remoto, por lo que se deberán incluir las dependencias necesarias dentro del gradle del proyecto.

3. Tras ello se creará la interfaz FilmAPI donde se definirán dos métodos de acceso remoto getFilms() y getGenres(), dichos métodos deberán llevar la etiqueta @GET para definirlos como funciones de acceso remoto, donde se indicará la ruta específica desde donde se obtendrán los datos. Como parámetros de la función se utilizarán el token API_Key obtenido anteriormente, y el language, es decir, el lenguaje en el que se obtendrán los datos.

4. Una vez se ha definido la interfaz de la API el siguiente paso será realizar la carga de datos. Dicha carga se realizará desde el método onCreate() de la LoginActivity, donde se realizará una llamada a la base de datos y comprobará si las tablas se encuentran con o sin datos, en caso se no tener datos alguno realizará una llamada al método getData(), que es el encargado de llamar a la funciones para cargar los diferentes datos.

5. getData() llamará a los métodos getFilms(), getGenres() y getFilmsGenres(), cada uno de estos métodos definirá un objeto retrofit, con la URL base de la página The Movie db y un conversor de tipo GSON para trabajar de forma mucho más sencilla con el archivo JSON obtenido desde la API, con retrofit se creará una instancia de la API con la que se realizarán las llamadas a los métodos mediante la función Call, la cual utilizará un parámetro CallBack que retornará los datos, a través de la definición de dos métodos, onResponse donde se obtendrán los resultados si la consulta tiene éxito, o onFailure donde retornará un error.

6. Además dentro del método onResponse se llamará a los métodos putFilmsOnDatabase, putGenresOnDatabase y putFilmsGenresListOnDatabase, donde utilizarán como parámetro la lista de elementos obtenido y se insertarán dichos elementos sobre la base de datos.

#### CU10 - Añadir pantalla "Acerca de"

La definición de la interfaz de usuario para la pantalla “Acerca de…” se llevará a cabo mediante el archivo activity_app_info.xml.

En él se definirá una ScrollView para incluir la vista de tipo scroll para aquellos dispositivos con la pantalla pequeña.

Dentro del ScrollView se definirá una ImageView y un TextView con el logo y el nombre de la aplicación.

Debajo de estos elementos se crearán una serie de elementos de tipo TextView con toda la información de la aplicación y de sus creadores.

Dicho Layout se mostrará cuando se pulse un botón definido dentro del método onCreateView del ProfileFragment. 

#### CU11 - Añadir filtros de búsqueda por título y etiquetas

Para llevar a cabo este caso de uso se ha modificado el layout asociado al fragmento _ExploreFragment_, _fragment_explore.xml_, para incluir las vistas necesarias. Concretamente, se ha segudio el siguiente proceso:

1. En primer lugar, para la búsqueda por título de obra, se ha incluido una _SearchView_. Esta es asignada un listener en el método _onCreateView()_ del fragmento. Este listener detecta la entrada de datos en la barra de búsqueda. Estos datos son utilizados para recorrer la lista de obras cargadas (_filmList_), por lo que en la búsqueda por título no se necesita recurrir a consultas a la base de datos. Así, al recorre dicha lista se utiliza una métrica muy sencilla para determinar si la película coincide con la búsqueda. Esta métrica considera dos aspectos para determinar qué obra devolver:
  * Si el título de la obra contiene la cadena introducida en la barra de búsqueda.
  * Si el número de cambios a realizar en la cadena introducida en la barra de búsqueda para transformarla en el título de la obra es menor o igual que 3. Esto se conoce como búsqueda de Levenshtein, implementada en la clase _LevenstheinSearch_.
De esta forma, recorrida la lista de películas, aquellas que cumplan con algunos de los dos aspectos mencionados son volcadas en una nueva lista que se emplea para alimentar el adaptador _FilmAdapter_.
1. En segundo lugar, en el mismo layout se ha incluido un _ChipGroup_. Este es cargado programáticamente con tantos _Chips_ como genéros se obtienen de consultar la BD. A cada uno de ellos, en el momento de su creación, se le asigna un listener cuyo cometido es realizar una consulta a la BD que devuelva una lista con las películas que incluyan el género asociado al _Chip_ pulsado. Dicha lista alimenta al _FilmAdapter_ para actualizar la IU.
1. En último lugar, junto a a la _SearchView_ y el _ChipGroup_, se ha añadido un botón cuyo único cometido es resetear los filtros, es decir, pasarle de nuevo al adapter la lista _filmList _que se obtuvo anteriormente con todas las películas de la BD.

#### CU12 - Eliminar comentario

La acción para eliminar un comentario se sustenta en la lista de comentarios que presenta la actividad _ItemDetailActivity_. Como ya se ha expicado en el **CU03 - Añadir Comentario**, esta lista es pasada como una referencia al fragmento _ItemDetailSocialFragment_. Así, al eliminar un comentario se actualizará esta lista y la lista de la actividad al mismo tiempo. Concretamente, al pasar dicha lista al adapter que los muestra (_CommentAdapter_), para cada uno de los items se comprueba si el usuario que publicó el comnetario coincide con el usuario loggeado (cuyo nombre se encuentra en las preferencias compartidas). En caso de ser así, el adapter habilitará en el item en cuestión de la RecyclerView un botón de eliminar. Este botón llamará al método _deleteComment()_ de la interfaz _DeleteCommentInterface_ para que la actividad _ItemDetailActivity_ se encargue de eliminar el comentario de la lista y retroalimente al adaptador.

Al igual que ocurría con la publicación de un comentario, la eliminación se hace efectiva en la BD cuando la actividad _ItemDetailActivity_ pasa a segundo plano (método _onStop()_).

#### CU13 - Añadir valoración (Estructural)

En la información viva del usuario se almacena un conjunto con todos los identificadores de las películas que ha valorado el usuario. Esta información es empleada al crear el fragmento _ItemDetailSocialFragment_ para habilitar o deshabilitar el botón de añadir valoración que aparece en su layout (ya que un usuario solo puede valorar una película una vez). En caso de no haber valorado la obra en cuestión, el botón permanecerá habilitado con un _onCick_ listener asociado para añadir la valoración cuyo valor coincide con el valor seleccionado del _NumberPicker_ situado justo a su izquierda. Esto último lo realiza el método _addRating()_. Concretamente, este se encarga de añadir la nueva película valorada a la información viva del usuario, actualiza los votos que ha recibido la película y los refleja en la base de datos. Finalmente, actualiza la IU para mostrar la nueva nota media.

#### CU16 - Añadir pantalla de visualización de una lista (“Favoritos” y “Pendientes”)
Como las pantallas de visualización de favoritos y pendientes se han definido de la misma forma ambas se comentarán de forma únic, para evitar redundancias.

En este caso se utilizarán dos layouts diferentes, los layouts fragment_favorites.xml / fragment_pendings.xml y favorites_item_list_content.xml / pendings_item_list_content.xml.

En el primer layout se definirá un RecyclerView que se corresponderá con la lista de las películas favoritas y pendientes respectivamente.

En el segundo layout se definirán los elementos que se encontrarán dentro de la RecyclerView anterior, en este caso se definirán unas CardView para representar cada película de forma independiente a través de tarjetas.

En el interior de las tarjetas se creará una ImageView que representará el poster de la película, una serie de TextView donde se mostrará el título de la película y la fecha de lanzamiento y una ImageBotton que será un botón que permitirá eliminar una película de la lista de favoritas o pendientes.

También se creará una clase Java que define un adapter FilmListAdapter donde se realizarán las llamadas de los elementos que se mostrarán en pantalla a través de sus respectivos identificadores.

Además dentro del adapter se creará un método onBindViewHolder donde se definirán las acciones de los botones mencionados anteriormente a través de la función onClick que permite eliminar cualquier elemento de la lista. 

Finalmente en los fragmentos FavoritesFrament y PendingsFragment dentro del método onCreateView se realizará una llamada al layout del RecyclerView para crear la lista de películas, y otra llamada al adaptador anterior para mostrar los elementos sobre la RecyclerView.


## Futuras ampliaciones

Finalizada la implementación de la aplicación, se han considerado algunas ideas de interés que podrían ser llevadas a cabo en un futuro. Entre ellas destacan las siguientes:

* Volcar la vista de detalle de las obras a un fragmento para poder implementar una interfaz de usuario que se adapte al tamaño de la pantalla del dispositivo en el que se ejecuta la aplicación. Esta idea fue comentada en la propuesta inicial, pero no se ha implementado puesto que ha quedado fuera de los casos de uso definidos.
* Traer de la API una mayor cantidad de obras audiovisuales, aumentando así el catálogo que puede explorar el usuario. Además, sería idónea mostrar la información de las películas en base a peticiones a la API constantemente. Esto permitiría que en caso de modificación de algún atributo de la película, los cambios se reflejarían automáticamente en la aplicación.
* Como ya se ha indicado en la organización del contenido, la aplicación soporta inglés, español, portugués y francés. Sin embargo, esto solo se aplica a las cadenas que han sido incluidas en la aplicación por parte de los integrantes del grupo, ya que la información textual de las películas es devuelta por la API en español. Sería una gran mejora el poder adaptar esa inforación al idioma del sistema siempre que fuese posible.

# Diseño Arquitectónico

En este apartado se aborda el estado final del proyecto tras realizar la refactorización del código. Así, en los siguientes subapartados se van a tratar temas como la decisiones tomadas tras recibir la retroalimentación de la entrega de seguimiento, los componentes que constituyen el producto desarrollado, qué patrones arquitectónicos se han incluido y cómo se ha logrado su interacción. Finalmente, se proprociona también un resumen de las carcaterísticas principales con las que cuenta la aplicación desarrollada y cómo ha sido la experiencia de los integrantes del equipo una vez finalizado todo el proceso.

Adicionalmente, en el apartado de [Implementación](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#implementaci%C3%B3n-1) se aborda con más detalle cómo ha sido el trabajo con los patrones arquitectónicos introducidos.

##  Decisiones tomadas

Respecto a la retroalimentación obtenida por parte del profesorado de la asignatura de ASEE en cuanto a la entrega de seguimiento, se puede afirmar que se obtuvieron muy buenos resultados a todos los niveles (descripción de la idea, análisis, diseño, implementación y documentación). Como único inconveninete, se comentó que la organización del código en paquetes no quedaba del todo clara. Por ello, en el siguiente subapartado se aborda la organización final del código que se tiene tras las refactorización.

### Nueva organización del contenido

En el apartado [Organización del contenido](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#organizaci%C3%B3n-del-contenido) se puede ver cómo estaba organizado el código anteriormente. A continuación, se muestra la nueva organización:

![Nueva organización del contenido](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/code_refact/codeOrganization.png)

Como se puede observar, el paquete "**ui**" ya no existe. Este contenía únicamente los fragmentos asociados a las cuatro secciones relacionadas por la _**Bottom Navigation Bar**_. Se ha decidido simplemente llevar todo este contenido al paquete "**fragments**".

Adicionalmente, se han creado dos nuevos paquetes:

* **repository**: almacena los dos repositorios empleados, _UsersRepository.java_ y _Repository.java_. Más tarde se abordarán en profundidad.
* **viewModels**: alamacena todos los ViewModel empleados, además del ViewModelFactory.

Por último, en la raíz del paquete principal de la aplicación se han añadido dos archivos, **AppContainer.java**, para las dependencias necesarias, y **MyApplication.java**, para la inicialización del contenedor definido en el anterior archivo. También se han incluido las pruebas en los paquetes **androidTest** y **Test**.

El resto de paquetes no han sido modificados.

##  Diagrama de componentes

A continuación, se muestra el diagrama de componentes resultante de realizar la refactorización:

![Diagrama de componentes](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/code_refact/Components.jpg)

En el anterior diagrama se pueden observar las dependencias existentes entre los distintos componentes. Se tienen así las siguientes partes muy bien diferenciadas:

* **FilmsNetworkDataSource**: define la fuente remota de datos, es decir, la conexión con la API. Como se puede observar, de la API se recuperan dos tipos de datos esenciales para la aplicación desarrollada, las películas y sus géneros.
* **Room**: como ya se mencionó en la entrega de seguimiento, se ha empleado Room para lograr la persistencia de datos. En el esquema resultante, Room actúa como **SSOT** (fuente de datos de verdad).
* **UsersRepository**: repositorio que trabaja con el acceso a los datos almacenados en Room relativos a los perfiles de usuario.
* **Repository**: repositorio que trabaja con el acceso a los datos en Room relativos a las películas y géneros almacenados.
* **ViewModels**: clases para almacenar y administrar los datos que son mostrados por pantalla. Estos realizan peticiones y observan a los datos de los repositorios.
* **Activities / Fragments**: actividades y fragmentos que se han creado para la presentación visual de la aplicación y el flujo de interacción del usuario. Para ello, hacen uso de la información devuelta por los ViewModels.

En el anterior diagrama destaca la presencia de dos **patrones arquitectónicos**: **Patrón Repository** y **Patrón ViewModel**. En el siguiente subapartado se tratan ambos patrones con mayor detalle.

##  Patrones arquitectónicos

Tal y como se acaba de comentar, se han empleado dos patrones arquitectónicos en la versión refactorizada del proyecto. Esta refactorización se ha basado en hacer uso del **Patrón Repository** y del **Patrón ViewModel**, cada uno con una finalidad bien definida. Una vez vistos los detalles de cada unos de estos patrones, se ofrece también una breve explicación de cómo se ha abordado la interacción entre componentes.

### Patrón Repository

El **Patrón Repository** se trata de un patrón que trabaja con el mapeo de metadatos, es decir, correspondencia entre los campos que se almacenan en la base de datos y los campos que tienen los objetos en memoria. Concretamente, este patrón define una capa intermedia o interfaz entre la capa de dominio y el mapeo de datos. Así, desde el "código de cliente" se define qué se quiere recuperar y se pasa a dicha capa intermedia del repositorio. Esa capa será la encargada de recibir qué se quiere y transformarlo en un objeto de consulta o código SQL (haciendo uso de, por ejemplo, los objetos DAO de los que ya se dispone en el proyecto) para, posteriormente, devolver los datos solicitados.

Partiendo de la anterior descripción básica de los que es el Patrón Repository, la principal ventaja que aporta su uso en el proyecto es la de gestionar las peticiones a Room o a la API desde un clase que no necesita conocer absolutamente nada de las capas que se tienen en niveles superiores, como las actividades o los fragmentos. Así, estas capas superiores únicamente necesitan comunicar al repositorio qué necesitan. Adicionalmente, el volcado de todo el código de acceso a Room o a la API, como es el caso de este proyecto, al repositorio (o repositorios), implica una gran mejora en la legibilidad y la claridad del código.

### Patrón ViewModel

El **Patrón ViewModel** se trata de un patrón basado en la creación de clases diseñadas para almacenar y administrar los datos relacionados con la interfaz de usuario, teniendo en cuenta su ciclo de vida. Más concretamente, los ViewModels van a permitir que los datos puedan sobrevivir a cambios de configuración de los dispositivos, como podría ser la rotación de la pantalla. Se busca así separar la propiedad de los datos de la vista de la lógica de controlador de IU.

Dentro del proyecto desarrollado, se han empleado los ViewModels para gestionar los datos de los que requiere la IU. Estos datos son solicitados por las actividades y/o los fragmentos, de forma que los ViewModels se los suministran o los piden al repositorio en cuestión. Se tiene así una capa adicional en la que se delega el trabajo que, en la entrega de seguimiento, era realizado por las propias actividades y fragmentos.

###  Interacciones entre componentes

La interacción entre componentes, como se puede observar en el diagrama anterior, se ha realizado de dos formas principalmente:

* **Solicitud directa de los datos requeridos**: para datos que no dependen de información procedente de una fuente de datos remota y que, por tanto, no pueden ser actualizados a no ser por la interacción del usuario, se ha optado por una solicitud directa. Por ejemplo, si la actividad de inicio de sesión necesita consultar la lista de usuarios ya registrados, dicha actividad solicita a su ViewModel que le facilite dicha información. Este ViewModel se comunicará, a su vez, con el repositorio (UsersRepository, concretamente) para que se la facilite. Así, este repositorio accederá a Room para traer dicha lista. Como se puede observar, se va realizando una delegación de trabajo de forma que cada capa no necesite saber nada de las demás, únicamente de su capa inmediatamente inferior. Es decir, una actividad depende de su ViewModel, pero desconoce todo acerca de los repositorios, de Room y de la fuente de datos remota.
* **Observación a través de LiveData**: al contario que en el caso anterior, existen diversos datos que pueden ser actualizados en cualquier momento, por ejemplo, las películas populares que devuelve la API. De esta forma, para evitar tener que realizar llamadas constantes que devuelvan los datos más recientes, se ha optado por utilizar un patrón de observación. En esto último consiste el **LiveData**. Concretamente, LiveData se trata de una clase que mantiene datos observables, respetando su ciclo de vida. Esto último implica que LiveData solo va a actualizar aquellos datos que se encuentren en un componente cuyo estado de ciclo de vida esté activo. Esta actualización de los datos es posible puesto que LiveData se basa en el patrón **Observer**. Es decir, se realiza una suscripción a un objeto, de forma que cuando este sea modificado se libere una notificación para actuar en consecuencia. Este mecanismo ha sido empleado, por ejemplo, con las películas y los géneros devueltos por la API empleada en el proyecto. Así, el repositorio se suscribe a las películas que devuelve la API y los ViewModels que lo requieran (ExploreFragmentViewModel, concretamente), se suscribe a la referencia mantenida por el repositorio. A su vez, la actividades o fragmentos pertinentes (ExploreFragment en este caso), se suscribe a la referencia mantenida por su ViewModel. De este modo, cuando se produce un cambio en los datos devueltos por la API, el repositorio actualiza su lista de películas, lo que a su vez actualiza la lista de películas del ViewModel. Esto también hará que la actividad o fragmento conozca sobre este cambio y realice una acción como respuesta (como por ejemplo, actualizar la IU para mostrar las nuevas películas recuperadas).

Como ya se ha indicado anteriormente, en el apartado de [Implementación](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#implementaci%C3%B3n-1) se proporcionan más detalles acerca de cómo ha sido la incorporación e implementación de estos patrones en el proyecto.

## Principales caracterísitcas de la app final

De forma breve, a continuación se listan las principales carcaterísticas de la aplicación una vez realizada la refactorización:

* La aplicación está pensada para ser multi-usuario. Así, se podrá acceder a un registro de usuario y un inicio de sesión en caso de contar ya con credenciales válidas. La idea de funcionar en modo multi-usuario, es que cada persona pueda valorar las películas que haya visto, publique los comentarios que crea conveniente en cada una de ellas, y lleve un control de sus películas favoritas y cuáles tiene pendiente por ver.
* En relación a lo anterior, para que el uso de la aplicación sea dinámico, se ha habilitado un inicio de sesión automático haciendo uso de las preferencias compartidas de Android. De este modo, el usuario no tendrá que introducir sus credenciales cada vez que entre a la aplicación. En caso de querer cerrar sesión, el usuario simplemente deberá dirigirse a la pantalla de perfil, en la que podrá realizar dicha acción (o incluso eliminar la cuenta). Esto hará que las preferencias sean borradas y la próxima vez que se acceda a la aplicación el login automático esté desactivado.
* La pantalla principal de la aplicación, una vez iniciada la sesión, muestra la lista de películas populares del momento. Esta lista se irá actulizando a lo largo de los días en función de la información que se vaya recibiendo de la API. Así, a pesar de comenzar con una lista de 20 películas (longitud de página devuelta por la API), al recibir nuevas películas se notificarán los cambios a través del patrón LiveData ya comentado, suponiendo su adición a la lista original mostrada.
* En la anterior pantalla se puede aplicar un filtro por género o por título de película. En este último caso, se ha aplicado una **búsqueda de Levenshtein** cada vez que el usuario introduce un nuevo caracter para ofrecer una experiencia más satisfactoria y tolerar un pequeño margen de error en la búsqueda de un título concreto.
* Junto a los filtros se ha incluido un botón para resetear la lista de películas. Este botón permite realizar una nueva consulta a la API para traer posibles nuevas películas y géneros.
* Al seleccionar una película se puede entrar a su detalle. Dentro de este se puede consultar su información básica, añadirla a favoritos y/o a pendientes, añadir una valoración (una sola vez por película) y publicar uno o más comentarios. Adicionalemte, los comentarios publicados por el propio usuario podrán ser eliminados por el mismo.
* En cuanto a la anterior valoración, en la información de cada película se muestran dos valoraciones, una procedente de la API (valoración de los usuarios de The Movie DataBase o TMDB), y otra propia de la aplicación. Esta segunda se irá calculando en función del número de votos recibidos por una película y de la nota otorgada con cada uno de esos votos. Concretamente, se permite al usuario valorar una película con una nota del 1 al 10.
* La aplicación se adapta al tema con el que se esté utilizando el dispositivo, pudiendo oscilar entre tema claro y tema oscuro.
* La aplicación se puede adaptar al idioma del sistema siempre que sea español, inglés, francés o portugués.

## Reflexión sobre el trabajo realizado

Finalizado el proyecto, el equipo tiene muy buenas sensaciones del trabajo que se ha realizado, principalmente debido a que la idea de aplicación propuesta desde un inicio ha sido llevada a la realidad de una forma fiel y, sobre todo, satisfactoria, ya que se ha obtenido como resultado un producto que cumple con las condiciones y requisitos de partida.

Ante todo, destacar el aprendizaje que se ha obtenido tras todo el proceso, ya que no solo se ha aprendido a cómo trabajar con el framework de Android y sus fundamentos, sino que también se han adquirido nuevas competencias relativas al trabajo con lenguajes de marcado, como XML, y lenguajes de programación como Java. En este último caso, los integrantes del equipo ya contaban con conocimientos previos del lenguaje, pero nunca se había trabajado con este dentro de un framework. Así, se ha obtenido una nueva visión de cómo aplicar todo lo aprendido de un lenguaje en nuevos entornos, observando al mismo tiempo lo que implica trabajar con herramientas dedicadas que establecen un flujo de trabajo distinto a lo que se había visto en anteriores asignaturas del grado.

En resumen, a pesar de quedar pendientes ciertas ampliaciones que se han tenido en cuenta ([Futuras ampliaciones](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#futuras-ampliaciones)), se considera que el trabajo desarrollado ha sido, en líneas generales, muy bueno y que el aprendizaje obtenido resultará de gran utilidad en el futuro próximo, ya sea en el ámbito educativo o laboral.

# Gestión del entorno

Como ya se ha comentado en apartados anteriores, la configuración del seguimiento de la planificación se ha realizado con la herramienta Jira y la implementación del proyecto con el entorno de desarrollo Android Studio. No obstante, para coordinar la gestión de la configuración, es decir, el código fuente que desarrolla el equipo, y para garantizar una gestión eficaz de la integración continua, es decir, asegurar que el código que se está generando es correcto y funciona adecuadamente, se ha trabajado con Git. En los siguientes subapartados se aportan más matices acerca de su uso.

##  Gestión de la configuración

La gestión de la configuración, que ha constituido el seguimiento del desarrollo del código fuente del proyecto, ha sido realizada con Git. Este ha permitido coordinar el trabajo entre los integrantes del grupo siguiendo un acuerdo o flujo de trabajo (_workflow_) denominado **_Gitflow_**.

Este flujo de trabajo, constituyendo uno de los _workflows_ más extendidos, se basa en un estricto modelo de ramas que define los roles asignados a cada una de ellas y que establece cuándo y cómo se debe trabajar. Concretamente, las bases se sientan alrededor de dos grandes ramas cuyo tiempo de vida es infinito, ramas "master" y "develop". A partir de ellas se pueden crear ramas de apoyo, como aquellas empleadas para el desarrollo de nuevas funcionalidades (ramas "feature" o, en el ámbito de este proyecto, ramas "CUXX" para los casos de uso), el arreglo de errores (ramas "hotfix") y la preparación de nuevas versiones (ramas "release").

En el caso de este proyecto, se ha comenzado creando desde un inicio, tras contar con la versión base del proyecto en la rama "master", la rama "develop". Partiendo de esta última rama se han creado al mismo tiempo las dieciséis ramas correspondientes a cada uno de los casos de uso ya presentados.

De esta forma, el código necesario para alcanzar la funcionalidad requerida por un caso de uso ha sido desarrollado en su rama correspondiente. Por ejemplo, el caso de uso CU01 ha sido desarrollado en la rama "CU01". Para obtener una visión más detallada de cómo ha sido el trabajo con estas ramas de "CUXX", se recomienda revisar los informes aportados por los cuatro miembros del equipo de trabajo en la sección [Progreso del proyecto](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#progreso-del-proyecto).

##  Integración Continua

Para garantizar el correcto funcionamiento del código que se ha ido desarrollando, siguiendo el flujo de trabajo ya presentado, se ha empleado la rama "develop" para ir volcando sobre ella los casos de uso una vez han sido implementados. Es decir, la idea básica es desarrollar un caso de uso en su rama correspondiente y, una vez implementado y probado, llevarlo a "develop". Al realizar este último movimiento se debe comprobar de nuevo que el nuevo código funciona adecuadamente antes de publicar los cambios en la rama "develop" remota. Esto, en términos generales, se consigue con un _merge_ triangular en el que se trae a la rama del caso de uso el código de "develop", para, una vez comprobado su fucionamiento, llevarlo de nuevo a "develop".

De nuevo, al igual que en el caso de la gestión de la configuración, se recomienda revisar los informes de cada uno de los miembros en la sección [Progreso del proyecto](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#progreso-del-proyecto) para ver de forma más detallada cómo ha sido abordada esta integración continua junto a las GitHub Actions.

# Implementación

En este apartado se aborda con mayor nivel de detalle la implementación de los patrones arquitectónicos introducidos en el apartado de [Diseño Arquitectónico](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#dise%C3%B1o-arquitect%C3%B3nico).

##  Modelo de datos

El modelo de datos sobre el que se ha trabajado se trata de un modelo relacional, es decir, una forma de representar los datos a través de tablas con tuplas y columnas. Como ya se ha indicado anteriormente, para esta tarea se ha hecho uso de Room. Además, anteriormente ya se ha reflejado el esquema de datos que ha sido volcado sobre las tablas pertinentes. Esto último se puede encontrar en el apartado [Esquema de datos](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#esquema-de-datos). 

##  Implementación de patrones arquitectónicos

### Implementación del Patrón Repository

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

### Implementación del Patrón ViewModel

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

##  Detalles de implementación

En cuanto a otros detalles de implementación a tener en cuenta durante la refactorización, se encuentran los siguientes:

* Previo a la refactorización, todo el código relativo a la interacción con la API se encontraba definido en la actividad LoginActivity. Esto se debía a que únicamente se consultaba a la API en la primera ejecución de la aplicación. En esta primera ejecución se aprovechaba a realizar la carga inicial de datos, que consistía simplemente en obtener la información de la primera página de películas populares y de los géneros. Se decidió incluir esta carga inicial en la actividad de inicio de sesión para aprovechar el tiempo que el usuario empleaba registrándose para recuperar mientras tanto toda la información de la fuente remota y no interferir en su experiencia de usuario una vez iniciada la sesión. Así, con la refactorización se decidió modularizar adecuadamente el código y se volcó esta interacción con la API a los ficheros FilmsNetworkLoaderRunnable.java (para la obtención de las películas) y GenresNetworkLoaderRunnable.java (para la obtención de los géneros), localizados en el paquete **API**. El trabajo con estos dos ficheros se centraliza en **FilmsNetworkDataSource.java**, tal y como se ha explicado anteriormente dentro de la implementación de Repository.java.
* Antes de la refactorización el botón de Reset que se encuentra en ExploreFragment únicamente volvía a mostrar por pantalla las películas ya almacenadas en Room. De esta forma, si se filtraba por título, se podía volver a contemplar la lista completa presionando dicho botón. Tras la refactorización, el comportamiento de este botón difiere ligeramente. Ahora, en vez de mostrar simplemente las películas que ya se tienen almacenadas, se realiza también una petición a la API en busca de posibles nuevas películas populares. Por tanto, este botón se ha asociado al LiveData que mantiene las películas actuales (_currentFilms_) y que es observada desde Repository.

# Gestión de la calidad del software

En este apartado se abordan los aspectos más importantes relacionados con la **Gestión de la calidad del software**. 

Concretamente, primero se mostrará todo el trabajo realizado en cuanto a la **Gestión de pruebas software**, como las herramientas empleadas, el flujo de trabajo y las tareas que han sido realizadas. Tras esto, se abordará el **análisis del código** que ha sido efectuado, qué problemas se han encontrado, cuáles se han solventado y cómo se ha conseguido.

##  Pruebas

Tal y como se ha indicado ya, en este primer apartado se va a tratar la **Gestión de pruebas software**. Entrando un poco más en detalle, se va detallar en primer lugar cómo se han implementado dichas pruebas, es decir, qué tipos de pruebas se han realizado, qué herramientas se han empleado, cómo se han configurado dichas herramientas, cómo ha sido el flujo de trabajo y qué tareas, en definitiva, han sido completadas.

En segundo y último lugar, se abordarán los resultados arrojados por dichas pruebas, su interpretación y, en caso de ser necesario, el arreglo de errores.

###  Pruebas implementadas

#### Pruebas unitarias

Las pruebas unitarias son una serie de test cuya funcionalidad principal es la comprobación y verificación del funcionamiento de bloques de código pertenecientes a un proyecto software.

Dichas pruebas suelen realizarse sobre métodos individuales para evaluar funcionalidades concretas y específicas del código de un proyecto software, permitiendo así una mejor detección de los posibles errores.

En algunos desarrollos se suele comenzar realizando los test antes que el código de la aplicación, para añadir una mayor fiabilidad al desarrollo del proyecto software, aunque supone un mayor conocimiento y experiencia en el desarrollo de las unidades de pruebas, lo que se refleja en un mayor coste de recursos y una mayor complejidad en el desarrollo.

Para la implementación de test unitarios dentro de Android Studio se han hecho uso de diferentes librerías específicas en el desarrollo de pruebas.

En concreto se han utilizado cuatro librerías: **JUnit, Mock Web Server, Mockito y Robolectric**

En los posteriores apartados se describirán de forma breve cada una de las herramientas de forma individual, las dependencias necesarias que han sido añadidas dentro del proyecto de Android Studio para el trabajo con estas y el uso que se ha hecho de las mismas para la verificación del código perteneciente a cada caso de uso.

##### JUnit

JUnit es un Framework de código abierto utilizado para automatizar pruebas unitarias dentro del lenguaje de Java.
El FrameWork proporciona un conjunto de clases, métodos y herramientas que permite al usuario facilitar y automatizar las unidades de prueba de un código software.
Algunas de las anotaciones más utilizadas son las siguientes:
**@Before:** Esta etiqueta indica que el método se debe ejecutar previamente a los métodos etiquetados con @Test. Se suele utilizar para iniciar variables que se utilizarán dentro de los métodos de prueba.
**@After:** Esta etiqueta indica que es un método de pruebas, encargado de comprobar y verificar el funcionamiento de un bloque de código.
**@Test:** Esta etiqueta indica que el método se debe ejecutar posteriormente a los métodos etiquetados con @Test. Se suele utilizar para limpiar variables o datos utilizados durante los test.
**@RunWith:** Esta etiqueta indica a una clase de pruebas que clase de JUnit se va a utilizar para desarrollar los test.

Funciones de comprobación:
**assertEquals(param_01, param_02):** Este método se encarga de comprobar que el parámetro número 1 es igual al parámetro número 2, en caso de no ser iguales saltará un error y el test será fallido, en caso contrario el test será correcto.
**assertNotEquals(param_01, param_02):** Este método funciona de forma inversa al anterior, es decir, comprueba que el parámetro número 1 es diferente del parámetro número 2,  de tal forma que si esto ocurre el test será correcto, y en caso contrario este mismo fallará.

Dentro de Android Studio se han añadido algunas dependencias para la utilización de las herramientas de la librería:

testImplementation 'junit:junit:4.13.2'
testImplementation 'androidx.test:core-ktx:1.5.0'
testImplementation 'androidx.test.ext:junit-ktx:1.1.4'
androidTestImplementation 'androidx.test.ext:junit:1.1.4'

Tras la agregación de las dependencias dentro del build.gradle del proyecto se utilizarán las etiquetas y funciones descritas anteriormente para la verificación de los bloques de código de cada uno de los casos de uso.
Los métodos etiquetados con @Before se encargarán de iniciar las variables utilizadas en las clases de prueba.
Los métodos etiquetados con @Test se encargarán de comprobar los métodos de cada uno de los casos de uso utilizando las funciones de comprobación de JUnit que indicarán la validez del código tras el éxito o error de los mismos.

##### Mock Web Server

Mock Web Server es una librería  creada por Square que permite comprobar el correcto funcionamiento de aquellos métodos encargados de realizar llamadas HTTP y HTTPS.
En concreto dicha librería permite especificar que respuestas debe devolver una solicitud y posteriormente verificar si esta es la esperada o no.

Para el uso de esta librería se ha incluido las siguiente dependencia dentro del build.gradle:

testImplementation("com.squareup.okhttp3:mockwebserver:4.2.1")

Esta librería ha sido utilizada para verificar el correcto funcionamiento del caso de uso CU08 - Obtener datos procedentes desde una API remota.
Para ello se ha creado una llamada a la API remota a través de los métodos de la interfaz FilmsAPI donde se especificará la salida que debe ser recibida y se comprobará que ésta es correcta para la verificación de los métodos.

##### Mockito

Mockito es un FrameWork de pruebas para Java de código abierto utilizado para probar las interacciones específicas entre un componente y sus dependencias dentro de la aplicación.

Mockito utiliza la etiqueta **@Mock** para crear un Mock, que será un objeto que permitirá tener las dependencias de la aplicación para la realización de los test.

Dentro del build.gradle se ha añadido la siguiente dependencia:
testImplementation 'org.mockito:mockito-core:3.3.3'

Dentro de los test unitarios se ha utilizado la etiqueta @Mock para mockear el contexto de la aplicación para la verificación de los métodos que hacían uso de ello.

##### Robolectric 

Robolectric es un Framework utilizado dentro de la industria de Android, que permite ejecutar unidades de test en un entorno simulado dentro de una JVM, liberando costes de ejecución y las posibles irregularidades de un emulador.

Para la utilización de la librería de Robolectric es necesario añadir la siguiente dependencia:
testImplementation 'org.robolectric:robolectric:4.4'

Dentro de los test unitarios se ha utilizado Robolectric para la ejecución de los test donde se han realizado mocks.

##### Consideraciones adicionales

A medida que se ha ido completando el desarrollo de los test unitarios se ha llegado a la problemática de que algunos de los casos de uso hacían uso de las mismas clases y sus métodos para su funcionamiento.
Se ha llegado a una decisión en común entre los integrantes del equipo donde se ha determinado que aquellos casos de uso que utilicen las mismas clases distribuyan los métodos para la comprobación y verificación de los mismos. SIendo los siguiente casos de uso los que han seguido esta decisión:

Los casos de uso CU01 y CU04 comparten algunos de los métodos de la clase User.
Los casos de uso CU03 y CU12 comparten algunos de los métodos de la clase Comments.

#### Pruebas funcionales

Las pruebas **funcionales** son las pruebas que proporcionan una gran fiabilidad debido a que revisan las funcionalidades ofrecidas por la aplicación sin preocuparse de la estructura de los módulos que proporcionan dicha funcionalidad. Estas pruebas también son llamadas de **caja negra** y, por lo general, comprueban que a partir de una entrada, la aplicación produce una salida específica.

Además, se realizan sobre la aplicación completa, incluyendo el hardware necesario, que, como es una aplicación móvil, será necesario usar un dispositivo físico o un emulador para que disponga de todas las capacidades de la aplicación.

Dichas pruebas pueden ser manuales o automatizarse con herramientas. En este caso, se ha usado la herramienta llamada _Espresso_ que automatiza estas pruebas.

En el siguiente apartado se describirá de forma breve _Espresso_, las dependencias necesarias que se han añadido en el proyecto y el uso de esta herramienta para la verificación de la interfaz de usuario de la aplicación en cada caso de uso.

##### Espresso

**_Espresso_** es un framework de testeo para Android creado por Google, que permite crear pruebas de interfaz de usuario y sincroniza automáticamente las acciones de los test con la interfaz de usuario de la aplicación. 

Algunas de las anotaciones más utilizadas son:
* **@Rule:** Esta etiqueta lanzará la actividad antes de cada test y la destruirá al final de cada test, es decir que se lanzará antes del método etiquetado con _@Before_ y se destruirá después del método etiquetado con _@After_.
* **@Before:** Esta etiqueta indica que el método se debe ejecutar previamente a los métodos etiquetados con @Test. Se suele utilizar para iniciar variables que se utilizarán dentro de los métodos de prueba.
* **@After:** Esta etiqueta indica que es un método de pruebas, encargado de comprobar y verificar el funcionamiento de un bloque de código.
* **@Test:** Esta etiqueta indica que el método se debe ejecutar posteriormente a los métodos etiquetados con @Test. Se suele utilizar para limpiar variables o datos utilizados durante los test.
* **@RunWith:** Esta etiqueta indica a una clase de pruebas que clase de JUnit se va a utilizar para desarrollar los test.

Esta herramienta funciona básicamente en tres bloques:
*  **_ViewMatchers_**, que permite encontrar un elemento en la vista.
* **_ViewActions_**, que permite ejecutar acciones sobre los elementos de la vista.
* **_ViewAssertions_**, que comprueba que la vista responde con el comportamiento esperado.

Dentro de _Android Studio_ se han añadido las siguientes dependencias:
androidTestImplementation 'androidx.test.espresso:espresso-contrib:3.5.0'
androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.0'

Tras agregar las dependencias en build.gradle, los test de _Espresso_ se podrán ejecutar sin ningún problema utilizando las funciones descritas anteriormentes.

##### Consideraciones adicionales

Para el caso de uso **CU08** no se ha desarrollado ningún test funcional debido a que no representa ningún cambio en el funcionamiento de la interfaz de usuario.

En todos las pruebas funcionales se inicia el test creando un usuario y se finaliza eliminando la cuenta para evitar así problemas con el Inicio de sesión automático que ha sido implementado en la aplicación.

#### Flujo de trabajo

Partiendo del trabajo realizado con Jira que se ha presentado en el apartado de [**Gestión de pruebas software - Trabajo con Jira**](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#gesti%C3%B3n-de-pruebas-software---trabajo-con-jira), el flujo de trabajo seguido es similar al que ya se presentó con las implementaciones de los casos de uso.

Así, en los siguientes subapartados se aborda paso a paso cómo han trabajado los integrantes del grupo.

##### Creación de ramas

Una vez realizada en Jira la redistribución de los responsables de completar las tareas de “**IMP - Test Components**” y “**TEST - Test and Evaluate**”, y después de poner de nuevo las tareas de “**INT - Integrate Each Subsystem**” e “**INT - Integrate the System**” como “Por Hacer”, se ha comenzando creando en el repositorio remoto las ramas necesarias para los test de cada uno de los casos de uso.

De este modo, el responsable de informar cada caso de uso ha creado una rama **Test_CUXX** desde “develop”. Por ejemplo, para el CU01, el Sr Blanco ha creado la rama Test_CU01 y la ha colgado de “develop”. En esta rama trabajará primero el integrante responsable de implementar el test unitario del caso de uso (responsable de la tarea “**IMP - Test Components**”). Realizado dicho trabajo, en segundo lugar trabajará sobre la rama el responsable de implementar el test funcional correspondiente (responsable de la tarea “**TEST - Test and Evaluate**”). Finalmente, sobre la rama actuará el miembro encargado de realizar la integración (responsable de “**INT - Integrate Each Subsystem**”). 

[Creación de las ramas](https://drive.google.com/file/d/1vDGF4AWr5pxfuYbrtCIXScdw0vOZvdEs/view?usp=share_link)

##### Implementación de pruebas

Como ya se ha indicado, en cada rama se deben implementar dos tipos de pruebas o test, test unitarios y test funcionales. 

En primer lugar, el integrante encargado de implementar el test unitario ha hecho un _checkout_ de la rama de test correspondiente al caso de uso en cuestión. Una vez sobre la rama, en local, se ha marcado la tarea “**IMP - Test Components**” como “En Progreso” a través del conector de Jira en _Andorid Studio_, se ha implementado dicho test y se ha comprobado su correcto funcionamiento. Hecho lo anterior, se ha realizado el _commit_ sobre la rama local y el _push_ para publicar los cambios en la rama remota, anotando en Jira la tarea como “Hecha” y registrando su trabajo. De esta forma ya quedan disponibles los cambios realizados para el integrante encargado de realizar el test funcional.

En segundo lugar, actualizado el proyecto, el responsable del test funcional ha hecho un _checkout_ de la rama del caso de uso en cuestión. En este punto, ya dispone del test unitario implementado anteriormente por otro de los integrantes. Así, el siguiente paso ha sido marcar la tarea “**TEST - Test and Evaluate**” como “En Progreso” y pasar a implementar el test funcional. De este modo, una vez comprobado que el test es correcto y todo funciona según lo esperado, se ha vuelto a hacer el _commit_ y el _push_ pertinentes, poniendo la tarea en Jira como “Hecha” y registrando el trabajo.

Tras todo este proceso, la rama de test del caso de uso debe tener ya en el repositorio remoto los dos tipos de pruebas implementadas, a la espera de que el miembro responsable de la integración realice su trabajo. Este trabajo es comentado en el siguiente subapartado.

##### Integración de ramas

Implementados los test pertinentes, el miembro del grupo encargado de realizar la tarea “**IMP - Integrate Each Subsystem**” ha actualizado el proyecto y ha hecho un _checkout_ de la rama de test correspondiente al caso de uso a entregar, poniendo, además, la tarea como “En Progreso” desde el conector de Jira.

Hecho lo anterior, el responsable de la tarea ha realizado un _merge_ con “develop”, incorporando todas las modificaciones realizadas sobre dicha rama.

* Como apunte, la tarea de integración del subsistema para el CU01 no ha podido llevarse a cabo, ya que no se habían realizado todavía cambios sobre “develop”.

Realizado el _merge_, se ha probado de nuevo el correcto funcionamiento de los test. Tras esto, se ha hecho un _push_ sobre la rama de test del caso de uso y se ha marcado la tarea en Jira como “Hecha”.

Finalizado lo anterior, el responsable de la tarea “**INT - Integrate the System**” ha actualizado el proyecto y ha hecho un _checkout_ de “develop”, poniendo la tarea como “En Progreso” desde el conector de Jira. Desde esta rama, en local, ha hecho un _merge_ con la rama de test del caso de uso que acaba de ser integrado. De nuevo, una vez probado que el comportamiento es el adecuado, se ha hecho el _push_ para publicar los cambios, poniendo también la tarea como “Hecha” en Jira.

Comentar también que la dinámica del grupo ha sido llevar a cabo este flujo de trabajo sobre 4 casos de uso a la vez, de forma que se pudiese trabajar de forma paralela. Esto se puede apreciar en los siguientes diagramas de ejemplificación.

[Primer subconjunto](https://drive.google.com/file/d/1jhyjDtW-mbPHHw8uexrJudsl7SfDvwBz/view?usp=share_link)

[Segundo subconjunto](https://drive.google.com/file/d/11yvRmvh7-o7aoECYe_FlEWsFwx_zhox1/view?usp=share_link)

[Tercer subconjunto](https://drive.google.com/file/d/1jKGLR2JeJBLOWTYZEXMwibVuprmrHEJL/view?usp=share_link)

[Cuarto subconjunto](https://drive.google.com/file/d/1FF_aA3fwkI8SmmmKB-iabRkh7gkhWPrS/view?usp=share_link)

##### Configuración de GitHub Actions e Integración final

Una vez realizadas las integraciones y disponer de todos los test en “develop”, se ha procedido, antes de realizar la integración final con “master”, a configurar la GitHub Action que permita ejecutar de forma automática los test unitarios implementados al hacer un _push_ sobre la rama “master”.

Para lo anterior, el Sr Naranja ha creado un nuevo workflow al que se le ha llamado **Android CI Test** (fichero **android_test.xml**). El _commit_ asociado a la creación de este fichero es el que tiene como identificador “**9d83d9b**”. En resumen, esta acción se encarga de ejecutar los test unitarios (comando ./glidew testDebug) cada vez que se haga un _push_ en “master”.

Configurada la Action, el propio Sr Naranja se ha encargado de realizar la integración final. Para ello, primero ha realizado un _checkout_ de la rama “develop” y ha hecho un _merge_ con “master”. Una vez comprobado que el funcionamiento es el esperado, se ha hecho un _push_ sobre “develop”. Por último, se ha hecho un _checkout_ de “master” y se ha realizado un _merge_ con “develop”. De nuevo, probado el funcionamiento, se ha hecho un _push_ sobre la rama, resultando en la ejecución automática de las dos GitHub Actions definidas, Android CI (android.yml) para la compilación, y Android CI Test (android_test.yml) para la ejecución de test automáticos. Ambas con resultados satisfactorios.

Se ha realizado un _merge_ triangular para la integración final ya que se habían subido imágenes a la carpeta “wiki_images” en “master” para poder insertar gráficos en la Wiki. Por ello, como la subida de imágenes supone la realización de _commits_ sobre la rama, se ha visto conveniente el _merge_ triangular mencionado.

###  Arreglo de errores

Una vez realizados los test, su ejecución ha revelado resultados muy satisfactorios, ya que estos han sido completados sin problema. De esto se infiere que la implementación de los casos de uso ha logrado un producto final que cumple con el comportamiento esperado por los desarrolladores.

Por ello, la ejecución de los test no ha llevado al equipo a tener que solventar o arreglar errores, por lo que no se proporciona información sobre ello en este apartado.

##  Análisis del código

Por último, en relación con la calidad del software, se ha realizado un análisis de la calidad del código para encontrar posibles problemas que afecten a la aplicación desarrollada. Así, en primer lugar se presenta la herramienta utilizada para realizar dicho análisis y cómo ha sido configurada y, en segundo lugar, se abordan los problemas solventadas en función del trabajo que ha realizado cada uno de los integrantes del grupo.

###  Análisis de la calidad del código

Para llevar a cabo el análisis de la calidad del código se ha recurrido a la herramienta SonarCloud. Así, partiendo de la última versión del proyecto (una vez incorporados todos los test) se han llevado a cabo los siguientes pasos:

* Cada uno de los integrantes del grupo ha integrado SonarCloud con GitHub a través de sus credenciales. Acto seguido, haciendo uso del plan gratuito que ofrece la herramienta, se ha importado la información de la organización sobre la que se ha estado trabajando, **UniExtremadura**. Por último, se ha configurado el proyecto pertinente, **proyecto-gps-asee-2022-23-gb01 (ProyectoASEE)**, seleccionándolo a partir de la lista de repositorios cargados de la organización.
* Para finalizar con la anterior integración, entre todos los integrantes del grupo, durante la correspondiente sesión práctica de laboratorio, se configuró una GitHub Action que realice el análisis del código de forma automática. Para ello, desde _SonarCloud -> Administration -> Analysis method_ se han seguido las instrucciones indicadas para alcanzar este objetivo. Concretamente, se ha modificado el fichero build.gradle y la GitHub Action ya existente que se utilizaba para la compilación automática de la aplicación. De esto se ha encargado el Sr Naranja, aunque como ya se ha indicado, todos los integrantes estaban presentes durante el proceso, ya que solo podía ser llevado a cabo por una persona. Adicionalmente, el Sr Blanco ha desactivado la opción de Análisis automático que venía por defecto en SonarCloud.
* Realizado lo anterior, se ha ejecutado de forma automática el primer análisis de la calidad del código. Este primer análisis, con identificador **42b3972a** se puede ver en SonarCloud en la pestaña Overview.
* A partir de este punto, cada uno de los integrantes del grupo ha trabajado con dos de las incidencias encontradas.

Cabe destacar que al principio del anterior proceso, por problemas con los permisos, se hicieron dos _fork_ sobre el repositorio asigando al grupo, uno por el Sr Blanco y otro por el Sr Naranja, aunque este último no era necesario. No obstante, dichos _fork_ no han resultado de utilidad ya que se solventó el problema con los permisos durante la propia sesión de laboratorio y se pudo trabajar directamente con el repositorio ofrecido por la organización.

###  Problemas solventados

Integrado SonarCloud y el repositorio de GitHub con el que se ha trabajado, cada uno de los integrantes del grupo se ha hecho cargo de dos incidencias sobre las que actuar. Para la resolución de dichas incidencias en el grupo se ha llegado a un acuerdo para crear nuevas ramas dentro del repositorio. Cada una de ellas dedicadas a la resolucón de una incidencia concreta. Por ejemplo, la primera incidencia resuelta por el Sr Blanco se ha realizado en la rama _SrBlanco-Issue1_. Así, una vez resueltas las incidencias se han ido integrando las ramas con "develop". Finalizado el trabajo, se ha hecho una integración final con "master", momento en el que se ha lanzado la GitHub Action configurada para la compilación y análisis del código.

**IMPORTANTE**: en estos apartados relativos al análisis del código se ha descrito de forma breve el trabajo que se ha realizado. Para tener una visión más detallada del trabajo de cada uno de los integrantes del grupo, a través del Aula Virtual de la asignatura cada uno de dichos integrantes ha entregado un informe personal en el que se ha detallado qué se ha hecho.

***
