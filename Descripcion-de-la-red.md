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
| 65   | Serv. / TS | 254      | 172.26.8.0    | 255.255.255.0 (/24)   | 172.26.8.10 – 172.26.8.254        | 172.26.8.1       | 172.26.8.255     |
| 99   | Nativa     | 254      | 172.26.12.0   | 255.255.255.0 (/24)   | 172.26.12.10 – 172.26.12.254      | 172.26.12.1      | 172.26.12.255    |


## Aprendizajes
* Donde se debe aplicar un
 