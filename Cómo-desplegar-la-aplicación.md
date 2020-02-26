Si has realizado cambios en la aplicación y deseas aplicar esos cambios a un entorno donde tengas la aplicación desplegada, tienes dos opciones:

## Manual
Mover desde tu carpeta local a la carpeta del despliegue todos los ficheros que has cambiado manualmente.

## Automática
Para evitar el engorroso proceso manual descrito arriba puedes usar un script llamado _deploy.sh_ que encontrarás en el directorio de la aplicación _scripts/deploy_. El proceso entonces sería el siguiente:
* Copia el script fuera de la carpeta de despliegue
* Dale permisos de ejecución al script. Puedes usar `$ chmod +x deploy.sh`
* Identifícate como usuario root. Puedes usar el comando `$ sudo su`
* Ejecuta el script con el comando `$ ./deploy.sh`
Cuando lo ejecutes, te preguntará dos cosas:
* Sobre qué rama quieres efectuar el despliegue. Por defecto es _master_.
* Cómo se llama la carpeta donde tienes la aplicación desplegada. Por defecto es _web_.
Una completados estos dos pasos, la aplicación se descargará desde el repositorio GIT, el despliegue actual se renombrará para tenerlo como copia de seguridad por si algo no funciona bien y se generará una nueva carpeta con el nombre que hayas especificado con todo lo necesario para que la aplicación funcione.