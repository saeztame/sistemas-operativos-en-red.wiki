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

# = significa que la frase es comentada y no ejecutada
; = se ejecuta/guarda el comando escrito