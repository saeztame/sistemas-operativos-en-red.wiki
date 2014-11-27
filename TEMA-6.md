**1. Introducción a los SO en red. Linux en red**


Linux Ubuntu tiene dos distribuciones disponibles diferentes, pero con funcionalidad similares:

**· Ubuntu Desktop**

**· Ubuntu Server**

En un entorno de red Linux podemos diferenciar claramente dos componentes:

**· Clientes:** Equipos normalmente configurados con distribuciones de SO monopuesto (DESKTOP) que se conectan y validan al servidor para poder empezar a trabajar en la red (cliente/servidor).

**· Servidores:** Equipos configurados con distribuciones de SO en red (server) que normalmente gestionan los inicios de sesión de usuarios en equipos clientes.

**1.1. Software de un sistema en red**

Los servidores proporcionan recursos a los clientes de la red. La red y el SO del cliente están coordinados de forma que todos los elementos de la red funcionen correctamente.

Linux es además un sistema multiusuario, es decir, varios usuarios se pueden conectar al equipo principal y trabajar en él independientemente del lugar desde donde hayan realizado la conexión. Las distribuciones de Ubuntu pueden trabajar hasta con dos procesadores de forma simultánea.

:8ball: El software en los clientes

:8ball: El software en los servidores

En general, el uso de un SO en red tiene como objetivo optimizar la utilización de una pequeña o gran red, y sobre todo realizar una gestión centralizada del software y de gran parte de los recursos hardware que se pueden gestionar en una red.

Las características más importantes que aportan los SO en red, son los siguientes:

· Compartir recursos

· Gestión de usuarios

· Gestión de la red

**1.3. Sistema de archivos en Linux Ubuntu Server**

**2. Instalación de Linux ubuntu Server**

"sudo do-release-upgrade": para actualizar nuestra versión Ubuntu.

http://sliceoflinux.wordpress.com/2010/06/15/instalar-ubuntu-server-10-04-lts/

**3. Personalización del Servidor Linux**

**3.1 Cambiar o configurar el nombre de equipo**

Para configurar el nombre de equipo etc...

       · "sudo nano /etc/hosts"

Después: · " sudo nano /etc/hostname"

**3.2 Cambiar o configurar la red de equipo**

Editaremos el fichero:

      · "Sudo nano /etc/network/interfaces"

* Parámetros que te pueden salir en la terminal: 

- auto lo: indica que se levantará la interfaz de loopback de forma automática durante el inicio del sistema.

- iface lo inet loopback: indica que la interfaz lo es la de loopback.

- auto eth0: indica que se levantará la interfaz de ethernet0 (eth0) con el inicio del sistema.

- iface eth0 inet dhcp: la dirección de red será asignada por un servidor DHCP.

![](http://i.gyazo.com/aab8a3b18bad41d222fbf8b9d997ae5b.png)

**4. Actualización del servidor**

**4.1 Configuración de los repositorios en Ubuntu Server**

Un repositorio es un conjunto de paquetes software organizados en un directorio especial con estructura arborescente. Por lo general, los repositorios contienen paquetes binarios o fuentes en modo bien organizado, con una estructura bien definida y constantemente actualizados. Los paquetes contenidos en un repositorio se indexan en estos archivos:

- " packages.gz y sources.gz "

Para comprobar los repositorios para posteriormente actualizarlos:

- Editar el archivo /etc/apt/sources.list

En la terminal pondríamos: sudo nano /etc/apt/sources.list

y podríamos modificarlo a mano.

**4.1 Actualización de software**

Comando: "sudo apt-get update" y posteriormente "sudo apt-get upgrade"
 
- Actualizar la versión completa del SO.

· "sudo apt-get dist-upgrade"

**4.3 Programar la corporación y actualizaciones de software**

Comando: "sudo apt-get install unattended-upgrades"

para comprobar que esta instalado correctamente: "sudo dpkg -l"

