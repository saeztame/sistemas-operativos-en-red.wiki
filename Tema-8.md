**1. Samba en Ubuntu Server**

Originalmente este protocolo se llamaba SMB (Server Message Block) y se utilizaba casi exclusivamente para comunicar equipos Windows con equipos DOS y puede compartir archivos e impresoras entre ambos. Actualmente se llama CIFS (Common Internet File System) porque puede utilizarse en cualquier sistema tipo Unix.

**1.1 Verificación de la instalación de Samba**

Comprobarlo con el comando: "sudo dkpg -l"

Para instalar los paquetes que falten: "sudo apt-get install samba smbclient samba-client smbfs"

Reiniciar servicio samba: "sudo service smb stop"
                          "sudo service smbd restart"

1.2 Análisis del fichero de configuración de Samba.

Primero haremos una copia: sudo cp /etc/samba/smb.conf /etc/samba/smb.conf bak

Después analizamos el contenido del fichero: sudo nano /etc/samba/smb.conf