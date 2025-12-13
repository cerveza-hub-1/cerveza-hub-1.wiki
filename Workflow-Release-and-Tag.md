Este workflow automatiza el proceso de generar una nueva release junto a su respectiva tag, generando a su vez un CHANGELOG donde se registran los cambios realizados clasificados por commits.
Con esto se pretende garantizar que cada merge en main publique una nueva versión de la aplicación.

## Funcionamiento

### Trigger del worflow
El workflow se ejecuta en cada `push` a la rama `main`. En caso de que el último commit no comience con `chore(release)`, se ejecutará el workflow, creando una nueva release y tag en función de los cambios que detecte a través del `CHANGELOG.md`. Este último se actualiza junto con con la nueva versión en el archivo `.cz.toml`. Para realizar esto último se debe realizar un commit automático directamente en la rama `main`.

En un primer momento, este commit a main estaba configurado para que lo hiciese el bot de github, pero finalmente se decidió poner el usuario de uno de los miembros del equipo para que se hiciese este commit automático.

Este commit tendrá siempre el formato `chore(release): <versión_actual> → <nueva_versión>` y, excepto uno de ellos, todos irán a nombre de usuario `Cristinafernandezchica.

En caso de que el último commit sea el que marca la release y tag (`chore(release)`), este workflow se marcará como `Skipped` para evitar la generación de un bucle infinito.

### Versionado
Para el versionado se utiliza el esquema `SemVer2`que sigue el formato `MAJOR.MINOR.PATCH`.
* **MAJOR**: se incrementa cuando hay cambios incompatibles con versiones anteriores. Ejemplo: `2.0.0 → 3.0.0`
* **MINOR**: se incrementa cuando se añaden funcionalidades nuevas de forma retrocompatible. Ejemplo: `3.0.0` → `3.1.0`
* **PATCH**: se incrementa cuando se corrigen errores o se hacen mejoras menores sin romper compatibilidad. Ejemplo: `3.1.0` → `3.1.1`

Cada una de estas versiones saltan sgún los commits realizados durante el desarrollo de la nueva versión, de la siguiente manera:
* **feat**: incrementa **MINOR**.
* **fix**: incrementa **PATCH**.
* **BREAKING CHANGE**: incrementa **MAJOR**. En este caso `BREAKING CHANGE:` se debe poner en el pie de la descripción de algún commit para que el cambio de MAJOR se haga efectivo.



Este workflow se ha tomado de un proyecto realizado previamente [Petclinic](https://github.com/gii-is-psg2/psg2-2425-g5-511) (en el que participó uno de los miembros del actual equipo), durante el tercer curso del grado, en la asignatura PSG2. Se le han realizado ligeras modificaciones para el funcionamiento en el proyecto.