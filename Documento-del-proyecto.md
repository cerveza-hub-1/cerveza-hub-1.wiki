# Índice

1. [Indicadores del proyecto](#1-indicadores-del-proyecto)
2. [Integración con otros equipos](#2-integración-con-otros-equipos)
3. [Resumen ejecutivo](#3-resumen-ejecutivo)
4. [Descripción del sistema](#4-descripción-del-sistema)
   - 4.1 [Metodología](#41-metodología)
   - 4.2 [Políticas del equipo](#42-políticas-del-equipo)
      - 4.2.1 [Política de Issues](#421-política-de-issues)
      - 4.2.2 [Política de ramas](#422-política-de-ramas)
      - 4.2.3 [Política de commits](#423-política-de-commits)
   - 4.3 [Relación con los subsistemas](#43-relación-con-los-subsistemas)
   - 4.4 [Cambios realizados](#44-cambios-realizados)

---

# 1. Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item | Dificultad
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |  ------------- | 
[Aguilar Morcillo, Marta](https://github.com/MartaAguilarMorcillo)| 50 | 18 | YY | 21 | 8 | Añadir comentarios en datasets (WIs 101) | Low |
[Amo Sánchez, Ángel](https://github.com/AngelAmoSanchez) | 50 | 30 | 2266 | 73 | 6 | Habilitar Doble Factor de Autenticación (2FA) | High |
[Chávez Malavé, Luis Emmanuel](https://github.com/luisemmanuelchavezm) | HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
[Fernández Chica, Cristina](https://github.com/Cristinafernandezchica) | 50 | 30 | 2944 | 60 | 8 | Ver perfil de usuario (WIs 69) y Fakenodo | Low y Mandatory, repectivamente |
[Gutiérrez González, Candela Jazmín](https://github.com/candeegtz) | 50 | 20 | YY | 12 | II | Descripción breve | H/M/L |
[Miranda Balastegui, Iván](https://github.com/Ivanmbus) | 50 | 61 | 1438 | 9 | 7 | Hacer un ranking de datasets por visualizaciones y descargas | Medium|
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve | H/M/L |

# 2. Integración con otros equipos
Finalmente, no se ha realizado la integración con ningún equipo.

# 3. Resumen ejecutivo
Para el desarrollo del proyecto **cerveza-hub-1**, se ha empleado una metodología ágil para favorecer la colaboración de los miembros y la integración continua de nuevas funcionalidades. Este enfoque nos permite cumplir con los plazos definidos sin comprometer la calidad del proyecto, asegurando que el producto final responda a las expectativas del usuario. El trabajo se estructura en ciclos iterativos con hitos clave (M0, M1, M2 y M3), enfocándonos en cada uno de ellos en objetivos funcionales concretos. Las tareas se dividen en Work Items o WI asignadas al equipo. En nuestro caso, se gestionan visualmente mediante Jira y GitHub Project en columnas **TODO**, **IN PROGRESS**, **DONE** y **REJECTED**. Este sistema favorece la priorización, pues tenemos un sistema de etiquetas para ello, y promueve la comunicación sobre los avances en el proyecto.

La metodología ágil se implementa mediante iteraciones de diferentes duraciones, entre M1 y M2 tres semanas, y entre M2 y M3 un mes y medio. En este tiempo se ha realizado el desarrollo de todos los componentes del proyecto, utilizando como principales vías de comunicación entre el equipo Discord y WhatsApp. Además, se ha realizado una revisión continua de los tableros Kanban del equipo para llevar una organización clara y estructurada, repartiendo tareas por hacer entre los integrantes del equipo para evitar la acumulación de tareas.

La estrategia de comunicación se ha estructurado en **tres niveles**:
  1. Comunicación rápida vía WhatsApp.
  2. Reuniones para detalles técnicos vía Discord o en persona.
  3. Documentación formal en la wiki del repositorio para decisiones arquitectónicas permanentes.
Esta estrategia nos ha permitido mantener una comunicación fluida, sin pérdidas de información entre miembros del equipo.

Para mantener un **flujo de trabajo ordenado**, se siguen políticas claras como la asignación de cada tarea a un responsable específico, etiquetándola según su complejidad, prioridad e impacto. Se usa una estructura de ramas de código basada en EGC Flow, con una rama `main` que representa la rama principal del proyecto, una rama `trunk` que representa la versión de preproducción del proyecto, y ramas `feature_*` donde se desarrollan las distintas tareas del proyecto. En cuanto a los commmits, estos siguen una política de Conventional Commits donde, por lo general, `feat` se utiliza para nuevas funcionalidades, `fix` para correcciones o `refactor` para refactorizar el código. Esta política se encuentra más detallada en su correspondiente apartado. 

En cuanto a las herramientas utilizadas para el desarrollo se hace uso de:

* **GitHub Actions**: para la configuración de pipelines CI/CD que se ejecutan automáticamente en cada push según las condiciones establecidas, incluyendo los siguientes workflows:

  **Workflows de validación:**
  - `CI_lint.yml`: Verificación con linters
  - `CI_pytest.yml`: Ejecución de tests unitarios y de integración
  
  **Workflows de construcción:**
  - `CD_dockerhub.yml`: Construcción de la imagen de Docker
  
  **Workflows de despliegue:**
  - `CD_render.yml`: Despliegue automático en producción (Render)
  - `CD_preproduction.yml`: Despliegue en preproducción (Render)
  
  **Workflows de calidad:**
  - `CI_codacy.yml`: Análisis del código con Codacy para métricas de calidad
  
  **Workflows administrativos:**
  - `CD_release.yml`: Creación automática de releases y tags versionados
  - `CI_ansible.yml`: Configuración y aprovisionamiento de entornos Vagrant

* **Codacy**: para analizar estáticamente el código, garantizando estándares de calidad.
* **Render**: para el despliegue de la aplicación en producción y preproducción a través de la imagen de **Docker**.
* **Docker**: que encapsula la aplicación en contenedores, garantizando la consistencia de la aplicación.

El desarrollo se realiza en **Visual Studio Code**, con extensiones para Python, análisis de código con **Flake8** y gestión de contenedores **Docker**. El sistema operativo base es **Ubuntu 22.04 o superior** para la compatibilidad con el proyecto. Como base de datos utilizamos **MariaDB** por su fácil integración con **Flask**, el framework que estructura la aplicación. Otras herramientas claves son **Selenium** (para pruebas de interfaz), **Docker** y **Vagrant** para entornos consistentes. El frontend utiliza Jinja2 para templates, complementado con JavaScript para interacciones dinámicas.

La calidad de las implementaciones se verifica mediante pruebas unitarias, de integración, de interfaz (con Selenium) o de carga con Locust. Los unitarios y de interfaz se ejecutan en cada integración en las ramas `feature_*`y `trunk`, asegurando que la integración sea fiable. Actualmente, mantenemos una cobertura del 83% según Codacy

Entre los principales desafíos técnicos superados destacan:
  1. La integración de new datatype tras la separación de los equipos.
  2. El uso de la imagen de Docker para la realización del despliegue.
  3. La configuración de la base de datos desplegada.
  4. La implementación de la recomendación de datasets sin la WIs new datatype, necesitando adaptación posterior.
Para la resolución de estas y otras incidencias técnicas, se han mantenido comunicaciones con la tutora del proyecto, realizando también consultas al resto del profesorado de la asignatura.

Por último, para la configuración del entorno de desarrollo se debe clonar el repositorio oficial desde GitHub y seguir las instrucciones detalladas en la documentación de instalación, configurando las dependencias y servicios requeridos. El proyecto ha demostrado la efectividad de combinar metodologías ágiles con distintas tecnologías útiles para el desarrollo del proyecto.

[Índice](#índice)

# 4. Descripción del sistema

## 4.1 Metodología
El proyecto está desarrollado siguiendo una metodología ágil que favorece la colaboración continua y la entrega progresiva de las distintas funcionalidades pedidas. Esto asegura la consecución de los objetivos establecidos para cada uno de los hitos del proyecto, manteniéndonos alineados con la calidad y las necesidades del usuario. El trabajo se ha organizado en iteraciones estructuradas en Milestones (M0, M1, M2 y M3). En cada uno de ellos se ha pretendido alcanzar las metas establecidas en la asignatura. Las funcionalidades están divididas, por tanto, en tareas manejables llamadas Work Items (WIs). Cada una de ellas se ha asignado a un miembro del equipo.

Para el manejo y seguimiento de estas tareas se han utilizado dos herramientas Kanban, Jira y GitHub Project. Esta decisión de utilizar ambas herramientas está basada en facilitar la visualización de las tareas por parte del profesor o profesora a la hora de corregir el proyecto y de los compañeros en la realización de los seguimientos, pues aunque el equipo planteó en un principio utilizar únicamente Jira, consideramos que GitHub Project es de más fácil seguimiento para todos los interesados. Estos tableros están organizados en tres columnas `TODO`, `IN PROGRESS`, `DONE` Y `REJECTED`. Dentro de estos tableros se utilizan distintas etiquetas que nos permiten clasificar las issues según su tipo y asignarles una prioridad. Las etiquetas de las que ha hecho uso el equipo son:

**Clasificación de WIs**
  * **WIs_fáciles**: Para indicar que la tarea pertenece a una WIs clasificada con dificultad fácil en la asignatura.
  * **WIs_medias**: Para indicar que la tarea pertenece a una WIs clasificada con dificultad media en la asignatura.
  * **WIs_difíciles**: Para indicar que la tarea pertenece a una WIs clasificada con dificultad difícil en la asignatura.
  * **Mandatory**: Para indicar que la tarea pertenece a una WIs clasificada como obligatoria en la asignatura.

**Prioridad** 
  * **low**: Para tareas de prioridad baja.
  * **medium**: Para tareas de prioridad media.
  * **high**: Para tareas de prioridad alta.

**Clasificación por finalidad**
  * **test**: Para tareas de testing.
  * **CI/CD**: Para tareas de implementación de CI o CD.
  * **docs**: Para tareas de documentación.
  * **Incidencia**: Para tareas que son incidencias detectadas.
  * **EXTRA**: Para tareas extra, no pedidas explícitamente para las entregas.
  * **enhancement**: Para tareas que suponen una nueva funcionalidad añadida.
  * **bug**: Para tareas que consistan en solucionar errores encontrados.

Este sistema nos ha permitido realizar una clasificación y priorización de las tareas de forma organizada, facilitando la realización de las tareas necesarias lo antes posible, evitando bloqueos de tareas en el proyecto.

[Índice](#índice) / [Descripción del sistema](#4-descripción-del-sistema)

## 4.2 Políticas del equipo 

### 4.2.1 Política de Issues
Para la gestión de las issues en el proyecto, se ha creado un formulario que genera las issus automáticamente en Jira y en GitHub Project a la vez. El formulario se encuentra disponible en el siguiente [enlace](https://docs.google.com/forms/d/e/1FAIpQLScwQkqQGxynOu-uB2ipcGayPQxH8K4aOa9jgo-Pb96t1WEEUg/viewform). Este formulario tiene distintos tipos de solicitudes, en función de la característica principal de las issue que se quiere crear, las categorías de solicitud son:  
* **Incidencia técnica**: Para incidencias detectadas durante el uso del producto.
* **Solicitud de cambio**: Para peticiones de cambio en el proyecto. Esto está pensado para los clientes que usen el producto.
* **Consulta general**: Para consultar preguntas frecuentes al equipo en cuanto al sistema desplegado. Pensado para usuarios futuros.
* **Issue interna**: Para issues que el equipo quiera crear internamente que no sean necesariamente errores en la aplicación.

A continuación, se va a explicar como funciona cada uno de estos apartados del formulario:

#### Incidencia técnica
Al seleccionar esta opción en el formulario, se plantean las siguientes cuestiones:
  * **Resumen**: Para especificar un resumen de la incidencia detectada. Este será el título de la issue que se creará en los tableros kanban del equipo.
  * **¿Cómo reproducir la incidencia?**: Para describir con detalle cómo reproducir en la aplicación la incidencia que se ha detectado. Esto formará parte de la descripción de la issue.
  * **¿Qué esperabas obtener? ¿Qué obtuviste?**: Para describir lo que se esperaba obtener al reproducir los pasos indicados anteriormente y lo que realmente ocurrió al reproducirlos. Esto formará parte de la descripción de la issue.
  * **¿Qué versión de nuestro producto usabas y que sistema operativo tienes?**: Para saber si es un problema de versiones del producto o sistema.
  * **Información adicional**: Para información adicional que se quiera aportar en referencia a la incidencia detectada. Esto formará parte de la descripción de la issue.

#### Solicitud de cambio
Al seleccionar esta opción en el formulario, se plantean las siguientes cuestiones:
  * **Resumen**: Para especificar un resumen de la incidencia detectada. Este será el título de la issue que se creará en los tableros kanban del equipo.
  * **Explique el motivo del cambio**: Para describir la razón por la que se quiere realizar el cambio que se va a describir a continuación. Esto formará parte de la descripción de la issue.
  * **Detalle qué cambio deseas proponer**: Para detallar el cambio que se quiere pedir como implementación en la aplicación. Esto formará parte de la descripción.

#### Issue interna
Al seleccionar esta opción, se plantearán las siguientes cuestiones:
  * **Resumen**: Para especificar un resumen de la incidencia detectada. Este será el título de la issue que se creará en los tableros kanban del equipo.
  * **¿Con qué elementos, componentes o documentos está relacionado?**: Para saber con qué módulo de la aplicación está relacionada. Esto formará parte de la descripción de la issue
  * **Trabajo a realizar**: Para describir qué se deberá realizar para la completitud de la tarea. Esto formará parte de la descripción de la issue.

#### Consulta general
Al seleccionar esta opción en el formulario, se plantean las siguientes cuestiones:
  * **No puedo acceder a la aplicación**: Al acceder se le proporcionará una respuesta predeterminada que es "Probablemente sea por un mantenimiento de rutina, intenta ingresar en 30 minutos".
  * **Tengo problemas con la descarga de datasets**: Al acceder a esta opción se le proporciona una respuesta predeterminada que es "El dataset puede estar deshabilitado temporalmente, intenta descargar otro similar".

Para las opciones `Incidencia técnica`, `Solicitud de cambio` e `Issue interna`, se generará una issue automáticamente en ambos tableros al enviar el formulario. Esta, en caso de ser una solicitud de cambio o una incidencia que provenga de alguien externo al equipo de mantenimiento del proyecto, se valorará su realización o no, pudiendo negar su implementación (pasándola a la columna `REJECTED` de los tableros). Luego, se priorizará mediante etiquetas y se asignará a un miembro del equipo lo antes posible para su implementación.

[Índice](#índice) / [Políticas del equipo](#42-políticas-del-equipo)

### 4.2.2 Política de ramas
El repositorio sigue la estructura de ramas EGC Flow para el desarrollo del proyecto.

#### Ramas principales
En el proyecto existen dos ramas principales:
* **`main`**: Que es la rama por defecto del proyecto, aquella que representa la versión activa de la aplicación. Con ella se hacen las releases y el despliegue continuo de producción.
* **`trunk`**: Representa la rama para la integración continua del proyecto. A partir de ella se despliega la versión de preproducción de la aplicación para realizar las comprobaciones previas al merge en main.

#### Ramas de funcionalidad
Las ramas de funcionalidad se crean para realizar tareas específicas. Estas siguen la siguiente nomenclatura: 
  * **`feature_<tarea a implementar>`**: se pueden utilizar tantas `_` como sean necesarias, siempre y cuando no se generen nombres ilegibles, con esto se pretende dar a entender qué se está realizando en la rama correspondiente.

Es importante que las ramas empiecen por `feature_` para la ejecución de determinados workflows.

Cabe destacar que en el proyecto existe una rama llamada `upstream-history` para la actualización del proyecto con los cambios del proyecto original, es decir, del proyecto del que se ha realizado este fork.

[Índice](#índice) / [Políticas del equipo](#42-políticas-del-equipo)

### 4.2.3 Política de commits

#### Estructura de los commits
Los commits deben seguir la siguiente estructura:

`<tipo>: <descripción de lo que se añade>`

Después del tipo de commit, de forma opcional, se puede incluir entre paréntesis el módulo o componente al que afecta el cambio de la siguiente forma:

`<tipo>(<módulo>): <descripción de lo que se añade>`

#### Tipos de commits

* **feat**: Para añadir nuevas funcionalidades.
* **fix**: Para la corrección de errores.
* **chore**: Para mantenimiento de despliegue.
* **refactor**: Para cambios en el código que no alteran ninguna funcionalidad.
* **docs**: Para documentación del proyecto.
* **test**: Para añadir tests.
* **style**: Para formateo de código o mejoras de legibilidad.

[Índice](#índice) / [Políticas del equipo](#42-políticas-del-equipo)

## 4.3 Relación con los subsistemas

El proyecto Cerveza Hub 1 interactúa con determinados subsistemas que complementan sus funcionalidades. Aquellos subsistemas que se incluyen son:

* **GitHub Actions**: Para la automatización de los despliegues, pruebas, release e integración continua (CI/CD). Los workflows configurados en GitHub Actions nos permiten pasar cada cambio en el código por distintos validadores antes de su integración en la rama principal del proyecto.
* **Codacy** Esta herramienta realiza el análisis estático del código para asegurar que se cumplen los estándares de calidad. Ayuda a identificar errores potenciales y mejorar la legibilidad del código junto con su mantenibilidad.
* **Fakenodo API**: Proporciona una simulación de Zenodo para facilitar la experimentación con la aplicación sin hacer uso del servicio real. Este está implementado de forma interna en el proyecto.
* **Render**: Es la herramienta que hemos utilizado para el despliegue de la aplicación en sus fases de producción y pre producción.
* **Docker**: Para la construcción de las imágenes a partir de las cuales se ha desplegado la aplicación.
* **Google Forms y Zapier**: Para la automatización de la creación de issues en ambos tableros (Jira y GitHub Project).

Además, aunque el equipo ha utilizado la instalación manual para el desarrollo del proyecto, se han configurado la instalación con **Docker** y con **Vagrant**.

[Índice](#índice)

## 4.4 Cambios realizados

* **WI 101 Comentarios en datasets**: Esta funcionalidad permite a los usuarios comentar en los datasets subidos a la aplicación. Además, el dueño del dataset podrá hacer de moderador de los comentarios de sus propios datasets, eliminando los comentarios que deseen. Como aspecto añadido a esta funcionalidad, se permite contestar a los comentarios ya publicados. De esta manera, se permite a los usuarios realizar preguntas, obtener información sobre el dataset o sugerir mejoras para el mismo.

* **WI 69 Ver perfil de usuario**: Esta funcionalidad permite entrar en el perfil de usuario de los usuarios registrados, pudiendo de esta manera ver sus datos de perfil, donde se incluyen el nombre, apellido, afiliación, email, y el listado de datasets subidos. Además, está disponible la paginación de los datasets subidos, haciendo más sencillo explorar todos los datasets que ha subido el usuario en caso de ser grandes cantidades. Al entrar en un dataset, el usuario puede entrar en el perfil de la persona que ha subido el dataset.

* **WI 83 Buscador avanzado de datasets**: Esta funcionalidad nos permite buscar datasets aplicando distintos filtros combinables entre sí. Algunos de los filtros que se han implementado han sido: por nombre, por autor, por etiquetas, por fechas, etc. Esto permite al usuario hacer una búsqueda rápida entre la una gran cantidad de datasets, pues nos permite combinar detalles específicos que, si tienes conocimientos de ellos, te permiten acelerar la búsqueda, ahorrando una gran cantidad de tiempo.

* **WI 100 Ranking de datasets**: Esta funcionalidad permite a cualquier usuario de la aplicación ver el ranking de los datasets más vistos o descargados de la aplicación, descubriendo de esta manera cuáles son los datasets más populares de la aplicación. Esta sección es accesible desde la barra lateral de la aplicación. En ella se puede ver el ranking de los datasets que están enlazados para que al pulsar en ellos se pueda ver toda su información.

* **WI 89 Doble factor de autenticación (2FA)**: Esta funcionalidad permite a los usuarios activar en sus cuentas el doble factor de autenticación, de forma que al iniciar sesión tras activarlo, además de la contraseña, se le pedirá un código número de 6 dígitos que le permitirá iniciar sesión. Esto es configurable desde el perfil del usuario, siendo necesario instalar alguna aplicación de gestión de este tipo de sistemas como Google Authenticator o Microsoft Authenticator. Esto aumenta la seguridad de las cuentas que lo tienen activado.

* **WI 98 Recomendación automática de datasets**: Esta funcionalidad ofrece sugerencias a los usuarios sobre datasets relacionados con el dataset que está visualizando en el momento, de forma que puede descubrir nuevos datasets que le puedan parecer interesantes. Esto está implementado de forma que, al entrar en un dataset, vemos en la parte inferior los datasets más parecidos, marcando el porcentaje de similitud, al dataset que se está visualizando, pudiendo ver esta característica de forma general, por autor, por etiquetas (tags) y por afiliación.

* **Fakenodo**: Esta funcionalidad proporciona una alternativa al servicio de Zenodo en forma de API integrada dentro de la propia aplicación. Esta implementada de forma que permite sincronizar los datasets que se suben a la aplicación, asignándoles un DOI y un record (este último en memoria, se pierde al entrar la aplicación en suspensión). Esta solo puede ser utilizada por usuarios con sesión iniciada, y tiene su propia interfaz dentro de la aplicación. Dentro del record que se crea, se puede acceder a la vista del dataset, descargar el dataset y ver el formato JSON del record, entre otras opciones.

* **New datatype**: Esta funcionalidad adapta la aplicación a un tipo de datos en específico, a un formato, que en nuestro caso es CSVs de cerveza. Esta comprueba las columnas que contiene el CSV filtrando el tipo de valor que se introduce en algunas de ellas para confirmar el tipo. Para poder subir el dataset, se tendrá que cumplir el formato de columnas implementados implementado, y la extensión deberá ser exclusivamente `.csv`. Para la subida de los datasets se tendrá que proporcionar, además, el título que se le desea dar, una descripción con un mínimo de 4 caracteres, el tipo de publicación, las etiquetas (separadas por comas si son varias), y se podrán añadir más autores a parte del que sube el dataset.

[Índice](#índice)

## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 
### Ejemplo de cambio: botón de “me gusta” en los metadatos de los datasets

Para ilustrar el proceso completo de desarrollo, se describe a continuación un ejemplo de cambio: la propuesta de añadir un botón de “me gusta” en los metadatos de los datasets, con el objetivo de permitir observar las valoraciones de los datasets por parte de los usuarios.

#### Propuesta y creación de la issue

El cambio podría ser propuesto mediante una **solicitud de cambio** a través del formulario de issues. En el formulario se describiría el motivo del cambio, por ejemplo, mejorar la visibilidad y valoración de los datasets más relevantes, y se detallaría la funcionalidad deseada a un nivel conceptual. Al enviarse el formulario, se generaría automáticamente una issue en Jira y en GitHub Project, ubicada inicialmente en la columna TODO.

#### Evaluación y priorización

Una vez creada la issue, el equipo evaluaría su viabilidad, impacto y alineación con los objetivos del proyecto y del milestone en curso. Al tratarse de una mejora funcional, se clasificaría como **enhancement**, se le asignaría una prioridad adecuada y se determinaría su dificultad. Si el cambio se considera adecuado para el estado actual del proyecto, la issue se mantendría activa; en caso contrario, podría ser rechazada y movida a la columna REJECTED, dejando constancia de la decisión.

#### Planificación e implementación

Tras la priorización, la issue se asignaría a un miembro del equipo y se movería a la columna IN PROGRESS. Se crearía una rama de funcionalidad específica siguiendo la nomenclatura establecida. Durante esta fase, el desarrollo se realizaría de manera incremental, con commits claros y trazables que reflejen el avance del trabajo.

A lo largo de la implementación, el equipo se apoyaría en las herramientas de integración continua para validar que el cambio no introduce regresiones ni problemas de calidad. Aunque los detalles técnicos no se abordan en este apartado, es importante destacar que el proceso está diseñado para detectar errores de forma temprana y asegurar que el sistema sigue siendo estable.

#### Integración y despliegue

Una vez completada la funcionalidad y superadas las validaciones necesarias, el cambio se integraría en la rama de integración continua (*trunk*). Desde este entorno de preproducción, se realizarían las comprobaciones finales antes de su promoción a producción. Finalmente, el cambio se integraría en la rama *main*, desencadenando el despliegue automático en producción a través de los workflows configurados.

La issue asociada se movería a la columna DONE, cerrando el ciclo de vida del cambio y dejando un registro completo del proceso seguido, desde la propuesta inicial hasta su disponibilidad para los usuarios finales.

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega