# CI del Proyecto

## Introducción general

Este proyecto cuenta con un sistema de **Integración Continua (CI)** basado en **GitHub Actions**, cuyo objetivo es garantizar la calidad, estabilidad y seguridad del código en todas las fases del desarrollo.  
Los distintos workflows se ejecutan automáticamente al hacer *push* a ramas de desarrollo (`feature_*`), a la rama `trunk` o a la rama `main`, permitiendo detectar errores de forma temprana y asegurar que el código cumple los estándares definidos antes de ser integrado.

El pipeline de CI cubre los siguientes aspectos clave:

- Ejecución de **tests automáticos** con Pytest.
- **Análisis de calidad de código** y estilo con Lint.
- **Análisis de cobertura y calidad** con Codacy.
- **Validación de playbooks de Ansible** mediante comprobaciones de sintaxis y linting.

Además, el uso de variables de entorno y secretos permite manejar configuraciones sensibles (como claves o tokens) de forma segura.

---

## Variables y acciones comunes relevantes

Antes de detallar cada CI, es importante entender algunos elementos comunes que aparecen en varios workflows:

### `CODACY_PROJECT_TOKEN`
```yaml
CODACY_PROJECT_TOKEN: ${{ secrets.CODACY_PROJECT_TOKEN }}
```
Esta variable de entorno es **específica de Codacy** y sirve para autenticar el proyecto frente a la plataforma.

Está registrada como un secret a nivel de proyecto en GitHub y permite subir los resultados de cobertura y análisis de calidad de forma segura.
### `FERNET_KEY`
```yaml
FERNET_KEY: ${{ secrets.FERNET_KEY }}
```
Esta variable de entorno es necesaria para el **work item de doble factor de autenticación (2FA).**

Se utiliza para el cifrado/descifrado de información sensible dentro de la aplicación durante la ejecución de los tests y procesos automatizados.
### Instalación de dependencias
```yaml
pip install -r requirements.txt
```
Esta acción es fundamental para descargar **todas las dependencias necesarias del proyecto**, incluyendo librerías específicas requeridas para que funcionen correctamente ciertos módulos y work items, como el **work item de automatic dataset recommendations.**

Sin este paso, los tests y análisis no podrían ejecutarse correctamente.

---

## Descripción específica de cada workflow
### `CI_pytest.yml`
### Descripción general
Este workflow se encarga de ejecutar la **batería de tests automáticos** del proyecto utilizando **Pytest**, asegurando que la lógica de la aplicación funciona correctamente antes de integrar cambios.

### ¿Cuándo se ejecuta?

- En cada push a ramas `feature_*`.
- En push a la rama `trunk`.

### ¿Qué hace?

- Configura un entorno Linux (`ubuntu-24.04`) con **Python 3.12**.
- Levanta un servicio de base de datos **MariaDB** mediante contenedores, simulando un entorno real para tests de integración.
- Define variables de entorno necesarias para:
  - Base de datos de test.
  - Entorno de Flask en modo `testing`.
  - Clave `FERNET_KEY` para el sistema de doble factor (2FA).
- Instala todas las dependencias del proyecto.
- Descarga recursos NLP necesarios (**NLTK** y **spaCy**).
- Ejecuta los tests de **Pytest** sobre los módulos principales del proyecto, excluyendo pruebas no relevantes (como Selenium).

### Objetivo

Garantizar que los cambios introducidos no rompen la funcionalidad existente y que la aplicación funciona correctamente en un entorno controlado.

---

### `CI_lint.yml`

### Descripción general

Este workflow valida la calidad del código y el cumplimiento de estándares de estilo en Python.

### ¿Cuándo se ejecuta?

- En push a ramas `feature_*`.
- En push a `trunk`.
- En push a `main`.

### ¿Qué hace?

- Configura un entorno con **Python 3.12**.
- Instala herramientas de análisis estático:
  - `flake8` para validaciones **PEP8**.
  - `black` para formato de código.
  - `isort` para orden de imports.
- Analiza el código en los módulos principales (`app`, `rosemary`, `core`).

### Objetivo

Asegurar que todo el código mantiene un estilo consistente, legible y alineado con las buenas prácticas, reduciendo errores y facilitando el mantenimiento.

