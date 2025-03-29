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
* Espacio de direccionamiento: 172.17x.0.0/16. Para poder encontrar la manera de distribuir el espacio de direccionamiento de forma eficiente usaremos VLANs con VLSM (Variable Length Subnet Mask). Esto nos permite crear VLANs con los requerimientos de tamaño que necesite cada una de las subredes en terminos de clientes o numero de subredes a crear.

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


# Aprendizajes

* ¿Se requiere asignación dinámica y/o estática? ¿Dónde se requiere cada tipo de asignación de direcciones IP?
- Sí, se requieren ambos tipos de asignación. La asignación dinámica mediante DHCP se utiliza en dispositivos cliente como PCs, laptops, tablets y smartphones, ya que estos pueden conectarse y desconectarse frecuentemente. En cambio, la asignación estática se reserva para dispositivos críticos como routers, switches y servidores (DHCP, DNS, Web), que requieren una dirección IP fija para asegurar su disponibilidad y funcionamiento constante dentro de la red.

* ¿La traducción de direcciones debe hacerse de forma dinámica, estática o por puertos?
- Se implementa traducción de direcciones por puertos (PAT) en el router R_SOHO, lo que permite que múltiples dispositivos internos compartan una única dirección IP pública para acceder a Internet. Esta técnica mejora la eficiencia del direccionamiento y es adecuada para entornos SOHO. Además, se utiliza enrutamiento dinámico con el protocolo RIP v2 para facilitar la comunicación entre VLANs y redes remotas sin necesidad de definir rutas manualmente.

* ¿En qué terminales se deben configurar los servicios requeridos?
- Los servicios deben configurarse en:

Router R_SOHO, para NAT, enrutamiento dinámico y direccionamiento por subinterfaces.

Switches SW1, SW2 y SW3, para la segmentación mediante VLANs y la propagación del tráfico.

Servidores, donde se instalan y configuran los servicios de DHCP, DNS y Web (HTTP).

* ¿Qué comando TCP/IP debe utilizar para verificar la asignación correcta de direcciones IP?
- El comando ipconfig en sistemas Windows permite visualizar las configuraciones de red del dispositivo, incluyendo dirección IP, máscara de subred y puerta de enlace predeterminada. Es útil para verificar si un dispositivo recibió correctamente una IP mediante DHCP.


![image](https://github.com/user-attachments/assets/1ac7695a-cfcd-4bae-9b73-98c8133caeaf)
> Fig 3. Comando ipconfig en PC1.

* ¿Qué comando CISCO debe utilizar para verificar la configuración de VLANs?
- El comando show vlan brief muestra el listado de VLANs configuradas en un switch, junto con los puertos asociados y su estado. Es útil para verificar la segmentación lógica de la red.


![image](https://github.com/user-attachments/assets/7d3a3edf-4523-431f-9a71-abdb1aee37d0)
> Fig 4. Comando show vlan brief en SW2.

* ¿Qué comandos TCP/IP debe utilizar para verificar la conectividad entre dispositivos?
- El comando ping permite comprobar la conectividad entre dos dispositivos en la red enviando paquetes ICMP. También se puede utilizar tracert para rastrear la ruta que sigue un paquete hasta su destino. En Packet Tracer, se pueden emular estos comandos o utilizar herramientas de simulación de paquetes.


![image](https://github.com/user-attachments/assets/35d91459-5ba5-4fdc-871c-6901a824107f)
> Fig 5. Comando ping en PC1.

* ¿Los PCs y dispositivos móviles tienen conectividad con su puerta de enlace? ¿Por qué?
- Sí, debido a que se configuraron correctamente las direcciones de gateway para cada VLAN y se distribuyeron automáticamente a través del servidor DHCP, garantizando que los dispositivos puedan alcanzar su puerta de enlace para acceder a otras redes.

* ¿Existe conectividad entre PCs de VLANs distintas? ¿Por qué?
- Sí, existe conectividad gracias a la implementación del enrutamiento dinámico con RIP v2 en el router R_SOHO, lo cual permite el reenvío de paquetes entre diferentes subredes asociadas a las VLANs.

* ¿Qué comando CISCO debe utilizar para verificar la configuración de STP?
- El comando show spanning-tree proporciona información detallada sobre el estado del protocolo STP, incluyendo qué puertos están bloqueados o activos, la prioridad del switch y la topología libre de bucles establecida.

* ¿Cuál Switch fue asignado como puente raíz? ¿Por qué?
- El switch SW3 fue configurado con la prioridad más baja, lo cual lo designa como puente raíz en la topología STP. Esto se hace para controlar el punto central del árbol de expansión y optimizar la red evitando bucles.

* ¿Qué comando TCP/IP debe utilizar para verificar Telnet entre dispositivos?
- El comando telnet [IP_del_dispositivo] permite establecer una conexión remota a través del protocolo Telnet. Si la sesión se inicia correctamente, se confirma que el servicio está activo y accesible en el dispositivo de destino.

* ¿En qué interfaces se deben configurar los protocolos OSPF o EIGRP (no RIP)?
- Este tipo de protocolos deben configurarse en las interfaces WAN o enlaces entre routers, es decir, en aquellas que interconectan distintas redes. En este laboratorio se usa RIP v2, pero OSPF/EIGRP serían aplicables en escenarios más grandes.

* ¿Todos los usuarios pueden acceder a la página web personalizada mediante el nombre de dominio?
- Sí, todos los usuarios tienen acceso gracias a la configuración del servidor DNS, que permite resolver correctamente el nombre del dominio hacia la dirección IP del servidor web ubicado en la red DMZ.

* ¿Requiere algún servicio adicional para el funcionamiento correcto de la red? ¿Cuál y por qué?
- No. La red funciona correctamente con los servicios implementados (DHCP, DNS, NAT y HTTP), cumpliendo los objetivos establecidos sin necesidad de servicios adicionales.