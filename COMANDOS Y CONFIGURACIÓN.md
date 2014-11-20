#COMANDOS#

**ver usuarios samba**: sudo pdbedit -l/ - lv

**WHO**: Lista quienes están conectado al servidor, con nombre de usuario, tiempo de conexión y el computador remoto desde donde se conecta.|| Sintaxis: who / w.

**WHOAMI** :  Escribe su nombre de usuario en pantalla.|| Sintaxis: whoami. X

**"Finger"** : Permite encontrar información acerca de un usuario.|| Sintaxis: finger / finger usuario.

**"Password"** : Se utiliza para establecer la contraseña a un usuario.|| Sintaxis: passwd nom_usuario.

**"WC"** : Cuenta los caráteres, palabras y líneas del archivo de texto.|| Sintaxis: wc nom_archivo.

**"Clear"** : Limpia la pantalla, y coloca el prompt al principio de la misma.|| Sintaxis: clear.

**"LS"** : Lista los archivos y directorios dentro del directorio de trabajo.|| Sintaxis: ls.

**sudo cat /etc/passwd**:

muestra usuario/cuentas con contraseña

**LS** : ls archivo1 archivo2 archivo3 ... subdir1 subdir2 subdir3 ... : muestra un listado de los archivos y subdirectorios especificados en la línea de órdenes. Para los archivos muestra el nombre solamente (o más información si se emplea alguna opción como -l ) y para los subdirectorios muestra todos los archivos incluidos en el subdirectorio.

**LS** -a" : Muestra los archivos ocultos.

**LS** - F" : Lista archivos y directorios mostrando un '/' adicional el que indica rutas diferenciando carpetas de archivos.

**LS** -l : Muestra un listado en el formato largo, con información de permisos, número de enlaces asociados al archivo, usuario, grupo, tamaño y fecha de última modificación además del nombre.

**LS -d **: Muestra solamente el nombre del subdirectorio, sin entrar en él ni dar un listado del contenido.

**LS** -s : muestra delante del nombre del fichero el tamaño en kilobytes del mismo.

**LS** -t : muestra ordenado por la fecha de última modificación.

**"Chown"** : Cambia el propietario de un archivo.|| Sintaxis: chown nom_propietario nom_archivo.

"Chmod" : Utilizado para cambiar la proteción o permisos de accesos a los archivos. r: lectura, w :escritura, x: ejecución +: añade permisos -:quita permisos u:usuario g:grupo del usuario o:otros || Sintaxis: chmod permisos nom_archivo.


#CONFIGURACIÓN#

/etc/hosts : Es usado por el sistema operativo para guardar la correspondencia entre dominios de Internet y direcciones IP.

/etc/hostname: Muestra o establece el nombre actual sel sistema. 

/etc/interfaces : Define las interfaces de red.

/etc/environment : El archivo /etc/environment contiene variables que especifican el entorno básico de todos los procesos.

**GREP:** El comando grep nos permite buscar, dentro de los archivos, las líneas que concuerdan con un patrón. Bueno, si no especificamos ningún nombre de archivo, tomará la entrada estándar, con lo que podemos encadenarlo con otros filtros. Por defecto, grep imprime las líneas encontradas en la salida estándar. Es decir, que podemos verlo directamente la pantalla, o redireccionar la salida estándar a un archivo. 

![](http://i.gyazo.com/e37d370dfc5e8cd40fa2d55dff00fa33.png)

![](http://i.gyazo.com/f97dac3d3f5f85b08c22dc4d958ab816.png)


**1. #El interfaz loopback#**

    El interfaz loopback es un interfaz virtual que no existe físicamente en el equipo, pero que realiza 
todas las funciones de un interfaz normal. Se pueden crear tantos interfaces loopback como se quiera.
Un interfaz loopback tiene las siguientes características:

· Siempre está activo (UP), a menos que se deshabilite expresamente con el comando
DISABLE (ver manual DM704 “Configuración y Monitorización”).
· Los paquetes destinados al interfaz loopback se procesarán localmente.
· Los paquetes enrutados a través del interfaz loopback (no destinados al propio interfaz) 
simplemente se descartarán, sin causar ningún tipo de error.
· Nunca se recibirá tráfico a través de un interfaz loopback.