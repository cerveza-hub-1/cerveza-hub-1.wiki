# Resumen de Configuración para Despliegue Local con Docker

## 1. Configuración del archivo `.env.docker.example`

Para realizar el despliegue en local, es necesario configurar el archivo `.env.docker.example` para que apunte a la base de datos **MariaDB** local. Los parámetros esenciales son:

```env
FLASK_APP_NAME="UVLHUB.IO(dev)"
FLASK_ENV=development
DOMAIN=localhost:5000

MARIADB_HOSTNAME=localhost
MARIADB_PORT=3306
MARIADB_DATABASE=tu_base_de_datos
MARIADB_TEST_DATABASE=tu_base_de_datos_test
MARIADB_USER=uvlhubdb_user
MARIADB_PASSWORD=uvlhubdb_password
MARIADB_ROOT_PASSWORD=uvlhubdb_root_password

WORKING_DIR=/app/
FERNET_KEY= la_fernet_key
FAKENODO_URL="http://localhost:5000/fakenodo/api/records"
```

Asegúrate de reemplazar `tu_base_de_datos`,`tu_base_de_datos_test`, `uvlhubdb_user`, `uvlhubdb_password`, `uvlhubdb_root_password` por los nombres reales, el usuario y las contraseñas de tus base de datos local.

---

## 2. Creación y levantamiento de contenedores

Con Docker instalado, se deben ejecutar los siguientes comandos:

### Crear los contenedores

```bash
docker compose -f ./docker/docker-compose.dev.yml --build
```

### Levantar los contenedores

```bash
docker compose -f ./docker/docker-compose.dev.yml up
```

---

## 3. Acceso a la aplicación en local

Una vez levantados los contenedores, utiliza la **segunda URL indicada por la aplicación** para poder trabajar con ella en tu entorno local.
