En este apartado se aborda el estado final del proyecto tras realizar una refactorización del código. Así, en los siguientes subapartados se van a tratar los componentes que constituyen el producto una vez refactorizado, qué patrones arquitectónicos se han incluido y cómo se ha logrado su interacción. Finalmente, se proprociona también un resumen de las carcaterísticas principales con las que cuenta la aplicación desarrollada.

En la página [6 - Implementación (tras refactorización)](https://github.com/xFranMe/moviecheck/wiki/6-%E2%80%90-Implementaci%C3%B3n-(tras-refactorizaci%C3%B3n)) se aborda con más detalle cómo ha sido el trabajo con los patrones arquitectónicos introducidos.

#  Decisiones tomadas

Debido a que la organización del código en paquetes no quedaba del todo clara, se ha decidido modificarla. Por ello, en el siguiente subapartado se aborda la organización final del código que se tiene tras las refactorización.

## Nueva organización del contenido

En el apartado [Organización del contenido](https://github.com/xFranMe/moviecheck/wiki/4-%E2%80%90-Implementaci%C3%B3n-inicial#organizaci%C3%B3n-del-contenido) se puede ver cómo estaba organizado el código anteriormente. A continuación, se muestra la nueva organización:

![Nueva organización del contenido](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/code_refact/codeOrganization.png)

Como se puede observar, el paquete "**ui**" ya no existe. Este contenía únicamente los fragmentos asociados a las cuatro secciones relacionadas por la _**Bottom Navigation Bar**_. Se ha decidido simplemente llevar todo este contenido al paquete "**fragments**".

Adicionalmente, se han creado dos nuevos paquetes:

* **repository**: almacena los dos repositorios empleados, _UsersRepository.java_ y _Repository.java_. Más tarde se abordarán en profundidad.
* **viewModels**: alamacena todos los ViewModel empleados, además del ViewModelFactory.

Por último, en la raíz del paquete principal de la aplicación se han añadido dos archivos, **AppContainer.java**, para las dependencias necesarias, y **MyApplication.java**, para la inicialización del contenedor definido en el anterior archivo. También se han incluido las pruebas en los paquetes **androidTest** y **Test**.

El resto de paquetes no han sido modificados.

#  Diagrama de componentes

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

#  Patrones arquitectónicos

Tal y como se acaba de comentar, se han empleado dos patrones arquitectónicos en la versión refactorizada del proyecto. Esta refactorización se ha basado en hacer uso del **Patrón Repository** y del **Patrón ViewModel**, cada uno con una finalidad bien definida. Una vez vistos los detalles de cada unos de estos patrones, se ofrece también una breve explicación de cómo se ha abordado la interacción entre componentes.

## Patrón Repository

El **Patrón Repository** se trata de un patrón que trabaja con el mapeo de metadatos, es decir, correspondencia entre los campos que se almacenan en la base de datos y los campos que tienen los objetos en memoria. Concretamente, este patrón define una capa intermedia o interfaz entre la capa de dominio y el mapeo de datos. Así, desde el "código de cliente" se define qué se quiere recuperar y se pasa a dicha capa intermedia del repositorio. Esa capa será la encargada de recibir qué se quiere y transformarlo en un objeto de consulta o código SQL (haciendo uso de, por ejemplo, los objetos DAO de los que ya se dispone en el proyecto) para, posteriormente, devolver los datos solicitados.

Partiendo de la anterior descripción básica de los que es el Patrón Repository, la principal ventaja que aporta su uso en el proyecto es la de gestionar las peticiones a Room o a la API desde un clase que no necesita conocer absolutamente nada de las capas que se tienen en niveles superiores, como las actividades o los fragmentos. Así, estas capas superiores únicamente necesitan comunicar al repositorio qué necesitan. Adicionalmente, el volcado de todo el código de acceso a Room o a la API, como es el caso de este proyecto, al repositorio (o repositorios), implica una gran mejora en la legibilidad y la claridad del código.

## Patrón ViewModel

El **Patrón ViewModel** se trata de un patrón basado en la creación de clases diseñadas para almacenar y administrar los datos relacionados con la interfaz de usuario, teniendo en cuenta su ciclo de vida. Más concretamente, los ViewModels van a permitir que los datos puedan sobrevivir a cambios de configuración de los dispositivos, como podría ser la rotación de la pantalla. Se busca así separar la propiedad de los datos de la vista de la lógica de controlador de IU.

Dentro del proyecto desarrollado, se han empleado los ViewModels para gestionar los datos de los que requiere la IU. Estos datos son solicitados por las actividades y/o los fragmentos, de forma que los ViewModels se los suministran o los piden al repositorio en cuestión. Se tiene así una capa adicional en la que se delega el trabajo que, en la entrega de seguimiento, era realizado por las propias actividades y fragmentos.

##  Interacciones entre componentes

La interacción entre componentes, como se puede observar en el diagrama anterior, se ha realizado de dos formas principalmente:

* **Solicitud directa de los datos requeridos**: para datos que no dependen de información procedente de una fuente de datos remota y que, por tanto, no pueden ser actualizados a no ser por la interacción del usuario, se ha optado por una solicitud directa. Por ejemplo, si la actividad de inicio de sesión necesita consultar la lista de usuarios ya registrados, dicha actividad solicita a su ViewModel que le facilite dicha información. Este ViewModel se comunicará, a su vez, con el repositorio (UsersRepository, concretamente) para que se la facilite. Así, este repositorio accederá a Room para traer dicha lista. Como se puede observar, se va realizando una delegación de trabajo de forma que cada capa no necesite saber nada de las demás, únicamente de su capa inmediatamente inferior. Es decir, una actividad depende de su ViewModel, pero desconoce todo acerca de los repositorios, de Room y de la fuente de datos remota.
* **Observación a través de LiveData**: al contario que en el caso anterior, existen diversos datos que pueden ser actualizados en cualquier momento, por ejemplo, las películas populares que devuelve la API. De esta forma, para evitar tener que realizar llamadas constantes que devuelvan los datos más recientes, se ha optado por utilizar un patrón de observación. En esto último consiste el **LiveData**. Concretamente, LiveData se trata de una clase que mantiene datos observables, respetando su ciclo de vida. Esto último implica que LiveData solo va a actualizar aquellos datos que se encuentren en un componente cuyo estado de ciclo de vida esté activo. Esta actualización de los datos es posible puesto que LiveData se basa en el patrón **Observer**. Es decir, se realiza una suscripción a un objeto, de forma que cuando este sea modificado se libere una notificación para actuar en consecuencia. Este mecanismo ha sido empleado, por ejemplo, con las películas y los géneros devueltos por la API empleada en el proyecto. Así, el repositorio se suscribe a las películas que devuelve la API y los ViewModels que lo requieran (ExploreFragmentViewModel, concretamente), se suscribe a la referencia mantenida por el repositorio. A su vez, la actividades o fragmentos pertinentes (ExploreFragment en este caso), se suscribe a la referencia mantenida por su ViewModel. De este modo, cuando se produce un cambio en los datos devueltos por la API, el repositorio actualiza su lista de películas, lo que a su vez actualiza la lista de películas del ViewModel. Esto también hará que la actividad o fragmento conozca sobre este cambio y realice una acción como respuesta (como por ejemplo, actualizar la IU para mostrar las nuevas películas recuperadas).

Como ya se ha indicado anteriormente, en la página [6 - Implementación (tras refactorización)](https://github.com/xFranMe/moviecheck/wiki/6-%E2%80%90-Implementaci%C3%B3n-(tras-refactorizaci%C3%B3n)) se proporcionan más detalles acerca de cómo ha sido la incorporación e implementación de estos patrones en el proyecto.

# Principales caracterísitcas de la app final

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