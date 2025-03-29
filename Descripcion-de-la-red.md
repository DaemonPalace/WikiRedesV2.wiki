# Topologia de red

## Descripcion general

La topología lógica presentada en la Fig. 2 representa una red de tipo SOHO (Small Office/Home Office) interconectada a través de routers de la serie 2811 y switches de capa 2 modelo 2960, conectados mediante enlaces seriales y troncales. La red se subdivide en múltiples VLANs que agrupan dispositivos según su función o ubicación, con acceso a servicios como DHCP, DNS, Web y conectividad hacia Internet.

En la topología propuesta, el protocolo DHCP cumple un rol esencial al asignar direcciones IP de forma dinámica a los dispositivos conectados en cada VLAN, centralizando esta función en un servidor ubicado en la VLAN 65. Por su parte, el protocolo STP (Spanning Tree Protocol) se encarga de prevenir bucles en la capa de enlace, seleccionando de forma automática rutas activas y bloqueando enlaces redundantes, lo que asegura estabilidad y redundancia sin colisiones. Finalmente, se emplea RIP v2 (Routing Information Protocol) como protocolo de enrutamiento dinámico entre los routers de borde, permitiendo el intercambio eficiente de rutas y la conectividad entre subredes locales y servicios externos a través de actualizaciones periódicas y enrutamiento por conteo de saltos.


