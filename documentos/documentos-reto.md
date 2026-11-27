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

Proyecto: Transformación de un aula convencional en un aula digitalizada
El objetivo del proyecto es transformar una aula tradicional en un aula informática moderna, equipada con ordenadores para los alumnos, un ordenador para el profesor, una infraestructura de red cableada, un rack principal con servidor DHCP y firewall, y distintos servicios de red para facilitar la conectividad, la seguridad y la gestión de los equipos.
1. Distribución física del aula
El aula estará formada por 4 filas de mesas con 5 ordenadores en cada fila, además de una mesa del profesor con su propio ordenador.
- 20 ordenadores para alumnos.
- 1 ordenador para el profesor.
- 4 switches de acceso, uno por fila.
- 1 rack principal.
- 1 switch central de distribución.
- 1 servidor de red.
- 1 firewall.
- Cableado Ethernet estructurado.
- Rosetas de red debajo de las mesas.
- Conexión a Internet.
En total, habrá 21 ordenadores.
2. Distribución del aula
La distribución se organizará de la siguiente forma:
Zona	Equipamiento	Conexión
Fila 1	5 ordenadores	Switch 1
Fila 2	5 ordenadores	Switch 2
Fila 3	5 ordenadores	Switch 3
Fila 4	5 ordenadores	Switch 4
Mesa profesor	1 ordenador	Switch central o switch dedicado
Rack principal	Servidor, firewall, switch central, patch panel	Red troncal

Los switches de cada fila estarán situados debajo de las mesas o en un lugar protegido, con ventilación adecuada y fijación segura. El cableado se instalará por debajo de las mesas, utilizando canaletas para evitar cables sueltos, tropiezos y daños.
3. Esquema de la topología de red
La topología que se utilizará será una topología en estrella extendida, donde los switches de cada fila se conectan a un switch central situado en el rack principal.
Internet
Proveedor de Internet (ISP)

Firewall
Seguridad · Filtrado · NAT

Switch central gestionable
Distribución de la red en el rack

Switch fila 1
5 PC
Switch fila 2
5 PC
Switch fila 3
5 PC
Switch fila 4
5 PC
Mesa del profesor
PC conectado al switch central o a un switch de acceso independiente
Servidor del aula
DHCP · DNS · Gestión · Archivos

Funcionamiento de la conexión
1. Internet llega al aula mediante el router o la ONT del proveedor.
2. El tráfico pasa al firewall, que controla las conexiones y protege la red.
3. El firewall se conecta al switch central del rack.
4. El switch central conecta con los cuatro switches de las filas mediante cableado estructurado.
5. Cada switch de fila conecta los cinco ordenadores de sus mesas.
6. El ordenador del profesor se conecta directamente al switch central o a un switch de gestión.
7. El servidor se conecta al switch central para proporcionar los servicios de red.
Las conexiones entre el rack y los switches de las filas se realizarán mediante cable Ethernet instalado en canaletas, bandejas o conducciones. En el rack se utilizará un patch panel para organizar las conexiones y facilitar el mantenimiento.

4. Equipamiento necesario
Equipamiento	Cantidad	Función
Ordenadores para alumnos	20	Trabajo y actividades educativas
Ordenador del profesor	1	Control y preparación de clases
Switches de acceso de 8 puertos	4	Conectar los 5 PCs de cada fila
Switch central gestionable de 24 puertos	1	Distribuir y gestionar la red
Firewall	1	Seguridad y control de tráfico
Servidor	1	Servicios de red
Rack de comunicaciones	1	Alojar equipos de red
Patch panel de 24 puertos	1	Organización del cableado
Rosetas RJ45	25 aprox.	Tomas de red para equipos y uplinks
Cable Ethernet Cat 6	Según instalación	Conexiones de red
Canaletas	Según instalación	Protección del cableado
UPS / SAI	1	Protección eléctrica y autonomía
Router/ONT del ISP	1	Acceso a Internet

Recomiendo switches Gigabit Ethernet, preferiblemente gestionables para poder configurar VLAN, controlar el tráfico y mejorar la seguridad de la red.
5. Cableado de red y conexión de las mesas
El cableado se instalará por debajo de las mesas, protegido mediante canaletas y bandejas. De esta manera, los cables no estarán a la vista ni obstaculizarán el paso de los alumnos.
Cableado de cada fila
En cada fila se instalará un switch de 8 puertos Gigabit:
- 5 puertos para los ordenadores de los alumnos.
- 1 puerto para la conexión de subida (uplink) hacia el rack principal.
- 2 puertos libres para ampliaciones, impresoras u otros dispositivos.
Cada ordenador se conectará al switch de su fila mediante un cable Ethernet Cat 6.

El switch de cada fila se conectará a una roseta RJ45 situada debajo o cerca de las mesas. Esa roseta estará cableada hasta el rack principal, donde se conectará al patch panel y posteriormente al switch central.

Esquema de una fila:
PC 1 ─────┐
PC 2 ─────┤
PC 3 ─────┤
PC 4 ─────┼── Switch de 8 puertos
PC 5 ─────┘          │
                     │ Cable Cat 6
                     ▼
               Roseta RJ45
                     │
            Cableado estructurado
                     │
                     ▼
             Patch panel (rack)
                     │
                     ▼
              Switch central


Se recomienda utilizar cableado Cat 6 para conseguir una conexión Gigabit estable y permitir futuras ampliaciones.

6. Rack principal de comunicaciones
El rack será el punto central de la infraestructura de comunicaciones del aula. En él se instalarán todos los dispositivos que permiten gestionar, proteger y distribuir la red.
Componentes del rack
Elemento	Función
Router/ONT	Recibir la conexión a Internet
Firewall	Filtrar conexiones y proteger la red
Switch central	Distribuir la conexión a las filas
Patch panel	Organizar el cableado de las rosetas
Servidor	Gestionar los servicios de red
UPS/SAI	Proteger los equipos frente a cortes eléctricos
Rack	Organizar y proteger todos los componentes

Se colocarán los equipos de forma ordenada, identificando cada puerto y cada cable mediante etiquetas, por ejemplo: F1-UPLINK, F2-UPLINK, F3-UPLINK, F4-UPLINK y PROFESOR.

7. Servicios de red incluidos
El aula digitalizada dispondrá de diferentes servicios de red para que los ordenadores puedan conectarse, comunicarse, acceder a Internet y utilizar recursos compartidos.


1. DHCP — Asignación automática de IP

Asignará automáticamente a cada ordenador una dirección IP, máscara de subred, puerta de enlace y servidor DNS, evitando configurar manualmente cada equipo.

2. DNS — Resolución de nombres

Traducirá nombres de dominio, como www.google.com, a direcciones IP para facilitar el acceso a páginas web y servicios.

3. Firewall — Seguridad de red

Controlará el tráfico entrante y saliente, bloqueará conexiones no autorizadas, permitirá las conexiones necesarias y aplicará reglas de seguridad.
4. Servidor de archivos

Permitirá almacenar, compartir y organizar documentos, actividades, ejercicios y recursos educativos para alumnos y profesores.
5. Servicio de directorio (AD o LDAP)

Permitirá gestionar usuarios, contraseñas, permisos y equipos desde un punto central, especialmente útil si se utiliza Windows.

6. Servicio de impresión

Gestionará una impresora compartida en la red, permitiendo que los alumnos y el profesor puedan imprimir documentos con permisos controlados.

7. Monitorización de red

Permitirá comprobar el estado de los switches, ordenadores, servidor y conexión a Internet, así como detectar fallos.

8. NTP — Sincronización horaria

Sincronizará la hora de todos los dispositivos de la red, necesaria para registros, seguridad y administración.



Servicios adicionales recomendados
- VLAN: separación lógica de la red entre alumnos, profesor, servidores y administración.
- Wi-Fi: conexión inalámbrica para dispositivos portátiles, tablets y otros equipos.
- Copias de seguridad: respaldos de los documentos y de la configuración del servidor.
- Gestión remota: administración de ordenadores y actualizaciones de software.
- Portal educativo: acceso a plataformas educativas locales o web.
8. Plan de direccionamiento IP y VLAN
Para mejorar la seguridad y la organización, se dividirá la red en varias VLAN (redes virtuales).
VLAN	Nombre	Red IP	Uso
VLAN 10	ALUMNOS	192.168.10.0/24	Ordenadores de los alumnos
VLAN 20	PROFESOR	192.168.20.0/24	Ordenador del profesor
VLAN 30	SERVIDORES	192.168.30.0/24	DHCP, DNS, archivos
VLAN 40	GESTIÓN	192.168.40.0/24	Administración de switches y equipos
VLAN 50	WIFI	192.168.50.0/24	Dispositivos inalámbricos

La puerta de enlace de cada VLAN estará configurada en el firewall, que permitirá o bloqueará la comunicación entre las distintas redes.
Ejemplo de asignación de direcciones
Dispositivo	IP
Firewall VLAN 10	192.168.10.1
Firewall VLAN 20	192.168.20.1
Firewall VLAN 30	192.168.30.1
Firewall VLAN 40	192.168.40.1
Servidor DHCP/DNS	192.168.30.10
Servidor de archivos	192.168.30.20
Switch central	192.168.40.2
Switch fila 1	192.168.40.11
Switch fila 2	192.168.40.12
Switch fila 3	192.168.40.13
Switch fila 4	192.168.40.14
PC profesor	DHCP VLAN 20
PCs alumnos	DHCP VLAN 10

Los ordenadores de los alumnos obtendrán las IP automáticamente mediante DHCP, por ejemplo, dentro del rango 192.168.10.100 – 192.168.10.220.

El servidor DHCP tendrá configurados diferentes ámbitos de direcciones para las distintas VLAN, utilizando DHCP Relay si el servidor está ubicado en una VLAN diferente.

9. Seguridad de la infraestructura
Para proteger el aula y evitar problemas de seguridad se implementarán las siguientes medidas:
- Firewall para controlar el tráfico de Internet y las conexiones internas.
- Separación entre la VLAN de alumnos y la VLAN del profesor.
- Acceso restringido a la VLAN de servidores.
- Contraseñas seguras para administrar switches, firewall y servidor.
- Bloqueo de puertos de switch que no estén en uso.
- Actualización periódica de los ordenadores y servidores.
- Antivirus o protección de endpoints en los equipos.
- Copias de seguridad periódicas de los datos.
- Protección física del rack mediante llave.
- UPS/SAI para evitar apagados inesperados.
- Filtrado de contenido web, si el firewall lo permite.
- Control de acceso a los archivos compartidos mediante permisos.

10. Esquema general completo
Este sería el esquema lógico final del proyecto:
                       INTERNET
                          │
                    ROUTER / ONT
                          │
                       FIREWALL
                  (NAT / SEGURIDAD)
                          │
                SWITCH CENTRAL (RACK)
          ┌───────────┬────────┼───────────┐
          │           │        │           │
      SERVIDOR    PROFESOR  SWITCH 1   SWITCH 2
      DHCP/DNS      PC        │           │
      ARCHIVOS                 5 PCs       5 PCs
          │
      SWITCH 3                 SWITCH 4
          │                       │
        5 PCs                   5 PCs

  Cableado estructurado Cat 6 mediante rosetas,
  patch panel y canaletas debajo de las mesas.


11. Resultado final del proyecto
Con esta transformación se conseguirá convertir el aula convencional en un aula digitalizada que dispone de:
- 21 ordenadores conectados a la red.
- Conectividad Gigabit mediante cable Ethernet.
- Un rack principal con servidor, firewall, switch central y patch panel.
- Cuatro switches de acceso, uno para cada fila.
- Cableado estructurado Cat 6 organizado por debajo de las mesas.
- Servicio DHCP para asignar direcciones IP automáticamente.
- Servicio DNS para resolver nombres.
- Servidor de archivos para compartir recursos.
- Gestión centralizada de usuarios y equipos.
- VLAN para mejorar la seguridad y organización.
- Firewall para controlar el acceso a Internet.
- Servicios de impresión, monitorización y copias de seguridad.
Conclusión: La infraestructura propuesta permitirá que los alumnos y el profesor trabajen de forma eficiente, con una conexión estable, segura y centralizada. Además, el diseño será escalable, ya que permitirá añadir nuevos ordenadores, impresoras, puntos de acceso Wi-Fi y otros dispositivos sin tener que modificar toda la instalación.

Si quieres, puedo prepararte también el plano visual del aula con las 4 filas de 5 ordenadores, las rosetas, los switches debajo de las mesas y el rack, como un dibujo técnico para entregar en el proyecto.

