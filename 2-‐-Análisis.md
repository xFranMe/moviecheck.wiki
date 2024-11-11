En esta ocasión se indican todos los casos de uso que conforman la aplicación introducida. Se presentan así dos tipos de casos de uso: los casos de uso estructurales, que son aquellos que implican la creación de una nueva estructura en el modelo de base de datos, y los casos de uso no estructurales. Adicionalmente, se abordan los requisitos funcionales y no funcionales que también han sido tenidos en consideración.

#  Casos de uso estructurales

* Crear usuario
* Marcar obra como “Favorita”
* Marcar obra como “Pendiente”
* Añadir comentario
* Añadir valoración
* Obtener datos procedentes de una API remota

#  Casos de uso no estructurales

* Eliminar usuario
* Consultar usuario (Añadir pantalla de detalle de usuario)
* Eliminar comentario
* Consultar obra (Añadir pantalla de detalle de una obra)
* Navegar entre vistas de una obra (Añadir tabs para navegar dentro del detalle de una obra)
* Desmarcar obra como "Favorita"
* Desmarcar obra como "Pendiente"
* Consultar “Favoritos” y “Pendientes” (Añadir pantalla de visualización de una lista)
* Filtrar resultados (Añadir filtros de búsqueda por título y etiquetas)
* Consultar información acerca de la app (Añadir pantalla "Acerca de")

# Requisitos funcionales

En lo que respecta a requisitos funcionales, se tiene que un usuario deberá registrarse para poder contar con unas credenciales con las que acceder a la app. Además, en caso de que lo desee, también podrá eliminar toda la información de su perfil para tramitar así su baja del sistema.

Una vez dentro de la app, el usuario podrá consultar una lista con los últimos estrenos del momento. A través de esta lista, o buscando un título concreto, podrá consultar la información en detalle de las obras. Se incluye también la posibilidad de aplicar filtros para facilitar la tarea de búsqueda.

Adicionalmente, se podrán marcar obras como “Favoritas” y “Pendientes”. Se da lugar así a la creación de las dos listas pertinentes, las cuáles podrán ser visualizadas y editadas (desmarcar una obra como “Favorita” y/o “Pendiente”). A través de estas listas podrá consultarse también el detalle de las obras, desde el cuál se podrán otorgar las valoraciones y publicar los comentarios deseados.

# Requisitos no funcionales

Por su parte, los requisitos no funcionales definidos se engloban en los siguientes puntos:

* **Usabilidad**: la interacción con la interfaz de usuario debe ser simple e intuitiva para lograr gestionar el propósito de la misma con versatilidad.
* **Disponibilidad**: se pretende que la aplicación mantenga sus servicios operativos durante el mayor periodo de tiempo posible.
* **Tiempo de respuesta**: al recuperar datos a través de una API se debe tratar de dar una respuesta lo antes posible al usuario.
* **Integridad**: los datos mostrados en todo momento deben ser correctos y estar actualizados.
* **Rendimiento**: se busca una baja utilización de los recursos disponibles (por ejemplo, en el uso de la batería y memoria principal) al tratarse básicamente de una aplicación de gestión y consulta.