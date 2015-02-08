**1.¿Todos las versiones de Windows pueden trabajar en varias plataformas hardware?**

Si, tiene bastante portabilidad del sistema gracias a la gestión multiplataforma hardware a través de la abstracción del hardware que hace el núcleo del SO.

**2.¿Cuál es la característica que determina la portabilidad de estos SO?**

La multitarea real.

**3.¿Se puede iniciar Windows Server en modo seguro?**

Claro, si pulsamos F8, antes de que el SO inicie, saldrá una pantalla donde habrán un par o 3 de opciones y una es " modo seguro ".

**4. Si suspendemos el equipo y se corta el suministro de corriente eléctrica, ¿que ocurre en el sistema?.**

Que al iniciarlo te saldrá la primera pantalla en negro con varias opciones: iniciar windows de forma normal o en modo seguro.

**5.¿Es lo mismo un dominio que el Directorio Activo o Active Directory?**

- Un dominio activo permite agrupar todos los objetos que se administran de forma estructurada y jerárquica.

- Active directory un servicio de red que guarda información de los recursos de la red y permite el acceso de los usuarios y las aplicaciones a dichos recursos.

**6.¿Un grupo se considera unidad organizativa?**

- Un grupo es un conjunto de objetos del mismo tipo que se utilizan fundamentalmente para la asignación de derechos, ordenadores, unidades de almacenamiento.

- Una unidad organizativa es una unidad jerárquica inferior del dominio, que puede estar compuesta por una serie de objetos y/o por otras unidades organizativas.

**7.Pon un ejemplo de un nombre completo de dominio.**

    - www.alejandro@tame.es

**8.¿Es lo mismo un bosque que un árbol?**

  NO

 - Un bosque es el conjunto de árboles de dominio.

 - El árbol es el conjunto de dominios formado por el nombre de dominio raíz, que todo esto esta dentro del bosque..

**9.¿Cuando se crea el dominio raíz en una organización?**

Cuando se crea el directorio activo, ya que tienes que crear dicho dominio raíz.

**10.¿Quien contiene la configuración del bosque?**

El directorio activo. Ya que es el que contiene todas las carpetas donde se guarda la información del dominio.

**11.Cuando agregamos nuevos dominios, ¿que tipo de elemento añadimos a la infraestructura de DA?**

Subdominios de otros dominios u otra infraestructura de árbol de dominio.

**12.Para crear una nueva estructura de dominio, ¿que pasos tenemos que seguir?**

Acceder a inicio y al dcpromo, crear un árbol  existente o nuevo árbol poner un FQDN y una contraseña.

**13.¿Se puede instalar un controlador de dominio adicional a un controlador de dominio principal?**

SI

**14.¿Y un controlador de dominio adicional para un bosque?**

SI

**15.¿Que tipos de objetos se manejan normalmente en DA?**

Usuarios globales, grupos, equipos, unidades organizativas..

**16.¿De que forma se reconoce cada objeto en el sistema?**

Con un número o identificación de equipo de forma única

**17.¿Que tipos de usuarios podemos administrar desde la herramienta Administración de equipos?**

Usuarios locales

**18.¿Es necesario configurar el servicio DNS para dar de alta un controlador de dominio en Windows server?**

No es necesario pero es aconsejable instalarlo para que nos resuelva los nombres de nuestro dominio