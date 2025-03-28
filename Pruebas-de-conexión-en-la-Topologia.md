## Verificación de Conectividad

### ¿Qué es una Conexión mediante un Ping?
Una **conexión mediante un ping** utiliza el comando `ping` para comprobar la conectividad entre dos dispositivos en una red IP. Este comando emplea el protocolo ICMP (Internet Control Message Protocol) enviando un mensaje "Echo Request" al dispositivo destino y esperando una respuesta "Echo Reply". Es una herramienta esencial para diagnosticar la comunicación en la red SOHO.

### ¿Cómo funciona?
1. El dispositivo origen envía un paquete ICMP "Echo Request" a la IP destino.
2. Si el destino está activo y conectado, responde con un "Echo Reply".
3. Se mide el tiempo de respuesta (latencia) y se verifica la pérdida de paquetes.

### Ejemplo en la Red SOHO
Para verificar la conectividad en nuestra topología, realizamos un ping desde una PC a la dirección IP `172.26.0.11` (por ejemplo, asignada a otra PC o al gateway):

#### Comando Ejecutado
```plaintext
ping 172.26.0.11

C:\>ping 172.26.0.11

Pinging 172.26.0.11 with 32 bytes of data:

Reply from 172.26.0.11: bytes=32 time<1ms TTL=128
Reply from 172.26.0.11: bytes=32 time<1ms TTL=128
Reply from 172.26.0.11: bytes=32 time=1ms TTL=128
Reply from 172.26.0.11: bytes=32 time<1ms TTL=128

Ping statistics for 172.26.0.11:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
```

## 7. Verificación de Conectividad con Send Simple PDU

### ¿Qué es "Send Simple PDU"?
La funcionalidad **"Send Simple PDU"** en Cisco Packet Tracer permite enviar un paquete ICMP (ping) de forma gráfica entre dos dispositivos en el modo de simulación. Es una herramienta rápida para verificar la conectividad en la red sin necesidad de usar la CLI, simulando el tráfico y mostrando su recorrido.

### Procedimiento en Packet Tracer
1. **Configuración Inicial**:
   - Aseguramos que la topología esté correctamente configurada con las VLANs, IPs y enrutamiento según el esquema de direccionamiento.

2. **Modo Simulación**:
   - Cambiamos a "Simulation Mode" desde la interfaz de Packet Tracer.

3. **Enviar un PDU Simple**:
   - Seleccionamos "Add Simple PDU" en la barra de herramientas.
   - Hacemos conexion de un pc con dos pc`s diferente. Uno conectado en la misma Vlan y otro conectado en una Vlan diferente 

4. **Ejecución y Observación**:
   - Usamos "Capture/Forward" para avanzar paso a paso y observar el trayecto del PDU en la red.
   - La lista de eventos mostró el envío del "Echo Request" y la respuesta "Echo Reply".

### Ejemplo de Verificación
Enviamos un PDU desde una PC en VLAN 30 (por ejemplo, IP `172.26.0.10`) hacia el dispositivo con IP `172.26.0.11`:
- **Resultado Exitoso**:
  - En la ventana "User Created PDUs", el estado indicó **"Successful"**.
  - El paquete llegó al destino y regresó, confirmando conectividad.
- **Captura de Event List**:

