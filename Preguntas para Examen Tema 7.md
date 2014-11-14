**1.¿ Puede iniciar root sesión en el equipo directamente?**

Si, pero no es recomendable.

**2.¿ Qúe significa un $ al final del prompt del símbolo del sistema en Linux?**

Es un símbolo de espera de ordenes. Al tenerlo podras manejar la terminal como usuario sin privilegios.

**3.¿ Y si aparece el carácter #?**

Pues te indica que eres el administrador del SO, de la terminal..

**4 Di al menos dos formas de apagar el equipo si hemos iniciado sesión como root.**

sudo shutdown -h now (apagar el equipo ahora) o sudo shutdown -h + (tiempo-deseado).

**5.¿ Puede cualquier usuario programar el apagado del SO?**

Poniendo Sudo...shutdown -h now, debería de poder.

**6.¿ Los comandos shutdown y reboot pueden utilizarse para lo mismo?**

Podríamos decir que los dos nos servirían para lo mismo, pero no son el mismo.

**7. ¿Qué hay que tener configurado en el equipo Linux Server para poder instalar paquetes adicionales?**



**8.¿ Cómo podemos saber qué puertos están abiertos en un equipo Linux Server?**

 sudo netstat -lp -inet 

**9.¿ Qué paquetes son estrictamente necesarios para instalar la compartición de archivos y compatibilidad con Windows?**
- Paquetes Samba

**10.¿ Es necesario reiniciar equipo tras instalar Samba?**

Si, hay que hacerlo con el comando /samba restart

**11.¿ Qué significa CUPS?**

Common Unix Printing System (Sistema de impresión común de Unix, abreviado CUPS) es un sistema de impresión modular para sistemas operativos de tipo Unix.

**12.¿ Es lo mismo iniciar sesión en modo local que en modo remoto?**

No tendrás todas las mismas herramientas.

**13. ¿ Cuál es el protocolo que se utiliza para iniciar sesión en forma remota en un equipo Linux Server?**

- Telnet, que sirve para simular la terminal remota.
- Y el servidor SSH (puTTy)

**14.¿ Qué herramienta se utiliza habitualmente para iniciar sesión en forma remota en Linux Server?**

- Servidor SSH o puTTy.

**15.¿ Es lo mismo iniciar sesión con Telnet que con SSH?**

Si,pero telnet utiliza el puerto 23 y SSH el puerto 22.

**16.¿ Si iniciamos sesion con un usuario estándar de forma remota en Linux Server, ¿podremos instalar software en Linux Server?**

No, solo el administrador podrá cuando se encuentra de formafísica en el equipo

**17. Si eliminamos un grupo, ¿que ocurre con los usuarios que pertenecen al mismo?**

No podemos borrar un grupo, hasta que quede completamente vacío de miembros dentro del mismo, mientras quede 1 no podríamos borrarlos, así que los borramos todos y posteriormente el grupo.

**18.¿ Qué comandos se utilizan para gestionar contraseñas?**

sudo passwd root
sudo passwd
e incluso: sudo change *(para dias, meses , años)

**19.¿ Qué características tienen los usuarios que pertenecen al grupo admin?**

**20.¿ Puede un grupo contener otros grupos?**

NO


**21.¿ Puede tener un usuario dos entradas en el fichero etc/passwd?**

https://es.scribd.com/doc/47324061/Ejercicios-1-a-22