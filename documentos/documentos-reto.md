PROYECTO DE DISEÑO DE UN AULA DIGITAL
Módulo: Proyecto Intermodular
Proyecto: MP05 – Servicios
Ámbito: Sistemas informáticos y servicios de red
1. INTRODUCCIÓN
El objetivo de este proyecto es diseñar un aula digital para un centro educativo, incorporando diferentes servicios y dispositivos informáticos que permitan mejorar el funcionamiento de las clases.
El aula contará con un servidor central basado en Ubuntu Server, una pizarra digital interactiva, una impresora de red y diferentes ordenadores para alumnos y profesores.
También se establecerán políticas de seguridad y sistemas de copias de seguridad para proteger la información y garantizar el correcto funcionamiento de todos los dispositivos.
2. INSTALACIÓN DE UBUNTU SERVER Y SERVICIOS CENTRALES
2.1. Descripción del servidor
Para gestionar los recursos del aula se utilizará Ubuntu Server, un sistema operativo basado en Linux diseñado para funcionar como servidor.
Este servidor central permitirá administrar la red, gestionar las direcciones IP, resolver nombres de equipos y compartir archivos entre los diferentes usuarios del aula.
2.2. Material necesario
Para instalar y configurar el servidor necesitaremos:
    • Un ordenador que actuará como servidor.
    • Sistema operativo Ubuntu Server.
    • Una conexión Ethernet.
    • Un switch de red.
    • Un router con conexión a Internet.
    • Un disco de almacenamiento para guardar los datos.
2.3. Instalación de Ubuntu Server
La instalación se realizaría mediante una memoria USB con la imagen ISO de Ubuntu Server.
Los pasos principales serían:
    1. Descargar la imagen ISO de Ubuntu Server desde su página oficial.
    2. Crear una memoria USB de instalación.
    3. Iniciar el ordenador desde la memoria USB.
    4. Seleccionar el idioma y las opciones de instalación.
    5. Configurar el nombre del servidor y crear un usuario administrador.
    6. Configurar el almacenamiento.
    7. Finalizar la instalación y reiniciar el equipo.
Una vez instalado, se actualizaría el sistema mediante los siguientes comandos:
sudo apt update
sudo apt upgrade
2.4. Configuración de la red
El servidor tendrá una dirección IP fija para que los demás dispositivos puedan localizarlo siempre en la misma dirección.
Utilizaremos la siguiente configuración de ejemplo:
Parámetro
Configuración
Dirección de red
192.168.10.0/24
Puerta de enlace
192.168.10.1
Servidor Ubuntu
192.168.10.10
Impresora
192.168.10.20
Pizarra digital
192.168.10.30
Rango DHCP
192.168.10.100 - 192.168.10.200
DNS
192.168.10.10
La dirección IP fija evitará que el servidor cambie de dirección y permitirá que los clientes accedan a sus servicios correctamente.
2.5. Servicios centrales
En el servidor se instalarán diferentes servicios para administrar el aula.
Servicio DHCP
El servicio DHCP permitirá asignar automáticamente direcciones IP a los ordenadores y demás dispositivos que se conecten a la red.
Se utilizará ISC DHCP Server para configurar el rango de direcciones disponibles, la puerta de enlace y los servidores DNS.
Servicio DNS
El servicio DNS permitirá traducir nombres de equipos a direcciones IP.
Se utilizará BIND9 para que los dispositivos puedan localizar los servidores y otros recursos de la red mediante nombres.
Servidor de archivos
Se utilizará Samba para compartir carpetas entre ordenadores con diferentes sistemas operativos.
Se crearán carpetas compartidas para profesores y alumnos, estableciendo permisos diferentes para cada grupo.
Por ejemplo, los profesores tendrán permisos para modificar los materiales educativos, mientras que los alumnos podrán acceder a los documentos necesarios para realizar sus actividades.
2.6. Comprobación del funcionamiento
Una vez configurados los servicios, se comprobaría que:
    • Los ordenadores reciben automáticamente una dirección IP.
    • Los dispositivos pueden resolver nombres mediante DNS.
    • Los alumnos y profesores pueden acceder a las carpetas compartidas según sus permisos.
    • Todos los equipos tienen conexión a Internet.
