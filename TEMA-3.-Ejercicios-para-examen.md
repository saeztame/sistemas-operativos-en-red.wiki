**1.¿Con que herramienta crearemos usuarios en un equipo Windows Server que ha sido promovido al controlador de dominio?**

Botón de inicio, luego herramientas administrativas y después en Administración de equipos.

**2.¿En que equipo de la red podrán iniciar sesión estos usuarios?**

En una red local

**3.Cuando tenemos promovido un equipo Windows Server a controlador de dominio, ¿podemos crear usuarios locales para iniciar sesión en el equipo?**

No, locales no

**4.¿Desde dónde podemos crear grupos en el Directorio Activo?**

En la parte de los usuarios y grupos del active directory

**5.¿Es necesario crear los grupos e la unidad organizativa en la que vienen creados los grupos integrados en el sistema.?**

Da igual, en cualquier unidad organizativa sirve.

**6.¿Cuantos grupos podemos crear en un equipo con Directorio Activo?**

Sino me equivoco, no hay límite.

**7. Si eliminamos un grupo de usuarios,¿eliminamos los usuarios que pertenecen al mismo?**

   - Así, eliminaremos a los usuarios pero solo en ese grupo, si tuviéramos por ejemplo uno usuario en dos grupos, el que queremos borrar y el que no, se borraría solo del grupo eliminado, en el otro seguiría estando.

**8.¿Podemos añadir grupos a otros grupos de usuarios?**

SI

**9.¿Podemos tener creadas dos grupos con el mismo nombre en dos unidades organizativas diferentes?**

Lo normal, es que cuando repitas el nombre del grupo, no te deje crearlo porque ya existe.

**10.¿Es obligatorio asignar una contraseña cuando se crea un usuario de Directorio Activo?**

De normal no puede haber un usuario sin su contraseña..

**11.¿Para qué sirve el nombre NetBios de un usuario de Directorio Activo?**

Para una identificación.

**12.¿Qué ocurre si modificamos el login de un usuario de Directorio Activo?**

Que se cambiara el nombre de inicio de sesión.

**13.¿Se pueden crear dos usuarios con el mismo nombre pero con distinto login?**

No, el nombre nunca puede ser el mismo.

**14.Si una cuenta de usuario está deshabilitada, ¿este podrá iniciar sesión en el sistema?**

No, las cuentas deshabitadas no están operativas dentro del sistema.

**15.¿Es obligatorio configurar el servicio DNS para que los usuarios se puedan validar en el dominio?**

No, no es necesario, ya que el dominio ya te lo esta validando gracias al Active Directory. 

**16¿Es necesario configurar el servicio DNS para establecer conectividad entre dominios sin relaciones de confianza?**

Si, porque para poder establecer una relación de confianza habrá que tener configurados los reenviadores del servicio dns.
 
**17.¿Quiénes pueden establecer relaciones de confianza entre dominios?**

El / Los Administradores de red.

**18.Si montamos una relación de confianza bidireccional del dominio1 con el dominio2 y del dominio2 con el dominio3, ¿que implicaciones tendrá este proceso?**

Que al juntar de alguna manera a los 3, el 1 con el 2 pero el 2 con el 3, tendrán relación de confianza entre ellos.

**19.¿Cuántas plantillas de usuario se pueden crear en Directorio Activo?**