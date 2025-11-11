Para asegurarte de que los mensajes de commit sigan la convención de **Conventional Commits**, debes configurar los hooks de Git localmente.  
Ejecuta los siguientes comandos desde la raíz del proyecto:

```bash
# Dar permisos de ejecución al script de validación
chmod +x scripts/commit-msg.sh

# Dar permisos de ejecución al hook de Git
chmod +x .githooks/commit-msg

# Configurar Git para usar la carpeta .githooks como origen de los hooks
git config core.hooksPath .githooks
```
Una vez hecho esto, cada vez que intentes hacer un commit, el mensaje será validado automáticamente.
Si no cumple la convención, verás un mensaje de error como este:
<pre> ERROR: Commit message does not follow Conventional Commits! Example of valid commit message: feat(auth): add login API endpoint fix(ui): correct button color </pre>
Si el mensaje es válido, el commit se realizará correctamente.