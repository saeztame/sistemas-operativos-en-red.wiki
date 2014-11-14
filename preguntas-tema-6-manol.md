#Tema 6
### 1. Indica al menos dos desventajas de la utilización de equipos en una red con o sin servidor.
Solución:
Una de ellas puede ser la gestión centralizada de los recursos de red, ya que en redes
sin servidor, no se puede centralizar este tipo de gestión y en redes con servidor, desde
el equipo principal, se pueden administrar los recursos compartidos de forma
centralizada.
Otra puede ser la flexibilidad de la red a la hora de ampliaciones o cambios. Una red sin
servidor es menos flexible, ya que cualquier modificación de la infraestructura
informática afecta a todos los equipos. En redes con servidor, los cambios solamente se
reflejarán en el servidor, tomando esta configuración el resto de equipos de la red.

### 2. ¿Puede utilizarse cualquier versión de Linux Ubuntu como servidor de red?
Solución:
Sí. Aunque hay versiones Server específicamente diseñadas para este fin, la mayoría de
distribuciones de sobremesa de Linux, y en concreto Ubuntu Desktop, se puede utilizar
como cliente o como servidor. La diferencia radica en que para que Linux Desktop actúe
como servidor tenemos que instalar, posteriormente a la instalación del SO, un conjunto
de paquetes extras que le confieran esta característica.

###3. ¿Podemos instalar Linux Server y Desktop Server en cualquier tipo de hardware?
Solución:
Por lo general sí, cumpliendo los requisitos mínimos para esa distribución.

###4. ¿Qué sistema de archivos utilizaremos normalmente para instalar equipos en
entorno Linux?
Solución:
Ext4 para la partición de sistema y swap para la partición de intercambio. Básicamente,
el sistema de archivos ext4 es una versión mejorada de ext2 y ext3, que es la versión
del sistema de archivos utilizada en distribuciones anteriores a la 11.10 de forma
habitual.
Linux también utiliza necesariamente un espacio del disco para realizar la paginación de
los programas. Esta zona, llamada de swap, es un espacio del disco que se configura
durante el proceso de instalación del sistema y que tiene su propia estructura.
El espacio swap en Linux es usado cuando la cantidad de memoria física (RAM) no es
suficiente. Si el sistema necesita más memoria y la memoria física está llena, las
páginas inactivas de la memoria se mueven al espacio swap. Mientras que el espacio
swap puede ser de ayuda para los ordenadores con poca memoria RAM, no debería
considerarse como algo que pueda sustituir a la propia RAM ni ampliarla. El espacio
swap se encuentra en discos duros o particiones que evidentemente tienen un tiempo de
acceso más elevado que la memoria física.
###5. Si utilizamos el sistema de archivos ext4 en servidores Linux, ¿qué ventajas y
desventajas encontraremos respecto del sistema de archivos ext3?
![ext4](https://s3-eu-west-1.amazonaws.com/tame/ext4.PNG)

###6. ¿De qué tipo son las particiones que pueden gestionar los SO de la familia Linux?
Solución:
Al igual que en sistemas Microsoft Windows, las particiones que se pueden realizar en
Linux son:
*  Primarias. Un máximo de 4.
*  Extendidas. Normalmente una con una o varias unidades lógicas.
*  Lógicas. Particiones dentro de la unidad extendida.
*  Swap. Partición obligatoria para intercambio.
Respecto de las versiones de Windows, indicar que el único tipo de partición diferente
que puede gestionar Linux es la partición de swap o partición de intercambio, destinada
exclusivamente para realizar la paginación de archivos y gestión de memoria virtual.

###7. ¿Qué sistemas de archivos pueden gestionar Linux en sus particiones?
Solución:
Los sistemas de archivos de las particiones Linux pueden ser del siguiente tipo:
 FAT32 o VFAT. Es el sistema de archivos tradicional de MS-DOS y las primeras
versiones de Windows. Por esta razón, es considerado como un sistema universal,
aunque padece de una gran fragmentación y es un poco inestable.
 NTFS. Es el nuevo sistema de Windows, usado a partir del 2000 y el XP. Es muy
estable. Tiene el problema de ser privativo, con lo cual otros sistemas operativos no
pueden acceder a él de manera transparente. Desde Linux solo se recomienda la
lectura, siendo la escritura en estas particiones un poco arriesgada.
 Ext2. Hasta hace poco era el sistema estándar de Linux. Tiene una fragmentación
bajísima, aunque es un poco lento manejando archivos de gran tamaño.
 Ext3. Es la versión mejorada de ext2, con previsión de pérdida de datos por fallos
del disco o apagones. En contraprestación, es totalmente imposible recuperar datos
borrados. Es compatible con el sistema de archivos ext2. Actualmente es el más
difundido dentro de la comunidad GNU/Linux y considerado el estándar de facto.
 Ext4. Es un sistema de archivos con registro por diario (en inglés, journaling),
anunciado el 10 de octubre de 2006, como una mejora compatible de ext3. La
principal novedad en ext4 es Extent, o la capacidad de reservar un área contigua
para un archivo. Esto puede reducir y hasta eliminar completamente la
fragmentación de archivos. Es el sistema de archivos por defecto desde Ubuntu
Jaunty.
 ReiserFS. Es el sistema de archivos de última generación para Linux. Organiza los
archivos de tal modo que se agilizan mucho las operaciones con éstos. El problema
de ser tan actual es que muchas herramientas (por ejemplo, para recuperar datos)
no lo soportan.
 Swap. Es el sistema de archivos para la partición de intercambio de Linux. Todos los
sistemas Linux necesitan una partición de este tipo para cargar los programas y no
saturar la memoria RAM cuando se excede su capacidad. En Windows, esto se hace
con el archivo pagefile.sys en la misma partición de trabajo, con los problemas que
conlleva.

###8. ¿Puedo instalar un SO Linux en una partición que no está activa?
Solución:
Sí se puede, pero el sistema no arrancará a menos que, por otro medio, indiquemos que
la partición activa es en la que acabamos de instalar el SO.

###9. ¿Se pueden redimensionar particiones durante el proceso de instalación en Linux
Server? Indica si es el caso, en que versión se puede realizar esta operación.
Solución:
Sí. Gracias al gestor de particiones que incorporan todas las distribuciones de Linux
Ubuntu, durante el proceso de instalación se pueden redimensionar particiones sin
perder los datos que pudieran contener. En versiones Server, el sistema de particionado
es más básico y en algunas versiones no es posible redimensionar particiones ya
existentes. Para redimensionarlas habría que eliminarlas y volverlas a crear, con la
consiguiente pérdida de información.

###10. ¿Qué diferencia existe entre instalar el SO Linux Server de forma guiada o de
forma manual?
Solución:
 Particionado guiado. Ubuntu realizará automáticamente el particionado del disco duro
asignando el espacio necesario para la partición primaria del sistema y la de
intercambio. Al tener más de un disco, podríamos marcar el botón de radio que aparece
más abajo y seleccionar uno u otro.
 Particionado manual. Es el que vamos a realizar nosotros, y consiste en distribuir el
espacio de almacenamiento del disco seleccionado a nuestro gusto. Con este tipo de
particionado podemos personalizar el sistema de archivos elegido, el tamaño de las
particiones, el tipo, ubicación en el disco y sobre todo, el disco, si es que hay mas de
uno, en el que instalaremos el SO.
