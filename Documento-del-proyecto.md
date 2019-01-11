# Resumen
En este proyecto se han abordado tareas de mejoras visuales así como la ampliación de la información mostrada durante la visualización de los resultados de una encuesta. Además, se han incluido varios tipos de encuestas y se ha permitido la visualización de la votación en tiempo real, sin necesidad de esperar a cerrarla. Para llevar a cabo estas tareas, hemos necesitado la cooperación de otros módulos del proyecto tales como votación y almacenamiento.

En su conjunto, el módulo de visualización de Decide ha evolucionado a un módulo más amigable con el usuario, con más información que ofrecer y con una accesibilidad mejorada.

# Introducción y contexto
El proyecto Decide busca establecer una plataforma de voto electrónico. Debido a su estructura de módulos, es posible centrar el desarrollo de funcionalidades en zonas específicas del proyecto. Los distintos módulos de Decide se comunican mediante APIs, por lo que cada módulo tiene una interfaz que le permite recibir peticiones del resto de módulos. Los módulos del proyecto son:
* Autenticación
* Censo
* Votaciones
* Cabina de votación
* Almacenamiento de votos
* MixNet o recuento
* Post-procesado
* Visualización de resultados

En concreto, nuestro sub-grupo, Decide-Ío-Visualización es el equipo encargado de la evolución del módulo de visualización dentro del grupo Decide-Ío de desarrollo. Este grupo pertenece al grupo 2 de la asignatura Evolución y Gestión de la Configuración, ésta pertenece al grado de Ingeniería del Software de la Universidad de Sevilla.

A grandes rasgos, mediante este sistema, es posible crear votaciones, incluir a usuarios en el censo de la votación, votar, hacer recuento de los votos emitidos y mostrar los resultados obtenidos. El objetivo de nuestro equipo de desarrollo es evolucionar el sistema a una etapa superior mediante la inclusión de nuevas funcionalidades y mejoras.

# Descripción del sistema
El sistema de visualización es el encargado de obtener los resultados de una votación tras pasar por el módulo de post-procesado, de tal modo que se muestran los resultados de la votación, esto es, los votos emitidos para cada una de las opciones. Este sistema es accesible por cualquier usuario siempre y cuando se conozca el ID de la votación. Para poder mostrar los resultados, previamente la votación ha tenido que ser cerrada y los votos procesados. 

El sistema de visualización se comunica con el sistema de votación (Voting) para obtener información sobre la encuesta (preguntas, posibles respuestas, etc.) y con el sistema de post-procesado para recuperar los resultados tras procesar los votos y eliminar aquellos que no sean considerados válidos. La comunicación se realiza mediante APIs.

Nuestro equipo ha incrementado las funcionalidades de las que dispone el sistema. Más concretamente, se han realizado las siguientes mejoras:
* **Definir una nueva interfaz usable mediante CSS**. La tarea consiste en mejorar el aspecto visual de la interfaz mediante CSS, de tal modo que la información mostrada sea más entendible y amigable para el usuario. 
* **Mostrar resultados en tiempo real**. Antes de esta mejora, si un usuario quería ver los resultados de una votación tenía que esperar a que ésta fuese cerrada y los votos procesados. Gracias a esta funcionalidad, cualquier usuario puede ver en cualquier momento los votos emitidos, incluso si la votación aún no ha finalizado.
* **Pintado de gráficas y estudio de datos**. Para facilitar la accesibilidad a la información y mejorar el aspecto visual de la interfaz, se han incluido gráficas y estadísticas que resumen los resultados de la votación.
* **Hacer la interfaz responsive**. Gracias a esta mejora, la interfaz de visualización es responsive, lo que permite mostrar la ventana en pantallas de cualquier tamaño y forma.
* **Implementar los diferentes tipos de votación**. Antes de esta mejora, toda la plataforma estaba limitada a un único tipo de votación. Gracias a esta implementación, el módulo de visualización es capaz de mostrar los resultados de más de un tipo de votación.

En el siguiente apartado se detallará como hemos hecho el reparto de estas tareas.

