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
5. [Visión global del proceso de desarrollo](#5-visión-global-del-proceso-de-desarrollo)
   - 5.1 [Solicitud del cambio](#51-solicitud-del-cambio)
   - 5.2 [Flujo de trabajo](#52-flujo-de-trabajo)
   - 5.3 [Implementación del cambio](#53-implementación-del-cambio)
   - 5.4 [Ejemplo aplicado](#54-ejemplo-aplicado)
6. [Entorno de desarrollo](#6-entorno-de-desarrollo)
   - 6.1 [Entorno de desarrollo usando flask](#61-entorno-de-desarrollo-usando-flask)
   - 6.2 [Entornos de desarrollo alternativos](#62-entornos-de-desarrollo-alternativos)
7. [Conclusiones y trabajo futuro](#7-conclusiones-y-trabajo-futuro)

---

# 1. Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item | Dificultad
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |  ------------- | 
[Aguilar Morcillo, Marta](https://github.com/MartaAguilarMorcillo)| 50 | 18 | 1090 | 21 | 8 | Añadir comentarios en datasets (WIs 101) | Low |
[Amo Sánchez, Ángel](https://github.com/AngelAmoSanchez) | 50 | 30 | 2266 | 73 | 6 | Habilitar Doble Factor de Autenticación (2FA) | High |
[Chávez Malavé, Luis Emmanuel](https://github.com/luisemmanuelchavezm) | 50 | 35 | 3002 | 40 | 8 | Buscador avanzado de datasets (WIs 83) y New datatype | Medium y Mandatory, repectivamente |
[Fernández Chica, Cristina](https://github.com/Cristinafernandezchica) | 50 | 30 | 2944 | 60 | 8 | Ver perfil de usuario (WIs 69) y Fakenodo | Low y Mandatory, repectivamente |
[Gutiérrez González, Candela Jazmín](https://github.com/candeegtz) | 50 | 20 | 1550 | 12 | 11 | Recomendación de datasets similares | High |
[Miranda Balastegui, Iván](https://github.com/Ivanmbus) | 50 | 61 | 1438 | 9 | 7 | Hacer un ranking de datasets por visualizaciones y descargas | Medium|
**TOTAL** | 300 | 194 | 12290 | 215 | 48 | Descripción breve | H/M/L |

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

# 5. Visión global del proceso de desarrollo

La gestión del cambio en el proyecto **cerveza-hub-1** se trata de un procedimiento estructurado que asegura que cualquier modificación de la línea base del software —ya sea la incorporación de un *work item* o la corrección de una incidencia— se evalúe, se clasifique con una prioridad, se implemente y se despliegue de manera controlada. El objetivo es garantizar que cada cambio que aporte valor al sistema no afecte a la estabilidad ni a la calidad del producto final.

## 5.1 Solicitud del cambio
Una solicitud de cambio es el punto de partida del proceso. Para poder crear una petición se debe acceder al formulario disponible, el cual permite solicitar distintos tipos de *issues*:

- **Incidencia técnica**: cuando al usar el sistema cerveza-hub-1 se experimenta algún tipo de anomalía o error.  
- **Solicitud de cambio**: cuando existe alguna desconformidad con la versión actual o se requiere una nueva funcionalidad.  
- **Consulta general**: para obtener respuestas a preguntas comunes sobre el sistema.  
- **Issue interna**: para la creación de *issues* internas del equipo de trabajo.  

Cada tipo de solicitud debe completarse con la información correspondiente:

- **Incidencia técnica**:  
  - Resumen: frase breve que describa la anomalía.  
  - ¿Cómo reproducir la incidencia?: pasos concretos para replicar el error.  
  - ¿Qué esperabas obtener? ¿Qué obtuviste?: comparación entre resultado esperado y obtenido.  
  - Versión del producto y sistema operativo utilizado.  
  - Información adicional relevante.  

- **Solicitud de cambio**:  
  - Resumen: descripción breve del cambio solicitado.  
  - Motivo del cambio: justificación de la necesidad.  
  - Detalle del cambio: explicación técnica o funcional de lo que se desea implementar.  

- **Issue interna**:  
  - Resumen: frase breve que describa la issue.  
  - Relación: elementos, componentes o documentos afectados.  
  - Trabajo a realizar: descripción detallada de las tareas necesarias.  

Una vez completada, la solicitud se crea automáticamente en los tableros Kanban de **GitHub Project** y **Jira**, quedando registrada para su gestión. Tras esta creación, se procede a aplicar el flujo de trabajo definido.

---

## 5.2 Flujo de trabajo
El flujo de trabajo establece los pasos que sigue cada solicitud de cambio:

1. **Recepción de la petición**: el cambio se registra formalmente en los tableros.  
2. **Toma de decisión**:  
   - **Aprobado**: se prepara y programa un paquete de trabajo, indicando su grado de prioridad y añadiendo las etiquetas correspondientes.  
   - **Rechazado**: se documenta la razón y se cierra la issue.  
3. **Análisis de impacto**: se evalúa la prioridad y se añaden las etiquetas correspondientes que reflejan la actividad: *WIs fácil, difícil, media, docs, test, incidencia…*.  
4. **Asignación de la tarea**: se asigna un responsable para su ejecución.  
5. **Implementación del cambio**: el miembro del equipo responsable del cambio inicia la fase de desarrollo.  
6. **Validación y despliegue**: el cambio pasa por pruebas y se despliega en entornos de preproducción y producción.  

Este flujo asegura que cada modificación esté controlada y trazada desde su origen hasta su despliegue final.

---

## 5.3 Implementación del cambio
La implementación de un cambio sigue un proceso técnico definido:

1. **Creación de rama**: se genera una rama a partir de `trunk` siguiendo la nomenclatura `feature_nombre-del-cambio`.  
2. **Desarrollo**: se implementa el cambio en la nueva rama, realizando commits con la convención *Conventional Commits* (ejemplo: `feat(dataset): añadir exportación CSV`).  
3. **Ejecución de pruebas**: se lanzan los tests unitarios, de integración y de interfaz.  
   - Si algún test falla, se analiza el impacto del error y se decide si adaptar la prueba a la nueva implementación o corregir la implementación.  
4. **Comprobación del funcionamiento correcto**: se valida que la nueva funcionalidad cumple con lo solicitado.  
5. **Push y CI/CD**: se sube la rama al repositorio y se ejecutan los pipelines de **GitHub Actions**.  
   - Si el pipeline falla, se corrigen los errores hasta que la validación sea satisfactoria.  
6. **Merge en trunk**: una vez validado, se integra la rama en `trunk` para pruebas en preproducción.  
7. **Despliegue en producción**: tras superar las validaciones, se hace merge en `main` y Render despliega la nueva versión.  
8. **Creación de issue para pruebas adicionales**: una vez desplegado el cambio, el encargado del cambio creará una issue destinada a la creación o ampliación de pruebas relacionadas con la nueva funcionalidad.  
   - Esta issue se clasifica con la etiqueta *test* y se asigna al mismo miembro a cargo del cambio.  
   - Su objetivo es garantizar que el cambio quede cubierto por pruebas unitarias, de integración y de interfaz, evitando que futuros desarrollos rompan la funcionalidad añadida.  
   - En caso de que se detecten incidencias derivadas del cambio, se crean issues adicionales vinculadas a la principal, cerrando el ciclo de retroalimentación entre desarrollo y calidad.  
   - El proceso de creación de pruebas seguirá el mismo flujo de trabajo de implementación del cambio.  

Este proceso asegura que cada cambio esté probado, validado y documentado antes de llegar a los usuarios finales, y que las pruebas evolucionen junto con el sistema para mantener la calidad a largo plazo.

---

## 5.4 Ejemplo aplicado
El cambio propuesto consiste en **modificar la lógica del sistema que actualmente muestra los datasets más descargados, para que muestre en primer lugar los menos descargados**. Este ejemplo permite ilustrar cómo se aplica el procedimiento de gestión del cambio de principio a fin.

#### 1. Solicitud del cambio
- **Tipo de issue**: Solicitud de cambio.  
- **Resumen**: “Modificar el ranking de datasets para mostrar los menos descargados”.  
- **Motivo del cambio**: Se busca dar visibilidad a datasets poco utilizados, fomentando su exploración por parte de los usuarios.  
- **Detalle del cambio**: Ajustar la consulta en la base de datos para ordenar los resultados en orden ascendente por número de descargas.  

La solicitud se crea en el formulario y se registra automáticamente en los tableros de **GitHub Project** y **Jira**.

#### 2. Flujo de trabajo
1. **Recepción de la petición**: la issue queda registrada en los tableros.  
2. **Decisión**: el cambio se aprueba.  
3. **Análisis de impacto**: se evalúa que el cambio afecta al módulo de datasets y se le asigna la prioridad *Medium* y se añade la etiqueta *solicitud de cambio*.  
4. **Asignación de la tarea**: se asigna a un desarrollador del equipo.  
5. **Implementación del cambio**: se inicia el desarrollo en una rama específica.  
6. **Validación y despliegue**: el cambio pasa por pruebas unitarias, de integración y de interfaz, y se despliega primero en preproducción y luego en producción.  

#### 3. Implementación técnica
1. **Creación de rama**: `feature_ranking_datasets_least_downloaded`.  
2. **Desarrollo**:  
   - Modificación de la consulta en el backend.  
   - Actualización de la plantilla (frontend) para reflejar el nuevo orden en la interfaz.  
   - Commit inicial:  
     ```text
     feat(ranking): cambiar lógica para mostrar datasets menos descargados
     ```  
3. **Ejecución de pruebas**:  
   - Pruebas unitarias para verificar que la consulta devuelve resultados en orden ascendente.  
   - Pruebas de integración para comprobar que el endpoint `/ranking` responde correctamente.  
   - Pruebas de interfaz con Selenium para validar que la vista muestra los datasets menos descargados.  
   - En caso de fallo, se corrige la implementación o se ajustan las pruebas.  
4. **Push y CI/CD**: se sube la rama y se ejecutan los pipelines de GitHub Actions (`lint`, `pytest`, `Codacy`).  
5. **Merge en trunk**: tras superar las validaciones, se integra en `trunk` y se despliega en Render (preproducción).  
6. **Despliegue en producción**: merge en `main` y despliegue automático en Render.  
7. **Creación de issue para pruebas adicionales**: se genera una issue con etiqueta *test* para ampliar la cobertura de pruebas, asegurando que futuros cambios no alteren la lógica del ranking.  

### 5. Resultado
El sistema ahora muestra en primer lugar los datasets menos descargados, cumpliendo con la solicitud de cambio. La funcionalidad queda documentada en la wiki y cubierta por nuevas pruebas, garantizando su estabilidad

---

# 6. Entorno de desarrollo 
 
A continuación se detalla el entorno de desarrollo utilizado durante el proyecto y los entornos de desarrollo alternativos.

## 6.1 Entorno de desarrollo usando flask

Los pasos para la instalación del repositorio son los siguientes:


### Actualizar el sistema

```bash
sudo apt update -y
sudo apt upgrade -y
```

### Clonar el repositorio

Clonar el repositorio usando ssh:

```bash
git clone git@github.com:cerveza-hub-1/cerveza-hub-1.git
cd cerveza-hub-1
```


### Instalar MariaDB

Si ya tienes instalada MariaDB puedes omitir este paso. MariaDB se necesita como base de datos relacional para la aplicación.

#### Instalar paquete oficial

MariaDB está disponible en los repositorios oficiales de Ubuntu:

```bash
sudo apt install mariadb-server -y
```

#### Iniciar el servicio de MariaDB

```bash
sudo systemctl start mariadb
```

#### Configurar MariaDB

Se recomienda ejecutar el script de seguridad inicial:

```bash
sudo mysql_secure_installation
```

Valores recomendados durante la configuración:

* **Enter current password for root (enter for none):** (enter)
* **Switch to unix_socket authentication [Y/n]:** `y`
* **Change the root password? [Y/n]:** `y`

  * New password: `uvlhubdb_root_password`
  * Re-enter new password: `uvlhubdb_root_password`
* **Remove anonymous users? [Y/n]:** `y`
* **Disallow root login remotely? [Y/n]:** `y`
* **Remove test database and access to it? [Y/n]:** `y`
* **Reload privilege tables now? [Y/n]:** `y`

#### Configurar bases de datos y usuarios

Accede a la consola de MariaDB:

```bash
sudo mysql -u root -p
```

Introduce `uvlhubdb_root_password` como contraseña de root y ejecuta:

```sql
CREATE DATABASE uvlhubdb;
CREATE DATABASE uvlhubdb_test;
CREATE USER 'uvlhubdb_user'@'localhost' IDENTIFIED BY 'uvlhubdb_password';
GRANT ALL PRIVILEGES ON uvlhubdb.* TO 'uvlhubdb_user'@'localhost';
GRANT ALL PRIVILEGES ON uvlhubdb_test.* TO 'uvlhubdb_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Configurar entorno de la aplicación

#### Variables de entorno

Crea un archivo `.env` en la ruta del proyecto que contenga la siguiente información

```bash
FLASK_APP_NAME="UVLHUB.IO(dev)"
FLASK_ENV=development
DOMAIN=localhost:5000
MARIADB_HOSTNAME=localhost
MARIADB_PORT=3306
MARIADB_DATABASE=uvlhubdb
MARIADB_TEST_DATABASE=uvlhubdb_test
MARIADB_USER=uvlhubdb_user
MARIADB_PASSWORD=uvlhubdb_password
MARIADB_ROOT_PASSWORD=uvlhubdb_root_password
WORKING_DIR=""
FERNET_KEY="lhvpygor43DhenxDWQkWfcWRUcuicXIBUQytyqDmZKY="
FAKENODO_URL="http://localhost:5000/fakenodo/api/records"
PYTHONPATH=.
```

#### Ignorar módulo de webhook

El módulo webhook solo se utiliza en despliegues Docker de preproducción. Para evitar problemas:

```bash
echo "webhook" > .moduleignore
```

### Instalar dependencias

#### Crear y activar entorno virtual

```bash
sudo apt install python3.12-venv
python3.12 -m venv venv
source venv/bin/activate
```

#### Instalar dependencias de Python

Actualizar pip y luego instalar dependencias:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```
### Script de post-instalación para descargar recursos de PLN y tests

El primer script es necesario para la ejecución de la aplicación ya que descarga los corpus necesarios de NTLK usados en la aplicación.  
El segundo script es necesario para el correcto funcionamiento de los tests de Profile, si se quisieran ejecutar en local. 

```bash
python scripts/download_nlp_resources.py
sudo apt-get install -y libzbar0 libzbar-dev
```

#### Instalar dependencias en modo editable (Rosemary)

Rosemary es una herramienta CLI de desarrollo. Para instalarla en modo editable:

```bash
pip install -e ./
```

Verifica la instalación ejecutando:

```bash
rosemary
```

### Ejecutar la aplicación

#### Aplicar migraciones

```bash
flask db upgrade
```

#### Población de base de datos

Para generar datos de prueba:

```bash
rosemary db:seed
```

#### Ejecutar servidor de desarrollo Flask

Por defecto, la aplicación se ejecuta en el puerto 5000:

```bash
flask run --host=0.0.0.0 --reload --debug
```

Sí has seguido los pasos podrás ver tu aplicación desplegada en: http://localhost:5000 

#### Referencias de instalación

Este manual de instalación se ha seguido según las directrices originales de instalación proporcionadas por la [guía de instalación de uvlhub](https://docs.uvlhub.io/installation/manual_installation) con respectivos cambios para el correcto funcionamiento de cerveza-hub-1.


## 6.2 Entornos de desarrollo alternativos

Por otro lado, tambien se puede trabajar en el desarrollo del proyecto a través del despliegue de contenedores docker siguiendo las directrices indicadas en [Configuración docker en local](Configuración-de-contenedores-docker-para-ejecución-en-local)

Además, se ofrece la posibilidad de trabajar en el desarrollo del proyecto a través de Vagrant, siguiendo las indicaciones en [Configuración de Vagrant](Configuración-de-máquina-virtual-Vagrant-para-ejecución-en-local)


# 7. Conclusiones y trabajo futuro

En este proyecto, hemos aprendido que es importante no solo lo que se hace, si no cómo se hace, el proceso que se sigue hasta tener una funcionalidad completamente integrada para una nueva versión de la aplicación. Hemos comprendido la importancia de seguir un proceso para la implementación de cambios en el proyecto.

Una de las lecciones más importantes ha sido la comunicación continua entre los miembros del equipo. Sin una comunicación efetiva, el equipo no podría haber llegado al nivel de implementación final, comunicando de la forma más rápida posible las decisiones importantes, como la separación de los equipos. Esto ha enzeñado al equipo la importancia de mantener una organización respecto al proyecto y las comunicaciones que afectan directamente al desarrollo del mismo.

También, la importancia de definir workflows que faciliten el trabajo del equipo con la automatización de múltiples procesos, permitiendo al equipo preocuparse por cuestiones más importantes.

En cuanto a futuras mejoras, a continuación se mencionan algunas de ellas:

* **Cambio de lengua**: Permitir a los usuarios seleccionar el lenguaje en que quieren ver la aplicación, permitiendo la accesibilidad a la aplicación de más personas.
* **Sistema de notificaciones**: Posibilidad de activar notificaciones por email o a través de la propia web para que te notifique de un númeor elevado de visualizaciones o descargas, o cuando comentan en alguno de tus datasets o te responden.
* **Edición de datasets**: Permitir la edición de datasets por si se ha cometido algún fallo en la creación, o para añadir nuevos archivos en un futuro.
* **Dashboard para análisis**: Incluir un dashboard para los usuarios que incluyan las métricas de visualizaciones y descargas de sus datasets, puediendo comprobar cuáles tienen mayor interés.
* **Modificar el README**: Modificar el README.md del proyecto para ponerlo en consonancia con la documentación del proyecto.