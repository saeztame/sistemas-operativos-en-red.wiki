**1. Samba en Ubuntu Server**

Originalmente este protocolo se llamaba SMB (Server Message Block) y se utilizaba casi exclusivamente para comunicar equipos Windows con equipos DOS y puede compartir archivos e impresoras entre ambos. Actualmente se llama CIFS (Common Internet File System) porque puede utilizarse en cualquier sistema tipo Unix.

**1.1 Verificación de la instalación de Samba**

Comprobarlo con el comando: "sudo dkpg -l"

Para instalar los paquetes que falten: "sudo apt-get install samba smbclient samba-client smbfs"

Reiniciar servicio samba: "sudo service smb stop"
                          "sudo service smbd restart"

Deberiamos tener instalador estos paquetes: 

- Samba 
- smbclient
- samba-common
- smbfs

**1.2 Análisis del fichero de configuración de Samba.**

Primero haremos una copia: sudo cp /etc/samba/smb.conf /etc/samba/smb.conf bak

Después analizamos el contenido del fichero: sudo nano /etc/samba/smb.conf

Y si configuráramos algo habría que reiniciarlo: "sudo reboot"

**1.3 Administración de Samba**

- **Localmente desde un terminal**: editando el fichero con privilegios de super usuario y modificando las líneasque correspondan para terminar grabando el fichero.

- **Remotamente mediante un navegador**: Ubuntu Server suministra una herramienta en entorno gráfico llamada SWAT (Samba Web Administration Tool) que nos permite acceder remotamente a través de cualquier navegador desde otro equipo a la configuración del fichero smb.con para administrar Samba de forma gráfica.

**2. Ubuntu Server como controlador de dominio**

Normalmente Linux Server se instala para tener funcionalidad concretas como servidor de correo (webmail), servidor FTP(filezilla), servidor de correo(Apache), servidor de impresoras (cups).

**2.2 Recursos compartidos Samba en un Ubuntu Server**

Creas una carpeta compartida : "sudo mkdir /carpetacompartida/datos"

Asignaremos recursos compartidos:

"sudo chmod 777 /carpetacompartida/datos"

Aqui tenemos algunas de las opciones más significativas de la compartición de carpetas:

- Security Options:

· read only. Compartir la carpeta como lectura (yes) o lectura escritura (no).

· guest ok. Permitir el acceso de invitados (yes) o solamente usuarios válidos (no).

· hosts allow. Nombres de equipos desde los que se ha validado a un usuario para que pueda acceder a la carpeta.

· hosts deny. Afecta a los que no pueden acceder a la carpeta.

- browse Options. 

 · Browseable. Que pueda verse (yes) o no verse (no) cuando naveguemos por la red.

- Event Log Options

· available. Si la carpeta compartida está disponible (yes).

**2.5 Eliminar recursos compartidos**

Entramos con el comando: "sudo nano /etc/samba/smb.conf"

Eliminamos la sección que referencia la carpeta compartida.

si por ejemplo se llama datos: borramos la sección entera de [datos]


**2.6 Acceder a recursos compartidos desde equipos Windows o Linux.**

**2.7 Mapeo de recursos compartidos desde equipos Windows o linux.**