![image](https://github.com/user-attachments/assets/447269a2-cabc-49b1-a1e0-30afa86f8254)
> Fig 2. Topologia logica en la sala de redes.

## Dispositivos utilizados

Hemos recreado la topologia propuesta en la sala de redes utilizando los siguientes dispositivos:

* Router Cisco 2811
* Switch Cisco 2960
* WLC 3504 (Wireless LAN Controller)
* LAP 3702i (Access Point)
* Servidor Web/DNS/DHCP
* PCs, laptops, impresoras, smartphones

## Subneteo - red SOHO

Se nos pide asignar las IPs del siguiente espacio de direccionamiento de forma que se cumplan los requisitos pedidos por cada VLAN.
* Espacio de direccionamiento: 172.17x.0.0/16 donde la x cambia para cada VLAN. Para poder encontrar la manera de distribuir el espacio de direccionamiento de forma eficiente usaremos VLANs con VLSM (Variable Length Subnet Mask). Esto nos permite crear VLANs con los requerimientos de tamaño que necesite cada una de las subredes en terminos de clientes o numero de subredes a crear.

### Proceso de subneteo

Ya que usamos VLSM para crear subredes con distintos tamaños de espacios de direccionamiento, heos de decidir las mascaras de subred para cada una de estas. Tomemos la subred 30 Guest. Se nos informa que se necesitan 1022 hosts conectados a la red, lo cual al pasarlo a binario es igual a 1111111110, contando el numero de bits nos da 10, y si se lo restamos a los 32 bits de una IP en el protocolo IPv4 nos da una mascara de subred de /22. Para verificar el tamaño podemos resolver 2^10 - 2 que nos da los 1022 usuarios deseados. 

Ahora separamos las primeras 1024 IPs de nuestro espacio de direccionamiento para nuestra dirección de red, nuestros 1022 hosts y una direccion de broadcast para la VLAN. Por ejemplo la VLAN 30 Guest toma las IPs de 172.26.0.0 hasta 172.26.3.255, siendo 172.26.0.1 la IP de la subred y 172.26.3.255 la IP de broadcast. Se puede hacer esto para las demas IPs para generar la siguiente tabla de direccionamiento.

| VLAN | Nombre     | Usuarios | Network IP    | Máscara              | Rango de IPs disponibles          | Default Gateway | Broadcast IP     |
|------|------------|----------|---------------|-----------------------|-----------------------------------|------------------|------------------|
| 30   | Guest      | 1022     | 172.26.0.0    | 255.255.252.0 (/22)   | 172.26.0.10 – 172.26.3.254        | 172.26.0.1       | 172.26.3.255     |
| 50   | Internal   | 1022     | 172.26.4.0    | 255.255.252.0 (/22)   | 172.26.4.10 – 172.26.7.254        | 172.26.4.1       | 172.26.7.255     |
| 65   | Service    | 254      | 172.26.8.0    | 255.255.255.0 (/24)   | 172.26.8.10 – 172.26.8.254        | 172.26.8.1       | 172.26.8.255     |
| 99   | Nativa     | 254      | 172.26.12.0   | 255.255.255.0 (/24)   | 172.26.12.10 – 172.26.12.254      | 172.26.12.1      | 172.26.12.255    |

### Asignacion de puertos

Los siguientes puertos en cada switch se configuran para la respectiva VLAN:

| VLAN | Nombre     | Puertos  |
|------|------------|----------|
| 30   | Guest      | 1-8      |
| 50   | Internal   | 9-16     |
| 65   | Service    | 17-20    |
| 99   | Nativa     | 21-24    |


## Aprendizajes
¿Se requiere asignación dinámica y/o estática? ¿Dónde se requiere cada tipo de asignación de direcciones IP?

Se requieren ambos tipos de asignacion ya que diferentes dispositivos tienen diferentes caracteristicas. En una SOHO tiene sentido usar DHCP ya que los dispositivos pueden ser intermitentes y no permanecer conectados a la red constantemente, mientras que un servidor WEB o DNS, o un dispositivo de red como un router o un switch si requiere de acceso constante y estatico, por lo que es razonable usar una direccion estatica.

¿La traducción de direcciones debe hacerse de forma dinámica, estática o por puertos?

En el proyecto se implementa enrutamiento dinámico mediante el protocolo RIP v2 en el router R_SOHO, lo que permite la comunicación automática entre las distintas VLANs y otras redes conectadas, facilitando el intercambio de rutas sin necesidad de configuraciones estáticas. Adicionalmente, para permitir el acceso de múltiples dispositivos internos a Internet, se utiliza traducción de direcciones por puertos (PAT), que permite que todos los clientes compartan una única IP pública al salir a la red externa.

¿En qué terminales se deben configurar los servicios requeridos?

Los servicios requeridos deben de configurarse en el router R_SOHO, y en los switches SW1, SW2, SW3 para la parte de direccionamiento y enrutamiento, y en los servidores para los servicios WEB, DNS o DHCP.

¿Qué comando TCP/IP debe utilizar para verificar la asignación correcta de direcciones IP?

El comando ipconfig nos deja verificar la informacion de nuestras conexiones de red, ya sea por una red Ethernet cableada o una conexión inalambrica Bluetooth o WiFi.



¿Qué comando CISCO debe utilizar para verificar la configuración de VLANs?

El comando que nos deja vuisualizar la informacion de las VLANs configuradas en los dispositivos es show vlan brief.

¿Qué comandos TCP/IP debe utilizar para verificar la conectividad entre dispositivos?

El comando de ping nos permite verificar la conexión entre dos dispositivos y podemos hacer uso de los packets de cisco para probar la conectividad mandando paquetes de manera emulada.

¿Los PCs y dispositivos móviles tienen conectividad con su puerta de enlace? ¿Por qué?

Sí, porque se configuraron correctamente los gateways por VLAN y se asignaron vía DHCP.

¿Existe conectividad entre PCs de VLANs distintas? ¿Por qué?

Sí, gracias al enrutamiento dinámico (RIP v2) implementado en R_SOHO.

¿Qué comando CISCO debe utilizar para verificar la configuración de STP?

El comando show spanning-tree nos muestra la informacion del protocolo, como que puertos estan bloqueados o disponibles, y tambien evita los bucles en la red.

¿Cuál Switch fue asignado como puente raíz? ¿Por qué?

El switch SW3, configurado con la prioridad más baja para controlar la topología STP.

¿Qué comando TCP/IP debe utilizar para verificar Telnet entre dispositivos?

El comando telnet <ip> se utiliza para establecer una conexión remota hacia otro dispositivo en la red a través del protocolo Telnet, permitiendo acceder a su línea de comandos desde un terminal.

¿En qué interfaces se deben configurar los protocolos OSPF o EIGRP (no RIP)?

El protocolo ded enrutamiento se configura en los enlaces o interfaces de enlace WAN entre routers.

¿Todos los usuarios pueden acceder a la página web personalizada mediante el nombre de dominio?

Si, debido a la correcta resolución de nombres por el servidor DNS y el enrutamiento configurado.

¿Requiere algún servicio adicional para el funcionamiento correcto de la red? ¿Cuál y por qué?

No, los servicios DHCP, DNS, NAT, y Web cubren los requerimientos de la red.
 