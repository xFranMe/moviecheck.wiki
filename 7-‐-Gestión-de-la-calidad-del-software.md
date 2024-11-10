En este apartado se abordan los aspectos más importantes relacionados con la **Gestión de la calidad del software**. 

Concretamente, primero se mostrará todo el trabajo realizado en cuanto a la **Gestión de pruebas software**, como las herramientas empleadas, el flujo de trabajo y las tareas que han sido realizadas. Tras esto, se abordará el **análisis del código** que ha sido efectuado, qué problemas se han encontrado, cuáles se han solventado y cómo se ha conseguido.

#  Pruebas

Tal y como se ha indicado ya, en este primer apartado se va a tratar la **Gestión de pruebas software**. Entrando un poco más en detalle, se va a especificar en primer lugar cómo se han implementado dichas pruebas, es decir, qué tipos de pruebas se han realizado, qué herramientas se han empleado, cómo se han configurado dichas herramientas, cómo ha sido el flujo de trabajo y qué tareas, en definitiva, han sido completadas.

En segundo y último lugar, se abordarán los resultados arrojados por dichas pruebas, su interpretación y, en caso de ser necesario, el arreglo de errores.

##  Pruebas implementadas

### Pruebas unitarias

Las pruebas unitarias son una serie de test cuya funcionalidad principal es la comprobación y verificación del funcionamiento de bloques de código pertenecientes a un proyecto software.

Dichas pruebas suelen realizarse sobre métodos individuales para evaluar funcionalidades concretas y específicas del código de un proyecto software, permitiendo así una mejor detección de los posibles errores.

En algunos desarrollos se suele comenzar realizando los test antes que el código de la aplicación, para añadir una mayor fiabilidad al desarrollo del proyecto software, aunque supone un mayor conocimiento y experiencia en el desarrollo de las unidades de pruebas, lo que se refleja en un mayor coste de recursos y una mayor complejidad en el desarrollo.

Para la implementación de test unitarios dentro de Android Studio se han hecho uso de diferentes librerías específicas en el desarrollo de pruebas.

En concreto se han utilizado cuatro librerías: **JUnit, Mock Web Server, Mockito y Robolectric**

En los posteriores apartados se describirán de forma breve cada una de las herramientas de forma individual, las dependencias necesarias que han sido añadidas dentro del proyecto de Android Studio para el trabajo con estas y el uso que se ha hecho de las mismas para la verificación del código perteneciente a cada caso de uso.

#### JUnit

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

Tras la agregación de las dependencias dentro del build.gradle del proyecto se utilizarán las etiquetas y funciones descritas anteriormente para la verificación de los bloques de código de cada uno de los casos de uso.
Los métodos etiquetados con @Before se encargarán de iniciar las variables utilizadas en las clases de prueba.
Los métodos etiquetados con @Test se encargarán de comprobar los métodos de cada uno de los casos de uso utilizando las funciones de comprobación de JUnit que indicarán la validez del código tras el éxito o error de los mismos.

#### Mock Web Server

Mock Web Server es una librería  creada por Square que permite comprobar el correcto funcionamiento de aquellos métodos encargados de realizar llamadas HTTP y HTTPS.
En concreto dicha librería permite especificar que respuestas debe devolver una solicitud y posteriormente verificar si esta es la esperada o no.

Para el uso de esta librería se ha incluido las siguiente dependencia dentro del build.gradle:

testImplementation("com.squareup.okhttp3:mockwebserver:4.2.1")

Esta librería ha sido utilizada para verificar el correcto funcionamiento del caso de uso CU08 - Obtener datos procedentes desde una API remota.
Para ello se ha creado una llamada a la API remota a través de los métodos de la interfaz FilmsAPI donde se especificará la salida que debe ser recibida y se comprobará que ésta es correcta para la verificación de los métodos.

#### Mockito

Mockito es un FrameWork de pruebas para Java de código abierto utilizado para probar las interacciones específicas entre un componente y sus dependencias dentro de la aplicación.

Mockito utiliza la etiqueta **@Mock** para crear un Mock, que será un objeto que permitirá tener las dependencias de la aplicación para la realización de los test.

Dentro del build.gradle se ha añadido la siguiente dependencia:
testImplementation 'org.mockito:mockito-core:3.3.3'

Dentro de los test unitarios se ha utilizado la etiqueta @Mock para mockear el contexto de la aplicación para la verificación de los métodos que hacían uso de ello.

#### Robolectric 

Robolectric es un Framework utilizado dentro de la industria de Android, que permite ejecutar unidades de test en un entorno simulado dentro de una JVM, liberando costes de ejecución y las posibles irregularidades de un emulador.

Para la utilización de la librería de Robolectric es necesario añadir la siguiente dependencia:
testImplementation 'org.robolectric:robolectric:4.4'

Dentro de los test unitarios se ha utilizado Robolectric para la ejecución de los test donde se han realizado mocks.

### Pruebas funcionales

Las pruebas **funcionales** son las pruebas que proporcionan una gran fiabilidad debido a que revisan las funcionalidades ofrecidas por la aplicación sin preocuparse de la estructura de los módulos que proporcionan dicha funcionalidad. Estas pruebas también son llamadas de **caja negra** y, por lo general, comprueban que a partir de una entrada, la aplicación produce una salida específica.

Además, se realizan sobre la aplicación completa, incluyendo el hardware necesario, que, como es una aplicación móvil, será necesario usar un dispositivo físico o un emulador para que disponga de todas las capacidades de la aplicación.

Dichas pruebas pueden ser manuales o automatizarse con herramientas. En este caso, se ha usado la herramienta llamada _Espresso_ que automatiza estas pruebas.

En el siguiente apartado se describirá de forma breve _Espresso_, las dependencias necesarias que se han añadido en el proyecto y el uso de esta herramienta para la verificación de la interfaz de usuario de la aplicación en cada caso de uso.

#### Espresso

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

Tras agregar las dependencias en build.gradle, los test de _Espresso_ se podrán ejecutar sin ningún problema utilizando las funciones descritas anteriormentes.

#### Consideraciones adicionales

Para el caso de uso **CU08** no se ha desarrollado ningún test funcional debido a que no representa ningún cambio en el funcionamiento de la interfaz de usuario.

En todos las pruebas funcionales se inicia el test creando un usuario y se finaliza eliminando la cuenta para evitar así problemas con el Inicio de sesión automático que ha sido implementado en la aplicación.

## Arreglo de errores

Una vez realizados los test, su ejecución ha revelado resultados muy satisfactorios, ya que estos han sido completados sin problema. De esto se infiere que la implementación de los casos de uso ha logrado un producto final que cumple con el comportamiento esperado por los desarrolladores.

Por ello, la ejecución de los test no ha llevado al equipo a tener que solventar o arreglar errores, por lo que no se proporciona información sobre ello en este apartado.

# Análisis del código

Por último, en relación con la calidad del software, se ha realizado un análisis de la calidad del código para encontrar posibles problemas que afecten a la aplicación desarrollada. Así, en primer lugar se presenta la herramienta utilizada para realizar dicho análisis y cómo ha sido configurada y, en segundo lugar, se abordan los problemas solventadas en función del trabajo que ha realizado cada uno de los integrantes del grupo.