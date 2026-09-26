# 1. Topología y Comparación de Diseño

_(Indicador: comparar diseños de conexión de LANs, servicios, protocolos y equipos de red aplicados a la topología SOHO propuesta.)_

## 1.1 Dispositivos

| Rol                                          | Dispositivo(s)                           | Modelo          |
|----------------------------------------------|------------------------------------------|-----------------|
| Router de borde SOHO                         | R_SOHO                                   | Cisco 2811      |
| Routers ISP (simulación de Internet)         | ISP_BOG, ISP_NET, ISP_TX                 | Cisco 2811      |
| Router de servidores                         | R_Servers                                | Cisco 2811      |
| Switches de intranet (acceso + distribución) | SW1_Intranet, SW2_Intranet, SW3_Intranet | Cisco 2960-24TT |
| Switch de DMZ / servidores                   | SW_DMZ                                   | Cisco 2960-24TT |
| Controlador inalámbrico                      | WLC1                                     | WLC-3504        |
| Punto de acceso                              | LAP1                                     | Aironet 3702i   |
| Servidores                                   | Web_Server, DNS_Server, DHCP_Server      | Server-PT       |
| Clientes cableados                           | PC0–PC18                                 | PC-PT           |
| Clientes inalámbricos                        | Smartphone0, Tablet PC0, Laptop0         | —               |
| Impresoras                                   | Printer0, Printer1                       | Printer-PT      |

## 1.2 Justificación de diseño

Decidimos usar tres switches de intranet (SW1, SW2 y SW3) en lugar de uno solo. SW1 queda como el punto central que conecta hacia R_SOHO y también lleva el troncal al WLC. SW2 y SW3 sirven de acceso. Así podemos separar el tráfico por VLAN sin cargar todo en un solo equipo y, si falla un patch panel o un cable, es más fácil aislar el problema por rack.

Las VLANs las definimos por función y no por switch físico: Guest (35), Internal (80), Servers_TI (40) y Native_Mgmt (99). Las tres se repiten en SW1, SW2 y SW3. Cualquier puerto de acceso puede quedar en la VLAN que necesitemos, sin tener que mover cables entre switches.

R_SOHO hace de frontera: NAT/PAT hacia Internet y enrutamiento inter-VLAN con subinterfaces 802.1Q (router-on-a-stick). No usamos switch L3 porque el laboratorio pide practicar NAT y el modelo SOHO normalmente no tiene equipos de alto rendimiento para switching inter-VLAN.

Para simular Internet pusimos tres routers ISP (BOG, NET y TX) en vez de una sola nube. Así pudimos levantar OSPF entre ellos y trabajar con enlaces seriales punto a punto y clock rate, más cercano a una topología real que un solo salto.

Los servidores (Web y DNS) los dejamos con IP pública directa en el segmento 203.0.118.0/28 detrás de R_Servers. No les aplicamos NAT porque tienen que ser alcanzables desde el lado de “Internet” (ISP_TX) sin traducción, como una DMZ real.

La parte inalámbrica la montamos con WLC1 + LAP1 (modelo centralizado) en lugar de APs autónomos. El enunciado pide practicar CAPWAP, WLANs y mapeo de VLANs dinámicas. Las mismas VLANs de intranet (35, 80 y 40) se usan también en el aire.

## 1.3 Alternativas que descartamos

| Alternativa que consideramos               | Por qué la descartamos                                                                 |
|--------------------------------------------|----------------------------------------------------------------------------------------|
| Un solo switch L3 para toda la red (sin R_SOHO) | No nos dejaba practicar NAT/PAT ni las subinterfaces 802.1Q, que son requisito del lab |
| Un solo router ISP en vez de tres          | No podíamos armar varias adyacencias OSPF ni probar distintos enlaces seriales         |
| AP autónomo en vez de WLC + LAP            | No cumplía el modelo de gestión centralizada (WLANs, VLAN dinámica, FlexConnect) que pide el enunciado |
| Aplicar NAT también a los servidores       | Rompía el requisito de que Web y DNS se vean con IP pública real desde el segmento de Internet simulado |