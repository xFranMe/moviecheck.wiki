En esta página se muestra la propuesta inicial de interfaz de usuario (IU) junto al resultdo final de la misma una vez implementada.

# Propuesta inicial

En este apartado se proporciona un vistazo a la propuesta inicial para la organización y el diseño de las pantallas de la aplicación.

##  Mapa de navegación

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

# Trabajo desarrollado

Partiendo de los aspectos considerados inicialmente que han sido expuestos a lo largo de la sección anterior, a continuación se presenta el trabajo desarrollado relativo al diseño de la interfaz de usuario de la aplicación. Tras esto, se abordarán detalles más concretos de cómo ha sido la implementación.

## Mapa de navegación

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