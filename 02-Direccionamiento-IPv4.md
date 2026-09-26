# 2. Direccionamiento IPv4 (VLSM)

_(Indicador: formular un esquema de direccionamiento IPv4 para la topología propuesta, documentando el proceso y completando tablas de subredes/direcciones.)_

## 2.1 Cómo armamos el VLSM

El espacio base que nos tocó es **172.22.0.0/16** (172.16 + 6, porque somos el equipo 6).

Empezamos por las VLANs que más hosts piden y fuimos bajando, para no desperdiciar direcciones:

1. VLAN 80 (Internal) → 1022 hosts → /22  
2. VLAN 35 (Guest) → 1022 hosts → /22  
3. VLAN 40 (Servers_TI) → 254 hosts → /24  
4. VLAN 99 (Native_Mgmt) → 254 hosts → /24  

Un /22 da 1022 hosts útiles (2^10 − 2). Contando el gateway, sigue alcanzando para los 1022 que pedía el enunciado.

## 2.2 Tabla de subneteo

| VLAN | Nombre      | Hosts req. | Red           | Máscara       | Rango útil                | Broadcast    | Gateway    |
|------|-------------|------------|---------------|---------------|---------------------------|--------------|------------|
| 35   | Guest       | 1022       | 172.22.0.0/22 | 255.255.252.0 | 172.22.0.1 – 172.22.3.254 | 172.22.3.255 | 172.22.0.1 |
| 80   | Internal    | 1022       | 172.22.4.0/22 | 255.255.252.0 | 172.22.4.1 – 172.22.7.254 | 172.22.7.255 | 172.22.4.1 |
| 40   | Servers_TI  | 254        | 172.22.8.0/24 | 255.255.255.0 | 172.22.8.1 – 172.22.8.254 | 172.22.8.255 | 172.22.8.1 |
| 99   | Native_Mgmt | 254        | 172.22.9.0/24 | 255.255.255.0 | 172.22.9.1 – 172.22.9.254 | 172.22.9.255 | 172.22.9.1 |

### Enlaces punto a punto

| Enlace             | Subred          |
|--------------------|-----------------|
| R_SOHO — ISP_BOG   | 201.250.6.0/30  |
| ISP_BOG — ISP_NET  | 97.110.86.0/30  |
| ISP_BOG — ISP_TX   | 97.110.86.4/30  |
| ISP_NET — ISP_TX   | 97.110.86.8/30  |
| ISP_TX — R_Servers | 203.0.118.16/30 |

### Segmento de servidores (DMZ)

La guía original proponía 203.0.119.0/23, pero esa dirección no es un límite válido de /23 (los bloques /23 empiezan en múltiplos de 2 en el tercer octeto). Usamos el bloque que sí lo contiene: **203.0.118.0/23**. De ahí sacamos el primer /28 para la LAN de servidores: **203.0.118.0/28** (14 hosts útiles).

## 2.3 Tabla de direccionamiento por interfaz

| Dispositivo  | Interfaz     | IP           | Máscara         | Notas                           |
|--------------|--------------|--------------|-----------------|---------------------------------|
| R_SOHO       | Fa0/0.35     | 172.22.0.1   | 255.255.252.0   | helper 172.22.8.2, NAT inside   |
| R_SOHO       | Fa0/0.80     | 172.22.4.1   | 255.255.252.0   | helper 172.22.8.2, NAT inside   |
| R_SOHO       | Fa0/0.40     | 172.22.8.1   | 255.255.255.0   | NAT inside                      |
| R_SOHO       | Fa0/0.99     | 172.22.9.1   | 255.255.255.0   | native, helper, NAT inside      |
| R_SOHO       | S0/0/0 (DTE) | 201.250.6.2  | 255.255.255.252 | NAT outside                     |
| ISP_BOG      | S0/0/0 (DCE) | 201.250.6.1  | 255.255.255.252 | clock rate 128000               |
| ISP_BOG      | S0/0/1 (DCE) | 97.110.86.1  | 255.255.255.252 | clock rate 128000               |
| ISP_BOG      | S0/1/0 (DCE) | 97.110.86.5  | 255.255.255.252 | clock rate 128000               |
| ISP_NET      | S0/0/0 (DTE) | 97.110.86.2  | 255.255.255.252 | —                               |
| ISP_NET      | S0/0/1 (DCE) | 97.110.86.9  | 255.255.255.252 | clock rate 128000               |
| ISP_TX       | S0/0/0 (DTE) | 97.110.86.6  | 255.255.255.252 | —                               |
| ISP_TX       | S0/0/1 (DTE) | 97.110.86.10 | 255.255.255.252 | —                               |
| ISP_TX       | S0/1/0 (DCE) | 203.0.118.17 | 255.255.255.252 | clock rate 128000               |
| R_Servers    | S0/0/0 (DTE) | 203.0.118.18 | 255.255.255.252 | —                               |
| R_Servers    | Fa0/0        | 203.0.118.1  | 255.255.255.240 | —                               |
| SW1_Intranet | VLAN 99      | 172.22.9.2   | 255.255.255.0   | raíz STP (prioridad 4096)       |
| SW2_Intranet | VLAN 99      | 172.22.9.3   | 255.255.255.0   | —                               |
| SW3_Intranet | VLAN 99      | 172.22.9.4   | 255.255.255.0   | —                               |
| SW_DMZ       | VLAN 1       | 203.0.118.4  | 255.255.255.240 | —                               |
| WLC1         | Management   | 172.22.9.5   | 255.255.255.0   | configuración manual vía GUI    |
| DHCP_Server  | Fa0          | 172.22.8.2   | 255.255.255.0   | DNS 203.0.118.3                 |
| Web_Server   | Fa0          | 203.0.118.2  | 255.255.255.240 | DNS 203.0.118.3, HTTP puerto 80 |
| DNS_Server   | Fa0          | 203.0.118.3  | 255.255.255.240 | —                               |

Los gateways usan siempre la primera IP útil de su subred. Los clientes finales reciben IP por DHCP (ver sección 3). Los servidores y las impresoras quedan con IP estática.