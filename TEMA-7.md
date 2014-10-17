**1.INICIO DE SESION Y CIERRE DE UBUNTU SERVER**

1.1 Configurar el inicio de sesión para root.

Lo primero que debemos hacer es asignarle una contraseña válida al usuario root del equipo.
 ejemplo: "-$ sudo passwd root"

**2.INSTALACION DE SOFTWARE DE RED EN UBUNTU SERVER**

**- Samba:** Es una reimplementación del protocolo de compartición de archivos e impresoras de Windows. Actualmente llamado CIFS, se utiliza en sistemas de tipo UNIX. De esta forma conseguimos que ordenadores MAC OS e incluso UNIS se vean en una red de equipos Windows.

**- DNS Server:** (Domain Name System) o sistema de nombres de dominio, es un sistema de nomenclatura jerárquica para ordenadores, servicios o cualquier recurso conectado a internet o red privada.

**- Print Server:** (servidor de impresoras), es un servicio que permite hacer que un equipo sea el que administre de forma centralizada las impresoras de una red.

**- Openssh-server:** (Secure SHell) es el denominado intérprete de órdenes seguro. Es el nombre de un protocolo y del programa que lo implementa, y se utiliza normalmente para acceder remotamente a otros equipos de la red a través de TCP/IP por el puerto de comunicaciones 22.

**3. CONEXION AL SERVIDOR LINUX POR SSH.**

![](http://i.gyazo.com/2594e07b177bfbc44da1c9e64db3372e.png)



**4. Usuarios en Linux Server**

Hay que tener en cuenta que todos los usuarios que vamos a gestionar en este S0 son usuarios locales del sistema, es decir, su gestión, alta, baja y modificación solamente afectarán al equipo en el que estemos gestionando estos usuarios, pero no al resto de equipos de la red.

**4.1 Alta de usuarios Linux**

http://gyazo.com/3bdf3ef1f7a70eda25a54282f6584301

![](http://i.gyazo.com/3bdf3ef1f7a70eda25a54282f6584301.png)

4.2 Borrado y eliminación de usuarios Linux.

http://gyazo.com/2926d8aca94b9d728067218ccc440fc9

4.3 Modificación de usuarios Linux

![](http://i.gyazo.com/a068775c064f397fd17f206e426bfc0d.png)





Si aún estás interesado en utilizar la cuenta root en tu servidor, sigue los pasos descritos a continuación:

Ejecuta el siguiente comando para asignar una nueva contraseña a la cuenta root:
***


* 1. "sudo passwd"

sudo preguntará por tu contraseña y posteriormente te pedirá que ingreses una nueva contraseña para root como se muestra a continuación:

* "[sudo] password for username: (ingresa tu propia contraseña)"

* "Enter new UNIX password: (ingresa una nueva contraseña para root)"

* "Retype new UNIX password: (repite la nueva contraseña para root)"

* "passwd: password updated successfully"

Para deshabilitar la cuenta root, ejecuta el siguiente comando:
***


* "sudo passwd -l root"

Para conocer más acerca de sudo, te recomiendo leer el manual ejecutando el comando "sudo man".


**4.5 Gestión de grupos.**

http://gyazo.com/65a781ddcd13eedfbf7168a1c5ab2e22

**Comandos:**
***


**- /etc/passwd:** Contiene información sobre cada usuario, (ID, grupo principal, descripción, directorio..).

**- /etc/shadow:** Contiene los passwords encriptados de los usuarios cuando se emplean shadow passwords.

**- /etc/group:** Contiene los grupos y los miembros de cada grupo, excepto para el grupo principal, que aparece en /etc/passwd.

**- /etc/skel:** Directorio que contiene el contenido del directorio de los nuevos usuarios.


 - Passwd root: Cambiar/saber la password del Super administrador.

 - sudo halt: Sirve para apagar el equipo.

 - Sudo poweroff: Esto también apaga el ordenador.

 - Sudo reboot: Reinicia el sistema.

 - Sudo shutdown -c: 










