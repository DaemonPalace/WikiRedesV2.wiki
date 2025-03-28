# Topologia de red

## Dispositivos utilizados

Hemos recreado la topologia propuesta en la sala de redes utilizando los siguientes dispositivos:

* Router Cisco 2811
* Switch Cisco 2960
* WLC 3504 (Wireless LAN Controller)
* LAP 3702i (Access Point)
* Servidor Web/DNS/DHCP
* PCs, laptops, impresoras, smartphones

![image](https://github.com/user-attachments/assets/447269a2-cabc-49b1-a1e0-30afa86f8254)
> Fig 2. Topologia logica en la sala de redes.

## Subneteo - red SOHO

Se nos pide asignar las IPs del siguiente espacio de direccionamiento de forma que se cumplan los requisitos pedidos por cada VLAN.
* Espacio de direccionamiento: 172.17x.0.0/16 donde la x cambia para cada VLAN. Para poder encontrar la manera de distribuir el espacio de direccionamiento de forma eficiente usaremos VLANs con VLSM (Variable Length Subnet Mask). Esto nos permite crear VLANs con los requerimientos de tamaño que necesite cada una de las subredes en terminos de clientes o numero de subredes a crear.

vlan 30, 1022 usuarios, submascara 255.255.252.0/22