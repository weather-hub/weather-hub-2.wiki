# Apartados del documento 

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

## Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)
Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item | Dificultad
------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | -------------
[Arrabal Hermoso, Pablo](https://github.com/pabloarrabalh) | HH | XX | YY | ZZ | #74, #92 | Create Communities, Following Users and Communities | L,M
[Rodríguez-Carretero Roldán, Francisco](https://github.com/Flamyon) | HH | XX | YY | ZZ | #103 | WI-Fakenodo | H
[García Hortal, Raquel](https://github.com/raqgarhor) | HH | XX | YY | ZZ | #69, #91 | View user profile, Active Session Management| H, L
[Pineda Pérez, Rafael](https://github.com/RafaelPinedaP) | HH | XX | YY | ZZ | #80,#92 | Community Notifications. Following User and Communities | M,M
[Bregu, Santia](https://github.com/santiabregu) | HH | XX | YY | ZZ | #76, #88 | Verification email, Viewing Minor Edit History | L,H
[Martín Carrillo, Ana](https://github.com/anamarva2) | HH | XX | YY | ZZ | #79 | Dataset Feedback | L
**TOTAL** | tHH | tXX | tYY | tZZ | tII | Descripción breve | H (2)/M(2)/L(3)

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto
  * Dificultad: señalar el grado de dificultad en cada caso. Además, en los totales, poner cuántos se han hecho de cada grado de dificultad entre paréntesis. 

## Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [weather-hub-1](https://github.com/weather-hub/weather-hub-1): Intereses comunes y pasión por la metodología, especialmente la observación de nubes durante horas. Además, está integrado por compañeros de clase con los que hemos trabajado previamente y realizado varios proyectos, se consideró que un proyecto que requiere tanta coordinación como este sería ideal contar con ellos.


## Resumen ejecutivo (800 palabras aproximadamente)
Se parte del proyecto base "UVLHub" tal y como se describe en el programa de la asignatura. A partir de esa base hemos seleccionado y priorizado los Work Items (WI) recogidos en la tabla de indicadores y los hemos trabajado para obtener funcionalidades que se describen en las Issues de github [enlace]. Los WI elegidos incluyen varias tareas relacionadas con el envío de notificaciones, la gestión de comunidades, gestión de sesión, verificación por correo y mejoras en la visualización de perfiles.

La decisión estratégica fue agrupar varios WI relacionados con notificaciones para aprovechar la misma infraestructura de envío de correo: de este modo implementamos un único servicio de notificación reutilizable que cubre alertas de actividad, confirmaciones de verificación y avisos de seguimiento. Esta decisión no solo trajo consigo cosas positivas, a su vez, generó incertidumbre en parte del equipo por si podría llegar a las LoC mínimas requeridas, lo que desembocó en la realización de 2 WIs por parte de algunos integrantes y la adición del módulo de Comunidades.

El WI de "Communities" no estaba inicialmente previsto en el alcance original, pero al elegir varios WI “hijos” estrechamente vinculados a la interacción entre usuarios (seguir comunidades, notificaciones de comunidad, y notificaciones de usuario) fue necesario implementarlo para mantener un flujo de trabajo coherente y una experiencia de usuario natural. La inclusión de "Communities" permitió integrar correctamente las dependencias entre WIs y tener un producto más lógico.

Durante el desarrollo hemos aprendido y aplicado de CI/CD de manera más práctica: partimos de los worflows existentes en el repositorio base y las adaptamos a nuestras necesidades. Además, creamos workflows adicionales orientados a automatizar tareas clave, como el versionado semántico y la generación automática del changelog, mejorando la trazabilidad y el mantenimiento del repositorio. De forma complementaria, se incorporaron pre-commit hooks con comprobaciones básicas de calidad (pruebas automáticas y análisis estático), lo que permitió detectar errores de manera temprana y reforzar la estabilidad del proceso de desarrollo.

Durante el desarrollo se emplearon las distintas tecnologías vistas en la parte práctica de la asignatura, como Selenium y Locust, para validar las funcionalidades implementadas. La organización y el reparto de tareas se gestionaron mediante el Kanban de GitHub, utilizando un template personalizado adaptado al proyecto, lo que facilitó la coordinación del equipo y el seguimiento del progreso.

En conjunto, el proyecto ha permitido aplicar de forma integrada los conceptos y herramientas trabajados a lo largo de la asignatura, tanto a nivel técnico como organizativo. Durante el desarrollo se enfrentaron dificultades de coordinación con el otro equipo, llegando incluso a considerarse la posibilidad de separar los grupos para avanzar de forma independiente. Sin embargo, gracias al esfuerzo conjunto y a la comunicación constante, esta situación se revirtió, logrando una integración satisfactoria de las funcionalidades desarrolladas.

## Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 

## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega