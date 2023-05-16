Welcome to the Laboratorio-3---Administraci-n-de-redes wiki!
# **_INTEGRANTES_**

Nicolas David Rincon Canon

Nicolas Santiago Alonso Torres

Juan Pablo Mateus Pardo


# **_LINK VIDEO_**
[https://youtu.be/GrX3nAO77dM](https://youtu.be/GrX3nAO77dM)

# **1. _INTRODUCCIÓN_**

La siguiente wiki tiene el fin de mostrar el procedimiento en el laboratorio No 3 - Gestión de redes y seguridad, en el que se incluya: (1) Síntesis de la metodología seguida para el montaje, configuración y verificación del funcionamiento de la topología en Cisco Packet Tracer; (2) Resultados de configuración y verificación de funcionamiento de la topología; (3) Respuestas a las preguntas formuladas en la sección de procedimiento; (4) Puntos solicitados en la sección de Resultados y Análisis. (5) Retos presentados durante el desarrollo de la práctica; y (6) Conclusiones, recomendaciones y referencias.

Para este laboratorio es necesario recordar los conceptos de redes LAN-WAN y routing IPv6 e IPv4, servicios de SLAAC, OSPF, EIGRP, para su funcionamiento correcto y adecuado.

##  **1.1 _TOPOLOGÍA_**
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78219039/8d4c4462-ffd9-4826-9f77-22a96aceec61)

## **1.2 _Configuración y verificación de la topología_**
Para la realización de este laboratorio es necesario agregar todos los componentes solicitados en la guía del laboratorio 3 Cisco Packet Tracer. Dentro de la aplicación empleamos los siguientes componentes:

* 8 PCs
* 6 Routers (2811 - con tarjetas WIC-2T)
* 6 Switches (2960)
* Multilayer switch (3650)
* 3 Servidores

Fue imprescindible realizar la configuración básica de todos los componentes mencionados anteriormente, teniendo como referente los conocimientos previos, pero para la configuración del multilayer switch fue necesario buscar información sobre este procedimiento.

# **2. _PROCEDIMIENTO_**

Se realizo la configuración de todos los elementos anteriores, con el conocimiento previo adquirido, se replicó la topología presentada por en la guía, la cual incluía dos intranets IPv6 con sus propias subredes, una zona desmilitarizada (DMZ) con dos servidores diseñados para alojar servicios de web, y una zona de amplia área de red (WAN) IPv4 a la que ambas intranets tenían acceso.

# **3. DISEÑO ESTRUCTURADO**

Para la elaboración de este laboratorio tuvimos que responder a ciertas preguntas relacionadas con la red; cada una de estas preguntas nos ayudo a aclarar, entender e infirir ciertos aspectos importantes para la creación de este proyecto tales como: ¿Dónde se deben almacenar las IPs?¿Cuantos host necesita cada subnet y cuantos dispositivos pertenecen a cada una?, además tambien se necesitaba saber cuantas subnets se necesitan en la topología?.


![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78219039/29bfad28-f98e-4ca7-a411-1d61284dcbc0)

Ahora si hablamos en terminos de la cantidad de IPs en IPv6 publicas podemos decir que nos quede una cantidad extremadamente grande haciendonos perder IPs usables por rango.

Como podemos ver en las especificaciones de la topología para las dos intranets es necesario 3 subnets en IPv6, cada una contiene 950 host; además  para el DMZ se necesitan 6 host ya que esta conformado por 1 interfaz del router R1_BOG, la interfaz del switch DMZ y los servidores WEB Y DNS.

Para las interfaces y para los servidores de los switches fue necesario asignarles direcciones de red de manera estática, logrando que la administración y el acceso sea mucho más eficaz y facil; y para la mayoria de los nodos terminales se prefirio darles un direccionamiento dinámico, ya que de esta manera se asigna IPs de manera automática y permite una administración más sencilla.
Stateless DHCP con EUI-64 fueron las configuraciones escogidas para este laboratorio permitiendonos que sea el router quien asigne el prefijo de red y el default gateway y que sea un servidor DHCPv6 quien asigne la información restante.

la OSPFv3 fue utilizada para la intranet BOG y EIGRPv6 para la intranet MAD, de esta manera para la WAN se uso OSPF y EIGRP como fue asignado en los requerimientos dados en la archivo del tercer laboratorio de administración de redes, creando un uso paralelo de varias rutas estáticas para redirigir el tráfico. El WAN IPv4 fueron necesarias solamente dos IPs ya que son enlaces punto a punto.

## **3.1_CONFIGURACIÓN DEL MLSW_**

### **3.1.1 MLSW(config)#: hostname MLSW:**

Aquí se  indica que el dispositivo de red se encuentra en modo de configuración y esperando a recibir una entrada del usuario. "hostname MLSW" es el comando que se introduce en la consola para cambiar el nombre del host a "MLSW".

### **3.1.2  MLSW(config)#: enable secret cisco:**

Se escribe el comando "enable secret" para establecer una contraseña secreta.


### **3.1.3 MLSW(config)#: ipv6 unicast-routing:**

El comando "ipv6 unicast-routing" se utiliza en dispositivos de red para habilitar el enrutamiento IPv6 y permite que el dispositivo enrute paquetes IPv6 unicast en la red. 

### **3.1.4 MLSW(config)#: no ip domain-lookup:**

El comando "no ip domain-lookup" en la configuración de un dispositivo de red impide que el dispositivo intente resolver nombres de dominio no válidos o no existentes. Esto ayuda a evitar retrasos y problemas de rendimiento en la red. En cambio, el dispositivo simplemente devuelve un mensaje de error inmediato cuando se ingresa un nombre de dominio no válido.

### **3.1.5 MLSW(config)#: ipv6 unicast-routing**<br>

"ipv6 unicast-routing" es un comando que habilita el enrutamiento unicast IPv6 en dispositivos de red Cisco. 

### **3.1.6 MLSW(config)#: vtp mode transparent**

"vtp mode transparent" establece el modo VTP del dispositivo en "transparente", lo que significa que no propaga información de VTP a través de sus puertos troncales y solo acepta configuraciones de VLAN localmente.

### 3.1.7 MLSW(config)#:line con 0
                     password cisco
                     login

Aquí se indica que se va a configurar la línea de consola 0 del dispositivo. "password cisco" establece la contraseña "cisco" para la línea de consola 0, lo que significa que será necesaria esta contraseña para acceder a la consola del dispositivo. "login" indica que se requerirá un nombre de usuario y una contraseña para acceder a la línea de consola.

## 3.2 _CONFIGURACIÓN VLANS_
### 3.2.1.  MLSW(config)#: vlan 25
                     name Tresury

Este comando configura una nueva VLAN en el switch MLSW y la nombra "Tresury". El número de la VLAN es 25.

### 3.2.2  MLSW(config)#: vlan 100
                  name Vice

Esto es un comando de configuración en un switch Cisco que define una nueva VLAN con el número de identificación 100 y le asigna el nombre "Vice". El prefijo "MLSW(config)#" indica que se está trabajando en modo de configuración global en un switch que usa el protocolo MLS (Multi-Layer Switching).

### 3.2.3.  MLSW(config)#: interface Vlan1
                  ipv6 address 2001:1200:B3:1::2/64

La línea de configuración "MLSW(config)#: interface Vlan1 ipv6 address 2001:1200:B3:1::2/64" establece la dirección IPv6 de la interfaz VLAN1 en un dispositivo de red. La dirección IPv6 asignada es "2001:1200:B3:1::2" con una máscara de subred de 64 bits. Esta configuración es necesaria para habilitar la comunicación IPv6 en la red.


## 3.3_CONFIGURACIÓN PUERTOS_
### 3.3.1 MLSW(config)#: int range g1/0/1-5
                  switchport mode trunk

El comando "int range g1/0/1-5" se utiliza para seleccionar el rango de interfaces de la capa 2 que se desea configurar. En este caso, se seleccionan las interfaces desde la 1 a la 5 del puerto GigabitEthernet 1/0. Luego, el comando "switchport mode trunk" se utiliza para establecer el modo de la interfaz seleccionada como troncal, lo que permite que la interfaz pueda transportar múltiples VLAN a través de ella.

### 3.3.2 MLSW(config)#: int range g1/6-12
                  switchport access vlan 25
                  switchport mode access
                  switchport nonegotiate

El comando "int range g1/6-12" configura una serie de interfaces de switch del puerto 6 al 12 del grupo 1. Luego, los comandos "switchport access vlan 25" y "switchport mode access" configuran el modo de acceso y la VLAN 25 para las interfaces. Finalmente, el comando "switchport nonegotiate" desactiva la negociación automática en las interfaces. En resumen, estos comandos configuran varias interfaces de switch en modo de acceso con una VLAN específica y desactivan la negociación automática.


Dándonos como resultado la siguiente tabla de direccionamiento IP:
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78219039/b7b49c81-0ff0-4b85-aa12-f006f6774cac)
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78219039/bd543e11-1630-4fc3-8544-efaff13f0b5a)