# Planificación del proyecto
Nuestro equipo, tal y como adelantamos en apartados anteriores, está formado por 5 miembros. Cada miembro se ha hecho responsable de una de las tareas citadas con anterioridad:
* **Carlos Guerra Lora**  -  Pintado de gráficas y estudio de datos
* **Jesús Pérez Carmona**  -  Implementar los diferentes tipos de votaciones
* **Francisco Javier Toro Ferreira**  -  Hacer la interfaz responsive
* **Ángel Fernández Sánchez**  -  Mostrar resultados en tiempo real
* **Javier Villalba Ramírez**  -  Definir una nueva interfaz usable mediante CSS

Además de esta lista, hay miembros que han realizado otras tareas importantes para el sistema y el equipo:
* **Carlos Guerra Lora**:
 > * Verificación de tareas de otros miembros del equipo
* **Jesús Pérez Carmona**:
> * Verificación de tareas de otros miembros del equipo
* **Francisco Javier Toro Ferreira**:
> * Verificación de tareas de otros miembros del equipo
* **Ángel Fernández Sánchez**:
 > * Integración con sistema de almacenamiento para mostrar datos adicionales sobre votación
 > * Verificación de tareas de otros miembros del equipo
* **Javier Villalba Ramírez**:
> * Coordinador del equipo: Gestión de equipo, tarea y documentación.
> * Coordinación con el resto de sistemas de la plataforma y encargado de la integración con el resto de sistemas.
> * Integración del sistema con travis
> * Integración del sistema con Heroku
> * Verificación de tareas de otros miembros del equipo

A grandes rasgos, el sistema de trabajo empleado ha sido que cada miembro del equipo se encargue del desarrollo de la tarea de la que es responsable, y en caso de necesitar ayuda (ya sea por falta de tiempo o por dificultades en el desarrollo), solicitarla al coordinador para que éste le asigne a algún otro miembro y recibir de este modo la ayuda necesaria.

La gestión de tareas se ha realizado a través de Github, haciendo uso de issues y proyectos. Se ha usado un tablero donde las issues pasan por 4 estados distintos: To do (tareas aún no comenzadas), In progress (tareas comenzadas), Ready to test (tarea finalizada pero pendiente de ser testeada) y Done (tarea finalizada y cerrada). Pulse [aquí](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/projects/1) para ver el tablero.

Han sido 3 las iteraciones empleadas para el desarrollo de proyecto, las cuales coinciden con los Milestones de la asignatura.
* **M1** (27/11/2018): Establecimiento de entorno de desarrollo, definición de procedimientos para gestión de código, tareas e incidencias, definición de tareas y pequeño incremento funcional.
* **M2** (17/12/2018): Mejoras en la gestión de incidencias, código y tareas, integración con Travis, finalización de al menos una funcionalidad y establecimiento de las integraciones con el resto de sistemas.
* **M3** (14/01/2019): Integración con Heroku, finalización de todas las tareas definidas y finalización de toda la documentación.

# Entorno de desarrollo
El conjunto de herramientas usadas para el desarrollo ha sido:
* **Visual Studio Code** v1.30
* **pgAdmin3** v1.22.2 (para Ubuntu 18.04)
* **pgAdmin4** v3.5 (para Windows 10)

Las versiones de **python** y **postgres** son v3.6 y v10.6 respectivamente.

Para montar el sistema, lo primero que tenemos que hacer es un _clone_ del repositorio. Aunque los comandos git pueden realizarse desde Visual Studio Code (Code de ahora en adelante), vamos a detallar los comandos a utilizar desde línea de comandos. Para hacer la copia del proyecto, nos dirigimos al repositorio, copiamos la URL y, dentro del directorio donde queremos almacenar el código, ejecutamos el siguiente comando.

`git clone https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io.git`

Una vez tenemos el código descargado, debemos instalar las dependencias del proyecto. Para ello nos movemos a la carpeta _/decide-io_ e instalamos mediante el comando _pip3_ el fichero _requirements.txt_.

`cd decide-io`

`pip3 install -r requirements.txt`

> Nota: Si no tiene instalado python v3.6 en su equipo, es necesario que se lo descargue antes de ejecutar el comando pip3. Además, según el sistema operativo que utilice, puede que tenga que añadir pip3 a las variables globales del sistema. 

> Nota 2: Es posible que durante la instalación de dependencias se produzca un error. Este error es provocado por la instalación de dependencias de postgres. Para solucionarlo, descargue e instale de forma manual la versión 10.6 de postgresql.

