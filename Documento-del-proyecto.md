# Nombre del proyecto: decide-single-LaMuela-1

- Grupo 1
- Curso escolar: 2022/2023
- Asignatura: Evolución y gestión de la configuración

## Indicadores del proyecto

| Miembro del equipo                                                      | Horas | Commits | LoC   | Test | Issues | Incremento                |
| ----------------------------------------------------------------------- | ----- | ------- | ----- | ---- | ------ | ------------------------- |
| [Contreras-Cervantes Santos, Jose María](https://github.com/josconsan1) | -     | 18      | 15    | 0    | 4      | Gestión de votaciones     |
| [Espada Hoyo, Pablo](https://github.com/pabesphoy)                      | -     | 8       | 23    | 0    | 0      | Estadisticas              |
| [García Ruiz, Juan Antonio](https://github.com/Juangr4)                 | -     | 22      | 1180  | 0    | 7      | API                       |
| [Rodríguez Rodríguez, Tomás Francisco](https://github.com/tomrodrod)    | -     | 3       | 39    | 0    | 0      | Creacion de votaciones    |
| [Vila Pavon, Francisco Javier](https://github.com/fravilpav)            | -     | 18      | 130   | 0    | 2      | Login y poder votar       |
| **TOTAL**                                                               | t-    | t69     | t1387 | t0   | t13    | Bot de Discord con decide |

## Resumen ejecutivo

Nuestro trabajo ha consistido en implementar un bot de Discord que utilice el proyecto de decide para añadir sus funcionalidades de votación dentro de los servidores de Discord. Se pretendia conseguir un diseño con el cual no sea obligatorio utilizar la interfaz web de decide y que todas las acciones puedan ser realizadas desde el cliente de Discord. Todo esto ha sido creado utilizando Java como lenguaje de programación.

## Descripción del sistema

Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

El sistema desarrollado debe su arquitectura a la librería utilizada para la creación del bot de Discord, siendo esta [JDA](https://jda.wiki/). Esta estructurado de la siguiente manera.

```
├── .github
│ ├── ISSUE_TEMPLATE
│ │ └── **.md
│ └── workflows
│   └── **.yml
├── src/main/java/org/lamuela
│ ├── api
│ │ ├── models
│ │ │ └── **.java
│ │ └── DecideAPI.java
│ ├── commands
│ │ └── **.java
│ ├── sqlite3
│ │ └── SQLMethods.java
│ ├── Decide.java
│ └── Storage.java
├── .env.example
├── Dockerfile
├── LICENCE.md
├── pom.xml
├── README.md
└── .gitignore
```

El paquete **commands** es el que contiene todas las clases encargadas de responder a los eventos de Discord. Sigue una aproximación de clase por funcionalidad de tal forma que se facilita el trabajo en paralelo al solo editar un archivo por feature.
Existen dos paquetes más. Uno de ellos es **api** en donde se ha implementado toda la lógica que permite utilizar los endpoints de decide en las demás clases. El otro es **sqlite3** que es donde se encuentra la clase que permite guardar y consultar datos usando el JDBC de sqlite3.
La clase principal es `Decide.java`, en esta es donde se construye y se unen todas las demás. Cada uno de los comandos debe estar registrado en esta.

### Funcionalidades identificadas

El sistema de ha dividido en 6 funcionalidades base. Estas son:

- **API**: Esta funcionalidad era la encargada de crear la clase que implementa todos los endpoints necesarios de decide. De esta forma, debia dar cobertura a las demás para que no tengan que preocuparse por decide.
- **Creación de votaciones**: El objetivo de esta funcionalidad es poder crear una votación de forma completa utilizando solo el cliente de Discord.
- **Gestión de votaciones**: Funcionalidad encargada de proporcionar una forma de poder empezar y terminar todas las votaciones que esten creadas. Se preocupa de dar soporte a las funcionalidades de **Capacidad de votar** y **Estadisticas**.
- **Login**: El único proposito de esta tarea es el de poder asociar usuarios de Discord a usuarios de la aplicación de Decide. De esta forma, todos los usuarios del servidor serian capaces de realizar aquellas acciones para las que requieran de una cuenta en Decide.
- **Capacidad de votar**: Esta funcionalidad tiene como objetivo el poder votar en votaciones ya iniciadas. De la misma forma que el resto, todo el sistema debe ser funcional desde el mismo cliente de Discord. Tambien debe respetar el sistema de Censos del que dispone Decide.
- **Estadisticas**: Funcionalidad encargada de poder mostrar de una forma amigable todas las estadisticas una vez terminada una votación. Para la misma se hara uso de graficas siendo estas una de las mejores opciones disponibles.

## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Para la gestión y organización del proyecto, se ha elegido un tipo de organización basada en un disctador benevolente, una persona de nuestro grupo a tomado la iniciativa y se ha encargado, de organizar las reuniones, indicar las tareas que devia realizar cada miembro del equipo y si fuera necesario, revisar el trabajo necesarío de cada uno.

Para poder llevar a cabo un análisis continuo del código y del estado de las pruebas, usaremos la herramienta SonarCloud, que previamente habiamos vinculado a nuestro repositorio de GitHub y que analiza cada pull-request que se haga hacia la rama master.

Para el seguimiento de las horas invertidas en el trabajo hemos utilizado toggl track, donde cada mienbro del equipo, puede crear su propio project y añadir las tareas que realiza. Miede el tiempo de cada tarea con un temporizador que tiene incorporado, además tiene una extensión con github, que facilita su uso.

Para la comunicación del equipo, hemos usado principalmente Discord, todas las reuninoes del equipo se han realizado através de está aplicación. 
Para una comunicación más cercana y acordar los dias y las horas de las reuniones, se ha usado la aplicación de WhatsApp, está además, ha servido para discutir y arreglar pequeños error y modificaciones.

Para realizar la documentación, hemos utilizado las herramienta Google Drive, que nos ha permitido crear los diferentes documentos y trabajar en un mismo documento de forma coletiva y síncrona. Estos documentos compartidos an evitado posibles error y solapamiento en las versiones.

Hemos usado Github como sistema de control de versiones, este nos ha permitido no solo albergar el código, sino también registrar los cambios que se an realizado. De esta forma, hemos tenemos un control de los commits y sabemos el avance de cada miembro en el proyecto.
Para la organización de las ramas, se ha creado una rama padre llamada master. Cada miembro del equipo tenia que crear una rama por cada issue que se le asignara. La issues se dividian en 3 tipos diferentes: [TASK],[FEATURE],[BUG], después, dependiendo del tipo de issue, se asignará un nombre a la rama, siendo la primera parabra de su nombre uno de este tipo:
- feat: (new feature).
- fix: (bug fix).
- docs: (changes to documentation).
- style: (formatting, missing semi colons, etc; no code change).
- refactor: (refactoring production code).
- test: (adding missing tests, refactoring tests; no production code change).
- chore: (updating grunt tasks etc; no production code change).

Para la realización de un commit, se ha seguido la política karma, que contiene el siguente formato:
<type>: <subject>

<body>

<footer>
Type values:
feat (new feature)
fix (bug fix)
docs (changes to documentation)
style (formatting, missing semi colons, etc; no code change)
refactor (refactoring production code)
test (adding missing tests, refactoring tests; no production code change)
chore (updating grunt tasks etc; no production code change)

Message body:
- Usamos imperativos, descriviendo no que archivos se an cambiado, sino que se a cambiado, o que se ha gregado.

Procederemos a mostrar un ejemplo para la creación de una rama:
- Si tenemos una issue de tipo FEATURE, entonces tendremos que crear una rama con el siguiente nombre:
 feat_<nombre_de_la_issue>

Procedemos a mostrar un ejemplo para la creación de un commit:
- Si tenemos la rama anterios y añadimos un commit, sería de la siguiente manera:
feat_<nombre_de_la_rama>:

Añadida una nueva caracterista para poder votar. 

Una vez que se realicó una pull request, no se podrá acceptar esta, por parte de la misma persona, que haya subido el commit y solo se aceptara, si con la comprovación de sonarcloud es correcta.

## Entorno de desarrollo

Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí.

Para la realización de este proyecto, hemos utilizado [Java 17](https://www.oracle.com/java/technologies/downloads/#java17). La gestión de todas las dependencias y versiones de las mismas estan gestionadas mediante [Apache Maven](). Debido a esto, no existe ninguna preferencia a la hora de utilizar un IDE u otro. Lo único que se pide es que pueda gestionar proyectos **Maven**. El archivo `.gitignore` se encargaba de impedir la subida de archivos de configuración de algunos de los editores más conocidos como [Eclipse](https://www.eclipse.org/), [VSCode](https://code.visualstudio.com/) o [IntelliJ](https://www.jetbrains.com/idea/).

Otro requisito indispensable para poder desarrollar lanzar el proyecto para comprobar los cambios hecho es Decide. Para el desarrollo, el usuario debe tener disponible una versión de Decide desplegada a la que poder conectar el proyecto. Tambien es necesario tener credenciales de administrador de la aplicación de Decide que fuera a usarse.

Para terminar de configurar tu entorno de desarrollo, tambien es necesario tener acceso al token de algun bot de Discord. Sin el, no se podría tampoco lanzar el proyecto.

Todas estas variables necesarias se escriben en un archivo llamado `.env`. El cual debe seguir el formato que tiene el archivo `.env.example` (pudiendose usar este como plantilla).
Tambien es posible añadir todos estos datos como variables de entorno del sistema y sin necesidad de crear ningun archivo adicional. Eso si, debe respetarse el nombre de las variables y seguir el que se indica en el archivo de plantilla.

## Conclusiones y trabajo futuro

Como conclusiones podemos extraer las siguientes:

- Trabajar en grupo nunca es sencillo.

Mejoras propuestas:

- Implementar un sistema de registro de usuarios utilizando Discord.
- Mejorar la parte que muestra las estadisticas de una votación terminada.
- Añadirle opciones de moderación para que sea capaz de gestionar más ambitos dentro del servidor de Discord.
