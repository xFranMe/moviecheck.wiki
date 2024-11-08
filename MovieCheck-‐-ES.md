Documentación del Proyecto GPS+ASEE 22/23 - Grupo B01

# Equipo de trabajo

El proyecto presentado en esta Wiki ha sido elaborado por los siguientes integrantes:

* Francisco Javier Mesa Martín - fmesamar@alumnos.unex.es

* Manuel Rodríguez Rodríguez - mrodrigunru@alumnos.unex.es

* David Salguero Carrasco - dasalguer@alumnos.unex.es

* Marcos Santos Muñoz - msantosby@alumnos.unex.es

***
# Introducción

En la presente documentación se aborda el proceso seguido para la confección del proyecto compartido entre las asignaturas de Gestión de Proyectos Software (GPS) y Arquitecturas Software para Entornos Empresariales (ASEE), impartidas en el Grado en Ingeniería Informática en Ingeniería del Software (GIIIS) ofrecido por la Universidad de Extremadura (UEx) a través de la Escuela Politécnica de Cáceres.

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

A continuación, se presentan con mayor detalle las funcionalidades principales de la aplicación a desarrollar. Al hacer uso del término “obra” se está haciendo referencia a películas y series indistintamente.  

* Consultar la información en detalle de una obra, como su título, año de publicación, director, reparto, sinopsis, etc.
* Buscar una obra concreta por título para acceder a su información directamente.
* Filtrar las obras listadas por género y otros atributos de interés, como valoración.
* Añadir una obra a la lista de “Favoritos”. Así, un usuario podrá mantener una colección con las obras que más le han gustado.
* Añadir una obra a la lista de “Pendientes”. Todo usuario podrá guardar aquellas obras que aún no ha visto, pero que le gustaría hacerlo en un futuro.
* Valorar una obra. La valoración de los usuarios (en una escala del 1 al 10) puede resultar de interés para que otros usuarios se fijen en obras no tan conocidas. 
* Añadir un comentario sobre una obra. Se podrá así compartir cualquier opinión con el resto de usuarios de la aplicación.

## Público objetivo

Hilando con los aspectos mencionados en los apartados anteriores, el perfil de usuario más objetivo es el de una persona cinéfila que se encuentre familiarizada con el uso de plataformas digitales para el consumo de contenido audiovisual, recurriendo a ellas asiduamente. Atendiendo a las estadísticas, las carcaterísticas que mejor cercan este perfil son las siguientes:

* **Edad**: la franja de edad que presenta una mayor actividad en plataformas digitales es de 16 a 29 años. Esta cuenta con un índice de acceso medio del 60%, es decir, el 60% de las personas cuya edad está comprendida entre dichos valores utilizan de forma asidua las plataformas comentadas. Destacan sobre todo Netflix con un índice del 88% y Amazon Prime con un 67,10%.
* **Situación laboral / Formación**: la mayor parte de los usuarios activos, según las encuestas, son estudiantes, desempleados o con trabajos esporádicos, que se encuentran realizando estudios post-obligatorios.
 
No obstante, cualquier persona que desee llevar un cierto control sobre las obras que ha visualizado y/o que le gustaría visualizar, es perfectamente candidata a usuario de esta app, con independencia del medio por el que se acceda a dichas obras. Además, todo ello independientemente de la edad, puesto que la interfaz diseñada permite realizar todas las acciones disponibles de forma sencilla e intuitiva.

# Análisis

En esta ocasión se indican todos los casos de uso que conforman la aplicación introducida. Se presentan así dos tipos de casos de uso: los casos de uso estructurales, que son aquellos que implican la creación de una nueva estructura en el modelo de base de datos, y los casos de uso no estructurales. Adicionalmente, se abordan los requisitos funcionales y no funcionales que también han sido tenidos en consideración.

##  Casos de Uso Estructurales

* Crear usuario
* Marcar obra como “Favorita”
* Marcar obra como “Pendiente”
* Añadir comentario
* Añadir valoración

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
* Obtener datos procedentes de una API remota
* Añadir pantalla "Acerca de"

##  Conjuntos de casos de uso

Tal y como se indica en el enunciado del proyecto, se plantea una situación en la que se comienza trabajando únicamente con algunos de los casos de usos mostrados anteriormente para después, en la quinta semana, sumar al proyecto el resto de casos de uso que se han dejado fuera del primer grupo. Se simula así un escenario real en el que el cliente solicita nuevas características para la aplicación en medio del proceso de desarrollo.

Se tiene así la siguiente división en dos subconjuntos de casos de uso.

### 1º Subconjunto

Este primer subconjunto, constituido por los casos de uso "originales", está formado por 3 casos de uso estructurales y 9 no estructurales:

* CU01 - Crear usuario (Estructural)
* CU02 - Marcar obra como “Favorita” (Estructural)
* CU03 - Añadir comentario (Estructural)
* CU04 - Eliminar usuario
* CU05 - Añadir pantalla de detalle de usuario
* CU06 - Añadir pantalla de detalle de una obra
* CU07 - Desmarcar obra como "Favorita"
* CU08 - Obtener datos procedentes de una API remota
* CU09 - Añadir tabs para navegar dentro del detalle de una obra
* CU10 - Añadir pantalla "Acerca de"
* CU11 - Añadir filtros de búsqueda por título y etiquetas
* CU12 - Eliminar comentario

### 2º Subconjunto

En este segundo subconjuto se recojen los nuevos casos de uso requeridos por el cliente a partir de la quinta semana. En total son 2 casos estructurales y 2 no estructurales:

* CU13 - Añadir valoración (Estructural)
* CU14 - Marcar obra como “Pendiente” (Estructural)
* CU15 - Desmarcar obra como "Pendiente"
* CU16 - Añadir pantalla de visualización de una lista (“Favoritos” y “Pendientes”)

## Requisitos funcionales

En lo que respecta a requisitos funcionales, se tiene que un usuario deberá registrarse para poder contar con unas credenciales con las que acceder a la app. Además, en caso de que lo desee, también podrá eliminar toda la información de su perfil para tramitar así su baja del sistema.

Una vez dentro de la app, el usuario podrá consultar una lista con los últimos estrenos del momento. A través de esta lista, o buscando un título concreto, podrá consultar la información en detalle de las obras. Se incluye también la posibilidad de aplicar filtros para facilitar la tarea de búsqueda.

Adicionalmente, se podrán marcar obras como “Favoritas” y “Pendientes”. Se da lugar así a la creación de las dos listas pertinentes, las cuáles podrán ser visualizadas y editadas (desmarcar una obra como “Favorita” y/o “Pendiente”). A través de estas listas podrá consultarse también el detalle de las obras, desde el cuál se podrán otorgar las valoraciones y publicar los comentarios deseados.

## Requisitos no funcionales

Por su parte, los requisitos no funcionales definidos se engloban en los siguientes puntos:

* **Usabilidad**: la interacción con la interfaz de usuario debe ser simple e intuitiva para lograr gestionar el propósito de la misma con versatilidad.
* **Seguridad y privacidad**: puesto que los usuarios emplearán credenciales para el acceso a la aplicación, habrá que controlar el acceso y la vulnerabilidad de los datos.
* **Disponibilidad**: se pretende que la aplicación mantenga sus servicios operativos durante el mayor periodo de tiempo posible.
* **Tiempo de respuesta**: al recuperar datos a través de una API se debe tratar de dar una respuesta lo antes posible al usuario.
* **Integridad**: los datos mostrados en todo momento deben ser correctos y estar actualizados.
* **Rendimiento**: se busca una baja utilización de los recursos disponibles (por ejemplo, en el uso de la batería y memoria principal) al tratarse básicamente de una aplicación de gestión y consulta.

# Metodología de desarrollo

Para desarrollar el proyecto de una manera eficaz y eficiente a lo largo del tiempo disponible, se va a seguir el modo de trabajo y las actividades establecidas por la metodología conocida como Proceso Unificado (Unified Process o UP). Este marco de trabajo será la base para transformar los requisitos del cliente en un sistema software completo, es decir, en la aplicación que se ha descrito en las secciones anteriores.

En los siguientes subapartados se profundiza más en el Proceso Unificado y la planificación resultante una vez seguidas sus directrices.

##  Proceso de desarrollo

Como se acaba de puntualizar, el proceso de desarrollo software seguido en este proyecto se trata del definido por el Proceso Unificado. Este se caracteriza por tres aspectos básicos:

* Es iterativo e incremental: el desarrollo se organiza en iteraciones que se reparten entre un total de 4 fases (Inicio, Elaboración, Construcción y Transición). La idea es incrementar el valor del producto en cada iteración añadiendo mejoras y nuevas funcionalidades.
* Está dirigido por casos de uso: estos casos de uso son los que van a definir la carga de trabajo en cada una de las anteriores iteraciones. Para cada uno de ellos se seguirá un proceso formado por 5 disciplinas (Requisitos, Análisis y Diseño, Implementación, Prueba y Despliegue).
* Está centrado en la arquitectura: al mismo tiempo que se añaden nuevas funcionalidades, la arquitectura del sistema se va construyendo de forma iterativa. Además, se asume que no existe un único modelo que sea aplicable a todo el sistema en desarrollo.

A modo de resumen y de forma muy general, el proceso de desarrollo especificado por el Proceso Unificado, que será aplicado en el siguiente apartado, establece la siguiente forma de proceder:

* Definición de tareas:
  * Determinar el tamaño de una iteración.
  * Calcular el número total de iteraciones que habrá en cada una de las 4 fases. Como norma general, el reparto debe ser Inicio - 10%, Elaboración - 10%, Construcción - 60% y Transición - 20%.
* Secuenciación de tareas:
  * Determinar los casos de uso estructurales.
  * Distribuir los casos de uso a lo largo de las distintas iteraciones, priorizando siempre los casos de uso estructurales.
* Obtención de la planificación:
  * Se debe tratar de maximizar el uso de los recursos disponibles en cada iteración siempre que sea posible.

##  Planificación del proyecto

A continuación, siguiendo las directrices del Proceso Unificado y teniendo en cuenta las restricciones impuestas en el enunciado del proyecto, se aborda en detalle la planificación llevada a cabo.

### Proceso de planificación
#### Restricciones del proyecto

* Con el cliente se fija inicialmente un plazo de desarrollo de 7 semanas. Este corto periodo de tiempo implica que la duración de las iteraciones se vea reducida a únicamente 1 semana.
* Los recursos de los que se dispone vienen reflejados en la siguiente tabla:

![Recursos Proyecto](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/Recursos.png)

* Respecto a los casos de uso, se parte de la idea de que todos presentan la misma complejidad, siendo el tiempo total dedicado a cada uno de ellos exactamente el mismo.
* Respecto a la planificación y distribución de casos de uso en iteraciones, se tiene que más de un rol puede participar en una misma disciplina de un caso de uso en una iteración. Sin embargo, una misma disciplina de un caso de uso concreto no puede ser abordada en más de una iteración, es decir, las disciplinas son indivisibles en lo que a iteraciones se refiere.

Las anteriores consideraciones serán tenidas en cuenta a lo largo de la planificación presentada en los siguientes subapartados.

#### Reparto de casos de uso

