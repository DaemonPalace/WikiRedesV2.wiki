# Resultados Obtenidos

Durante el desarrollo del laboratorio de redes, logramos implementar exitosamente una red SOHO funcional, segmentada mediante VLANs, con direccionamiento eficiente a través de VLSM, y conectividad asegurada mediante enrutamiento dinámico. Se integraron correctamente los dispositivos de red (routers, switches, access points y servidores) y se configuraron los servicios esenciales como DHCP, DNS, NAT y Web.

La asignación dinámica de direcciones IP mediante DHCP permitió que los dispositivos cliente se conectaran a la red sin necesidad de configuración manual, mientras que los dispositivos críticos como servidores y equipos de infraestructura recibieron direcciones estáticas para garantizar su disponibilidad. El protocolo RIP v2 facilitó el enrutamiento entre las distintas VLANs y redes externas, mientras que la traducción de direcciones mediante PAT permitió el acceso simultáneo de múltiples dispositivos a Internet a través de una sola IP pública.

La segmentación de la red mediante VLANs se verificó mediante el comando show vlan brief, y se confirmó la conectividad entre dispositivos tanto dentro como fuera de sus respectivas subredes con comandos como ping y tracert. El comando show spanning-tree demostró que STP estaba activo, previniendo bucles en la topología. También se logró acceso remoto a los dispositivos mediante Telnet, evidenciando una correcta configuración de acceso remoto seguro.

# Conclusiones

La implementación de VLANs junto con el uso de VLSM permitió una segmentación lógica y eficiente de la red, aprovechando al máximo el espacio de direccionamiento IPv4 disponible.

La combinación de asignación dinámica para dispositivos cliente y estática para equipos críticos garantizó un equilibrio entre flexibilidad operativa y estabilidad en la conectividad.

El protocolo de enrutamiento RIP v2 facilitó la comunicación entre las distintas subredes sin necesidad de rutas estáticas, cumpliendo adecuadamente con los requerimientos de conectividad del laboratorio.

La configuración de PAT (Port Address Translation) resultó ser una solución efectiva y sencilla para permitir el acceso a Internet desde múltiples dispositivos internos utilizando una única dirección IP pública.

La correcta implementación del protocolo STP aseguró una red estable, sin bucles, y con capacidad de recuperación ante fallos en la topología de capa 2.

El uso de herramientas como ping, ipconfig, telnet y comandos de verificación como show permitió comprobar fácilmente el correcto funcionamiento de los servicios configurados en la red.