---

### `CI_codacy.yml`

### Descripción general

Este workflow se centra en el análisis de calidad, seguridad y cobertura de código, integrándose con la plataforma **Codacy**.

### ¿Cuándo se ejecuta?

- En push a ramas `feature_*`.
- En push a `trunk`.
- En push a `main`.

### ¿Qué hace?

- Ejecuta el pipeline en varias versiones de Python (**3.11 y 3.12**) para asegurar compatibilidad.
- Levanta un servicio de base de datos (**MySQL**) para los tests.
- Instala las dependencias del proyecto.
- Descarga recursos NLP necesarios.
- Realiza una auditoría de seguridad de dependencias con `pip-audit`.
- Ejecuta los tests con cobertura.
- Genera un informe de cobertura (`coverage.xml`).
- Sube los resultados a Codacy utilizando:
  - `CODACY_PROJECT_TOKEN` para la autenticación.
  - Variables de entorno necesarias para la base de datos y el sistema 2FA (`FERNET_KEY`).

### Objetivo

Medir la cobertura de tests, detectar problemas de calidad y vulnerabilidades de seguridad, y centralizar estos resultados en Codacy para su seguimiento.

---

### `CI_ansible.yml`

### Descripción general

Este workflow valida la sintaxis y calidad de los playbooks de **Ansible** utilizados en el proyecto.

### ¿Cuándo se ejecuta?

- En push a `feature_*`.
- En push a `trunk`.
- En push a `main`.

### ¿Qué hace?

- Instala Ansible y las herramientas necesarias (`ansible-lint`).
- Descarga colecciones requeridas (por ejemplo, `community.mysql`).
- Verifica la sintaxis del playbook principal (`00_main.yml`).
- Ejecuta **Ansible Lint** para detectar malas prácticas o errores comunes.

### Objetivo

Asegurar que la infraestructura definida con Ansible es correcta, consistente y libre de errores antes de ser utilizada en despliegues reales.

---

## Conclusión

El conjunto de workflows de CI proporciona una cobertura completa de calidad, abarcando tests, estilo de código, seguridad, cobertura y validación de infraestructura.  
Gracias a este enfoque, el proyecto mantiene un alto nivel de fiabilidad y facilita el desarrollo colaborativo y la integración continua.

---

# CD del Proyecto

## Introducción general

El proyecto cuenta con un sistema de **Despliegue Continuo (CD)** basado en **GitHub Actions**, diseñado para automatizar de forma controlada y segura la entrega de la aplicación a los distintos entornos de ejecución.

El CD se apoya directamente en los resultados del **pipeline de CI**, de manera que **solo se despliega código que ha superado previamente todos los controles de calidad, seguridad y validación de infraestructura**.
Este enfoque garantiza que cada despliegue corresponde a una versión estable y verificada del proyecto.

El pipeline de CD cubre los siguientes aspectos clave:

* **Despliegue automático a preproducción** tras validaciones de CI en la rama `trunk`.
* **Publicación de imágenes Docker en Docker Hub** para producción.
* **Despliegue automático a producción** en Render desde la rama `main`.
* **Versionado semántico, generación de changelog y creación de releases** en GitHub.

Todo el proceso se gestiona mediante *workflow_run*, lo que permite **encadenar workflows** y asegurar que cada paso solo se ejecuta si los anteriores han finalizado correctamente.

---

## Variables y acciones comunes relevantes

Antes de detallar cada workflow de CD, es importante destacar algunos elementos comunes:

### `FERNET_KEY`

```yaml
FERNET_KEY: ${{ secrets.FERNET_KEY }}
```

Esta variable de entorno es necesaria para el correcto funcionamiento de la aplicación durante el despliegue, ya que permite mantener la coherencia con el sistema de cifrado utilizado en los entornos de ejecución (por ejemplo, el work item de doble factor de autenticación).

### Webhooks de Render

```yaml
deploy_url: ${{ secrets.RENDER_DEPLOY_HOOK_URL }}
deploy_url: ${{ secrets.RENDER_DEPLOY_HOOK_URL_PROD }}
```

Los despliegues a Render se realizan mediante **deploy hooks**, almacenados como secretos en GitHub.
Esto permite lanzar despliegues de forma segura sin exponer credenciales ni tokens sensibles en el repositorio.