Una vez hemos conseguido instalar todas las dependencias, accedemos a la terminal de postgres para crear la base de datos.

`sudo su - postgres`

Una vez dentro, creamos el usuario y contraseña de la base de datos.

`psql -c "create user postgres with password 'postgres'"`

y por último, creamos la base de datos.

`psql -c "create database postgres owner postgres"`

Cuando hayamos creado el usuario y la base de datos, nos salimos del terminal de postgres con `exit`.

Ya tenemos creada la base de datos, pero la tenemos vacía. Antes de continuar, es necesario actualizar un par de ficheros para poder desplegarlo en local. Estos cambios son necesarios debido a que la plataforma está configurada para que se integre automáticamente con Travis y Heroku.

1. **Creación del fichero local_settings.py**

   Modificamos el nombre del fichero `local_settings.example.py` por `local_setting.py`. Lo abrimos y añadimos en `DATABASES > default` la siguiente línea: 
   > 'PASSWORD': 'postgres',

2. **Modificación del fichero settings.py**

   Dentro de decide, accedemos al directorio decide. Ahí veremos un fichero llamado `settings.py`, lo abrimos y realizamos los siguientes cambios:
   1. Eliminamos la línea `import django_heroku`
   2. Cambiamos la línea `BASEURL = 'https://decideiovisualizer.herokuapp.com'` por `BASEURL ='http://localhost:8080'`
   3. Eliminamos la línea `django_heroku.settings(locals())`

Una vez realizados los cambios, continuamos con la creación de las tablas y la inserción de datos iniciales. Debemos ejecutar los siguientes comandos:

`cd decide`

`python3 manage.py migrate`

Por último, para poder acceder a la administración de la plataforma, debemos crear un superusuario.

`python3 manage.py createsuperuser`

Se nos solicitará una serie de datos. Como username podemos poner _visualizer_ y como contraseña _visualizer12345_, por ejemplo (no es necesario insertar el email). Por último, arrancamos el servidor:

`python3 manage.py runserver`

Si no se ha producido ningún error, podremos acceder a la plataforma a través de la URL: `localhost:8000/admin`. Una vez dentro, insertamos las credenciales creados anteriormente y ya tendremos acceso a la administración de la plataforma.