# 4. Configuración de los servidores Web y DNS: 
### 4.1 Web:
Se configuran y se dejan activados los servicios HTTP y HTTPS.
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/d4ca8090-0f79-4898-998f-7567ff794b23)

Se procedió a subir la pagina web personalizada.
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/869c262e-6f51-425b-9b8e-b56c0d4e2539)
### 4.2 DNS:

Se activo el servicio DNS, agregando el dominio de la pagina con las iniciales de los integrantes del equipo.
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/ba904de5-e8d0-4c81-bb17-01bc5aa992b0)

# 5. Redes Virtuales, Puertos de Conexión, Servidor de Configuración Dinámica de Hosts y Protocolo de Árbol de Extensión.
### 5.1 Router R1_BOG vlan:
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/4f420cec-b1e8-4505-a8d5-b35eea351632)
Se identifican las VLANs y direcciones IP necesarias para la Red BOG.

### 5.2 Router R2_ESP Vlan:
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/89a4cd95-0d39-4629-b54d-988af0b5664b)

Se pueden observar las VLANs y direcciones IP necesarias para la red ESP
### 5.3 STP Switches.
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/8abe6a7f-94de-4a95-b47a-1898020ad89d)

Lo anterior se verifico en todos los switches.

### 5.4 DHCP
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/a3ec390b-f33b-46b8-b276-1b76998adb64)

Se puede observar la asignación adecuada de todos los componentes por parte del servidor DHCPv6.

![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/def3a226-e409-4ef8-8904-bfb75c0c1f15)

Configuración del servidor con IPv6.

![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/901ae1d7-497a-41fc-a8e8-345fa568d9ab)

Configuración del router con IPv6.

### 5.5 Dual Stack y Tunneling
### Tunneling ISP_BOG y ISP_ESP
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/149cc5b6-28d5-4ad1-a086-b0e060eee7bb)
### Dual Stack 
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/c35da074-3b85-4697-bd9b-999eb2b877c5)

### 5.6 EIGRP:
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/33b0b567-d6bd-48d7-87e3-1807d253d482)
Aquí podemos observar que, mediante el comando EIGRP ya conoce la topología.
### 5.7 OSPF:
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/1ad1a8aa-5d5c-4156-b447-cadeffe28a86)
 
### 5.8 ACCESS LIST:
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78420439/6b5a3d59-3137-46a7-b766-9542385825e4)







# **_DESAFIO_**
Como retos podemos decir que la construcción de un red empresarial implementada en IPv6 e IPv4 fue uno de los retos más grandes, ya que la creación de 4 redes las cuales 3 utilizaban IPv6 y la red que intercomunicaba 2 de las redes IPv6 es IPv4. Implementar los metodos de Dual Stack y Tunneling fue otro de los retos más grandes haciendo que sea necesario investigar por autonomia para poder aclarar las preguntas generadas mientras se realizaba el proyecto y por ultimo el reto más grande fue afianzar nuestras habilidades y corregir nuestros errores encontrados en los laboratorios pasados, ya que nuestro desempeño anteriormente fue muy bajo.

# **_CONCLUSIÓN_**
En el laboratorio se llegó a la conclusión de que uno de los retos fue retomar, repasar y aprender más sobre los temas vistos en comunicación de redes del semestre pasado y los temas vistos en lo que llevamos de este semestre, además nos dimos cuenta de que realizar este tipo de laboratorios nos ayuda para afianzar nuestros conocimientos y a utilizar los temas como tunneling, IPv6, protocolos dinámicos, entre otros. Por último nos enfrentamos a nuevos retos y mirar la solución de diferentes problemas que aún no se habían visto.

# **_REFERENCIAS_**

1). Juan M. Lopez King, 2186 Notas de Clase Administración de Redes, Lecture 1, Jan-2023. Available: [https://unisabanaedu.sharepoint.com/r/sites/Section_37300134612186/SiteAssets/2186%20PERIODO%202023-1%20ADMINISTRACION%20DE%20REDES%20Notebookd=wf53b990c0dd740d49b14a4e13d51a5ef&csf=1&web=1&e=47W75j] [Accessed 4-Mar-2023]
2). Juan M. Lopez King, 2186 Notas de Clase Administración de Redes, Lecture 6, Mar-2023. Available: [https://unisabanaedu.sharepoint.com/r/sites/Section_37300134612186/SiteAssets/2186%20PERIODO%202023-1%20ADMINISTRACION%20DE%20REDES%20Notebook?d=wf53b990c0dd740d49b14a4e13d51a5ef&csf=1&web=1&e=43VQwp] [Accessed 4-Mar-2023]