**1.¿Que nombre recibe el servicio Samba?**

Originalmente este protocolo se llamaba SMB (Server Message Block) y se utilizaba para comunicar equipo Windows con equipos DOS y poder compartir archivos e impresoras entre ambos. Actualmente se le llama CIFS (porque puede instalarse en tipo Unix).

**2.¿Es necesario reiniciar el equipo cuando terminamos de instalar Samba?**

Si, siempre que tengas que realizar alguna modificacion de nombre de equipo, red, o reinstalacion de software....

**3.¿Es necesario el paquete smbclient en el Servidor Linux?**

si, sería necesario ya que contiene herramientas para poder acceder a otro equipos en la red y obtener recursos compartidos de los mismos.

**4.¿Se puede administrar Samba sin instalar SWAT?**

Si se puede, SWAT es una herramienta de administración web.

**5.¿La contraseña de root para administrar SWAT, ¿tiene que ser obligatoriamente la misma que la que se utiliza para entrar en el sistema?**

Preferiblemente si, pero no es obligatorio

**6.¿Que usuarios pueden hacer que un equipo Linux se convierta en controlador de dominio?**

Usuario root

**7.¿Con qué comando se establecen contraseñas para los usuarios que desean administrar SWAT?**

**8.¿De que forma se puede administrar SWAT desde otro equipo de la red?**

Con Webmin

**9.¿En qué ubicación podemos encontrar el fichero de configuración smb.conf de Samba?**

$ /etc/samba

**10.¿Qué indican los caracteres # y ; en el fichero smb.conf?**

cuando es # -> significa que la frase es comentada y no ejecutada.

cuando es ; -> se ejecuta/guarda el comando escrito.

**11.¿Que significa cada una de las partes de esta línea: http://localhost:901?**

Es el modo de controlar samba mediante sitio web con el SWAT

**12. ¿Puede cualquier usuario administrar SWAT?**

**13.¿En que parte de SWAT podemos modificar la configuración del servidor Samba?**

**14.¿Qué significa cada uno de los siguientes parámetros en el fichero smb.conf?**

a) workgroups: el nombre NetBios de dominio del equipo que queremos crear.

b) netbios name: el nombre netBios del equipo pero que no es el de workgroup.

c) security: permite configurar Samba como un servidor de autenticación para lo usuarios dados de alta como usuarios Samba.

d) preferred master: con esta opción activamos que Samba será el controlador del dominio Maestro preferido en la red.

e) domain logons: con esta opción habilitamos el soporte para que actúe como controlador de dominio, y se puedan validar clientes Windows.

**15.¿Como se reinician los servicios Samba?**

comando: "sudo /etc/init.d/samba restart o stop"

**16.¿Qué entrada del fichero smb.con se utiliza para habilitar el inicio de sesión de usuarios en el controlador de dominio?**

**17.¿Qué comando se utiliza para listar los usuarios de Samba en un equipo?**

comando:  " sudo pdbedit -L " //" cat /etc/passwd "

**18.¿Cuántas contraseñas tiene root si es usuario Linux, administra SWAT y es usuario Samba?**



**19.¿De qué forma se asigna una contraseña Samba a un usuario?**

- "sudo passwd" ..

**20.¿Qué formas conoces de agregar usuarios Samba al sistema?**

comando : " sudo adduser & addgroup "

**21.¿Cuántas formas conoces de administrar recursos compartidos con Samba?**



**22.¿Qué parámetros hay que indicar para que cualquier usuario de la red pueda acceder a un recurso Samba y pueda escribir en él?**

comando: "chmod 777"

**23.¿Es correcto el comando "$ sudo smbclient //192.168.1.0./word?**

SI, esta bien.


**24.¿Qué comando se utiliza para saber qué equipos hay en la red en entorno comando?**

sudo /etc/netstat

**25.¿Con qué comando podemos conocer los recursos compartidos de un equipo en la red?**

$ "sudo nmap -sP 192.168.1.1-255"
  "sudo nmap -sP -PI -PT 192.168.1.0/"

**26.¿De qué forma indicamos que cualquier usuario de la red tiene acceso a un recurso compartido en Linux?**

$ "sudo smbclient -L \\ubuntuserver"

**27.¿Con qué nombre verán los usuarios de la red un recurso compartido en Linux?**

El que tu le pongas cuando lo añades en el smb.conf "[carpeta1]"**28.¿En qué equipo se integran por defecto los equipos Linux?**

**29.¿Se pueden acceder desde un equipo Linux a un Windows directamente?**

Pienso que si, siempre que tengamos instalado el Samba, con la opción conectarse a un servidor desde el explorador de archivos.
**30.¿Son iguales los usuarios Linux y los usuarios Samba?**

No, porque Linux es un SO por así dicho, y Samba un programa administrativo de Linux.

**31.¿De qué forma se gestionaran usuarios UNIX?¿Y los usuarios Samba?**

**32.¿Puede existir un usuario Samba si no existe su usuario equivalente en UNIX?**

- Teniendo en cuenta si hay contraseña en el usuario, tiene que estar en UNIX previamente.

El unico motivo que no haría falta es que la carpeta no tenga contraseña ni nada y podremos entrar hasta desde Windows.

**33.¿Con qué herramienta se administran gráficamente los usuarios y recursos Samba?**

- Gadmin Samba