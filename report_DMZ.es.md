
# Informe de configuración de DMZ con Cisco Packet Tracer

## 1. Objetivo del laboratorio

El objetivo de este laboratorio fue diseñar e implementar una arquitectura de red segura utilizando una Zona Desmilitarizada (DMZ). Se buscaba permitir el acceso desde una red externa a un servidor web ubicado en la DMZ, sin comprometer la seguridad de la red interna (LAN).

Para ello, se aplicaron conceptos clave como:

- Configuración de direccionamiento IP
- Implementación de NAT estático
- Uso de listas de control de acceso (ACLs) para filtrar tráfico

## 2. Topología implementada

La red está compuesta por tres segmentos diferenciados:

**LAN interna (192.168.1.0/24):**
Contiene el equipo del usuario (PC_Internal). Es la red que debe mantenerse protegida.

**DMZ (192.168.2.0/24):**
Contiene el servidor web (Server_DMZ). Esta red permite ofrecer servicios accesibles desde el exterior, pero con restricciones.

**Red externa (192.168.3.0/24):**
Simula Internet, desde donde un cliente externo (PC_External) accede al servidor.

### Dispositivos utilizados

- 1 Router Cisco (Router_FW)
- 3 Switches (uno por red)
- 3 dispositivos finales:

PC_Internal
Server_DMZ
PC_External

El router actúa como elemento central, conectando las tres redes y aplicando las políticas de seguridad.

## 3. Plan de direccionamiento IP

| Dispositivo           | IP           | Máscara       | Gateway     |
| --------------------- | ------------ | ------------- | ----------- |
| PC_Internal           | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Server_DMZ            | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC_External           | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |
| Router_FW Gi0/0 (LAN) | 192.168.1.1  | 255.255.255.0 | -           |
| Router_FW Gi0/1 (DMZ) | 192.168.2.1  | 255.255.255.0 | -           |
| Router_FW Gi0/2 (Ext) | 192.168.3.1  | 255.255.255.0 | -           |

## 4. Configuración aplicada (resumen técnico)

### 4.1 Configuración de interfaces

Se configuraron las interfaces del router con sus respectivas direcciones IP:

interface g0/0
ip address 192.168.1.1 255.255.255.0
no shutdown

interface g0/1
ip address 192.168.2.1 255.255.255.0
no shutdown

interface g0/2
ip address 192.168.3.1 255.255.255.0
no shutdown

### 4.2 Configuración de NAT

Se utilizó NAT estático para mapear el servidor de la DMZ a una IP accesible desde la red externa:

ip nat inside source static 192.168.2.10 192.168.3.1

Configuración de interfaces para NAT:


interface g0/1
ip nat inside

interface g0/2
ip nat outside

Esto permite que el servidor interno (192.168.2.10) sea accesible desde el exterior mediante la IP 192.168.3.1.

### 4.3 Configuración de ACLs

#### ACL 100 – Acceso desde Internet

Permite únicamente tráfico HTTP desde cualquier origen hacia el servidor publicado:

access-list 100 permit tcp any host 192.168.3.1 eq 80

Aplicación:
interface g0/2
ip access-group 100 in

#### ACL 101 – Seguridad DMZ → LAN

Bloquea cualquier intento de acceso desde la DMZ hacia la red interna:

access-list 101 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 101 permit ip any any


Aplicación:
interface g0/1
ip access-group 101 in


## 5. Verificaciones realizadas

Se realizaron pruebas funcionales para comprobar tanto conectividad como seguridad:

### Conectividad básica

Ping desde cada dispositivo a su gateway: correcto
Comunicación entre redes antes de aplicar ACLs: correcta

### Acceso web

PC_External → http://192.168.3.1 → acceso correcto al servidor
PC_Internal → http://192.168.2.10 → acceso correcto

### Pruebas de seguridad

Ping desde PC_External a 192.168.3.1 → bloqueado
Ping desde Server_DMZ a PC_Internal → bloqueado

Estas pruebas confirman que:
El servidor es accesible desde Internet
La red interna está protegida


## 6. Problemas encontrados y solución

Durante la implementación, surgieron problemas relacionados con la configuración de ACLs:

Bloqueo total del tráfico debido a reglas demasiado restrictivas
Errores en la aplicación de ACLs en interfaces incorrectas

La solución consistió en:

Revisar el orden de las reglas
Asegurar el uso de "permit ip any any" cuando era necesario
Aplicar las ACLs en la interfaz y dirección correcta (inbound)


## 7. Conclusiones y recomendaciones

Este laboratorio permitió aplicar conceptos fundamentales de seguridad en redes:

Uso de NAT para exposición controlada de servicios
Implementación de ACLs como mecanismo de firewall básico
Importancia de segmentar redes mediante una DMZ

Se recomienda:

Verificar siempre la conectividad antes de aplicar seguridad
Documentar cada cambio en la configuración
Probar cada regla de forma incremental

## 8. Capturas de evidencia

Se adjuntan capturas que muestran:

Configuración del router (interfaces, NAT, ACLs)
Pruebas de conectividad con ping
Acceso web desde cliente externo
Bloqueo de tráfico no permitido