3. INSTALACIÓN Y CONFIGURACIÓN DE LA PIZARRA DIGITAL
3.1. Descripción de la pizarra digital
El aula contará con una pizarra digital interactiva que permitirá mostrar contenidos multimedia, realizar explicaciones y trabajar con aplicaciones educativas.
Este dispositivo facilitará la participación de los alumnos y permitirá al profesor utilizar recursos digitales durante las clases.
3.2. Material necesario
Para instalar la pizarra digital necesitaremos:
    • Una pizarra digital interactiva.
    • Un ordenador conectado a la pizarra.
    • Un cable HDMI para transmitir la imagen.
    • Un cable USB si se necesita transmitir las funciones táctiles.
    • Una conexión a Internet.
    • El software y los controladores compatibles con el modelo elegido.
3.3. Instalación y conexión
La instalación se realizaría siguiendo estos pasos:
    1. Colocar la pizarra digital en una ubicación adecuada del aula.
    2. Conectarla a la corriente eléctrica.
    3. Conectar el ordenador del profesor mediante HDMI.
    4. Conectar el cable USB para habilitar las funciones táctiles, si el modelo lo requiere.
    5. Conectar la pizarra a la red mediante Ethernet o Wi-Fi, si dispone de esta función.
    6. Instalar los controladores y el software proporcionado por el fabricante.
3.4. Configuración
Una vez instalada, se configurarían los siguientes elementos:
    • Resolución: se seleccionaría la resolución compatible con la pantalla.
    • Sonido: se comprobaría el funcionamiento de los altavoces.
    • Calibración táctil: se ajustaría la pantalla para que detecte correctamente los puntos de contacto.
    • Conexión a Internet: se configuraría el acceso a la red.
    • Software educativo: se instalarían las aplicaciones necesarias para utilizar recursos interactivos.
Es importante comprobar previamente que el software y los controladores sean compatibles con el sistema operativo del ordenador conectado.
3.5. Mantenimiento
Para garantizar su funcionamiento se realizarían las siguientes tareas:
    • Limpiar periódicamente la superficie de la pantalla.
    • Revisar los cables y las conexiones.
    • Mantener actualizado el software.
    • Comprobar el funcionamiento táctil.
    • Evitar golpes y utilizar productos de limpieza adecuados.
4. CONFIGURACIÓN DE LA IMPRESORA DE RED
4.1. Descripción de la impresora
El aula contará con una impresora de red que permitirá imprimir documentos desde cualquier ordenador autorizado, sin necesidad de conectar físicamente cada equipo a la impresora.
Se utilizará una impresora láser con conexión Ethernet o Wi-Fi, adecuada para imprimir documentos educativos de forma rápida.
4.2. Material necesario
Para realizar la instalación necesitaremos:
    • Una impresora de red.
    • Un cable Ethernet o conexión Wi-Fi.
    • Un switch o router.
    • Los controladores de la impresora.
    • Ordenadores clientes desde los que imprimir.
4.3. Conexión y configuración
La instalación se realizaría de la siguiente manera:
    1. Conectar la impresora a la corriente eléctrica.
    2. Conectarla a la red mediante un cable Ethernet o Wi-Fi.
    3. Asignarle una dirección IP fija o crear una reserva DHCP.
    4. Comprobar que responde correctamente dentro de la red.
    5. Instalar los controladores necesarios en los ordenadores.
    6. Añadir la impresora en cada equipo utilizando su dirección IP.
