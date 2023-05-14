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

# **_DISEÑO ESTRUCTURADO_**

Para la elaboración de este laboratorio tuvimos que responder a ciertas preguntas relacionadas con la red; cada una de estas preguntas nos ayudo a aclarar, entender e infirir ciertos aspectos importantes para la creación de este proyecto tales como: ¿Dónde se deben almacenar las IPs?¿Cuantos host necesita cada subnet y cuantos dispositivos pertenecen a cada una?, además tambien se necesitaba saber cuantas subnets se necesitan en la topología?.


![image](https://github.com/juanpablo130502/Laboratorio-3---Administraci-n-de-redes/assets/78219039/29bfad28-f98e-4ca7-a411-1d61284dcbc0)

Ahora si hablamos en terminos de la cantidad de IPs en IPv6 publicas podemos decir que nos quede una cantidad extremadamente grande haciendonos perder IPs usables por rango.

Como podemos ver en las especificaciones de la topología para las dos intranets es necesario 3 subnets en IPv6, cada una contiene 950 host; además  para el DMZ se necesitan 6 host ya que esta conformado por 1 interfaz del router R1_BOG, la interfaz del switch DMZ y los servidores WEB Y DNS.

Para las interfaces y para los servidores de los switches fue necesario asignarles direcciones de red de manera estática, logrando que la administración y el acceso sea mucho más eficaz y facil; y para la mayoria de los nodos terminales se prefirio darles un direccionamiento dinámico, ya que de esta manera se asigna IPs de manera automática y permite una administración más sencilla.




# **_CONCLUSIÓN_**

En conclusión se logró exitosamente completar el laboratorio, alcanzando los objetivos de diseño estructurado, subneteo y selección de protocolos como InterVLAN, enrutamiento dinámico y redistribución de protocolos. También se fortalecieron conocimientos previos y se adquirieron nuevos conceptos en migración, redistribución y enrutamiento dinámico, y se resaltó la importancia de la documentación y la toma de decisiones en la resolución de problemas. Además, se hizo hincapié en la necesidad de implementar herramientas de seguridad como IPsec VPN y gestión de dispositivos para simplificar la administración de redes. Por último, se identificaron algunos errores generados por Packet Tracer y se reiteró la relevancia de la experiencia práctica en la formación de profesionales integrales en redes.

# **_DESAFIO_**
1. Mientras se configuraban los servicios de red IPv6 stateless DHCPv6, SLAAC y ACL en la red empresarial, se determinó que era crucial para asegurar el correcto funcionamiento de las direcciones IP en cada red. Para acomodar una gran cantidad de hosts (hasta 950), se optó por implementar stateful DHCPv6, lo que permitió un seguimiento más eficiente de las direcciones asignadas. Sin embargo, durante la configuración, surgieron problemas relacionados con las VLANs en la red, lo que obstaculizó la obtención de información precisa de la red, como la configuración del servidor DNS o la asignación de direcciones IP de una VLAN a otra.



# **_REFERENCIAS_**