# Laboratorio 2 — Redes SOHO y Servicios IPv4

**Curso:** Redes y Comunicación de Datos 2026-2  
**Equipo:** 6 (X = 6)  
**Integrantes:** Juan David Gualteros Plazas, Camal Rafael Redondo Nessi, Ethian Daniel White Ortiz

## Índice

1. [Topología y Comparación de Diseño](01-Topologia-y-Diseno.md)
2. [Direccionamiento IPv4](02-Direccionamiento-IPv4.md)
3. [VLANs y Switching](03-VLANs-y-Switching.md)
4. [Problemas de Configuración y Validación (por capas TCP/IP)](04-Problemas-y-Validacion-TCPIP.md)
5. [Simulación y Resultados](05-Simulacion-y-Resultados.md)
6. [Referencias (IEEE)](06-Referencias-IEEE.md)
7. [Anexo — Running Configs Completos](07-Anexo-Running-Configs.md)
8. [Acta de Reparto de Trabajo](08-Acta-Reparto-Trabajo.md)

## Resumen del escenario

Montamos una red SOHO con salida a Internet a través de tres proveedores simulados (ISP_BOG, ISP_NET e ISP_TX). Dentro de la intranet usamos tres switches (SW1, SW2 y SW3_Intranet) con cuatro VLANs:

- Guest (35)
- Internal (80)
- Servers_TI (40)
- Native_Mgmt (99)

El router de borde es R_SOHO. Tiene NAT/PAT y subinterfaces 802.1Q para las VLANs. Hay un segmento de servidores con direcciones públicas (R_Servers, Web_Server y DNS_Server) y una red inalámbrica controlada por el WLC-3504 (WLC1) con el AP LAP1.

El dominio de servicios que usamos es **`jdcred.net`** (iniciales de los tres integrantes). El Web_Server quedó en 203.0.118.2 y el DNS_Server en 203.0.118.3.