Como ya se ha indicado en la sección [Conjunto de casos de uso](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#conjuntos-de-casos-de-uso), se comienza trabajando únicamente con una bolsa de casos de uso reducida. Por ello, la planificación aquí detallada se centra exclusivamente en ese primer subconjunto, formado por 12 casos de uso. La división exacta puede consultarse en la sección mencionada.

La inclusión de los 4 casos de usos restantes del segundo subconjunto en la quinta semana se verá reflejada en la sección [Distribución de los casos de uso](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#distribuci%C3%B3n-de-los-casos-de-uso).

#### Tamaño y número de iteraciones

El tamaño de iteración ya viene dado por las restricciones del proyecto. Esta duración es de **1 semana**.

Como el plazo de tiempo designado por el cliente es de 7 semanas, el número total de iteraciones del que se dispone en un inicio es de **7 iteraciones**.

![Número total de iteraciones](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/formulas/IteracionesProyecto.png)

#### Tiempo bruto dedicado al proyecto

Dado que el plazo de tiempo total para el proyecto es de 7 semanas, cada semana se trabaja 5 días y cada día tiene una jornada laboral de 8 horas, el **tiempo total bruto que una sola persona dedica al proyecto es de 280 horas**.

![Tiempo bruto dedicado por rol](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/formulas/TiempoBrutoPersona.png)

Como se dispone de 4 roles diferentes, el tiempo total bruto dedicado al proyecto será de 280 multiplicado por 4, resultando en **1120 horas**. Sin embargo, en las restricciones del proyecto se ha indicado para cada rol una dedicación diferente, es decir, no todos los roles van a dedicar el mismo número de horas en trabajar en el proyecto. 

#### Tiempo neto dedicado al proyecto

Aplicando cada porcentaje de dedicación a su rol correspondiente, el tiempo que es dedicado por cada rol al proyecto es el siguiente:

![Tiempo neto dedicado por rol](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/formulas/DedicacionRol.png)

En resumen:

* Jefe de proyecto dedica 56 horas.
* Arquitecto software dedica 280 horas.
* Desarrollador Senior dedica 280 horas.
* Desarrollador Junior dedica 140 horas.

Así, sumando los resultados obtenidos para cada uno de los roles, el **tiempo total neto dedicado al proyecto es de 756 horas**.

#### Tiempo productivo dedicado al proyecto

La **productividad laboral** es un factor a tener muy en cuenta a la hora de estimar el número total de horas reales que se van a dedicar a un proyecto, ya que un trabajador, por norma general, no dedica el 100% de su tiempo disponible al trabajo que se le encomienda. Por ello, a la planificación que se está realizando también hay que aplicarle esta productividad. No hacerlo supondría contar con un tiempo de dedicación poco realista que, sin duda, se quedaría corto en la mayoría de las ocasiones.

Realizada una pequeña investigación, se ha encontrado que según el [Instituto Nacional de Estadística (INE)](https://www.ine.es/jaxiT3/Datos.htm?t=32938), la productividad laboral española para el segundo trimestre de 2022 es del 3,3792 en una escala sobre 4. Es decir, se trata de una productividad laboral del 85% aproximadamente (84,5%).

![Productividad laboral según el INE](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/ProductividadINE.jpg)

De este modo, para obtener de forma definitiva el tiempo total y real dedicado al proyecto solo quedaría aplicar el anterior porcentaje de productividad laboral a los resultados obtenidos en el apartado anterior.

![Tiempo produtivo dedicado por rol](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/formulas/TiempoProductivo.png)

En resumen:

* Jefe de proyecto dedica 47,6 horas productivas.
* Arquitecto software dedica 238 horas productivas.
* Desarrollador Senior dedica 238 horas productivas.
* Desarrollador Junior dedica 119 horas productivas.

Sumando los resultados obtenidos para cada uno de los roles, el **tiempo total productivo dedicado al proyecto es de 642,6 horas**.

#### Reparto del tiempo productivo

Una vez obtenido el tiempo total productivo que se dedica al proyecto, se procede a repartirlo entre el modelado de negocio (Business Model o BM) y el resto de disciplinas de casos de uso.

Para el modelado de negocio se reserva un 15% del total, obteniendo una dedicación de **96,39 horas**. Por otro lado, para el resto de disciplinas de casos de uso se reserva el 85% restante, resultando en una dedicación de **546,21 horas**.

![Reparto del tiempo productivo](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/formulas/RepartoTiempoProductivo.png)

Adicionalmente, del 85% (546,21 horas) reservado para los casos de uso se ha decidido reservar un 10% extra para dedicar también al modelado de negocio. El porqué de esta decisión se debe al tiempo y esfuerzo que se le dedica dicha disciplina durante las fases de Inicio y Elaboración.

![Fases del Proceso Unificado](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/EsfuerzoDisciplinas.png)

De este modo, aplicando el 10% sobre el 85% dedicado a CU, se obtiene una cantidad de **54,62 horas adicionales para BM**. Sumando dichas horas al tiempo que ya se había atribuido anteriormente al modelado de negocio, este cuenta con **151,01 horas en total**.

Asimismo, las anteriores 54,62 horas deben ser descontadas del tiempo dedicado a CU (que es lo mismo que aplicar el 90% del 85% original), resultando finalmente en un total de **491,59 horas dedicadas a casos de uso**.

![Reparto final del tiempo productivo](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/formulas/RepartoFinal.png)

#### Tiempo dedicado por caso de uso

Partiendo de que en el apartado anterior se ha obtenido un total de 491,59 horas para CU y que, inicialmente, se trabaja exclusivamente con el primer subconjunto de casos de uso (formado por 12 casos de uso), el tiempo dedicado por caso de uso se obtiene de dividir las 491,59 horas entre los 12 casos de uso vigentes. Este reparto es equitativo, es decir, se otorga el mismo número de horas a cada uno de los casos de uso ya que en las restricciones del proyecto se ha indicado que todos los casos de uso presentan la misma complejidad. En definitiva, **a cada caso de uso se le dedican 40,97 horas**.

![Tiempo dedicado a un caso de uso](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/formulas/TiempoCasoDeUso.png)

#### Reparto del tiempo de caso de uso entre disciplinas

Siguiendo el flujo de trabajo impuesto por la metodología seguida, el Proceso Unificado, para elaborar cada caso de uso se deben completar de forma iterativa e incremental una serie de disciplinas. Estas disciplinas son: Requisitos (R), Análisis y Diseño (A&D), Implementación (IMP), Test e Integración (T&I) y Despliegue (D). Cada una de estas disciplinas requiere de una dedicación y un esfuerzo diferente. Por ello, tomando como referencia otra vez la gráfica de dedicación de las disciplinas en las fases del Proceso Unificado (vista anteriormente) y el propio [esfuerzo aplicado en dichas fases](https://sceweb.uhcl.edu/helm/RationalUnifiedProcess/), se ha asignado un porcentaje a cada una de ellas para repartir de forma efectiva el tiempo dedicado a un caso de uso.

![Gráfica de esfuerzo de las fases del Proceso Unificado](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/EsfuerzoDedicacion.png)

Atendiendo a las gráficas comentadas, los porcentajes obtenidos son los siguientes:

* **Requisitos (R)**: esta disciplina es abordada en su mayor parte durante las fases de Inicio y Elaboración. El esfuerzo dedicado en estas fases es aproximadamente del 5% y el 20% respectivamente. Por ello, se ha decidido otorgar a esta disciplina un **10%** del tiempo total de un caso de uso.
* **Análisis y Diseño (A&D)**: en su mayor parte es tratada en la fase de Elaboración. Como su esfuerzo es del 20%, también se asigna un **20%** a esta disciplina.
* **Implementación (IMP)**: esta tercera disciplina se aborda entre las fases de Elaboración y Construcción. Partiendo de que en ambas fases se dedica un esfuerzo del 20% y el 65% respectivamente, se ha optado por asignarle un porcentaje del **40%**.
* **Test e Integración (T&I)**: las pruebas se realizan de forma moderada a lo largo de las fases de Construcción y Transición. Ambas fases presentan un esfuerzo del 65% y 10% respectivamente. Teniendo en cuenta que la dedicación a esta disciplina no es tan intensa a lo largo de dichas fases, se le otorga un **20%** del tiempo de un caso de uso.
* **Despliegue (D)**: esta disciplina se efectúa principalmente durante la fase de Transición, a la que se dedica un 10%. Por ello, se le asigna el **10%** restante del tiempo total dedicado a un caso de uso.

Aplicando los porcentajes establecidos, las horas dedicadas a cada disciplina en la elaboración de un caso de uso quedan de la siguiente forma:

![Tiempo dedicado a las disciplinas de un caso de uso](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/formulas/TiempoDisciplinas.png)

En resumen:

* **Requisitos (R)**: 4,1 horas (10%)
* **Análisis y Diseño (A&D)**: 8,19 horas (20%)
* **Implementación (IMP)**: 16,39 horas (40%)
* **Test e Integración (T&I)**: 8,19 horas (20%)
* **Despliegue (D)**: 4,1 horas (10%)

#### Asignación de disciplinas a roles

Tal y como se ha indicado previamente, en este proyecto hay disponible 4 roles diferentes: Jefe de Proyecto (JP), Arquitecto Software (AS), Desarrollador Senior (DS) y Desarrollador Junior (DJ). Cada uno de esto roles presenta una dedicación propia y debe ser asignado las tareas que le correspondan. Dichas tareas son las disciplinas que se desarrollan a lo largo de las iteraciones, es decir, el modelado de negocio (BM) y el resto de disciplinas de CU ya vistas.

Para realizar un reparto realista, se ha consultado la [documentación sobre la metodología de Proceso Unificado proporcionada por la Universidad de Houston](https://sceweb.uhcl.edu/helm/RationalUnifiedProcess/process/workflow/ovu_core.htm). Dicha documentación otorga un análisis en detalle de cada una de las disciplinas involucradas, incluyendo los distintos roles que participan en cada una de ellas. Un ejemplo de los roles que intervienen en la disciplina de Requisitos es el siguiente:

![Roles involucrados en la disciplina de Requisitos](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/RolesDisciplinas.png)

Como se puede observar, son roles mucho más específicos, aunque sirve de guía general para poder realizar una correspondencia entre los cuatro roles disponibles en este proyecto. Así, la siguiente tabla refleja la asignación de disciplinas realizada.

![Tabla de reparto de disciplinas entre roles](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/TablaRoles.png)

#### Tiempo asignado a cada rol por iteración

Finalmente, antes de continuar con la distribución de los casos de uso, se procede a estimar el tiempo del que dispone cada rol para dedicar a las diferentes disciplinas en cada una de las iteraciones. En este caso, se debe tener en cuenta que el Jefe de Proyecto dedica todo su tiempo (47,6 horas) al modelado de negocio (BM). Por otro lado, respecto al resto de roles, se divide su tiempo disponible entre el número total de iteraciones (7):

![Tiempo asignado a cada rol por iteración](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/formulas/AsignacionRolIteracion.png)

Se tiene así lo siguiente:

* Arquitecto Software tiene asignadas **34 horas** por iteración.
* Desarrollador Senior tiene asignadas **34 horas** por iteración.
* Desarrollador Junior tiene asignadas **17 horas** por iteración.

###  Distribución de los casos de uso

Realizada la planificación inicial del proyecto, se distribuyen los distintos casos de uso a lo largo de las iteraciones disponibles. Concretamente, se han realizado dos distribuciones, reflejadas ambas a través de hojas de Excel. La primera de ellas cuenta únicamente con los 12 casos de uso que componen el primer subconjunto. Esta se trataría de la distribución estimada según las primeras indicaciones del cliente. Por otro lado, la segunda distribución ya incluye el segundo subconjunto de casos de uso que entran en juego a partir de la quinta semana, simulando la inclusión de los nuevos requisitos solicitados por el cliente. Como cada iteración dura una semana, la segunda distribución variará a partir de la quinta iteración.

En la representación de ambas distribuciones se sigue el mismo esquema. En el "eje Y" se tienen los distintos casos de uso, apareciendo resaltados en rojo aquellos que son estructurales. En el "eje X" se tienen las iteraciones del proyecto. Adicionalmente, las disciplinas llevadas a cabo a lo largo de las iteraciones para los distintos casos de uso aparecerán de varios colores. El color azul indica que la disciplina ha sido llevada a cabo por el Arquitecto Software, el amarillo por el Desarrollador Senior y el verde por el Desarrollador Junior.

La primera distribución, denominada como "**Distribución Inicial**", es la siguiente:

![Distribución inicial de los casos de uso](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/DistribucionInicial.png)

Por otro lado, la segunda y definitiva distribución, denominada como "**Distribución Modificada**", es la que se aprecia a continuación:

![Distribución modificada de los casos de uso](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/DistribucionModificada.png)

Como se puede observar, en esta última distribución se han añadido 2 iteraciones adicionales para poder llevar a cabo todas las disciplinas de los nuevos casos de uso. Además, en todo momento se ha priorizado la consecución de los casos de uso estructurales, no empezar con las implementaciones hasta la fase de Elaboración y los despliegues hasta la fase de Transición, y maximizar el uso del tiempo disponible por cada rol. Sobre esto último se profundiza en el siguiente apartado.

###  Análisis de la distribución

Partiendo de las dos distribuciones previas, a continuación se presentan una serie de tablas que muestran el trabajo y esfuerzo realizado por cada uno de los roles involucrados a lo largo de las iteraciones.

Para la "**Distribución Inicial**" se tienen los siguientes registros:

* **Arquitecto Software**

![Tiempo dedicado por el Arquitecto Software](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/TablaArquitectoSoftware.png)

La participación del Arquitecto Software se da principlamente en las primeras 5 iteraciones. En las dos últimas el tiempo dedicado se ve reducido significativamente ya que no es el responsable de las disciplinas que se abordan durante la fase de Transición. Esto se aprecia mejor en la siguiente gráfica de esfuerzo.

![Gráfica de esfuerzo del Arquitecto Software](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/DI_EsfuerzoAS.png)

En resumen, emplea 180,28 horas y se reserva 57,72 horas.

* **Desarrollador Senior**

![Tiempo dedicado por el Desarrollador Senior](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/TablaDesarrolladorSenior.png)

El caso del Desarrollador Senior es bastante similar al caso del Arquitecto Software, salvo que ahora sí que tiene mayor presencia en la fase de Transición al trabajar con despliegues. Por ello, su gráfica de esfuerzo es similar a la anterior.

![Gráfica de esfuerzo del Desarrollador Senior](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/DI_EsfuerzoDS.png)

Finalmente consume 217,14 horas y se reserva 20,86 horas.

* **Desarrollador Junior**

![Tiempo dedicado por el Desarrollador Junior](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/TablaDesarrollarJunior.png)

Por último, el Desarrollador Junior participa en todas las iteraciones disponibles salvo en la primera. Esto se debe a que las implementaciones, disciplina en la que empieza a involucrarse este rol, no comienzan hasta la segunda iteración (cuando empieza la fase de Construcción). 

![Gráfica de esfuerzo del Desarrollador Junior](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/DI_EsfuerzoDJ.png)

Este emplea 94,22 horas y se reserva 24,78 horas.

Sumando todos los tiempos empleados por los tres roles (tiempo consumido) se tiene un total de **491,64 horas**. Este valor se encuentra muy próximo al valor estimado en la planificación, que era de **491,59 horas**.

Por otro lado, para la "**Distribución Modificada**", se han obtenido los siguientes resultados:

* **Arquitecto Software**

![Tiempo dedicado por el Arquitecto Software (Distribución Modificada)](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/TablaMod_AS.png)

De igual forma que ocurría en la Distribución Inicial, la participación del Arquitecto Software se da en las primeras 7 iteraciones, mientras que en las dos últimas el tiempo dedicado se ve reducido significativamente, correspondientes a la fase de Transición. Su nueva gráfica de esfuerzo se presenta a continuación.

![Gráfica de esfuerzo del Arquitecto Software (Distribución Modificada)](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/DM_EsfuerzoAS.png)

Este emplea ahora 229,45 horas y se reserva 8,55 horas.

* **Desarrollador Senior**

![Tiempo dedicado por el Desarrollador Senior (Distribución Modificada)](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/TablaMod_DS.png)

De nuevo, el Desarrollador Senior se comporta de forma similar al Arquitecto Software, pero con mayor presencia durante la Transición. Su gráfica de esfuerzo es prácticamente idéntica.

![Gráfica de esfuerzo del Desarrollador Senior (Distribución Modificada)](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/DM_EsfuerzoDS.png)

Consume 229,4 horas y se reserva 8,6 horas.

* **Desarrollador Junior**

![Tiempo dedicado por el Desarrollador Junior (Distribución Modificada)](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/TablaMod_DJ.png)

Por último, el Desarrollador Junior participa otra vez en todas las iteraciones disponibles exceptuando la primera de ellas. Esto se debe al mismo motivo, a que las implementaciones, disciplina en la que empieza a involucrarse este rol, no comienzan hasta la segunda iteración (cuando empieza la fase de Construcción). 

![Gráfica de esfuerzo del Desarrollador Junior (Distribución Modificada)](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/DM_EsfuerzoDJ.png)

Este emplea finalmente 98,3 horas y se reserva 20,7 horas.

Con esta nueva distribución, el tiempo consumido asciende a las **557,15 horas**.

###  Planificación del proyecto

Partiendo de la distribución de casos de uso completa ("Distribución Modificada") y del esfuerzo realizado por los distintos roles en cada una de las 9 iteraciones, se ha elaborado una planificación del proyecto haciendo uso de la herramienta software [Microsoft Project](https://www.microsoft.com/es-es/microsoft-365/project/project-management-software).

Esta herramienta tiene por objetivo planificar y controlar proyectos, favoreciendo la productividad del equipo de trabajo, mejorando la colaboración entre los diferentes roles, evitando retrasos y asegurando entregas en los plazos previstos. Para ello, permite planificar tareas de forma más detallada, otorga una visión de todo el proyecto para la toma de decisiones y detección de errores, y proporciona informes en tiempo real sobre la evolución del proyecto para poder realizar análisis de distintos aspectos de forma sencilla e intuitiva.

Haciendo uso de este software, en primer lugar se han definido los [recursos](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#restricciones-del-proyecto) que están disponibles en el proyecto:

![Recursos del proyecto](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/Project_Recursos.png)

Se tienen así los roles que ya se han comentado anteriormente. Para cada uno de ellos se refleja su dedicación al proyecto (columna “Capacidad”) y su coste por hora (columna “Tasa”). Además, se ha decidido no incluir un valor para el coste de las horas extra, ya que se ha planificado el proyecto para adaptar las tareas a realizar a la jornada laboral y la dedicación de cada uno de los roles presentes.

Establecidos los recursos, se ha procedido a realizar dos planificaciones, una orientada a iteraciones y otra a casos de uso.

#### Planificación por Iteraciones

##### Descripción general

Para ejecutar esta planificación, en primer lugar se ha definido la tarea denominada "PROYECTO". Esta se trata de la tarea principal que va a actuar como contenedor del resto de las tareas a definir en las 9 iteraciones que se van a ir construyendo.

![Planificación por Iteraciones](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/Project_Iteraciones.png)

Así, por cada una de las iteraciones presentes se han incluido las tareas a realizar. Estas tareas se dividen en dos grupos principales:

* _**Management disciplines**_: contiene disciplinas propias de BM. Estas se clasifican, a su vez, en las tres siguientes categorías:

  * _Project Management_
  * _Environment_
  * _Configuration & Change Management_

  Si bien en las distribuciones realizadas en Excel este tipo de tareas no se reflejaban, ahora en Project deben tenerse en cuenta. Aquí entran en juego los roles que dedican parte de su tiempo a dichas tareas. Por un lado, está el Jefe de Proyecto, que dedica a BM todo el tiempo que tiene disponible (47,60 horas) y, por otro lado, el Arquitecto Software que dedica el sobrante del que dispone al realizar las tareas que tiene asignadas de CU.

* _**Use cases disciplines**_: dentro de esta categoría se abordan las distintas disciplinas que están presentes en la iteración en cuestión. Por ejemplo, echando un vistazo a la Distribución Modificada, se tiene que en la Iteración 01 se abordan dos disciplinas, Requisitos (_Requirements_ o R) y Análisis & Diseño (_Analysis and Design_ o A&D) a lo largo de los primeros 6 casos de uso. Por tanto, dentro de estas disciplinas aparecerán las tareas relativas a _Requirements_ y _Analysis and Design_.

![Disciplinas en la Iteración 1](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/Project_Iteracion1.png)

No obstante, siempre se debe realizar un pequeño porcentaje de tareas asociadas a BM. Estas estarán presentes tanto dentro como fuera (_Business Modeling_ en la captura anterior) de las disciplinas de CU.

![BM en disciplinas de CU](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/Project_BM_Requisitos.png)

Como ya se ha comentado anteriormente, serán el Jefe de Proyecto y el Arquitecto Software los encargados de completarlas.

A continuación, se aborda los distintos aspectos de la planificación realizada de forma más detallada.

##### Distribución de tareas

Tal y como se ha especificado previamente, el proyecto consta de 9 iteraciones que se dividen en cuatro fases: Inicio (1 iteración), Elaboración (1 iteración), Construcción (5 iteraciones) e Implementación (2 iteraciones). Cada una de estas fases cuenta con una serie de objetivos a cumplir antes de poder avanzar a la siguiente fase. A continuación se presenta, a modo de resumen, el trabajo realizado en cada una de las fases y sus respectivas iteraciones:

* **Inicio**: es la encargada de iniciar el proyecto y su objetivo principal es definir los requisitos para los casos de uso estructurales en una sola iteración (**Iteración 1**). En su planificación se realizarán las tareas de **BM** correspondientes además de las tareas de **Requisitos (RE)** de los casos de uso CU01 - CU06 y las tareas de **Análisis y Diseño (A&D)** de los casos de uso CU01 - CU05. Cada una de estas tareas de CU se compondrán a su vez de dos subtareas que distribuirán el tiempo de la tarea principal.

* **Elaboración**: su objetivo principal en la implementación de los casos de uso estructurales. Esta fase tiene una duración de una única iteración (**Iteración 2**), en la que se realizarán las tareas de BM correspondientes a dicha iteración y la **Implementación (IMP)** de los casos de uso CU01 - CU05. La tarea de implementación, al igual que la de Requisitos y Análisis y Diseño, se compone de dos subtareas.

* **Construcción**: esta fase, compuesta por 5 iteraciones, no finaliza hasta comenzar con los primeros Despliegues de casos de uso. 
  * **Iteración 3**: además de las tareas propias de **BM**, se abordarán los **Requisitos (RE)** de los casos de uso CU07 - CU10, el **Análisis y Diseño (A&D)** de los casos de uso CU06 - CU08, y las tareas de **Test (TEST)** e **Integración (INT)** para los casos de uso CU01 - CU05. 
  * **Iteración 4**: en esta segunda iteración de la Construcción se realizarán, como siempre, las tareas de BM pertinentes junto a los **Requisitos (RE)** de los casos de uso CU11 y CU12, el **Análisis y Diseño (A&D)** de los casos de uso CU09 - CU11, y las tareas de **Test e Integración (TEST + INT)** para los casos de uso CU06 - CU08.
  * **Iteración 5**: en esta iteración aparecerá una ampliación del número de casos de uso debido a la demanda de nuevas funcionalidades por parte del cliente. Dentro de dichos casos de uso aparecen más estructurales (CU13 y CU14) a los cuales se les decide dar prioridad. Junto a ellos aparecen también otros dos casos de uso no estructurales (CU15 y CU16). Por ello, en esta iteración se realizarán, además de las tareas propias de **BM**, las tareas de **Requisitos (RE)** y de **Análisis y Diseño (A&D)** para los nuevos casos de uso introducidos (CU13 - CU16). También se completarán las tareas de **Test e Integración (TEST + INT)** para los casos de uso CU06 - CU08.
  * **Iteración 6**: en esta cuarta fase de la Construcción se procederá con las **Implementaciones (IMP)** de los casos de uso CU09 - CU14, seguido de las tareas de **Test e Integración (TEST + INT)** de los casos de uso CU13 - C14. Todo ello acompañado del trabajo de **BM** correspondiente.
  * **Iteración 7**: se corresponde con la última de las iteraciones de la fase de Construcción, momento en el que se ejecutan las tareas de **Implementación (IMP)** de los casos de uso CU11, CU12 y CU15, y las tareas de Test e Integración (TEST + INT) de los casos de uso CU09 - CU012.

* **Implementación**: la **Iteración 8** es el momento en el que se comienzan a realizar los **Despliegues (D)** de los casos de uso que se encuentren con las tareas de Test e Integración (TEST + INT) finalizadas. Estos se realizan por paquetes de casos de uso y se componen por tres subtareas.
  * **Iteración 8**: se realizan los despliegues de los primeros 8 casos de uso (CU01 - CU08). Además, se abordan también las tareas de **BM**, la **Implementación (IMP)** del caso de uso CU16 y las tareas de **Test e Integración (TEST + INT)** de los casos de uso CU15 y CU16. 
  * **Iteración 9**: finalmente, en esta última iteración de la planificación se realizan los últimos **Despliegues (D)** del proyecto en un paquete con los últimos 8 casos de uso (CU09 - CU16).

##### Vistas

Para dar lugar a toda la distribución de tareas anterior, sobre la planificación se han utilizado múltiples vistas dentro de la herramienta de MS Project. Estas vistas proporcionan diferente información que ayuda a comprender el proceso tanto de manera global como de manera específica.

###### Diagrama de Gantt

La primera de las vistas empleadas es la vista del **Diagrama de Gantt**, con la que se puede observar toda la información y el orden de las tareas definidas en el proyecto. Así, en el panel izquierdo de la vista aparecen una serie de columnas con información clave. De izquierda a derecha se tiene:

* **Nombre de tarea**: nombre de la tarea que se está tratando. 
* **Duración**: tiempo en días que se tarda en realizar la tarea. 
* **Comienzo**: fecha de inicio de las tareas.
* **Fin**: fecha de finalización de las tareas.
* **Predecesoras**: indica cuáles serán las tareas predecesores, es decir, aquellas que son necesarias realizar antes de comenzar la tarea que se esté tratando.
* **Nombre de los recursos**: recursos asignados (roles) para la realización de las tareas.
* **Trabajo**: tiempo en horas dedicado a las tareas. 

Finalmente, en el panel derecho de la vista se puede apreciar toda la distribución a través de un diagrama en el que se incluyen los días de la semana correspondientes a cada iteración, los días de la semana en los que se realiza una determinada tarea, el recurso encargado de realizar dicha tarea y las tareas predecesoras si esta las tuviese.

![Diagrama de Gantt](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/project_Diagrama_Gantt.PNG)

###### Uso de Tareas

La segunda vista utilizada es la de **Uso de Tareas**. Sobre la parte izquierda de esta nueva vista se tiene la misma información que la que aparece en la anterior vista del Diagrama de Gantt. Sin embargo, en el panel derecho se ofrece algo completamente diferente. 

La información proporcionada en esa parte derecha muestra cuáles son las horas dedicadas a cada una de las tareas, de forma que en todo momento se puede saber qué tareas se están realizando en un determinado día y qué cantidad de tiempo se les ha asignado. Toda la información mostrada en esta parte se puede verificar si se analiza la columna "Trabajo", ya que las horas deben coincidir.

Por todo ello, es sobre esta vista donde se han realizado las asignaciones de los tiempos de cada tarea dentro de la planificación.

![Vista de Uso de Tareas](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/project_Uso_Tareas.PNG)

###### Uso de Recursos

La tercera y última vista a la que se ha recurrido es la de **Uso de Recursos**. Esta vista proporciona también cuáles son las tareas realizadas en cada una de las iteraciones, pero de una forma diferente a las dos vistas anteriores, ya que aquí dichas tareas se agrupan y engloban dentro de los recursos (roles) a los que han sido asignadas.

Así, en la parte izquierda de esta vista se encuentran los recursos del proyecto y el trabajo total realizado por los mismos. Mientras tanto, en la parte derecha se encuentran distribuidos los tiempos de las tareas a lo largo de los días que constituyen las diferentes iterciones.

![Vista de Uso de Recursos](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/project_Uso_Recursos.PNG)

Por ejemplo, para ver las tareas asociadas al Arquitecto Software a partir de esta vista habría que hacer click sobre el icono situado inmediatamente a la izquierda de su nombre en la columna "Nombre del recurso". Esto desplegará en el panel izquierdo una lista con todas sus tareas asignadas dentro del proyecto junto al trabajo en horas realizado en cada una de ellas. Por otro lado, en el panel derecho aparecerá la distribución de horas de las tareas en cada uno de los días de una iteración determinada.

![Uso de Recursos del Arquitecto Software](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/project_Uso_Recursos_AS.PNG)

Respecto a lo anterior, para seguir una planificación lo más fiel posible a las estadísticas encontradas acerca de la productividad laboral, además de distribuir el tiempo de forma homogénea entre todas las tareas presentes en los 5 días hábiles de la iteración, se ha aplicado el 85% de dicha productividad al monto total de la jornada laboral (8 horas diarias). Por ello, la jornada laboral del Arquitecto Software, por ejemplo, es de 6,8 horas diarias. A esta cantidad de tiempo también se le aplica la dedicación de cada uno de los roles, siendo el caso del Arquitecto Software del 100%. Esto quiere decir que el Arquitecto Software dedica en su totalidad sus 6,8 horas productivas diarias al proyecto. Aún así, es posible que un rol no pueda emplear sus horas productivas diarias en realizar tareas a lo largo de todas las iteraciones. Por ejemplo, el Desarrollador Junior no trabaja en la primera iteración, a pesar de tener tiempo, ya que no hay tareas disponibles de su nivel.

![Uso de Recursos del Desarrollador Junior](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/project_Uso_Recursos_DJ.PNG)

##### Camino crítico

Una de las cosas más importantes dentro una planificación es el seguimiento del **camino crítico**. 
El camino crítico está conformado por las tareas críticas del proyecto. Dichas tareas son aquellas que no pueden ser modificadas o atrasadas en tiempo, ya que son las que determinan la fecha de finalización de las iteraciones y del proyecto en general. En el caso del proyecto que se está desarrollando, las tareas que conforman el camino crítico son aquellas que inician y finalizan las actividades principales del proyecto, es decir, el desarrollo de las disciplinas de cada caso de uso (RE, A&D, IMP, TEST e INT y D), así como también las tareas padre donde se encuentran definidas cada una de estas según cada caso de uso e iteración.

Dentro de Microsoft Project hay una manera de marcar cuáles son las tareas críticas y así determinar el camino crítico de la planificación del proyecto en desarrollo. Así, si se marca una tarea como crítica, esta aparecerá en amarillo. También se pueden ver dichas tareas marcadas en rojo en el panel derecho de la vista del Diagrama de Gantt.

![Camino Crítico](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/project_Tareas_Criticas.PNG)

En la anterior imagen se pueden apreciar algunas de las tareas críticas y no críticas de la primera iteración del proyecto. Aquellas que son críticas, como ya se ha mencionado, están marcadas de color amarillo (en rojo en el panel derecho), mientras que las no críticas permanecen en blanco.

#### Planificación por Casos de Uso

Por otro lado, se tiene la **Planificación por Casos de Uso**. En este caso, el reparto de horas sigue siendo exactamente el mismo, pero la organización de las tareas pasa de centrarse en las iteraciones a hacerlo ahora en cada caso de uso a nivel individual.

![Planificación por Casos de Uso](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/Project_CU.png)

Ahora las tareas de BM se concentran en el grupo denominado _MANAGEMENT_. Además, el resto de tareas de BM que se encontraban en _Business Modeling_ pasan a concentrase en _General Task_, de forma que para cada caso de uso se recogen exclusivamente sus tareas relacionadas con disciplinas de CU, exceptuando los despliegues, que se dan al final.

![Detalle de la Planificación por Casos de Uso](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/Project_CU_Detalle.png)

Las vistas empleadas, la organización de los recursos y el camino crítico permanecen inalterados. Por ello, todo lo visto para la **Planificación por Iteraciones** también es aplicable en esta segunda planificación.

###  Análisis de la planificación

Tras elaborar las dos anteriores planificaciones, se procede con la realización de un análisis del trabajo realizado. Para ello, se va a hacer uso de las facilidades que Microsoft Project ofrece para la generación de informes. Estos informes tienen la misión de extraer y mostrar la información de una forma mucho más clara y entendible a través de diversos diagramas.

#### Carga de trabajo prevista

Este primer informe refleja la carga de trabajo de los diferentes roles a lo largo del desarrollo del proyecto. Como se puede observar en el diagrama de barras, la distribución de la mayoría de horas se reparte entre el Arquitecto Software (AS) y el Desarrollador Senior (DS) con más de 200 horas de dedicación. Tras estos se encuentran el Desarrollador Junior (DJ) cuyas horas no sobrepasan las 150 y el Jefe de Proyecto (JP) con menos de 50 horas, tal y como se había estimado desde un principio con las distribuciones de Excel.

![Informe de carga de trabajo](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/Informe_Tiempo_Trabajo_Recursos.PNG)

#### Horas reales dedicadas

En esta ocasión se muestra la cantidad de horas reales dedicadas por cada uno de los diferentes roles, así como también las fechas de Inicio y de Fin de trabajo de cada uno de ellos. 

Si se realiza una comparación entre el tiempo de trabajo de cada uno de los roles dentro de la planificación del Project y el tiempo consumido de estos dentro de las [distribuciones de Excel](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#distribuci%C3%B3n-de-los-casos-de-uso), se puede ver que las horas son prácticamente iguales y varían en unas pocas décimas. Dichas variaciones son:

* **Jefe de Proyecto**: 0,35 horas más en Project.
* **Arquitecto Software**: 1,4 horas más en Project.
* **Desarrollador Senior**: 1,37 horas más en Project.
* **Desarrollador Junior**: 0,06 horas más en Project.

![Informe de Horas dedicadas](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/Informe_Tiempo_Restante_Recursos.PNG)

#### Disponibilidad

En este informe se aprecia cuál es la disponibilidad, en términos de horas, de cada uno de los roles a lo largo de las primeras iteraciones del proyecto. En el gráfico se puede observar cómo el Desarrollador Junior (DJ) posee una alta disponibilidad al comienzo del proyecto, en las fases de Requisitos (RE) y Análisis y Diseño (A&D), y cómo a medida que avanza el proyecto su disponibilidad decrece debido a que entra en las fases de Implementación (IMP), Integración (INT), Test (TEST) y Despliegues (D). Con respecto al Arquitecto Software (AS) y al Desarrollador Senior (DS), su disponibilidad aumenta en las últimas iteraciones del proyecto en la fase de implementación. Por último, la disponibilidad del Jefe de Proyecto (JP) se mantiene de forma uniforme desde el inicio al fin del proyecto, ya que en todas y cada unas de las iteraciones se deben realizar tareas de Business Modeling (BM).

![Informe de Disponibilidad](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/Informe_Disponibilidad_Recursos.PNG)

#### Coste del proyecto

A continuación, se refleja el coste acumulado del proyecto a medida que avanzan las iteracioes. Se tiene así que el coste del proyecto no supera los 5000€ en la fase inicial, aumentando dicha cantidad de forma lineal a medida que se avanza hacia las fases de desarrollo finales, donde el coste termina superando los 20000€.

![Informe del Coste del Proyecto](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/Informe_Coste_Proyecto.png)

#### Coste de los recursos

El último informe se trata de un diagrama que muestra el coste total de los recursos empleados en el proyecto. Como se puede observar el Arquitecto Software (AS) y el Desarrollador Senior (DS) tienen un coste superior a los 8000 euros, mientras que por otro lado el Desarrollador Junior (DJ) y el Jefe de Proyecto (JP) no llegan a los 3000 euros. La razón de ser de estos costos se puede ver reflejada a través de las horas de dedicación de cada uno de los roles sobre el desarrollo del proyecto, siendo los dos primeros roles el 100% de su tiempo y los otros dos roles el 50% y el 20% respectivamente.

![Informe de Coste de los Recursos](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/project/Informe_Coste_Recursos.PNG)

##  Configuración del seguimiento de la planificación

Realizadas las distribuciones de los casos de uso en las hojas de Excel y las planificaciones pertinentes a través de Microsoft Project, el siguiente paso ha sido plantear el seguimiento de las tareas del proyecto a través del software de [Jira](https://www.atlassian.com/es/software/jira).

Jira se trata de una herramienta de desarrollo software orientada a la gestión de proyectos que permite hacer un seguimiento exhaustivo del flujo de trabajo y de las tareas que componen todo el proceso de desarrollo.

En los siguientes subapartados se aborda la forma de proceder de cada uno de los integrantes del grupo al trabajar y plasmar la planificación del proyecto con esta herramienta. Junto a ello, también se ofrecen los resultados obtenidos a través de los reportes proporcionados por Jira.

### Configuración inicial

Antes de que cada equipo comenzase a introducir sus respectivas incidencias de tipo tarea, se han creado los _Sprints_ necesarios (1 por cada iteración, es decir, 9 _sprints_ de una semana de duración).

![Sprints de Jira](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/jira_sprints.png)

Hecho lo anterior, se han creado las incidencias épicas con las que se va a trabajar. Estas incidencias se corresponden con los 16 casos de uso definidos en el proyecto.

![Incidencias Épicas en Jira](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/jira_informe_enlace_epicas_01.PNG)

A estas incidencias se enlazarán posteriormente las tareas que se vayan creando. Comentar también que las épicas asociadas a casos de uso estructurales han sido marcadas con la máxima prioridad (_Highest_), mientras que el resto tendrán prioridad media (_Medium_).

### Sr. Blanco
####  Proceso seguido

##### Equipo

El equipo en el que el Sr. Blanco (Francisco Javier Mesa Martín) actúa como Jefe de Proyecto (JP) se trata del **Equipo nº 1**. Este equipo presenta la siguiente distribución de roles:

![Equipo 1](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/jira_equipo1.png)

Se tiene así que el Sr. Marrón (Manuel Rodríguez Rodríguez) actúa como Arquitecto Software (AS), el Sr. Naranja (David Salguero Carrasco) como Desarrollador Senior (DS) y el Sr. Azul (Marcos Santos Muñoz) como Desarrollador Junior (DJ).

##### Asignación de CU

Como se puede observar en la anterior tabla de equipo, los casos de uso que han sido asignados al Sr. Blanco son los siguientes:

* CU01 - Crear usuario (Estructural)
* CU04 - Eliminar usuario
* CU05 - Añadir pantalla de detalle de usuario
* CU08 - Obtener datos procedentes de una API remota

Para realizar esta asignación se han tenido en cuenta varios aspectos:

* Cada equipo debe tener asignado un número equitativo de casos de uso. Es decir, si hay 16 casos de uso en total, a cada equipo le corresponden 4.
* Cada equipo debe tener asignado, como mínimo, un caso de uso estructural. En este caso, el caso de uso estructural asignado al Sr. Blanco es el CU01 (Creación de un usuario).
* Los casos de uso asiganados a un equipo deben estar correlacionados. Esto con el fin de trabajar en el desarrollo de tareas de índole similar. En caso de no contar con suficientes casos de uso bajo este criterio, se añadirán aquellos que estén más "aislados". Por ejemplo, este es el caso del CU08 (Obtención de datos de una API remota).

##### Creación de tareas

Para la creación de tareas se ha tomado como partida la [Planificación por Casos de Uso](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#planificaci%C3%B3n-por-casos-de-uso). De esta forma, para cada caso de uso asignado se han ido creando las tareas correspondientes a las distintas disciplinas. Por ejemplo, para la disciplina de Requisitos (_Requirements_ o RE) se tienen dos tareas, _Analyze the Problem Understanding Stakeholder Needs_ y _Define and Refine the System Requirements_. Tomando como referencia el CU01, se tiene lo siguiente para la primera de estas tareas:

![Tarea de RE del CU01](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/jira_CU01_RE.png)

Se destacan las siguientes consideraciones:

* Las tareas siempre se han nombrado siguiendo el mismo patrón para un entendimiento más fácil: CU _XX_ - IT _X_ - _Disciplina_ - _Nombre tarea_
* Las tareas pertenecientes a casos de uso estructurales, cuya prioridad es máxima, también han sido asignadas la prioridad más alta (_Highest_). El resto de tareas tendrán prioridad media (_Medium_).
* Como etiquetas se han añadido siempre el caso de uso en cuestión, la iteración en la que se ejecuta la tarea y la disciplina de la que forma parte. En el ejemplo propuesto las etiquetas deben ser CU01, IT1 y RE.
* El sprint siempre coincide con la iteración de la planificación.
* Se ha considerado que las tareas dentro de una misma disciplina se bloquean siguiendo el orden de aparición. Es decir, la segunda tarea de una disciplina estará bloqueada por la primera. Asimismo, la tercera tarea estaría bloqueada por la segunda. En el ejemplo mostrado, esta primera tarea de RE bloquea (_blocks_) la siguiente tarea de RE (_Define and Refine the System Requirements_). Así, al crear esta última tarea en Jira, aparecerá que está bloqueada por (_is blocked by_) la tarea de _Analyze the Problem Understanding Stakeholder Needs_ que se aprecia en la imagen.
* Respecto al bloqueo de tareas, también se ha contemplado que la primera tarea de una disciplina siempre estará bloqueada por la última tarea de la disciplina anterior. Es decir, la segunda y última tarea de RE (_Define and Refine the System Requirements_) bloquerá a la primera tarea de A&D, con independencia de la iteración en la que esta se encuentre.
* El informador siempre será el rol que ha creado la tarea. Como en este equipo es el Sr. Blanco el encargado de definir las incidencias, siempre será él el informador.
* El responsable será el miembro del grupo que tenga asignado el rol que aparece en la planificación de la tarea. Por ejemplo, si la tarea de _Analyze the Problem Understanding Stakeholder Needs_ la realiza el Arquitecto Software, será el Sr. Marrón quién se encargue, puesto que actúa como dicho rol dentro del equipo.
* Las fechas de inicio y finalización coinciden con las fechas plasmadas también en la planificación (columnas de "Comienzo" y "Fin" respectivamente).
* El valor de estimación orginal y restante se obtiene de la columna "Trabajo" de la planificación. Esta columna contiene el número de horas dedicadas a la tarea en cuestión.

Partiendo de todos los aspectos comentados hasta ahora, el Sr. Blanco ha informado de un total de 13 tareas por cada uno de los 4 casos de uso que tiene asignados, es decir, **52 tareas** en total. Estas se distribuyen de la siguiente forma a lo largo de los _sprints_:

* **Sprint 1 (Iteración 1) - 12 tareas**
  * **CU01**: 2 tareas RE y 2 tareas A&D
  * **CU02**: 2 tareas RE y 2 tareas A&D
  * **CU05**: 2 tareas RE y 2 tareas A&D
* **Sprint 2 (Iteración 2) - 6 tareas**
  * **CU01**: 2 tareas IMP
  * **CU02**: 2 tareas IMP
  * **CU05**: 2 tareas IMP
* **Sprint 3 (Iteración 3) - 16 tareas**
  * **CU01**: 2 tareas INT y 2 tareas TEST
  * **CU02**: 2 tareas INT y 2 tareas TEST
  * **CU05**: 2 tareas INT y 2 tareas TEST
  * **CU08**: 2 tareas RE y 2 tareas A&D
* **Sprint 4 (Iteración 4) - 2 tareas**
  * **CU08**: 2 tareas IMP
* **Sprint 5 (Iteración 5) - 4 tareas**
  * **CU08**: 2 tareas INT y 2 tareas TEST
* **Sprint 6 (Iteración 6) - 0 tareas**
* **Sprint 7 (Iteración 7) - 0 tareas**
* **Sprint 8 (Iteración 8) - 12 tareas**
  * **CU01**: 3 tareas D
  * **CU02**: 3 tareas D
  * **CU05**: 3 tareas D
  * **CU08**: 3 tareas D
* **Sprint 9 (Iteración 9) - 0 tareas**

####  Análisis del progreso

##### Creadores de incidencias

En este primer reporte se tiene un gráfico de tarta que muestra cuántas incidencias han sido creadas por los distintos miembros del grupo.

![Reporte de Creadores de Incidencias](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/jira_creadores_incidencia.png)

Como se puede observar, tanto el Sr. Blanco como el Sr. Marrón han creado las 52 incidencias de tarea pertinentes (procedentes de los 4 casos de uso que tienen asignados cada uno). Sin embargo, el Sr. Azul despunta con un total de 78 incidencias. Esto se debe a que este miembro del grupo ha sido el responsable de crear las 16 épicas de los casos de uso. Además, debido a un reajuste en el reparto de los casos de uso entre equipos, este mismo miembro creó 10 tareas que más tarde fueron modificadas por el Sr. Naranja. Por esta razón aparece el Sr. Azul con 26 incidencias creadas de más y el Sr. Naranja con 10 incidencias de menos.

##### Incidencias enlazadas a épicas

Tal y como se ha comentado, por cada caso de uso se tiene un total de 13 tareas repartidas entre las distintas disciplinas. De esta forma, para comprobar que una vez introducidas todas las incidencias no se ha cometido ningún error al enlazarlas con las épicas, se ha decidido generar una tabla de datos que muestre esta información. El resultado obtenido es el siguiente:

![Enlace de incidencias a épicas](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/jira_informe_enlace_epicas_02.PNG)

Efectivamente, se puede comprobar que cada épica tiene asociada 13 incidencias. Destacar que el valor "Ninguno" con 16 incidencias está haciendo referencia a las propias incidencias épicas, por lo que no es relevante.

### Sr. Naranja
####  Proceso seguido

##### Equipo

El Jefe de Proyecto (JP) del **Equipo nº 3** es el Sr. Naranja (David Salguero Carrasco), siendo el resto de roles asignados los siguientes:

![Tabla del equipo nº 3](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/jira_tabla_naranja.png)

Dentro de este equipo el Arquitecto Software (AS) será el Sr. Azul (Marcos Santos Muñoz), el Desarrollador Senior (DS) será el Sr. Blanco (Francisco Javier Mesa Martín) y el Desarrollador Junior (DJ) será el Sr. Marrón (Manuel Rodríguez Rodríguez). Estos roles serán los encargados de realizar las tareas correspondientes a los casos de uso CU03 (Estructural), CU11, CU12 y CU13 (Estructural).

##### Asignación de CU

Los casos de uso correspondientes son los anteriormente mencionados:

* CU03 - Añadir comentario (Estructural)
* CU11 - Añadir filtros de búsqueda por título y etiquetas
* CU12 - Eliminar comentario
* CU13 - Añadir valoración (Estructural)

Los aspectos tenidos en cuenta para la asignación de los CU han sido comentados dentro del subapartado del Sr. Blanco, por lo que se omitirá dicha información para evitar redundancia en la documentación.

##### Creación de tareas

Para la creación de tareas se han tomado en cuenta tanto la Planificación por Iteraciones como la Planificación por Casos de Uso. A cada caso de uso se le ha asignado las tareas correspondientes a su disciplina, por ejemplo para la Implementación (IMP) de los CU se tienen las tareas de _Implement Components_ y _Test Components_. Si tomamos como ejemplo el CU03, el paso para la creación de una tarea sería el descrito a continuación.

Sobre el apartado de incidencias, en Jira, dentro del proyecto se pulsará sobre la opción de _Crear incidencia_ y posteriormente _Abrir en diálogo_. Tras realizar este paso se abrirá un cuadro con una serie de campos a rellenar para completar la creación de la tarea:

* **Proyecto**: en este campo se seleccionará el proyecto en el cual se va a crear la incidencia.
* **Tipo de incidencia**: sobre este campo se seleccionará el tipo de incidencia que se va a crear, pudiendo ser esta de tipo Historia, Tarea, Error o Épica.
* **Resumen**: se trata de el campo donde se insertará el nombre de la incidencia que seguirá el formato CUXX - ITX - DISCIPLINA - TAREA.
* **Informador**: es la persona encargada de crear la tarea. Siempre será el Jefe de Proyecto (JP) del equipo correspondiente, en este caso el Sr. Naranja (David Salguero Carrasco).
* **Descripción**: se trata de una pequeña descripción de la tarea a realizar que ayuda comprender al responsable cuál es el trabajo que debe realizar.
* **Prioridad**: es la prioridad que se le asigna al CU para su realización. Tomará valor _Highest_ para los casos de uso estructurales y valor _Medium_ para casos de uso no estructurales.
* **Etiquetas**: son una serie de etiquetas que permitirán filtrar posteriormente la tarea para tener un mejor acceso sobre estas. Por lo general, las etiquetas serán el número de iteración (ITX), el caso de uso tratado (CUXX) y la disciplina a la cual pertenece la tarea (R, A&D, IMP, TEST, INT o D).
* **Incidencias y Enlazadas Incidencia**: estos campos permiten establecer relaciones entre las incidencias.
* **Responsable**: es el encargado de realizar una tarea en concreto. Este debe pertenecer al recurso (rol) que se ha asignado dentro de las planificaciones de Ms Project.
* **Enlace de épica**: establece cuál es la épica a la que pertenece el caso de uso.
* **_Sprint_**: indica a que _sprint_ o iteración pertenece la realización de dicha tarea.
* **Estimación original y Estimación restante**: indican el tiempo estimado que debe durar la tarea, estas deben coincidir con el campo "Trabajo" de la planificación. Estas tendrán el formato XX h XX m, es decir, XX horas y XX minutos.
* **Fecha de entrega**: es la fecha de fin de la tarea que se corresponde con el campo fin de la planificación.

Tras definir dichos campos se pulsará sobre el botón "Crear". Como ejemplo, se creará la tarea _Implement Component_ del caso de uso CU03:

![Diálogo de creación de incidencias 01](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/campos_incidencia_01.PNG)

![Diálogo de creación de incidencias 02](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/campos_incidencia_02.PNG)

Como resultado de la incidencia creada se obtiene lo siguiente:

![Resultado creación incidencia](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/campos_incidencia_03.PNG)

En caso de haber algún tipo de error en la incidencia está podrá ser modificada desde el botón de 
2Editar". A su vez se pondrán asignar comentarios acerca de la tarea y cambiar el estado de esta entre Por Hacer, En progreso o Hecho.

Las consideraciones tomadas para la creación de incidencias son las mismas comentadas por el Sr. Blanco.

El Sr. Naranja ha informado de 13 tareas diferentes cada una asociadas a sus correspondientes disciplinas e iteraciones:

* **Sprint 1 (Iteración 1) -  4 tareas**
  * **CU03**: 2 tareas RE y 2 tareas A&D 
* **Sprint 2 (Iteración 2) -  2 tareas** 
  * **CU03**: 2 tareas IMP
* **Sprint 3 (Iteración 3) -  4 tareas**
  * **CU03**: 2 tareas INT y 2 tareas TEST 
* **Sprint 4 (Iteración 4) -  6 tareas**
  * **CU11**: 2 tareas RE y 2 tareas A&D 
  * **CU12**: 2 tareas RE 
* **Sprint 5 (Iteración 5) -  6 tareas**
  * **CU12**: 2 tareas A&D 
  * **CU13**: 2 tareas RE y 2 tareas A&D 
* **Sprint 6 (Iteración 6) -  6 tareas** 
  * **CU13**: 2 tareas IMP, 2 tareas INT y 2 tareas TEST
* **Sprint 7 (Iteración 7) -  12 tareas** 
  * **CU11**: 2 tareas IMP, 2 tareas INT y 2 tareas TEST
  * **CU12**: 2 tareas IMP, 2 tareas INT y 2 tareas TEST
* **Sprint 8 (Iteración 8) -  3 tareas**
  * **CU03**: 3 tareas D
* **Sprint 9 (Iteración 9) -  9 tareas**
  * **CU11**: 3 tareas D
  * **CU12**: 3 tareas D

####  Análisis del progreso

##### Trabajo asignado

En este informe se muestra el número de tareas asignadas a cada una de las personas encargadas de realizar el proyecto:

![Informe Asignados](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/jira_informe_asignados_01.PNG)

Si se analizan los resultados del diagrama de tarta, el número de incidencias asignadas son completamente diferentes, esto es debido a que existen 4 equipos de trabajo totalmente diferentes donde cada uno de los roles asignados en el equipo van rotando sobre las cuatro personas encargadas del proyecto. Las 16 incidencias sin asignar pertenecen a los 16 CU definidos como tareas épicas.

##### Reparto de incidencias

Otros de los informes más relevantes es el informe de _Sprint_. Este informe reporta el número de incidencias que se realizan en cada una de las iteraciones de la planificación.

![Informe Sprints](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/jira_informe_sprint.PNG)

En este caso el número de incidencias depende completamente de las disciplinas realizadas en cada iteración, y el número de tareas de cada una de estas. Esto permite conocer el número de tareas necesarias que se deben realizar en cada una de las iteraciones.

### Sr. Azul
####  Proceso seguido

##### Equipo

El jefe de proyecto del 4º y último equipo es el Sr. Azul (Marcos Santos Muñoz). Y este equipo está formado por el Arquitecto Software, que es el Sr. Blanco (Francisco Javier Mesa Martín), por el Desarrollador Software, que es el Sr. Marrón (Manuel Rodríguez Rodríguez), y por el Desarrollador Junior, que es el Sr. Naranja (David Salguero Carrasco).

![Tabla contenido nº4](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/Tabla_contenido_4.png)

##### Asignación de CU

Los casos de usos asignados a este equipo, como se puede ver en la tabla superior, son:

* CU09 - Añadir tabs para navegar dentro del detalle de una obra.
* CU10 - Añadir una Bottom Navigation Bar que enlace con las principales funcionalidades de la aplicación.
* CU14 - Marcar obra como “Pendiente” (Estructural).
* CU15 - Desmarcar obra como "Pendiente".

Los aspectos tenidos en cuenta para la asignación de los CU ha sido comentada dentro del subapartado del Sr. Blanco por lo que se omitirá dicha información para evitar redundancia en la documentación.

##### Creación de tareas

Para la creación de las tareas se ha tomado como punto de partida la Planificación por Iteraciones. Por ello, para cada iteración, se ha ido creando la tarea correspondiente a las disciplinas de los casos de usos anteriores en orden cronológico. Por ejemplo: para la iteración 3 se han creado las dos tareas (Analyze the Problem Understanding Stakeholder Needs y Define and Refine the System Requirements) correspondientes a la disciplina de Requisitos (RE) del CU09. He aquí la primera tarea mencionada a modo de ejemplo: 

![Tarea de RE del CU09](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/Tarea_RE_CU09.png)

Proceso de creación de una tarea épica:

* Como nombre y resumen de las épicas se ha optado por usar la siguiente plantilla: CUXX - NOMBRE DE CASO DE USO.
* El tipo de incidencia debe ser Épica.
* El informador es el miembro que ha creado la épica (en este caso el Sr. Azul), que será responsable de definir las incidencias.
* En la descripción se ha escrito una explicación de cada caso de uso.
* A las épicas/caso de usos estructurales se les ha asignado la prioridad Highest y al resto Medium.
* Las etiquetas coinciden con el caso de uso de esta manera: CUXX.

![Creacion de un epica](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/Proceso_creación_épica.png)

Y, tras crear las tareas como han comentado el Sr. Blanco y el Sr. Naranja, al visualizar una épica se pueden observar las tareas asociadas a esta, un ejemplo sería la épica del CU09:

![Visualizacion de un epica](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/Visualizacion_epica.png)

Como resumen del trabajo del Sr. Azul, este ha informado de un total de 78 tareas (entre tareas relacionadas con las disciplinas de los casos de usos, las épicas de los casos de usos y los spring), que están distribuidas de la siguiente manera:

* **Iteración 1 -  0 tareas**
* **Iteración 2 -  0 tareas**
* **Iteración 3 -  4 tareas**
  * **CU09**: 2 tareas RE
  * **CU10**: 2 tareas RE
* **Iteración 4 -  4 tareas**
  * **CU09**: 2 tareas A&D
  * **CU10**: 2 tareas A&D
* **Iteración 5 -  8 tareas**
  * **CU14**: 2 tareas RE
  * **CU15**: 2 tareas RE
  * **CU14**: 2 tareas A&D
  * **CU15**: 2 tareas A&D
* **Iteración 6 -  10 tareas**
  * **CU09**: 2 tareas IMP
  * **CU10**: 2 tareas IMP
  * **CU14**: 2 tareas IMP
  * **CU14**: 2 tareas INT
  * **CU14**: 2 tareas TEST
* **Iteración 7 -  10 tareas**
  * **CU15**: 2 tareas IMP
  * **CU09**: 2 tareas INT
  * **CU10**: 2 tareas INT
  * **CU09**: 2 tareas TEST
  * **CU10**: 2 tareas TEST
* **Iteración 8 -  4 tareas**
  * **CU15**: 2 tareas INT
  * **CU15**: 2 tareas TEST
* **Iteración 9 -  12 tareas**
  * **CU09**: 3 tareas D
  * **CU10**: 3 tareas D
  * **CU14**: 3 tareas D
  * **CU15**: 3 tareas D

####  Análisis del progreso

##### Incidencias asociadas a épicas

A continuación se muestra un gráfico de tarta que muestra cuantas incidencias están asociadas a las épicas:

![Reporte de enlace de epica](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/Reporte_Enlace_epica.png)

Como se muestra en la figura,  todas las épicas tienen el mismo número de incidencias, en este caso, 13. Y también, resaltar, que las 16 incidencias que no están relacionadas con ninguna épica, son las propias épicas.

##### Incidencias creadas por cada miembro

![Tabla de datos de creadores](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/Tabla_datos_creadores.png)

Como se muestra en la figura,  el señor Azul tiene creadas 78 incidencias de las cuales 52  son del número de tareas procedentes de los casos de uso, 16 son de la creación de las tareas épicas y otras 10 debido a un cambio imprevisto cuando ya se había comenzado a crear todo en Jira,, aunque estas 10 fueron modificadas por el Sr. Naranja. El Sr. Blanco y el Sr. Marrón han creado 52 incidencias, que es el número de tareas procedentes de los casos de uso, y el Sr. Naranja ha creado 42 y ha modificado 10.

### Sr. Marrón
####  Proceso seguido

##### Equipo

![Tabla del equipo nº 2](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/marron.png)

##### Asignación de CU

Los casos de uso correspondientes son los anteriormente mencionados:
El jefe de proyecto seleccionado para el equipo 2 es el Señor Marrón (Manuel Rodíguez Rodriguez). En este equipo se integran el Arquitecto Software (Señor Naranja), el Desarrollador Software(Señor Azul) y el Desarrollador Junior (Señor Blanco), los cuales son los encargados de implementar cuatro Casos de Uso. Estos casos de uso son:
* CU02: Marcar obra como “favorita” (Estructural)
* CU06: Añadir pantalla de detalle de una obra
* CU07: Desmarcar obra como favorita
* CU16: Añadir pantalla de visualización de una lista (“Favoritos” y “Pendientes”)
Los aspectos tenidos en cuenta para la asignación de los CU ha sido comentada dentro del subapartado del Sr. Blanco por lo que se omitirá dicha información para evitar redundancia en la documentación.

##### Creación de tareas

Para llevar a cabo la creación de tareas se ha tenido en cuenta la Planificación por iteraciones así como la Planificación por casos de uso. A cada caso de uso se les asigna las tareas correspondientes. A continuación se muestra el paso para la creación de una tarea para el caso de uso 2:
Sobre el apartado de incidencias dentro del proyecto se pulsará sobre la opción de Crear incidencia y posteriormente Abrir en diálogo.
Tras realizar este paso se abrirá un cuadro con una serie de campos a rellenar para completar la creación de la tarea:
En el campo Proyecto se selecciona el proyecto en el cual se va a crear la incidencia. En el apartado Tipo de incidencia se seleccionará el tipo de incidencia que se va a crear, pudiendo ser esta de tipo Historia, Tarea, Error o Épica. En cuanto al campo Resumen se introducirá el nombre de la incidencia, seguirá el formato CUXX - ITX - DISCIPLINA - TAREA. Para el campo Informador se selecciona la persona encargada de crear la tarea, siempre será el Jefe de Proyecto (JP) del equipo correspondiente, en este caso se trata del Sr. Marrón (Manuel Rodriguez Rodriguez). En el campo Descripción incluye la descripción de la tarea a realizar, el cual ayuda a comprender al responsable cuál es el trabajo que debe realizar. El campo Prioridad es la prioridad de implementación que se le asigna al CU. Tomará valor Highest para los casos de uso estructurales y valor Medium para casos de uso no estructurales. En cuanto al campo Etiquetas, éstas permitirán filtrar posteriormente la tarea para tener un mejor acceso sobre estas, por lo general las etiquetas serán el número de iteración (ITX), el caso de uso tratado (CUXX) y la disciplina a la cual pertenece la tarea (R, A&D, IMP, TEST, INT o D). Los campos Incidencias y Enlazadas Incidencia permiten establecer relaciones entre las incidencias, bloqueando una de ellas hasta que su predecesora no haya sido terminada.
En cuanto al Responsable se trata del encargado de realizar una tarea en concreto, este debe pertenecer al recurso (rol) que se ha asignado dentro de las planificaciones de Microsoft Project. El campo Enlace de épica establece cuál es la incidencia épica a la cual pertenece el caso de uso. El campo Sprint hace referencia a qué iteración pertenece la realización de dicha tarea. Los campos Estimación original y Estimación Restante indican el tiempo estimado que debe durar la realización de la tarea, estas deben coincidir con el campo Trabajo de la planificación. Tendrán el formato XX h XX m, es decir, XX horas y XX minutos. Por último, en cuanto al campo Fecha de entrega se trata de la fecha de fin de la tarea que se corresponde con el campo fin de la planificación.

Una vez definidos los campos se deberá pulsar sobre el botón “Crear”. El proceso de creación de una tarea (tanto épicas como normales) ya han sido comentadas por los señores Azul y Blanco, respectivamente.

En caso de haber algún tipo de error en la incidencia está podrá ser modificada desde el botón de Editar, a su vez se pondrán asignar comentarios acerca de la tarea y cambiar su estado entre Por Hacer, En progreso o Hecho.

Las consideraciones tomadas para la creación de incidencias son las mismas comentadas por el Sr. Blanco.
El Sr. Marrón ha informado de 13 tareas diferentes cada una asociadas a sus determinadas disciplinas e iteraciones correspondientes:
Iteración 1 -  4 tareas
        CU02: 2 tareas RE y 2 tareas A&D 
        CU06: 2 tareas RE
Iteración 2 -  2 tareas
	CU02: 2 tareas IMP
Iteración 3 -  10 tareas
	CU02: 2 tareas INT y 2 tareas TEST
	CU06: 2 tareas A&D
	CU07: 2 tareas RE y 2 tareas A&D 
Iteración 4 -  4 tareas
	CU06: 2 tareas IMP
	CU07: 2 tareas IMP
Iteración 5 -  12 tareas
	CU06: 2 tareas INT y 2 tareas TEST
        CU07: 2 tareas INT y 2 tareas TEST
        CU16: 2 tareas RE y 2 tareas A&D
Iteración 8 -  15 tareas
	CU16: 2 tareas IMP,  2 tareas INT y 2 tareas TEST
	CU02: 3 tareas D
        CU06: 3 tareas D
        CU07: 3 tareas D
Iteración 9 -  3 tareas
        CU16: 3 tareas D

####  Análisis del progreso

##### Tipos de incidencias

En este informe se muestran los tipos de incidencias que contiene el proyecto.

![Informe incidencias](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/cuadromarron.png)

Como se observa, el proyecto se compone de 16 tareas épicas y 208 tareas normales. Esto es, las 16 tareas épicas se descomponen en un total de 208 tareas.

##### Asignación de incidencias

Otros de los informes más relevantes es el informe de incidencias asignadas. Este informe reporta cuantas incidencias están asignadas a cada integrante del equipo.

![Informe Asignacion](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/jira/tablamarron.png)

Como se puede observar, hay 16 incidencias sin asignar, las cuales hacen referencia a las incidencias épicas. Éstas no se asignan ya que están divididas en tareas normales, que si se encuentran asignadas.

##  Progreso del proyecto

Una vez realizada la configuración del seguimiento de la planificación a través de la herramienta Jira, se ha procedido con la implementación del proyecto haciendo uso del entorno de desarrollo Android Studio. Así, con el objetivo de gestionar el progreso de dicha implementación y del estado del proyecto en general, se ha trabajado con Git y el repositorio remoto asignado al grupo de trabajo GB01 para la implementación de cada uno de los 16 casos de uso presentados anteriormente.

A continuación, se abordan ciertos cambios que han sido realizados sobre la anterior configuración del seguimiento de la planificación, el proyecto base del que se ha partido, los informes elaborados por cada uno de los integrantes del grupo acerca de su forma de proceder y sus conclusiones respecto al trabajo realizado. Finalmente, en el apartado [**Gestión de pruebas software - Trabajo con Jira**](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#gesti%C3%B3n-de-pruebas-software---trabajo-con-jira), se aborda el trabajo realizado con Jira en cuanto a las tareas relacionadas con las pruebas software del proyecto. Sobre esto último se profunzidará mucho más en el apartado de [**Pruebas**](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#pruebas).

Adicionalmente, en el apartado [Gestión del entorno](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#gesti%C3%B3n-del-entorno) que puede encontrarse en esta misma documentación, se aborda la configuración de las herramientas empleadas para la tarea de integración continua y cómo esta ha sido llevada a cabo basándose en el flujo de trabajo seguido (Gitflow).

### Reorganización inicial

Como ya se mostró en los informes aportados por cada uno de los integrantes del equipo en la configuración del seguimiento de la planificación, cada uno de los miembros involucrados se encargaba de informar sobre 4 casos de uso relacionados:

* **Sr Blanco**: CU01, CU04, CU05 y CU08.
* **Sr Naranja**: CU03, CU11, CU12 y CU13.
* **Sr Azul**: CU09, CU10, CU14 y CU15.
* **Sr Marrón**: CU02, CU06, CU07 y CU16.

Partiendo de lo anterior, la tarea de implementación de componentes (_Implements Components_) fue asignada en función de la planificación que fue elaborada de forma previa en Excel y Project. Esto ha supuesto, en un inicio, la siguiente carga de trabajo para cada uno de los miembros:

* El Sr Blanco debía implementar los casos de uso CU03, CU09, CU10, CU11, CU13 y CU15.
* El Sr Naranja debía implementar los casos de uso CU02, CU04 y CU16.
* El Sr Azul debía implementar los casos de uso CU05, CU06, CU07, CU08 y CU12.
* El Sr Marrón debía implementar los casos de uso CU01 y CU14.

Claramente, la carga de trabajo queda muy descompensada para la anterior tarea. Por este motivo, se decidió que, para que cada miembro realice la misma carga de trabajo, la mejor opción era reorganizar los casos de uso en la tarea de implementación de componentes. Así, en Jira se ha modificado el miembro responsable de llevar a cabo dicha implementación. El resultado de lo anterior es el siguiente:

* El Sr Blanco debe implementar los casos de uso CU03, CU07, CU13 y CU15.
* El Sr Naranja debe implementar los casos de uso CU02, CU04, CU09 y CU16.
* El Sr Azul debe implementar los casos de uso CU05, CU08, CU10 y CU12.
* El Sr Marrón debe implementar los casos de uso CU01, CU06, CU11 y CU14.

Esta reorganización implica que el caso de uso CU06, informado por el Sr Marrón, sea implementado a su vez por el Sr Marrón. Es decir, el rol de Jefe de Proyecto estaría realizando tareas de implementación propias del Arquitecto Software o Desarrollador Senior. Lo mismo ocurre con el caso de uso CU10 y el Sr Azul. Se quería puntualizar esta situación para indicar que el equipo de desarrollo estaba al tanto de la misma.

Adicionalmente, el **CU08 - Obtener datos de una API remota** no se marcó como estructural. Esto ha sido modificado para darle prioridad e implementarlo antes que el resto de casos de uso no estructurales.

A partir de esta última distribución se ha realizado la implementación del proyecto y el seguimiento de su progreso.

### Primer commit y proyecto base

Para la asignatura de ASEE se subió inicialmente un proyecto vacío a la rama “master”, momento en el que aún no se tenía una propuesta clara sobre el proyecto Android que se iba a desarrollar. Por ello, una vez se tenía en claro dicha propuesta, se hizo un _commit_ y _push_ a la rama “master” con el proyecto base definitivo sobre el que comenzar a trabajar. Todo ello antes de crear ninguna otra rama en el repositorio remoto.

El anterior _commit_ tiene como descripción “First commit” y como identificador “**a1a1975915264e360a9bbb7e23e6d74a201537ec**”. Además, ha sido realizado por el Sr Blanco (Francisco Javier Mesa Martín), encargado de esta tarea. A partir de este _commit_ se comenzó con el trabajo descrito en los informes presentados a continuación.

### IMPORTANTE - Consideraciones adicionales

#### Merge inicial en las ramas de casos de uso

Se quiere puntualizar que antes de la implementación de cada caso de uso (tarea IMP - Implement Components), si así se requería, se ha realizado un primer _merge_ para traer los posibles cambios de la rama "develop". Este _merge_ supone un commit que realmente no está asociado a ninguna de las tareas a llevar a cabo, pero se ha optado por asociarlo como parte de la tarea de integración del sistema. Normalmente este se ha nombrado como "**Merge develop into CUXX**".

#### Integración de Subsistema

En el desarrollo de los casos de uso CU01, CU02, CU03, CU04, CU07, CU08, CU09 y CU10 se ha dado la situación en la que la implementación ha sido secuencial, es decir, han sido desarrollados de forma aislada y no se han desarrollado en paralelo debido a las dependencias en el código de dichos casos de uso, por lo que la tarea de _Integrate Each Subsystem_ no ha podido ser realizada al no contar con cambios realizados de forma simultánea en la rama "develop".

#### Erratas en la descripción de commits

* El commit con identificador **c477126d26d220f4102e243eb7ca58d5d35696c4** tiene como descripción "PGB01-140 Merge develop into CU05". Su correcta descripción debería ser "PGB01-140 CU05 - IT3 - INT - Integrate Each Subsystem".
* El commit con identificador **d66e3e499ed3eee47a2804ab84375b3c91463767** tiene como descripción "PGB01-220 CU16 - IT8 - INT - Integrate the Subsystem". Su correcta descripción debería ser "PGB01-220 CU16 - IT8 - INT - Integrate the System".

#### Configuración de GitHub Actions y Hotfix

Con el objetivo de realizar una compilación automática del código que es publicado en la rama "master", se ha configurado una Action de Android CI para lograr dicho objetivo. El resultado de esto ha sido la creción en dicha rama de un nuevo archivo, android.yml (dentro de .github/workflows), cuyo ID de _commit_ es **5c6b1a4606d26a99c4230fa7306c7e1803b348b2**. Sin embargo, la primera compilación realizada por esta acción al ser creada falló, por lo que se decidió borrar el archivo generado (ID de _commit_ **e2159f110482f23da7351c9c3bd0c87519d5dd96**) para volver a crearlo mediante una nueva configuración de la Action. Esta nueva configuración se corresponde con el ID de _commit_ **fc814e446a39ca3f5971cf2a07c9bff5efd17d3f**. No obstante, la compilación de esta última configuración también falló.

A partir de la anterior situación, se determinó que la compilación fallaba ya que la Action definida estaba configurada para compilar sobre la carpeta "main" en lugar de la carpeta "debug", la cuál sí que cuenta con todos los recursos necesarios para el proyecto. Para modificar este error se ha creado la rama "**hotfix/actions_debug**", que cuelga directamente de la rama "master". En esta nueva rama se ha modificado el fichero android.yml para que la compilación sea realizada sobre la carpeta "debug" mencionada.

Hecho lo anterior, sobre la rama "develop" se han integrado las ramas "master" y "hotfix/actions_debug". Una vez realizados los _merge_ pertinentes (**9304e4c86288299f9f1c42719db409bdb2ef935f** y **e5abc101ee0737a6fb45aad614139e42bf509d05**), se ha comprobado el correcto funcionamiento del código desarrollado, incluida su compilación con Gradle. Finalmente, desde "master" se ha traido la rama "develop" para así traer todo el trabajo que se ha desarrollado, siendo satisfactoria su compilación automática.

**IMPORTANTE**: A la hora de añadir imágenes al proyecto para poder hacer uso de ellas en esta Wiki, se realiza un commit y push a la rama "master" de forma automática. Por ello, la GitHub Action definida se ha ejecutado varias veces. La primera ejecución que debe ser considerada es la que tiene como nombre descriptivo "Merge develop into master for final integration". Esta es la que se ha ejecutado cuando todos los casos de uso en "develop" fueron llevados finalmente a "master".

### Sr Blanco

#### Proceso seguido

A continuación, se describe la forma de trabajar que ha seguido el Sr Blanco.

##### Configuración de herramientas

En primer lugar, se ha configurado el servidor (conector) de Jira en el entorno de desarrollo de Android Studio. Para ello, se ha hecho uso del plugin que se puede descargar a través del _Marketplace_ del entorno, denominado como **_Jira Integration_**. Su configuración se ha basado simplemente en indicar la ubicación del servidor y las credenciales de acceso.

Una vez probado que la conexión con dicho servidor era satisfactoria, se ha iniciado sesión en GitHub a través de un token desde Android Studio para poder aparecer reflejado como autor de los cambios que se van realizando en el repositorio remoto y en Jira.

##### Creación de ramas

Configuradas las herramientas con las que trabajar, el Sr Blanco ha creado en primer lugar la rama “develop” en el repositorio remoto. Esta rama centralizará todo el código desarrollado antes de ser llevado a la rama “master”.

Hecho lo anterior, ha creado también, desde un inicio, las ramas de los casos de uso que este informa, es decir, las ramas “CU01”, “CU04”, “CU05” y “CU08”.

De forma paralela, ha indicado a través de Jira, en las tareas de implementación de componentes asociadas a dichos casos de uso, una descripción del trabajo que debe ser realizado y qué ficheros deberían ser agregados o modificados para completar dicho trabajo de forma satisfactoria.

##### Implementación de casos de uso

Como ya se ha comentado, el Sr Blanco se ha encargado de implementar los casos de uso CU03, CU07, CU13 y CU15.

Para la implementación de cada caso de uso, a través del conector de Jira configurado en Android Studio, se ha ido marcando la tarea de implementación desarrollada en cada momento como “En progreso”, seleccionando como rama la correspondiente al caso de uso en desarrollo del repositorio local. En caso de que el caso de uso a implementar necesitase la implementación llevada a cabo en casos de uso anteriores, primero se ha realizado un _merge_ de la rama "develop" en la rama del caso de uso en cuestión.

Una vez finalizada la implementación del caso de uso en cuestión, se ha probado su correcto funcionamiento y se ha realizado el _commit_ al repositorio local indicando en su descripción el identificador y nombre de la tarea que aparece en Jira.

Hecho lo anterior, se ha hecho _push_ sobre la rama del caso de uso en el repositorio remoto para publicar los cambios realizados.

##### Integración de casos de uso

Para las tareas de integración del subsistema, el Sr Blanco se ha situado en la rama correspondiente al caso de uso a integrar, y a través de un _merge_ se ha traido la rama “develop” para añadir los posibles cambios que se hubiesen podido realizar en el repositorio remoto. En caso de que esta contase con cambios realizados, se ha realizado también, una vez se ha comprobado que el comportamiento es el correcto, el _push_ correspondiente para hacerlos efectivos en la rama remota del caso de uso en cuestión. No obstante, este _merge_ no siempre ha sido posible, puesto que la rama 
"develop" no siempre ha presentado cambios en el momento de realizar la integración.

Por otro lado, para las tareas de integración del sistema, el Sr Blanco se ha situado en la rama “develop”, de forma local, para hacer un _merge_ con la rama del caso de uso a integrar. Aplicados los cambios en local y comprobado que el funcionamiento de la aplicación es el correcto, se ha realizado el “push” correspondiente para hacer públicos los cambios en la rama "develop" remota.

##### Configuración y mezcla final con la rama "master"

Una vez integrados los 16 casos de uso en la rama "develop", el Sr Blanco se ha encargado de mezclar dicha rama con la rama "master". Para ello, en primer lugar se ha configurado el repositorio remoto de GitHub para añadir la Action de Android CI que permite la compilación automática del código que es publicado en la rama "master". Los problemas que ha conllevado esto ya se han comentado en la anterior sección de **Configuración de GitHub Actions y Hotfix**.

Hecho lo anterior, desde Android Studio se ha hecho un _checkout_ de la rama "master" para realizar un _merge_ con la rama "develop" que ya contiene todos los casos de uso integrados (además del hotfix comentado ya anteriormente). Finalmente, se han publicado los cambios en la rama "master" del repositorio remoto.

####  Análisis del progreso

Por último, en este apartado se presentan dos informes generados a través de Jira para mostrar resultados alcanzados tras todo el proceso de implementación e integración.

##### Incidencias resueltas para un caso de uso

Partiendo del caso de uso CU01, informado por el Sr Blanco, se tiene que las incidencias que han sido resueltas hasta el momento, tras la implementación y la integración, son las que se pueden apreciar en el siguiente informe:

![Incidencias CU01](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/continuousIntegration/Incidencias%20CU01.png)

##### Incidencias totales resueltas

Tal y como se puede observar en el siguiente gráfico de tarta, se han resuelto un total de 112 incidencias, es decir, exactamente el 50% del total de incidencias registradas con la planificación del proyecto. Esta cifra es la correcta, puesto que, tras todo el trabajo realizado, para cada caso de uso se han completado las 2 tareas asociadas a Requisitos, las 2 tareas asociadas a Análisis & Diseño, la tarea de Implement Components de la Implementación, y las 2 tareas de Integración (tareas que se pueden apreciar en el informe anterior). Es decir, 7 tareas completadas por cada caso de uso. Por tanto, multiplicando dicha cifra por 16 casos de uso que se tienen, se obtienen las 112 incidencias resueltas.

![Incidencias resueltas](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/continuousIntegration/Incidencias%20resueltas.png)

### Sr Naranja
#### Proceso seguido
En el siguiente apartado se describe el proceso seguido por el Sr.Naranja en el desarrollo de la práctica 3.
##### Configuración de herramientas
Para el desarrollo de esta práctica se han utilizado como herramientas los plugins de Android Studio sobre GitHub y Jira.

Dado que el proyecto ha sido importado desde un repositorio remoto de GitHub no ha sido necesario seguir un proceso de instalación y configuración para su uso, simplemente sobre la barra superior de Android Studio y en el apartado “Git” aparecen las herramientas de dicho plugin.

En el caso del plugin de Jira ha sido necesario seguir un proceso de instalación y configuración del mismo.

Para ello se ha accedido al Marketplace de Android Studio accediendo a través de la configuración:

![jira_01](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/8302d4adc5b7313642aeb7f6a705e5fa1ce6f2e9/wiki_images/continuousIntegration/Jira_01.png)

Dentro del MarketPlace se buscará la herramienta mediante tu nombre y se instalará, en este caso la herramienta ya se encuentra instalada:

![](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/8302d4adc5b7313642aeb7f6a705e5fa1ce6f2e9/wiki_images/continuousIntegration/Jira_02.PNG)

Una vez instalada la herramienta, el siguiente paso será la configuración del servidor para ello se creará un nuevo servidor donde se especificará la URL de Jira, el usuario y contraseña proporcionados por los profesores para el desarrollo de las prácticas de la asignatura de GPS:

![](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/8302d4adc5b7313642aeb7f6a705e5fa1ce6f2e9/wiki_images/continuousIntegration/Jira_03.PNG)

Una vez introducido los datos se pulsará sobre el botón “test”, si devuelve un mensaje de conexión exitosa se pulsará sobre el botón “ok” para finalizar la configuración, si devuelve un mensaje erróneo se deberá revisar y corregir algunos de los parámetros de las credenciales.

##### Creación de ramas
Tras realizar el proceso de configuración de las herramientas para la práctica tres, el Sr.Naranja se ha encargado de crear las ramas para los casos de uso CU03, CU11, CU12 y CU13, que se corresponden con los casos de uso que este informa para las tareas “Implements Components”, las cuales han sido modificadas añadiendo sobre estas una descripción de los pasos que se deberán seguir para su realización.

##### Implementación de casos de uso
En este caso el Sr. Naranja se ha encargado de implementar también cuatro casos de uso CU02, CU04, CU09 y CU16.
Para la implementación de estos en primer lugar, se deberá utilizar el plugin de Jira para asignar la tarea correspondiente, que en este caso será la tarea de Implements Componentes de cada uno de estos casos de uso, donde se modificará el estado de la tarea a “en progreso”.
Tras cambiar el estado de la misma se realizará el código correspondiente de la misma se deberá hacer un Checkout sobre la rama remota del CU correspondiente para crear la rama local donde se desarrollará el código de la misma.
Si alguna de las implementaciones de los casos de uso tuviera dependencia de código de otros casos de uso será necesario de forma previa realizar un merge entre la rama remota  develop y la rama local correspondiente, para así traer el código necesario.
Antes de proceder a llevar el código de la rama local a la remota se deberá comprobar el funcionamiento de la aplicación, para así evitar enviar código erróneo, si la aplicación funciona de forma correcta simplemente se seguirá con el siguiente paso, en caso contrario se tendrá que revisar el código y corregir los errores.
Una vez se ha finalizado la implementación del código se procederá a utilizar un Smart Commit utilizando ell nombre y el identificador correspondiente a la tarea y las opciones #done #time que se encargarán de completar la tarea y asignar el tiempo correspondiente al desarrollo.
Tras realizar dicho commit se realizará un push de la rama local a la rama remota, para así tener los cambios sobre el repositorio.


##### Integración de casos de uso
Tras realizar la implementación de los casos de uso el siguiente paso será la integración de los mismos, desde la rama correspondiente a cada caso de uso hacia la rama develop.
Para ello el Sr. Naranja en primer lugar deberá comprobar si la rama develop ha sufrido algún cambio, los cuales deberá llevar sobre la rama correspondiente que se quiere integrar, para ello se realizará un merge desde develop al CU, tras ello se comprobará que la aplicación funcione correctamente, y finalmente si esta no es errónea se realizará un push de la rama local del caso de uso a la rama remota.
Tras ello se procederá a realizar el paso inverso, es decir, traer los cambios de la rama del caso de uso a la rama develop.
Para ello el Sr. Naranja se posicionará sobre la rama develop y realizará un merge desde la rama del CU correspondiente a la develop, nuevamente se comprobará el funcionamiento de la app, y finalmente se realizará un push al repositorio remoto para así tener todo el código disponible.

####  Análisis del progreso
Tal y como se comentó en el apartado “Reorganización inicial”, la asignación de tareas para los diferentes miembros del equipo quedaba repartida de una forma desbalanceada, por lo que se decidió modificar y reasignar las tareas a diferentes miembros del equipo para tener así un desarrollo equitativo.
En este apartado se mostrarán las diferencias del número de incidencias asignadas, comparando el informe realizado al comienzo de la práctica con un nuevo informe donde se reflejarán dichas reorganizaciones.
El primer informe muestra la organización inicial de incidencias tras introducir la planificación inicial, donde el Sr. Blanco se encargaba de realizar 63 incidencias, el Sr. Naranja 59, el Sr. Azul 41 y el Sr. Marron 45, tal y como se mencionó en su momento en el informe las 16 tareas sin asignar se corresponden con las épicas de cada caso de uso.

![](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/8302d4adc5b7313642aeb7f6a705e5fa1ce6f2e9/wiki_images/continuousIntegration/Indicendias_01.PNG)

En el segundo informe se reflejan los cambios sufridos tras la reasignación de tareas, donde ahora el Sr. blanco se encargará de realizar 61 incidencias, dos menos que en el informe anterior, el Sr. Naranja realizará otras 61, es decir, dos más que en el informe inicial, el Sr. Marron al igual que el Sr. Naranja realizará dos tareas más que en la planificación inicial pasando de las 45 a las 47 incidencias, finalmente el Sr. Azul tendrá asignada 2 tareas menos realizando 39 en vez de las 41 iniciales, y al igual que en la planificación inicial se muestran se asignación las 16 tareas épicas de los CU.

![](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/8302d4adc5b7313642aeb7f6a705e5fa1ce6f2e9/wiki_images/continuousIntegration/Indicendias_02.PNG)

### Sr Azul
#### Proceso seguido

A continuación, se describirá la forma de trabajo seguida por el Sr Azul.

##### Configuración de herramientas

Como todos los miembros del grupo, se ha configurado el servidor de Jira en Android Studio a través de un plugin denominado **_Jira Integration_**, que se puede encontrar y descargar mediante el _Marketplace_ de la aplicación. Para configurarlo, simplemente se ha indicado la ruta del servidor junto con las credenciales de cada integrante del grupo. Tras esto se comprueba que la conexión con el servidor ha sido satisfactoria.

Por último, se ha iniciado sesión, a través de un token desde Android Studio, en GitHub, gracias al cual, el autor de los cambios realizados en el repositorio remoto y Jira aparece como tal.

##### Creación de ramas

Después de que el Sr Blanco haya creado la rama "develop", se procede a crear las ramas de los casos de usos de los que el Sr Azul informa, que son “CU09”, “CU10”, “CU14” y “CU15”. De igual manera, se ha indicado en las descripciones de las tareas de _Implement component_ de estos casos de usos, el trabajo que se debe realizar, así como qué ficheros se ven afectados para completar la implementación satisfactoriamente.

##### Implementación de casos de uso

Como ya se ha mencionado, el Sr Azul es el encargado de implementar los casos de uso CU05, CU08, CU10 y CU12.

El proceso seguido a la hora de implementar dichos casos de usos ha sido muy similar a lo descrito por el Sr Blanco, por lo que se explicará brevemente lo realizado por el Sr Azul.

Para la implementación, se ha marcado como “En progreso” la tarea a través del conector de Jira, mencionado anteriormente, se ha seleccionado la rama correspondiente al caso de uso y se ha realizado un _merge_ de “develop” para “traer” los cambios y el código a la rama del caso de uso. Tras esto se procede a implementar el código relativo al caso de uso y, tras esto, se ha realizado un _commit_ al repositorio local y, por último, un _push_ sobre la rama en el repositorio remoto para “subir” los cambios realizados.

##### Integración de casos de uso

El proceso seguido para la integración de los casos de usos es muy similar a lo descrito por el Sr Blanco, por lo que se explicará brevemente lo realizado por el Sr Azul.

Para las tareas de _Integrate Each Subsystem_, se ha situado en la rama del caso de uso correspondiente, se ha realizado un _merge_ de “develop” por si hubiera cambios que se hubiesen podido hacer durante la implementación. En caso positivo y tras comprobar que la aplicación funcionaba correctamente, se ha realizado un _push_ para “subir” los cambios. Sin embargo, en caso de que no hubiera cambios, como ha sido el caso en algunos CU, se pasaría a la siguiente tarea.

Tras lo anterior, para las tareas de _Integrate the System_, se ha situado en la rama “develop”, se ha realizado un _merge_ del caso de uso a integrar y, tras comprobar que la aplicación funciona correctamente, se ha realizado un _push_ para “subir” los cambios en la rama “develop” remota.

####  Análisis del progreso

Por último, se mostrará un informe generado gracias a Jira para mostrar los resultados alcanzados tras el proceso de implementación e integración.

##### Incidencias resueltas para un caso de uso

Como se puede observar en el caso de uso CU09, las incidencias que han sido resueltas y quedan por resolver hasta el momento, tras la implementación e integración, son las que se muestran a continuación. Se puede ver, que las únicas incidencias que quedan por resolver son las relacionadas con los test y el despliegue.

![Incidencias CU09](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/continuousIntegration/EstadoCU09.png)

### Sr Marrón
#### Proceso seguido
A continuación, se describirá la forma de trabajo que ha seguido el Sr. Marrón

##### Configuración de herramientas
Siguiendo el mismo proceso que los demás integrantes del grupo, se ha configurado un servidor de Jira en el entorno de desarrollo, haciendo uso de un plugin, descargable desde la sección _Marketplace_. El plugin es **_Jira Integration_** y para configurarlo se debe indicar la ruta del servidor de jira así como las credenciales de cada trabajador. Una vez configurado y testeada la conexión, se inicia sesión en Github a través de un token que proporciona Android Studio. Este token permite aparecer como autor de los cambios y que los cambios se realicen de forma simultanea tanto en GitHub como en Jira.

##### Creación de ramas

Una vez creada la rama develop por el Sr. Blanco, se procede a crear las ramas de los casos de uso que cuelgan de ella. En este caso, el Sr. Marrón crea las ramas de los casos de uso que informa, es decir, se crean las ramas “CU02”, “CU06”, “CU07” y “CU16”. Además, se indica en Jira la descripción del trabajo que debe ser realizado, así como los archivos que deben ser modificados o añadidos para estos casos de uso.

##### Implementación de casos de uso

Como se ha comentado, el Sr. Marrón se ha encargado de implementar los casos de uso 01, 06, 11 y 14. El proceso seguido a la hora de implementar estos casos de uso es similar al explicado por el Sr. Blanco.

##### Integración de casos de uso

El proceso seguido a la hora de realizar las tareas de integración del subsistema y del sistema son similares a las explicadas con anterioridad por el Sr. Marrón. Debido a problemas con el entorno de desarrollo, el Sr. Marrón tuvo que realizar dos veces la tarea de _Integrate the Subsystem_ en el caso de uso 13.

####  Análisis del progreso

En este apartado se presenta un informe generado a través de Jira para mostrar resultados alcanzados tras el proceso de implementación e integración.

##### Incidencias totales resueltas

Como se observa, se han resuelto un total de 112 incidencias, lo que hace un 50% del total. El 50% restante corresponde a las tareas de testing y despliegue de la aplicación.

![Incidencias totales](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/blob/master/wiki_images/continuousIntegration/incidenciasResueltas.png)

### Gestión de pruebas software - Trabajo con Jira

Tal y como se comentó previamente sobre el apartado de [**Reorganización inicial**](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#reorganizaci%C3%B3n-inicial), cada uno de los integrantes del equipo es encargado de informar cuatro casos de uso siguiendo la siguiente distribución:

* **Sr. Blanco**: CU01, CU04, CU05, CU08.
* **Sr. Naranja**: CU03, CU11, CU12, CU13.
* **Sr. Azul**: CU09, CU10, CU14, CU15.
* **Sr. Marrón**: CU02, CU06, CU07, CU16.

Partiendo de la información anterior, para la gestión de pruebas habrá dos tareas correspondientes que han de seguirse, “**Test Components**” y “**Test and Evaluate**”, cada una de ellas con una distribución diferente de responsables para realizar cada tarea. Dicha distribución proviene de la planificación inicial realizada sobre las tablas Excel y el software de Microsoft Project, la cuál origina la siguiente distribución de responsabilidades:

**Distribución para “Test Components”:**

* **Sr. Blanco**: CU09, CU10, CU13, CU15.
* **Sr. Naranja**: CU02, CU04, CU16.
* **Sr. Azul**: CU05, CU06, CU07, CU08, CU12.
* **Sr. Marrón**: CU01, CU03, CU11, CU14.

**Distribución para “Test and Evaluate”:**

* **Sr. Blanco**: CU03, CU06, CU07.
* **Sr. Naranja**: CU01, CU08, CU14, CU15.
* **Sr. Azul**: CU02, CU04, CU05, CU16.
* **Sr. Marrón**: CU09, CU10, CU11 CU12, CU13.

Como se puede apreciar, en ambas distribuciones hay una leve descompensación en la carga de trabajo donde alguno de los integrantes posee una tarea de menos mientras que otro de ellos posee alguna tarea de más (lo que compensaría la distribución inicial de la tarea de _Implement components_ que también fue reorganizada por el mismo motivo). Así, para conseguir una equidad en la carga de trabajo entre cada uno de los miembros e integrantes del equipo se ha realizado una pequeña distribución obteniendo la siguiente nueva carga de trabajo:

**Nueva distribución para “Test Components”:**

* **Sr. Blanco**: CU09, CU10, CU13, CU15.
* **Sr. Naranja**: CU02, CU04, CU05, CU16.
* **Sr. Azul**: CU06, CU07, CU08, CU12.
* **Sr. Marrón**: CU01, CU03, CU11, CU14.

**Nueva distribución para “Test and Evaluate”:**

* **Sr. Blanco**: CU03, CU06, CU07, CU09.
* **Sr. Naranja**: CU01, CU08, CU14, CU15.
* **Sr. Azul**: CU02, CU04, CU05, CU16.
* **Sr. Marrón**: CU10, CU11, CU12, CU13.

Para llevar a cabo esta distribución se ha tenido en cuenta de que el miembro encargado de realizar la tarea tras la distribución nunca coincida con el rol de jefe de proyecto.

Sobre Jira esta distribución se ha reflejado mediante la modificación de los responsables encargados de realizar las tareas.

Dentro de Jira las tareas que han de ser modificadas durante el desarrollo de la práctica han de ser la tarea “**Test Components**” perteneciente a la implementación y la tarea “**Test and Evaluate**” perteneciente a los test, que se corresponden con las implementaciones de los test unitarios y funcionales de cada caso de uso respectivamente. De forma adicional, se añadirá una descripción a cada una de las incidencias de las tareas de test donde se detalla de forma exhaustiva cuál es el proceso que debe seguirse para completar la implementación de las mismas.

Ambas tareas también deben pasar por el proceso de cambiar el estado de la tarea de “Por Hacer” a “En Progreso”, posteriormente la implementación de los correspondientes test unitarios o funcionales, y, finalmente, se registrará el tiempo de trabajo de la tarea y se cerrará la misma cambiando el estado de “En Progreso” a “Hecho”.

Además, para el desarrollo de la integración de los test (una vez estos han sido implementados) será necesario de forma previa configurar las tareas de integración de Jira ("**Integrate Each Subsystem**" e "**Integrate the System**"). Estas nuevamente cambiarán su estado y pasarán de estar en “Hecho” a estar “Por Hacer”, debido a que se marcaron como "Hechas" durante las integraciones de las implementaciones de los distintos casos de uso. Así, según se vayan integrando los test, dichas tareas de integración se podrán ir marcando de nuevo como "En progreso" y "Hecho" una vez hayan sido completadas. Así, al final del proceso, las tareas de integración deben tener 2 commits realizados verificando las integraciones para las tareas de implementación de CU y de test.

En el apartado de [Pruebas](https://github.com/UniExtremadura/proyecto-gps-asee-2022-23-gb01/wiki/Proyecto-GPS-&-ASEE#pruebas) se ofrece más información acerca de los test unitarios y funcionales realizados.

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
