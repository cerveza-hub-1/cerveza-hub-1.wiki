# Resumen de Configuración y Despliegue Local con Vagrant

## 1\. Preparación del Entorno Local

Para el despliegue local con Vagrant, la configuración de la máquina virtual (VM) se define a través de dos archivos principales: el `.env` (para variables de entorno) y el `Vagrantfile` (para la configuración de la VM y el aprovisionamiento con Ansible).

### 1.1. Configuración del archivo `.env`

En primer lugar hay que asegurar que el archivo `.env` para cargar las variables esté correctamente configurado con los parámetros de la aplicación. Estos parámetros serán inyectados a la VM por Ansible.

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

WORKING_DIR= la_ruta_de_trabajo  # Usualmente se establece en "/vagrant/" en el Vagrantfile
FERNET_KEY= la_fernet_key
FAKENODO_URL="http://localhost:5000/fakenodo/api/records"
```

-----

## 2\. Creación y Aprovisionamiento de la VM
### 2.1. Levantar y Aprovisionar la VM

Desde el directorio que contiene el `Vagrantfile` (`cd vagrant/`), ejecuta el siguiente comando:

```bash
vagrant up
```

Este comando:

1.  Busca la "box" de Ubuntu.
2.  Configura el *port forwarding* (ej: 5000:5000).
3.  Sincroniza la carpeta local con `/vagrant` en la VM.
4.  Ejecuta el playbook `00_main.yml` de Ansible para instalar todas las dependencias y la base de datos.

### 2.2. Reaprovisionamiento

Si la VM ya está encendida y solo necesita volver a ejecutar el aprovisionamiento (por ejemplo, después de cambiar un archivo de Ansible), usa:

```bash
vagrant provision
```

-----

## 3\. Solución de Errores Críticos del Host (VMX/KVM)

Se ha añadido este apatado ya que en sistemas **Linux** (especialmente donde Docker o KVM se usan para virtualización), podría encontrar el siguiente error al intentar iniciar la máquina virtual:

> There was an error while executing `VBoxManage`, a CLI used by Vagrant
for controlling VirtualBox. The command and stderr is shown below.
> Command: ["startvm", "7c2e75f3-d96c-41a8-b2f8-e30f9da3955f", "--type", "headless"]
> Stderr: VBoxManage: error: VirtualBox can't operate in VMX root mode. Please disable the KVM kernel extension, recompile your kernel and reboot (VERR_VMX_IN_VMX_ROOT_MODE)
> VBoxManage: error: Details: code NS_ERROR_FAILURE (0x80004005), component ConsoleWrap, interface IConsole


Este error ocurre porque **KVM** (el módulo de virtualización nativo de Linux) está usando recursos de hardware que **VirtualBox** necesita para funcionar, para liberar estos recursos en el Host sin reiniciar el sistema ejecuta los siguientes comandos. 

**1. Descargar el Módulo KVM del Kernel:**

Dependiendo de tu CPU (Intel o AMD), ejecuta el comando para descargar el módulo del kernel específico. Esto libera los recursos:

```bash
# Si tienes un procesador Intel:
sudo rmmod kvm_intel

# Si tienes un procesador AMD:
sudo rmmod kvm_amd
```

**2. Descargar el Módulo Base de KVM:**

Una vez que el módulo específico haya sido descargado (si la CPU es compatible), descarga el módulo base de KVM:

```bash
sudo rmmod kvm
```

### 3\. Reintentar el Comando Vagrant

Una vez que KVM esté inactivo, puedes volver a ejecutar tu comando de Vagrant para continuar con el despliegue:

```bash
vagrant reload --provision
# o, si prefieres un inicio limpio:
vagrant up
```

-----

## 4\. Acceso a la Aplicación en Local

Una vez completado el aprovisionamiento, la aplicación Flask se ejecuta dentro de la máquina virtual. Debido a la configuración de `forwarded_port` en el `Vagrantfile`, puedes acceder a ella directamente desde tu navegador en el Host:

```
http://localhost:5000
```