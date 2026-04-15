# dmz-lab
Este proyecto consiste en la creación de una red segmentada con una Zona Desmilitarizada (DMZ) utilizando Cisco Packet Tracer.

Permitir el acceso a un servidor web desde una red externa, garantizando que la red interna permanezca protegida mediante el uso de NAT y ACLs.

La red está dividida en tres segmentos:

LAN interna → 192.168.1.0/24
DMZ → 192.168.2.0/24
Red externa → 192.168.3.0/24

Dispositivos:

Router Cisco (Router_FW)
3 switches
3 hosts (PC_Internal, Server_DMZ, PC_External)

Configuración clave:
NAT
ip nat inside source static 192.168.2.10 192.168.3.1
ACL Internet → DMZ
access-list 100 permit tcp any host 192.168.3.1 eq 80
ACL DMZ → LAN
access-list 101 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 101 permit ip any any

Resultados esperados:
Acceso web desde red externa → permitido
Ping desde red externa → bloqueado
Acceso desde LAN a DMZ → permitido
Acceso desde DMZ a LAN → bloqueado

Las capturas de pantalla se incluyen en el informe del proyecto.