![Administración de la plataforma](https://i.imgur.com/uuaA4zf.jpg)

# Gestión de incidencias
La gestión de incidencias, tanto las de procedencia interna como las de procedencia externa, está definido en el documento [guía_incidencias.md](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/blob/master/gu%C3%ADa_incidencias.md). Los coordinadores decidimos colocar un documento en la raíz del repositorio que sirviese de guía para todo aquel que quisiese crear o gestionar una incidencia.

Tal y como se detalla en el documento citado, existen 2 plantillas que pueden ser de utilidad a la hora de crear nuevas incidencias. Estas plantillas son [bug_report.md](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/blob/master/.github/ISSUE_TEMPLATE/bug_report.md) y [feature_request.md](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/blob/master/.github/ISSUE_TEMPLATE/feature_request.md).

A continuación, vamos a poner 2 ejemplos de gestión de incidencias, una interna y otra externa.

* **Incidencia interna** [#4](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/issues/4)

   Para comenzar, vemos que la definición de la incidencia sigue la plantilla de nueva petición.
   ![enunciado issue](https://i.imgur.com/8S7FpIW.png)

   Fijémonos ahora en las etiquetas usadas:

   ![Etiquetas](https://i.imgur.com/YUTEwIp.png)

   Como podemos ver, la prioridad de la issue es alta, pues es una de las cinco tareas fundamentales del proyecto. Además, vemos que es una issue de mejora, es decir, vamos a añadir una nueva funcionalidad al sistema. El rol encargado de realizar la tarea es el desarrollador y ya se encuentra en proceso de resolución.

   ![cambios de estado](https://i.imgur.com/ROTtlAi.png)

   Tal y como hemos visto con la etiqueta `En proceso`, la tarea es asignada a su responsable y es movida a la columna `In progess` del tablero de tareas, de tal modo que ya hemos indicado correctamente el estado de la issue.

   Unos días después se realizó un commit relacionado con la issue.

   ![commit1](https://i.imgur.com/pitpZMn.png)

   Puesto que el commit incluía cambios que añadían funcionalidades nuevas al sistema, el nombre del commit comienza con `FEAT`. De este modo identificamos rápidamente el motivo del commit.
   Como se puede apreciar, el commit no pasó los test de integración continua de Travis (cruz roja en el lado derecho de la imagen), por lo que se necesitó posteriores commit para enmendar dicho error.

   ![commit2](https://i.imgur.com/H5QfhOZ.png)

   Un segundo commit soluciona el error anterior, y para identificar dicha intencionalidad, el nombre del commit comienza con `FIX`. Esta vez si pasamos los test de Travis (tick verde en el lado derecho de la imagen).

   Puesto que ya hemos finalizado la parte de desarrollo, pasamos la incidencia a la columna `Ready to test` del tablero de tareas. Además, comentamos que no ha sido posible realizar test de travis adicionales, ya que los cambios únicamente afectan a código HTML y CSS. cambiamos la etiqueta `En proceso` por `Pendiente de prueba` y `Desarrollador` por `Tester` y asignamos a otro miembro del equipo la tarea de testear el código (En este caso, Jesús Pérez Carmona).

   ![Ready to test](https://i.imgur.com/wVx5avf.png)

   Una vez Jesús ha realizado las pruebas oportunas, realiza un comentario donde se indica que todo ha salido bien. Además, cambia la etiqueta `Pendiente de prueba` por `cerrada`, se cierra la issue y de forma automática, se cambia a la columna `Done` del tablero de tareas.

   ![Cierre](https://i.imgur.com/PVlkUC0.png)

* **Incidencia externa** [#3](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/issues/3)
   En este caso, la incidencia fue creada por un miembro externo, perteneciente al equipo de almacenamiento de Decide-Ío. El usuario también hace uso de la plantilla de nueva petición. El usuario nos solicita la implementación de una nueva funcionalidad capaz de mostrar datos estadísticos de la votación a través de una nueva API que nos facilitan.

   Para agilizar el proceso de creación de issue de miembros externos al equipo, no se le pide que añada etiquetas, sino que es el Coordinador del equipo el encargado de hacerlo. De este modo, Javier Villalba Ramírez añade las etiquetas `Nueva`, `Mejora`, `Media`, `Desarrollador`, así se indica que es una tarea nueva, sin asignar, de prioridad media, cuyo rol necesario para su realización es un desarrollador y cuyo objetivo es una mejora del sistema actual.

   ![Etiquetas](https://i.imgur.com/XcRVEiM.png)

   A continuación, el coordinador asigna la issue a Ángel Fernández y al usuario que creó la issue (para que le lleguen las notificaciones cuando se produzcan avances). Se cambia el estado de la issue de `Nueva` a `Asignada` y se añade al tablero de tareas.

   ![Asignación](https://i.imgur.com/rKzKKnm.png)

   Además, se añade a un tercer miembro, pues tiene una tarea relacionada y podría ayudar en caso de necesidad.

   ![Asignación2](https://i.imgur.com/ibUoKAZ.png)

   Más tarde, Ángel comienza el desarrollo de la tarea. Para ello, cambia la etiqueta `Asignada` a `En proceso` y cambia la issue a la columna `In progress` del tablero de tareas.

   ![In progress](https://i.imgur.com/644Lm11.png)

   A partir de ese punto, Ángel y el usuario de Almacenamiento de contacto intercambian mensajes referentes a dudas acerca de la implementación.

   ![Duda1](https://i.imgur.com/h6Se61t.png)

   Por último, Ángel realiza un commit junto a un comentario donde da por finalizado su parte del desarrollo y queda a la espera de la integración con almacenamiento para poder dar por finalizada la issue.

   ![Fin desarrollo](https://i.imgur.com/BvUzMvu.png)

# Gestión de depuración
Como ejemplo de la gestión de un bug y su posterior depuración, vamos a analizar la incidencia [#1](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/issues/1).

Esta incidencia sigue la plantilla de reportes de bugs. En el enunciado se expone que se produce una excepción en Travis durante la fase `before script`.

![Enunciado](https://i.imgur.com/qd9HQf2.png)

Además, se añaden las etiquetas oportunas. Se considera que la incidencia tiene una prioridad media, que está relacionada con un mal comportamiento pero que no afecta al funcionamiento en local de la plataforma, que el rol más idóneo para resolver la issue es un tester y se le asigna a Javier Villalba.

![Etiquetas](https://i.imgur.com/G3a9AY0.png)

Posteriormente se comienza su resolución, por lo que se cambia de estado (Cuando se realizó esta issue se utilizaba Trello como gestor de tareas, por lo que no aparecerá ninguna referencia al tablero hasta el final de la issue).

![En proceso](https://i.imgur.com/PEx7hPc.png)

Javier comenta el causante del problema y realiza un commit solucionando el bug.

![Commit](https://i.imgur.com/pcBs5Pn.png)

Puesto que la verificación de la issue es muy simple, Javier se autoasigna a sí mismo la tarea de testeo.


![Pruebas](https://i.imgur.com/9eTX7fN.png)

Por último, se cierra la issue.

![Cierre](https://i.imgur.com/aehR5ch.png)

# Gestión del código fuente

La gestión de código está definida en el documento [proceso_de_gestion_de_codigo.pdf](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/blob/master/doc/proceso_de_gestion_de_codigo.pdf). En este documento se detalla cómo usar correctamente Git, así como el proceso de realizar commits. En este documento también se hace referencia a una [plantilla](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/blob/master/.commit-template.txt) personalizada para hacer commits, donde se especifica el formato a seguir y el contenido de los mensajes al realizar una subida de código.

A continuación, vamos a ver un par de ejemplos. Veremos un ejemplo de commit y otro de cómo se gestionan las ramas dentro de nuestro repositorio.

* **Commit** [#57cf3893f4bde4c67dcff77873709fda777940e0](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/commit/57cf3893f4bde4c67dcff77873709fda777940e0)

   ![enunciado commit](https://i.imgur.com/CYK5CUw.png)

   Siguiendo el esquema de la plantilla de commits, comenzamos la subida definiendo el tipo de commit y un breve resumen, en este caso en concreto `FEAT. Integración con Heroku`. El tipo "FEAT" se utiliza cuando estamos añadiendo nuevas características al sistema (aunque no sean características completas).

   Continuamos haciendo una descripción de los cambios realizados, en este caso comentamos los ficheros que han sido modificados y la razón por la que se realizan dichos cambios.

   Por último, añadimos una referencia a la issue con la que está relacionada dicho commit, en este caso la issue [#11](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/issues/11). De este modo, en la propia incidencia aparecerá la referencia al commit realizado, consiguiendo así relacionar ambos elementos.

   ![Referencia a incidencia](https://i.imgur.com/AoOSMkd.png)

* **Gestión de ramas**. [F02](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/tree/F02)

   Tal y como está definido en el documento de gestión de código, nuestro equipo de desarrollo Decide-Ío-Visualización tiene su propio Fork, del cual nacen ramas de desarrollo por cada funcionalidad a añadir. La nomenclatura a seguir es Fnn (donde "nn" es un número), por ejemplo, la rama F02 es la rama de desarrollo para la funcionalidad "mejora de la interfaz mediante CSS". Cada miembro del equipo de trabajo es el responsable de crear, mantener y integrar sus propias ramas.

   Si nos dirigimos a los commit realizados en esta rama, vemos que únicamente Javier Villalba ha realizado cambios en ella (aunque cualquier otro miembro del equipo podría haber realizado commits en ella), ya que éste es el encargado de gestionar su rama.

   ![Commits F02](https://i.imgur.com/KtsSB1T.png)

   Una vez se ha finalizado el desarrollo de la funcionalidad, se integran los cambios con la rama Master.

   ![Integración con master](https://i.imgur.com/LbTEadf.png)

   Y, por último, tras comprobar que la integración se ha realizado correctamente, se cierra dicha rama.

   ![Cierre de rama](https://i.imgur.com/PZXcHju.png)

# Gestión de la construcción e integración continua

Para la construcción del proyecto y para dar soporte a la integración continua, hacemos uso de [Travis CI](https://travis-ci.org/).

El repositorio está configurado para poder interactuar con Travis CI (fichero [.travis.yml](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/blob/master/.travis.yml)).
Cuando alguien realiza un commit en el repositorio, Travis comienza un nuevo build de forma automática. En caso de producirse un error durante la construcción del proyecto o los test, se notificará a los miembros del equipo afectados. Si accedemos a la web de Travis, vemos como, desde su integración con el proyecto, se han realizado los procesos de testeo y construcción.

![Travis](https://i.imgur.com/VAZxbrO.png)

![Travis 2](https://i.imgur.com/1OfW89v.png)

Si, por ejemplo, entramos en el último build de la rama Master, vemos que el commit relacionado con la integración de la rama F02 con la Master ha pasado las pruebas.

![Travis F02](https://i.imgur.com/3tljYrY.png)

Además, en el propio commit de Github aparece un tick verde notificando que se han pasado las pruebas de Travis.

![Tick verde](https://i.imgur.com/sHYoeUk.png)

# Gestión de liberaciones, despliegue y entregas

* **Licencia**

   El proyecto tiene la licencia software GNU [Affero General Public License v3.0](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/blob/master/LICENSE), una licencia Copyleft que permite el uso, distribución y acceso y modificación del código. La condición de esta licencia es que, en caso de realizar modificaciones en el código, dicha distribución debe tener la misma licencia que el proyecto padre, es decir una licencia Affero GPLv3.0. Puesto que el proyecto padre de Decide-Ío-Visualización pertenece a [Wadobo](https://github.com/wadobo/decide/blob/master/LICENSE), y puesto que dicho proyecto tiene la licencia Affero GPLv3.0, este proyecto también debe tenerla.

* **Proceso de liberación y despliegue**

   El proyecto está integrado con Heroku, de tal modo que cada vez que se realiza un commit en la rama Master del repositorio, se publica una nueva versión del sistema. Para dotar de cierta estabilidad y seguridad, la publicación de la nueva versión en Heroku únicamente se realiza si previamente el código ha pasado las pruebas de integración continua de Travis. Para explicar el proceso, vamos a poner un ejemplo: Un miembro del equipo de desarrollo termina la implementación de una funcionalidad, y tras realizar una serie de pruebas, decide integrar su rama con la rama Master. Tras realizar la integración, Travis detecta que se ha realizado un commit y comienza a ejecutar sus pruebas. Si Travis da el visto bueno, se lo comunica a Github, quien a su vez llama a Heroku para comenzar la publicación de una nueva versión estable del código.

   ![Aplicación Heroku](https://i.imgur.com/vROZBex.png)

   Para llevar a cabo esta tarea, en la configuración de Heroku debemos [permitir el despliegue automático](https://devcenter.heroku.com/articles/github-integration) del proyecto una vez se ha terminado las pruebas de sistema de integración continua (en este caso, de Travis CI). Además, debemos configurar los ficheros [requirements.txt](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/blob/master/requirements.txt) y [settings.py](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/blob/master/decide/decide/settings.py), además de añadir un nuevo fichero [procfile](https://github.com/EGC-DECIDE-IO-Visualizacion/decide-io/blob/master/Procfile) en la raíz del proyecto.

   ![Configuración Heroku](https://i.imgur.com/5mjhQ3w.png)

   Aunque Heroku permite el despliegue automático de cualquier rama, debido a nuestro sistema de gestión de código, hemos preferido dejar la rama por defecto (Master) como rama a desplegar, ya que es en dicha rama donde se encuentra la versión estable más actualizada del proyecto.

   Click [aquí](https://decideiovisualizer.herokuapp.com/admin/) para acceder al sistema desplegado en Heroku. (credenciales para realizar pruebas: **admin**:**admin123456789**)

# Mapa de herramientas

Para mostrar las herramientas usadas para la gestión de la configuración y como se conectan entre ellas, vamos a realizar antes un listado de las herramientas utilizadas, sin incluir las herramientas usadas para el desarrollo.

* Gestión de equipos: GitHub, Whatsapp y Telegram
* Gestión de incidencias: GitHub
* Gestión del código fuente: GitHub
* Gestión de la construcción e integración continua: Travis CI
* Gestión del despliegue: Heroku

A continuación, vamos a analizar una por una las herramientas usadas y como se han conectado con el resto de ellas.

* **Gestión de equipos**

   Para la gestión de tareas usamos los tableros de GitHub. Estos tableros nos permiten crear columna de estados para las tareas. De este modo, tenemos 4 posibles estados: To do, In progress, Ready to test y Done.

   ![Tablero](https://i.imgur.com/H1bzaQ5.png)

   Una issue corresponde a una tarea, y cada una de ellas es etiquetada y asignada a algún miembro del equipo, de tal modo que es responsabilidad de la persona asignada el mantener la tarea actualizada. A su vez, cada tarea se puede relacionar con commits (gestión del código) e incidencias (gestión de incidencias).

   Por otro lado, como canales de comunicación internos, usamos Whatsapp, y el coordinador se comunica con el resto de coordinadores a través de grupos de Telegram.

* **Gestión de incidencias**

   Para gestionar las incidencias, tal y como se explica detalladamente en el apartado de gestión de incidencias, utilizamos GitHub, en concreto, las issues de GitHub, que nos permiten enlazar personas con tareas (gestión de equipos) y commits (gestión del código).

   ![Issues](https://i.imgur.com/Gewpcf2.png)

* **Gestión del código fuente**

   La gestión del código también la realizamos a través de GitHub. Mediante los repositorios que ofrece GitHub, podemos llevar un control de los commits que se hacen, crear y gestionar ramas de desarrollo y aislar el desarrollo de funcionalidades.

   A través de los comentarios en los commits, podemos relacionar código con issues. Además, gracias a la integración de GitHub con Travis CI y Heroku, podemos automatizar las pruebas y construcción de integración continua y el despliegue.

   ![Travis](https://i.imgur.com/qeEmSL7.png)

   ![Heroku](https://i.imgur.com/yiN1fac.png)

* **Gestión de la construcción e integración continua**

   Para la gestión de la integración continua usamos Travis CI. Para conectar Travis con GitHub únicamente hay que decirle a Travis el repositorio que debe gestionar y, desde GitHub, dar permisos a Travis para que acceda al código. Una vez conectados ambos sistemas, la construcción y las pruebas se realizan de forma automática tras cada commit realizado.

   ![Travis](https://i.imgur.com/6uWVGzV.png)

* **Gestión del despliegue**

   El despliegue se gestiona a través de Heroku. La configuración en Heroku permite conectarse directamente con un repositorio de GitHub, y, tras dar permisos a Heroku desde GitHub para que pueda acceder al código, éste realiza los despliegues de forma automática tras cada commit que haya pasado las pruebas de integración continua.

   ![Heroku](https://i.imgur.com/iIDlgDN.png)

   GitHub es el encargado de orquestar la coordinación entre Travis y Heroku.

A modo de resumen, las herramientas se comunican entre ellas de la siguiente forma:

![Esquema](https://i.imgur.com/Iv0MSHR.png)

# Ejercicio de propuesta de cambio

Para mostrar el funcionamiento de todos los componentes en su conjunto, vamos a poner un ejemplo de lo que se tendría que hacer, paso a paso, para una petición de cambio concreta.

Imaginemos que el módulo de censo nos habilita una API a través de la cual podemos saber los nombres de las personas registradas en el censo de una votación y nos quieren pedir que mostremos la lista de personas que aún no han votado.

Lo primero que tiene que hacer el módulo de censo es dirigirse a nuestro repositorio GitHub y leer el documento guía_incidencias.md, donde se explica cómo crear una issue nueva. Una vez ha creado la issue en nuestro repositorio, el coordinador del equipo, Javier Villalba, verá la incidencia recién creada, le pondrá etiquetas y le asignará la issue a un miembro del equipo. Las etiquetas a utilizar, puesto que es una petición nueva de mejora de importancia media, serían: `Nueva`, `Mejora`, `Media` y `Desarrollador`. De forma automática, la issue se habrá colocado en la columna `To do` del tablero del proyecto. 

Por último, tras evaluar la carga de trabajo de cada miembro del equipo, le asignará la tarea tanto al coordinador del grupo de censo (para que esté atento a las notificaciones) como al miembro del equipo que se va a responsabilizar de la tarea, en este caso, Carlos. Acto seguido cambiará la etiqueta `Nueva` por `Asignada`.

Una vez se ha creado y asignado correctamente la issue, Carlos podría comenzar a realizar la tarea, para ello, primero debería crear una nueva rama de desarrollo, por ejemplo, F08. A continuación, cambiará la etiqueta `Asignada` por `En proceso`, colocará la issue en la columna `In progress` del tablero y comenzará su desarrollo en local.

A lo largo del desarrollo, a Carlos le podrían surgir dudas. Para resolverlas, Carlos se debería dirigir a la issue y comentar su duda. Cuando el coordinador del grupo de censo viese el comentario, este le contestará en la misma issue, de tal modo que se iría intercambiando mensajes a través del mismo canal.

Carlos podría ir haciendo commits cada pocos días en su repositorio local, siempre y cuando los cambios no dejen el sistema en un estado inestable. Puesto que Carlos tendría configurado su Git local con la plantilla de commits disponible en la raíz del repositorio, cada vez que Carlos hiciese un commit, seguiría dicha plantilla, referenciando la issue dentro de los comentarios. Cuando lo crea oportuno, Carlos podría hacer un push, para sincronizar sus commits (recordemos, commits que dejan el sistema estable). 

Tras cada commit subido al repositorio remoto, Travis lanzará la construcción y las pruebas oportunas de la rama de desarrollo del proyecto. Puesto que los cambios no se estarían produciendo en la rama Master, Heroku no realizará ningún despliegue.

Una vez que Carlos haya considerado que ha finalizado la implementación del código junto a sus correspondientes test para Travis, éste podría subir los cambios al repositorio remoto, cambiar la etiqueta `En proceso` por `Pendiente de prueba`, colocará la issue en la columna `ready to Test` del tablero y le notificará al coordinador del equipo que la tarea está pendiente de prueba.

El coordinador, Javier Villalba, volverá a evaluar la carga de trabajo de cada miembro del equipo y asignará a uno para que realice las pruebas, en este caso, Jesús. Acto seguido, Javier cambiará la etiqueta `Desarrollador` por `Tester`, ya que éste será el rol de Jesús.

Una vez Jesús haya finalizado las pruebas (y suponiendo que todo ha ido bien), éste comentará en la issue que las pruebas han sido realizadas satisfactoriamente, cambiará la etiqueta `Pendiente de prueba` por `Cerrada` y cerrará la issue. Automáticamente, la issue pasará a la columna `Done` del tablero.

Para finalizar, Carlos deberá crearse una pequeña issue para cerrar la rama F08. Repitiendo el proceso descrito anteriormente acerca de la creación de issues, Carlos se asignará a si misma dicha tarea con el rol de `Integrador`. Tras llevar a cabo la integración de la rama F08 con la rama Master, éste se lo comunicará al coordinador para que asigne a otro miembro a que verifique que todo funciona correctamente (mismo proceso que antes). Se cerrará la issue y el proceso para el equipo habrá terminado.

Cuando se produjese la integración con la rama Master, a parte de las tareas de comprobación de Travis (y tras realizarlas satisfactoriamente), Heroku comenzaría a ejecutarse automáticamente y desplegaría una nueva versión del proyecto en la misma URL en la que estaba antes la otra versión.

# Conclusiones y trabajo futuro

A modo de conclusión, como equipo de desarrollo, creemos que el proyecto está bien estructurado en el aspecto arquitectónico, sin embargo, la coordinación entre módulos puede llegar a ser muy caótica, sobre todo si se plantea una integración de todos los Fork de uno de los grupos (como es nuestro caso, grupo Decide-Ío) y alguno de los equipos abandona la asignatura o deja tareas sin realizar, puesto que la integración de ciertas partes no se podrá llevar a cabo.
Además, el retraso de otros módulos pueden afectar al resto de módulos, dando un resultado general no demasiado bueno.

Por otro lado, de forma interna, hemos aprendido a gestionar sistemas de forma automática, sobre todo la automatización de pruebas y despliegue. También hemos aprendido mucho sobre la gestión del código y sobre el abanico de posibilidades que GitHub nos ofrece, no solo como desarrolladores, sino también en la gestión de equipo y la sincronización con otros sistemas.

Por último, se nos ocurren una serie de items que pueden ser mejorables en futuros cursos, a parte de los elementos que hemos decidido no implementar de la [lista de propuestas](https://github.com/EGCETSII/decide/blob/master/doc/issues.md). Proponemos:
* Permitir la descarga de informes del resultado de las votaciones.
* Poder compartir con redes sociales el resultado de una votación cerrada.
* Dar la posibilidad de mostrar una lista de todos los votantes.
* Habilitar la posibilidad de poner tiempo límite a la votación, y que este tiempo se mostrase en el módulo de visualización.
* Hacer el módulo de visualización visible en la administración del sistema.
* Generar la URL de la visualización de la encuesta tras su creación para poder copiarla y compartirla.


