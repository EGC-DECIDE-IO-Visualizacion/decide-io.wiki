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
# Gestión de depuración
## Gestión del código fuente
## Gestión de la construcción e integración continua
## Gestión de liberaciones, despliegue y entregas
## Mapa de herramientas
## Ejercicio de propuesta de cambio
# Conclusiones y trabajo futuro



