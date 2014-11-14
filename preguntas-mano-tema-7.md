
#Tema 7

###1. ¿Puede iniciar root sesión en el equipo directamente?
Solución:
No. El usuario root, de momento, tras el proceso de instalación del sistema, no cuenta
con contraseña. Es por ello por lo que no puede iniciar sesión en el equipo. Si
tuviéramos el entorno gráfico instalado, tendríamos que realizar una configuración
especial, en el entorno de entrada al sistema, para permitir que root se pueda loguear al
mismo.

###2. ¿Qué significa un $ al final del prompt del símbolo del sistema en Linux?
Solución:
Indica que el usuario que ha iniciado sesión es un usuario que, independientemente de
los permisos que tenga o los grupos a los que pertenezca, es un usuario normal o
estándar.


###3. ¿Y si aparece el carácter #?
Solución:
En este caso, el usuario que ha iniciado sesión es root.


###4. ¿Di al menos dos formas de apagar el equipo si hemos iniciado sesión como root?
Solución:
Podremos poner cualquiera de estos dos comandos:
 root@ubuntuserver:~# reboot
 root@ubuntuserver:~# shutdown -r now
En este caso no es necesario poner sudo, ya que root es el usuario principal en el
equipo. Si estos comandos los ejecutara otro usuario, tendría que poner lo siguiente:
 paco@ubuntuserver:~$ sudo reboot
 paco@ubuntuserver:~$ sudo shutdown -r now

###5. ¿Puede cualquier usuario programar el apagado del SO?
Solución:
Sí, pero solo si tiene permisos para ello. Simplemente tendrá que ejecutar cualquiera de
estos dos comandos:
 paco@ubuntuserver:~$ sudo poweoff
 paco@ubuntuserver:~$ sudo shutdown -h now

###6. Los comandos shutdown y reboot, ¿pueden utilizarse para lo mismo?
Solución:
Sí. Reboot solamente hace eso, reiniciar el equipo, pero shutdown, según el parámetro
que le pongamos, puede utilizarse para apagar o para reiniciar el equipo: shutdown -h
o shutdown -r

###7. ¿Qué hay que tener configurado en el equipo Linux Server para poder instalar
paquetes adicionales?
Solución:
En el equipo Linux Server debemos tener configurados los siguientes elementos:
 El fichero /etc/network/interfaces, para tenerle asignada una dirección IP estática con
mascara de subred, puerta de enlace y resolución de nombres, o simplemente tener
todo configurado para salir a Internet a través de DHCP.
 Que el equipo tenga un nombre único en la red.
 Haber actualizado la información de paquetes disponibles en los repositorios:
o paco@ ubuntuserver:~$ sudo apt-get update
 Haber actualizado el software del equipo:
o paco@ ubuntuserver:~$ sudo apt-get upgrade
Hecho todo esto, podemos proceder a instalar paquetes en Linux Server.

###8. ¿Cómo podemos saber que puertos están abiertos en un equipo Linux Server?
Solución:
De varias formas, entre ellas, ejecutando el siguiente comando:
 paco@ubuntuserver:~$ netstat -anp --tcp

###9. ¿Qué paquete o paquetes son estrictamente necesarios para instalar la
compartición de archivos y compatibilidad con Windows?
Solución:
En principio bastaría con instalar solamente el paquete samba pero posteriormente
tendríamos que añadir otras dependencias para poder configurar determinados accesos
a carpetas compartidas a nuestro equipo Linux. Es por lo que directamente, instalaremos
todo lo que es necesario para este servidor de recursos compartidos. Los paquetes a
instalar son: samba, samba-client, smbfs smbclient, y las dependencias que de ellos se
deriven. Para ello se deberá utilizar el siguiente comando.
paco@ubuntuserver:~$ apt-get install samba smbclient camba-client smbfs

###10. Es necesario reiniciar el equipo tras instalar Samba?
Solución:
No. Lo que podemos hacer es reiniciar los servicios de Samba sin tener que reiniciar
necesariamente un equipo aunque, a veces, si vemos que el servicio no se reinicia
correctamente, podemos hacerlo. Para reiniciar los servicios Samba, podemos ejecutar
el siguiente comando:
 paco@ubuntuserver:~$ sudo service smbd restart
