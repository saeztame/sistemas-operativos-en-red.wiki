**1.Indica al menos dos desventajas de la utilización de equipos en una red con o sin servidor.**

Desventajas con servidor:
 
-  Una de las desventajas de la utilización de equipos en una red con servidor es que cuando el servidor se cae, a todos los equipos conectados a este servidor les afecta.
- Si se excediera el limite de pc's conectados podría saturarse.
- Es máas difícil gestionar grupos/usuarios.

Desventaja sin servidor: 

- Sin servidor cada usuario tiene poder de realizar cualquier operación sin control ninguno.
- No se disponen de mecanismos adecuados de autentificación de usuarios y de acceso a los recursos de la empresa.

**2.¿Puede utilizarse cualquier versión de Linux Ubuntu como servidor red?**

No, solo se pueden utilizar con versión Server
- podríamos instalar en un desktop la parte de servidor.

**3.¿Podemos instalar Linux Server y Desktop Server en cualquier tipo de hardware? Indica los requerimientos mínimos de instalación para estos dos SO comparándolas entre sí.**

Requisitos
Los requisitos para una versión server linux son mínimos debido a que no utiliza el entorno gráfico, pero para que actúe como servidor dependiendo del tráfico que tengamos puede requerir más.

- Mínimo (Consola)

256 MB de memoria
2 Gb de espacio en HDD (Incluido swap)
AMD o Intel Procesador de 64-32bits
Incluido AMD Optaron y Intel EM64T Xeon, para versiones de 64.

- Mínimo (Gráfico)

512 MB de memoria
4 Gb de espacio en HDD (Incluido swap)
AMD o Intel Procesador de 64-32bits
Tarjeta Gráfica VGA, monitor con resolucián de 800x600



**4.¿Qué sistema de archivos utilizaremos normalmente para instalar equipos en entorno Linux?**

Posiblemente alguno de ext3 y actualmente ext4.

**5.Si utilizamos el sistema de archivos ext4 en servidores Linux, ¿qué ventajas y desventajas encontraremos respecto del sistema de archivos ext3?**

Ventajas de ext4: 

- poder trabajar con ficheros de hasta 16TB
- Los journals(proporciona mas velocidad a los cabezales de los discos duros) en ext4 que dará mayor rendimiento que ext3.


![](https://camo.githubusercontent.com/00356fa6892b262b4d02a91490e068f3f1620801/68747470733a2f2f73332d65752d776573742d312e616d617a6f6e6177732e636f6d2f74616d652f657874342e504e47).
**6.¿De que tipo son las particiones que pueden gestionar los SO de la familia Linux?**

- Primarias
- Lógicas

**7.¿Qué sistemas de archivos puede gestionar Linux en sus particiones?**

- NTFS
- FAT
- FAT 32
- Ext3, Ext4


**8.¿Puedo instalar un So Linux en una partición que no está activa?**

Si, pero habría que activarla si o si, para que funcionara o la leyera.


**9.¿Se pueden redimensionar particiones durante el proceso de instalación en Linux Server? indica en que versión/es.**

Si, en la 12.04 y 14.04

**10.¿Qué diferencia existe entre instalar el SO Linux Server de forma guiada o de forma manual?**

**11.¿Es obligatorio la partición swap para instalar Linux Server?**

- La particion swap es obligatoria, la utiliza el sistema operativo, es el espacio de intercambio una zona del disco que se usa para guardar las imágenes de los procesos que no han podido ser grabado en memoria física. A este espacio se le suele llamar swap, del inglés "intercambiar".

**12.Indica para qué se instalan los siguientes servicios durante la instalación de Linux server: DNS, Samba, SSH y Print Server.**

Los paquetes de los servicios que se pueden instalar son:

- **DNS server**: instala BIND para gestionar nombres de dominio.

- **LAMP server**: Apache, MySQL y PHP en un mismo conjunto de paquetes.

- **Mail server:** paquetes generales de Postfix usados para ofrecer servicios de correo electrónico.

- **OpenSHH server**: paquetes necesarios para instalar un servidor SSH.

- **Print server:** instala los paquetes necesarios para un servidor de impresión.

- **Samba file server**: instala los paquetes necesarios para un servidor de archivos Samba, especialmente útil si tenemos pensado montar el servidor en redes donde sistemas Windows y Linux conviven.

**13.¿Qué ocurre si durante el proceso de instalación de Linux Server instalamos un servicio que posteriormente no vamos a utilizar?**

Tienes la opción de posteriormente eliminarlo o dejarlo ahí y no utilizarlo.

**14.¿Se pueden instalar posteriormente en Linux Server los servicios no instalados durante el proceso de instalación?**

Si, se podrían instalar todos los que: en el comando "taksel" te abre la opción para instalar o eliminar programas.
- Mediante la terminal

**15.¿Puede iniciar sesión el usuario root directamente en el sistema?**

No, hay que activarlo con el comando : "sudo su" al entrar en la terminal.

**16.Qué ocurre si durante la instalación de un paquete no ponemos el comando sudo?**

**17.¿Qué ficheros es necesario retocar para cambiar el nombre al equipo?**

comando: "sudo /etc/hostname" 

**18.¿Qué fichero es el que contiene la configuración de IP del equipo?**

- "sudo etc/network/interfaces"

**19.¿Qué dos valores son obligatorios para configurar la IP de un equipo en modo consola?**

LA IP y la mascara de subred (address y nestmak)

**20.¿Es obligatorio poner gateway en la configuración del fichero interfaces?**

Su propósito es traducir la información del protocolo utilizado en una red inicial al protocolo usado en la red de destino.

**21.¿Qué fichero es el que contiene la información referente a los repositorios y en qué ruta se encuentra?**

"sudo /etc/apt/sources.list."

**22.¿Qué fichero es el que contiene la configuración de acceso a la red a través de proxy para los instaladores Linux?**

- fichero: /etc/apt/apt.conf

**23.¿Qué aplicación hay que instalar para poder gestionar las actualizaciones automáticas?**

- Ubuntu After install
