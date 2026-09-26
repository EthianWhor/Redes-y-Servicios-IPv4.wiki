# 3. VLANs y Switching

## 3.1 VLANs que definimos

| VLAN | Nombre      | Uso                                                         |
|------|-------------|-------------------------------------------------------------|
| 35   | Guest       | Clientes invitados (cableados e inalámbricos)               |
| 40   | Servers_TI  | Servidores locales, impresoras y personal de TI             |
| 80   | Internal    | Usuarios internos                                           |
| 99   | Native_Mgmt | Gestión de switches, WLC y AP (VLAN nativa de los troncales)|

## 3.2 Asignación de puertos por switch

**SW1_Intranet**  
Troncales: Fa0/1 hacia WLC1, Fa0/24 hacia R_SOHO, Gi0/1 y Gi0/2 hacia SW2 y SW3.  
VLAN nativa 99, permitidas 35, 40, 80 y 99.

| Rango de puertos            | VLAN            |
|-----------------------------|-----------------|
| Fa0/2–8                     | 35 (Guest)      |
| Fa0/9–15                    | 80 (Internal)   |
| Fa0/16–19                   | 40 (Servers_TI) |
| Fa0/20–23                   | 99 (Mgmt)       |
| Fa0/1, Fa0/24, Gi0/1, Gi0/2 | Troncal         |

**SW2_Intranet**  
Troncal Gi0/1 hacia SW1.

| Puerto(s) | VLAN | Dispositivo                                               |
|-----------|------|-----------------------------------------------------------|
| Fa0/1     | 99   | LAP1 (vía IC2 J5 ← IC1 J5)                                |
| Fa0/2     | 35   | PC1                                                       |
| Fa0/3     | 80   | PC2                                                       |
| Fa0/4     | 40   | Printer0                                                  |
| Fa0/5–10  | 35   | —                                                         |
| Fa0/11–16 | 80   | —                                                         |
| Fa0/17–20 | 40   | PC13, PC14 (patcheados vía patch panel IC1→IC2)           |
| Fa0/21    | 99   | PC5 — gestión (vía IC2 J6 ← IC1 J6 ← Panel B J6 ← toma 5) |
| Fa0/22–24 | 99   | —                                                         |

**SW3_Intranet**  
Troncal Gi0/1 hacia SW1.

| Puerto(s) | VLAN | Dispositivo                                                     |
|-----------|------|-----------------------------------------------------------------|
| Fa0/1     | 40   | DHCP_Server                                                     |
| Fa0/2     | 35   | PC3                                                             |
| Fa0/3     | 80   | PC4                                                             |
| Fa0/4     | 40   | Printer1                                                        |
| Fa0/5–10  | 35   | —                                                               |
| Fa0/11–16 | 80   | —                                                               |
| Fa0/17–20 | 40   | PC15, PC16, PC17, PC18 (patcheados vía patch panel IC1/IC2→IC3) |
| Fa0/21–24 | 99   | —                                                               |

En todos los puertos de acceso dejamos `spanning-tree portfast`. Se puede ver en los running-config de SW1, SW2 y SW3 (por ejemplo en SW2, interface FastEthernet0/17: `switchport access vlan 40` + `spanning-tree portfast`).

## 3.3 Spanning Tree

Configuramos SW1_Intranet como puente raíz de las VLANs de usuario con:

Lo comprobamos con `show spanning-tree` (captura en la sección 5):

- VLAN 35: Root ID priority 4131 (4096 + sys-id-ext 35) → “This bridge is the root”
- VLAN 40: Root ID priority 4136 (4096 + sys-id-ext 40) → “This bridge is the root”
- VLAN 80: Root ID priority 4176 (4096 + sys-id-ext 80) → “This bridge is the root”

Los troncales (Fa0/1, Gi0/1, Gi0/2 y Fa0/24) quedan todos en Designated/Forwarding. La topología de switches es en estrella (SW1 en el centro hacia SW2 y SW3), así que no hay lazo físico y RSTP/PVST+ no tiene nada que bloquear. Aun así fijamos la prioridad para que el comportamiento sea predecible si más adelante se agrega un enlace de respaldo.