o también
 paco@ubuntuserver02:~$ sudo service smbd stop
 paco@ubuntuserver02:~$ sudo service smbd start


###11. ¿Que significa CUPS?
Solución:
Common Unix Printing System o Sistema de Impresión Común de Unix. Es un sistema
de impresión, diseñado casi en exclusividad para sistemas operativos tipo Unix, que
permite que un ordenador actúe como servidor de impresión. El ordenador que ejecuta
CUPS, sea Ubuntu Server o Desktop, actúa como un servidor que es susceptible de
aceptar trabajos de impresión desde otros ordenadores de la red.

###13. ¿Cuál es el protocolo que se utiliza para iniciar sesión en forma remota en un
equipo Linux Server?
Solución:
De forma genérica, aunque hay otras muchas formas, realizaremos la conexión
mediante los siguientes protocolos:
 Telnet. Telnet es un protocolo que permite acceder a la línea de comandos del
servidor, para realizar cualquier tipo de administración del sistema, típicamente Linux o
Unix. Telnet suele escuchar el puerto 23. Para acceder por Telnet a un servidor
necesitaremos que ese servidor de soporte Telnet y además tener una cuenta de
usuario en la máquina a la que te conectas. Existen diversos programas cliente que
podemos utilizar para hacer Telnet. Uno de los más utilizados es Putty.
 SSH. Al ser Telnet es un protocolo poco seguro, en la actualidad prácticamente
se ha dejado de usar. Ahora lo normal es utilizar SSH, que es otro protocolo muy similar,
aunque con mejoras de seguridad sustanciales. SSH es un protocolo de comunicación en redes muy similar a Telnet, pero en el que todas las comunicaciones viajan de
manera encriptada. SSH suele trabajar en el puerto 22 y los programas que permiten
comunicación por Telnet lo más normal es que lo permitan también mediante SSH. Por
ejemplo, el mencionado Putty también trabaja con SSH.

###14. ¿Qué herramienta se utiliza habitualmente para iniciar sesión en forma remota en
Linux Server?
Solución:
Putty. Normalmente se utilizará esta herramienta para iniciar sesión remota por Telnet o
SSH de forma remota tanto desde equipos Windows como Linux.

###15. ¿Es lo mismo iniciar sesión con Telnet que con SSH?
Solución:
No. La diferencia radica en la seguridad. SSH (Secure SHell) es el nombre de un
protocolo y del programa que lo implementa, y sirve para acceder a máquinas remotas
de forma segura, a diferencia de Telnet que trabaja sin seguridad de transferencia de
datos.

###16. Si iniciamos sesión con un usuario estándar de forma remota en Linux Server,
¿podremos instalar software en Linux Server?
Solución:
Sí. Siempre y cuando el usuario tenga concedidos privilegios o permisos de
superusuario en el sistema. La mayoría de los procedimientos sobre máquinas Linux, se
pueden realizar remotamente de forma similar a localmente.

###17. Si eliminamos un grupo, ¿qué ocurre con los usuarios que pertenecen al mismo?
Solución:
Simplemente que pierden los privilegios que se les hubiera concedido al grupo, pero
nada más. Los usuarios seguirán existiendo, podrán loguearse en el equipo, tendrán su
carpeta personal de trabajo, etc.


###18. ¿Que comandos se utilizan para gestionar contraseñas?
Solución:
Los comandos chage y passwd.

###19. ¿Qué características tienen los usuarios que pertenecen al grupo admin?
Solución:Son usuarios administradores del sistema, y pueden realizar casi todas las
operaciones en el mismo, como dar de alta usuarios, impresoras, instalar software,
actualizar el equipo. Por defecto el usuario principal del equipo o el usuario que lo instaló
pertenecen a este grupo.


###20. ¿Puede un grupo contener otros grupos?
Solución:
Sí. No es lo más habitual, pero puede darse el caso.

###21. ¿Puede tener un usuario dos entradas en el fichero /etc/passwd?
Solución:
No. Solamente podrá contener una entrada por cada usuario dado de alta en el sistema,
ya que el UID del mismo tiene que ser único.