La dirección IP de ejemplo será 192.168.10.20, evitando así que cambie y provoque problemas de conexión.
4.4. Gestión de la impresión
Para gestionar las impresiones desde Ubuntu se puede utilizar CUPS (Common UNIX Printing System).
CUPS permite administrar impresoras, configurar trabajos de impresión y controlar las colas de documentos.
Se establecerían permisos para que los profesores y alumnos autorizados puedan utilizar la impresora.
También se podría limitar el acceso a determinados usuarios para evitar impresiones innecesarias.
4.5. Mantenimiento
Para mantener la impresora en buen estado se realizarían estas tareas:
    • Revisar los niveles de tóner.
    • Sustituir los consumibles cuando sea necesario.
    • Limpiar el equipo periódicamente.
    • Actualizar los controladores.
    • Comprobar la conexión de red.
    • Eliminar los trabajos de impresión bloqueados.
5. POLÍTICAS DE SEGURIDAD Y COPIAS DE SEGURIDAD
5.1. Objetivo de la seguridad
La seguridad informática es fundamental para proteger los equipos y la información almacenada en el aula digital.
Se establecerán diferentes medidas para evitar accesos no autorizados, pérdidas de información y problemas de seguridad.
5.2. Gestión de usuarios y contraseñas
Se crearán diferentes cuentas de usuario según las funciones de cada persona.
    • Administrador: tendrá acceso completo al servidor y podrá gestionar los servicios.
    • Profesores: podrán acceder a los recursos educativos y modificar sus documentos.
    • Alumnos: tendrán acceso limitado a las carpetas y aplicaciones necesarias para las clases.
Todos los usuarios deberán utilizar contraseñas seguras, que combinen letras, números y caracteres especiales.
Además, cada usuario tendrá una cuenta individual para evitar compartir credenciales.
5.3. Permisos de acceso
Se establecerán permisos diferentes para proteger los archivos y carpetas.
Por ejemplo:


Usuario
Permisos
Administrador
Control total
Profesores
Leer, crear y modificar documentos
Alumnos
Acceso a materiales y carpetas autorizadas
De esta forma, los alumnos no podrán modificar archivos importantes del servidor ni acceder a información privada de los profesores.
5.4. Protección de la red y los equipos
Para proteger el aula se aplicarán las siguientes medidas:
    • Activar el cortafuegos del servidor mediante UFW.
    • Mantener Ubuntu y los programas actualizados.
    • Utilizar contraseñas seguras.
    • Restringir los accesos a los servicios del servidor.
    • Instalar protección antivirus cuando sea necesaria.
    • Evitar conectar dispositivos USB desconocidos.
    • Utilizar conexiones de red protegidas.
5.5. Sistema de copias de seguridad
Las copias de seguridad permitirán recuperar archivos y configuraciones en caso de fallos, errores humanos o pérdida de información.
Se realizarán copias periódicas de:
    • Documentos de los profesores.
    • Trabajos de los alumnos.
    • Configuraciones del servidor.
    • Archivos compartidos.
    • Datos importantes del sistema.
Se utilizará un sistema de copias de seguridad automáticas con almacenamiento en un disco externo y, cuando sea posible, una segunda copia en otra ubicación.
5.6. Plan de copias de seguridad
Se establecerá el siguiente calendario:
Tipo de copia
Frecuencia
Contenido
Incremental
Diaria
Archivos modificados
Completa
Semanal
Todos los datos importantes
Copia externa
Mensual
Información más importante
Las copias se conservarán durante un periodo determinado y se comprobará periódicamente que los archivos pueden recuperarse correctamente.
También se aplicará la regla 3-2-1: mantener tres copias de los datos, en dos tipos de almacenamiento diferentes y una de ellas fuera de las instalaciones.
5.7. Recuperación de datos
En caso de pérdida de información, se utilizarían las copias de seguridad para recuperar los documentos y las configuraciones.
El procedimiento sería:
    1. Identificar qué archivos o servicios se han perdido.
    2. Localizar la copia de seguridad más reciente que esté en buen estado.
    3. Recuperar los archivos necesarios.
    4. Comprobar que la información funciona correctamente.
    5. Revisar el origen del problema para evitar que vuelva a suceder.
