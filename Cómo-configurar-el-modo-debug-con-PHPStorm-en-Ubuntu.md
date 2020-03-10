# Introducción
Para poder desarrollar nuevas funcionalidades o analizar el comportamiento de la aplicación para resolución de errores, es importante poder hacer _debug_ en tiempo de ejecución, inspeccionar el contenido de variables y analizar el flujo de la aplicación. Para ello, vamos a ver los pasos necesarios para activar el modo _debug_ con [xdebug](https://xdebug.org/).

# Instalar xdebug en Ubuntu
Ejecutar el siguiente comando:
<pre>sudo apt-get install php-xdebug</pre>

Para comprobar que el módulo se ha instalado con éxito, puedes usar la función phpinfo() y comprobar que xdebug está presente.

# Habilitar el módulo xdebug
Ejecutar el comando:
<pre>sudo phpenmod xdebug</pre>

# Configurar xdebug
Edita el fichero _/etc/php/5.6/mods-available/xdebug.ini_ añadiendo las siguientes lineas al final del fichero:
<pre>
xdebug.remote_enable = 1
xdebug.remote_port = 9000
xdebug.idekey = PHPSTORM
xdebug.show_error_trace = 1
xdebug.remote_autostart = 0
</pre>

# Reiniciar apache
Ejecutar el comando:
<pre>sudo service apache2 restart</pre>

# Configurar PHPStorm
Ir a Settings -> Languages & Frameworks -> PHP. En el apartado CLI Interpreter pulsar en los tres puntos (...) Seleccionar /usr/bin/php y hacer click en Aceptar.

Pulsar el botón _Start Listening for PHP Debug Connections_

# Arrancar la aplicación
Arrancar la aplicación y añadir lo siguiente al final de la URL ?XDEBUG_SESSION_START=1

# Referencias
[Debugging PHP on Linux with Xdebug and PHPStorm](https://www.youtube.com/watch?v=3idASlzGTg4)