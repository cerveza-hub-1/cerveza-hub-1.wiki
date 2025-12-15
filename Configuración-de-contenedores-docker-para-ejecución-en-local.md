# Resumen de Configuración para Despliegue Local con Docker

## 1. Configuración del archivo `.env.docker.example`

Para realizar el despliegue en local, es necesario configurar el archivo `.env.docker.example` para que apunte a la base de datos **MariaDB** local. Los parámetros esenciales son:

```env
FLASK_APP_NAME="UVLHUB.IO(dev)"
FLASK_ENV=development
DOMAIN=localhost
MARIADB_HOSTNAME=db
MARIADB_PORT=3306
MARIADB_DATABASE=cerveza_hub
MARIADB_TEST_DATABASE=cerveza_hub_test
MARIADB_USER=uvlhubdb_user
MARIADB_PASSWORD=uvlhubdb_password
MARIADB_ROOT_PASSWORD=root_password
WORKING_DIR=/app/
FERNET_KEY="lhvpygor43DhenxDWQkWfcWRUcuicXIBUQytyqDmZKY="
FAKENODO_URL="http://localhost:5000/fakenodo/api/records"
PYTHONPATH=.
```

---

## 2. Creación y levantamiento de contenedores

Con Docker instalado, se deben ejecutar el siguiente comando:

### Construir y levantar los contenedores

```bash
docker compose -f ./docker/docker-compose.dev.yml up --build
```


## 3. Acceso a la aplicación en local

Una vez levantados los contenedores, la aplicación debería estar desplegada en la segunda url proporcionada en el log.
