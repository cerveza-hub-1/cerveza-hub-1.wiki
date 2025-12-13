# Apartados del documento 

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

## Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item| Dificultad
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |  ------------- | 
[Aguilar Morcillo, Marta](https://github.com/MartaAguilarMorcillo)| HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
[Amo Sánchez, Ángel](https://github.com/AngelAmoSanchez) | HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
[Chávez Malavé, Luis Emmanuel](https://github.com/luisemmanuelchavezm) | HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
[Fernández Chica, Cristina](https://github.com/Cristinafernandezchica) | HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
[Gutiérrez González, Candela Jazmín](https://github.com/candeegtz) | HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
[Miranda Balastegui, Iván](https://github.com/Ivanmbus) | HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve | H/M/L |

## Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 

## Resumen ejecutivo (800 palabras aproximadamente)
Para el desarrollo del proyecto cerveza-hub-1, se ha empleado una metodología ágil para favorecer la colaboración de los miembros y la integración continua de nuevas funcionalidades. Este enfoque nos permite cumplir con los plazos definidos sin comprometer la calidad del proyecto, asegurando que el producto final responda a las expectativas del usuario. El trabajo se estructura en ciclos iterativos con hitos clave (M0, M1, M2 y M3), enfocándonos en cada uno de ellos en objetivos funcionales concretos. Las tareas se dividen en Work Items o WI asignadas al equipo. En nuestro caso, se gestionan visualmente mediante Jira y GitHub Project en columnas TODO, IN PROGRESS y DONE. Este sistema favorece la priorización, pues tenemos un sistema de etiquetas para ello, y promueve la comunicación sobre los avances en el proyecto.

Para mantener un flujo de trabajo ordenado, se siguen políticas claras como la asignación de cada tarea a un responsable específico, etiquetándola según su complejidad, prioridad e impacto. Se usa una estructura de ramas de código basada en EGC Flow, con una rama `main` que representa la rama principal del proyecto, una rama `trunk` que representa la versión de preproducción del proyecto, y ramas `feature_*` donde se desarrollan las distintas tareas del proyecto. En cuanto a los commmits, estos siguen una política de conventional commits donde, por lo general, `feat` se utiliza para nuevas funcionalidades, `fix` para correcciones o `refactor` para refactorizar el código. Esta política se encuentra más detallada en su correspondiente apartado. 

En cuanto a las herramientas utilizadas para el desarrollo, se hace uso de **GitHub Actions** para la integración y despliegue continuos, **Codacy** para analizar estáticamente el código, garantizando estándares de calidad, **Render** para el despliegue de la aplicación en producción y preproducción a través de la imagen de **Docker**, entre otras herramientas.

EL desarrollo se realiza en **Visual Studio Code**, con extensiones para Python, análisis de código con **Flake8** y gestión de contenedores **Docker**. El sistema operativo base es **Ubuntu 22.04 o superior** para la compatibilidad con el proyecto. Como base de datos utilizamos **MariaDB** por su fácil integración con **Flask**, el framework que estructura la aplicación. Otras herramientas claves son **Selenium** (para pruebas de interfaz), **Docker** y **Vagrant** para entornos consistentes.

La calidad de las implementaciones se verifica mediante pruebas unitarias, de integración, de interfaz (con Selenium) o de carga con Locust. Los unitarios y de interfaz se ejectuan en cada integración en las ramas `feature_*`y `trunk`, asegurando que la integración sea fiable.

Por último, para la configuración del entorno de desarrollo se debe clonar el repositorio oficial desde GitHub y seguir las instrucciones detalladas en la documentación de instalación, configurando las dependencias y servicios requeridos.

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