6. PRUEBAS DE CONECTIVIDAD Y VALIDACIÓN FINAL
6.1. Objetivo de las pruebas
Una vez definido el diseño del aula digital, se realizarán diferentes pruebas en un entorno virtual para comprobar que las configuraciones propuestas y los servicios centrales funcionarían correctamente.
Para ello, se utilizará un programa de virtualización como VirtualBox o VMware, donde se podrán crear máquinas virtuales que simulen el servidor y los ordenadores clientes del aula.
El objetivo es verificar la conectividad entre los dispositivos y comprobar el funcionamiento de los servicios antes de realizar una posible instalación real.
6.2. Preparación del entorno virtual
Se creará un entorno de pruebas compuesto por los siguientes elementos:
Máquina virtual
Función
Ubuntu Server
Servidor principal del aula
Ubuntu Desktop
Ordenador cliente de prueba
Ubuntu Desktop 2
Segundo ordenador cliente
Red virtual
Simular la conexión entre los dispositivos
Se utilizará la red de ejemplo 192.168.10.0/24, manteniendo las direcciones IP establecidas anteriormente en el proyecto.
6.3. Pruebas de conectividad
Para comprobar que los dispositivos pueden comunicarse entre sí, se utilizará el comando ping.
Por ejemplo, desde un ordenador cliente se ejecutaría:
ping 192.168.10.10
Si se reciben respuestas del servidor, significará que existe comunicación entre ambos dispositivos.
También se comprobará la conexión con la puerta de enlace y con los demás equipos de la red.
6.4. Validación de los servicios centrales
Se realizarán pruebas específicas para verificar cada servicio:
DHCP: se comprobará que los ordenadores clientes reciben automáticamente una dirección IP dentro del rango configurado.
DNS: se utilizará el comando nslookup para comprobar que el servidor puede resolver correctamente los nombres de los equipos.
Servidor de archivos: se comprobará que los usuarios pueden acceder a las carpetas compartidas y que los permisos establecidos funcionan correctamente.
Impresora de red: se verificará que los equipos pueden localizar la impresora y enviar trabajos de impresión. Si no se dispone de una impresora física, se comprobará su configuración mediante el servicio de impresión virtual.
Pizarra digital: se comprobará la conectividad de red y la comunicación con el ordenador del profesor. Su funcionamiento táctil y físico deberá validarse posteriormente con el dispositivo real.
6.5. Comprobación de seguridad y copias de seguridad
También se realizarán pruebas para verificar que las medidas de seguridad funcionan correctamente.
Se comprobará que:
    • Los usuarios no pueden acceder a carpetas sin autorización.
    • Los alumnos tienen permisos limitados.
    • El cortafuegos permite únicamente las conexiones necesarias.
    • Las copias de seguridad se realizan correctamente.
    • Los archivos guardados pueden recuperarse a partir de una copia de seguridad.

6.6. Validación final
Una vez terminadas las pruebas, se analizarán los resultados para comprobar que el diseño del aula digital cumple los requisitos establecidos.


Elemento comprobado
Resultado esperado
Conexión entre equipos
Comunicación correcta
DHCP
Asignación automática de IP
DNS
Resolución correcta de nombres
Servidor de archivos
Acceso según permisos
Impresora
Conexión y envío de documentos
Pizarra digital
Conectividad con la red
Seguridad
Acceso restringido
Copias de seguridad
Recuperación correcta de archivos
Si todas las pruebas se realizan correctamente, se considerará que la preparación teórica del aula digital ha sido validada en el entorno virtual.
Las pruebas que dependan de dispositivos físicos, como la pantalla táctil de la pizarra o la impresión real de documentos, quedarán pendientes de una comprobación con el hardware correspondiente.