### Encadenamiento con `workflow_run`

Todos los workflows de CD se disparan **únicamente tras la finalización satisfactoria de uno o varios workflows de CI**, garantizando que no se despliega código que no haya sido validado previamente.

---

## Descripción específica de cada workflow

### `Preproduction deploy`

### Descripción general

Este workflow gestiona el **despliegue automático del entorno de preproducción**, permitiendo validar el comportamiento de la aplicación en un entorno lo más cercano posible a producción antes de realizar el despliegue final.

### ¿Cuándo se ejecuta?

* Cuando finalizan correctamente los workflows:

  * `Codacy CI`
  * `Python Lint`
  * `Ansible Syntax Check`
* Siempre que el código provenga de la rama `trunk`.

### ¿Qué hace?

* Verifica que todos los workflows previos han concluido con éxito.
* Comprueba que la rama origen es `trunk`.
* Descarga el código del repositorio.
* Lanza el despliegue en Render mediante un **deploy hook** específico de preproducción.

### Objetivo

Disponer de un entorno intermedio donde validar la aplicación ya integrada, reduciendo riesgos antes del despliegue a producción.

---

### `Publish image in Docker Hub`

### Descripción general

Este workflow se encarga de **construir y publicar la imagen Docker del proyecto** en Docker Hub, lo que permite disponer de artefactos versionados y reutilizables para el despliegue en producción.

### ¿Cuándo se ejecuta?

* Tras la finalización correcta de:

  * `Codacy CI`
  * `Python Lint`
  * `Ansible Syntax Check`
* Cuando el código pertenece a la rama `main`.

### ¿Qué hace?

* Descarga el código del repositorio.
* Inicia sesión en Docker Hub usando credenciales almacenadas como secretos.
* Construye la imagen Docker:

  * Etiquetándola con el **SHA del commit**.
  * Generando también la etiqueta `latest`.
* Publica ambas etiquetas en Docker Hub.

### Objetivo

Garantizar que cada versión desplegada en producción corresponde a una imagen Docker trazable, reproducible y correctamente versionada.

---

### `Deploy to Render`

### Descripción general

Este workflow gestiona el **despliegue automático a producción**, asegurando que solo se publica código completamente validado y empaquetado.

### ¿Cuándo se ejecuta?

* Tras la finalización satisfactoria de:

  * `Codacy CI`
  * `Python Lint`
  * `Publish image in Docker Hub`
  * `Ansible Syntax Check`
* Cuando el código pertenece a la rama `main`.

### ¿Qué hace?

* Verifica que todos los workflows previos han sido exitosos.
* Descarga el repositorio.
* Ejecuta el despliegue en Render mediante el **deploy hook de producción**.

### Objetivo

Automatizar el despliegue a producción reduciendo errores manuales y asegurando que solo versiones estables y verificadas llegan al entorno final.

---

### `Tag`

### Descripción general

Este workflow se encarga del **versionado automático del proyecto**, la generación del changelog y la creación de releases en GitHub siguiendo buenas prácticas de versionado semántico.

### ¿Cuándo se ejecuta?

* En cada push a la rama `main`.

### ¿Qué hace?

* Comprueba que el commit no sea un commit automático de release.
* Ejecuta **Commitizen** para:

  * Calcular la nueva versión del proyecto.
  * Generar el changelog automáticamente a partir del historial de commits.
* Crea un **tag de versión** en GitHub.
* Publica un **GitHub Release** con el changelog asociado.

### Objetivo

Mantener un historial de versiones claro, trazable y automatizado, facilitando el seguimiento de cambios y la gestión de releases.

---

## Conclusión

El sistema de **CD del proyecto** complementa el pipeline de CI proporcionando un flujo completamente automatizado que abarca:

* Despliegue controlado a preproducción.
* Construcción y publicación de artefactos Docker.
* Despliegue seguro y automático a producción.
* Versionado semántico y generación de releases.

Este enfoque garantiza **alta fiabilidad, trazabilidad y seguridad** en cada despliegue, reduciendo riesgos y facilitando un desarrollo continuo y profesional alineado con prácticas DevOps modernas.

