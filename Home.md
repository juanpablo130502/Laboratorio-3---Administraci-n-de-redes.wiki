Welcome to the Laboratorio-3---Administraci-n-de-redes wiki!
# **_INTEGRANTES_**

Nicolas David Rincon Canon

Nicolas Santiago Alonso Torres

Juan Pablo Mateus Pardo


# **_LINK VIDEO_**

# **_INTRODUCCIÓN_**

La siguiente wiki tiene el fin de mostrar el procedimiento en el laboratorio No 3 - Gestión de redes y seguridad, en el que se incluya: (1) Síntesis de la metodología seguida para el montaje, configuración y verificación del funcionamiento de la topología en Cisco Packet Tracer; (2) Resultados de configuración y verificación de funcionamiento de la topología; (3) Respuestas a las preguntas formuladas en la sección de procedimiento; (4) Puntos solicitados en la sección de Resultados y Análisis. (5) Retos presentados durante el desarrollo de la práctica; y (6) Conclusiones, recomendaciones y referencias.

Para este laboratorio es necesario recordar los conceptos de redes LAN-WAN y routing IPv6 e IPv4, servicios de SLAAC, OSPF, EIGRP, para su funcionamiento correcto y adecuado.

## **_TOPOLOGÍA_**
Durante el laboratorio, se replicó la topología presentada por en la guía, la cual incluía dos intranets IPv6 con sus propias subredes, una zona desmilitarizada (DMZ) con dos servidores diseñados para alojar servicios de web, y una zona de amplia área de red (WAN) IPv4 a la que ambas intranets tenían acceso.
![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78219039/8d4c4462-ffd9-4826-9f77-22a96aceec61)

# **_PROCEDIMIENTO_**
El primer paso fue incorporar todos los componentes solicitados en la topología en Cisco Packet Tracer, incluyendo la adición de interfaces adicionales, como puertos, y conectar todas las interfaces, tal como se muestra en la imagen de la topología proporcionada.

**MATERIALES:**
* 8 Pc's
* 1 Multilayer Switch 3650
* 2 Servidores
* 6 Switches 2960 
* 6 Switches 2811

# **_DISEÑO ESTRUCTURADO_**

Para la elaboración de este laboratorio tuvimos que responder a ciertas preguntas relacionadas con la red; cada una de estas preguntas nos ayudo a aclarar, entender e infirir ciertos aspectos importantes para la creación de este proyecto tales como: ¿Dónde se deben almacenar las IPs?¿Cuantos host necesita cada subnet y cuantos dispositivos pertenecen a cada una?, además tambien se necesitaba saber cuantas subnets se necesitan en la topología?.

(IMAGEN DE LA TABLA DE SUBNETEO EN IPV6)


# **_CONCLUSIÓN_**



# **_DESAFIO_**


1. Durante la configuración de los servicios de red IPv6 stateless DHCPv6, SLAAC y ACL en la red empresarial, se encontró que es esencial para garantizar el correcto funcionamiento de las direcciones IP de cada red. Para resolver el problema de tener una gran cantidad de hosts, se optó por implementar stateful DHCPv6, lo que permitió llevar un seguimiento más eficiente de las direcciones asignadas. Sin embargo, durante la configuración, se presentaron problemas relacionados con las VLANs en la red, lo que dificultó en algunos casos la obtención de información precisa de la red, como la configuración del servidor DNS o la asignación de direcciones IP de una VLAN a otra.


# **_REFERENCIAS_**

* Cisco - Catalyst 3650 Switch IPv6 Configuration Guide - IPv6 First-Hop Security [Cisco Catalyst 3650 Series Switches] - Chapter 11: https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3650/software/release/3se/ipv6/configuration_guide/b_ipv6_3se_3650_cg/b_ipv6_3se_3650_cg_chapter_0111.html
* Cisco. "SNMP Support". Cisco IOS SNMP Configuration Guide, Release XE 16. Disponible en: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/xe-16/snmp-xe-16-book/nm-snmp-cfg-snmp-support.html.
* Cisco IOS SNMP Configuration Guide, Release XE 16 - Configuring SNMP Support [Cisco IOS XE 16]
(https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/xe-16/snmp-xe-16-book/nm-snmp-cfg-snmp-support.html)
* Cisco IOS Security Configuration Guide, Release XE 16 - Configuring IPv6 over IPv4 GRE Tunnels for VPNs with IPSec https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_vpnips/configuration/xe-16/sec-sec-for-vpns-w-ipsec-xe-16-book/sec-ipv6-ipv4-gre.html