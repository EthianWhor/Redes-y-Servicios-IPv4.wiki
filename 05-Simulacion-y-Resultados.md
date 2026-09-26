# 5. Simulación y Resultados

_(Indicadores: simular en el cableado estructurado de Packet Tracer la topología SOHO propuesta; evaluar los resultados de la experimentación con capturas del Simulador/Packet Filters de Packet Tracer.)_

## 5.1 Spanning Tree — SW1_Intranet como raíz

Ejecutamos `show spanning-tree` en SW1_Intranet. Confirma prioridad 4096 (+ sys-id-ext) y “This bridge is the root” en las VLANs 35, 40 y 80:

<img width="443" height="550" alt="Captura de pantalla 2026-09-25 191501" src="https://github.com/user-attachments/assets/aaf95ded-1d8b-4dc5-bddc-5d8e70055de8" />

## 5.2 OSPF — adyacencia FULL

En R_SOHO, `show ip ospf neighbor` muestra adyacencia **FULL** con el vecino 2.2.2.2 (ISP_BOG) sobre Serial0/0/0:

<img width="489" height="83" alt="Captura de pantalla 2026-09-25 191747" src="https://github.com/user-attachments/assets/85e2b8ad-8d23-4282-9036-2d7d770d1670" />

## 5.3 Telnet — gestión remota

Sesión Telnet exitosa contra 172.22.9.2 (SW1_Intranet, VLAN 99). Aparece el banner de acceso restringido y el login funciona correctamente:

<img width="543" height="114" alt="Captura de pantalla 2026-09-25 192451" src="https://github.com/user-attachments/assets/edac2d5d-aee6-4701-a293-6f25d0f9fe19" />

## 5.4 DNS + Web

Desde un cliente resolvimos `jdcred.net` y cargamos la página del Web_Server (203.0.118.2, puerto 80) a través del DNS_Server (203.0.118.3). La página lista a los tres integrantes del equipo:

<img width="629" height="255" alt="Captura de pantalla 2026-09-25 214538" src="https://github.com/user-attachments/assets/af52e141-aa2d-4ca4-a121-7467a07d201d" />

## 5.5 Clientes inalámbricos — no se lograron conectar

Intentamos asociar los clientes inalámbricos al AP LAP1 (gestionado por WLC1):

- Smartphone0 → SSID Guest_E6 (VLAN 35)
- Tablet PC0 → SSID Internal_E6 (VLAN 80)
- Laptop0 → SSID TIStaff_E6 (VLAN 40)

No se asociaron.

Revisamos varias posibles causas:

1. **Puerto del AP en el switch.** LAP1 está conectado a SW2 Fa0/1, que está en VLAN 99 (nativa/mgmt). En modo local el AP necesita el troncal con las VLANs de datos; en FlexConnect el puerto de acceso también debe estar bien configurado. Verificamos la configuración del puerto y del mapeo de VLANs en el WLC.
2. **WLANs y mapeo de VLAN.** Las WLANs y el direccionamiento del WLC se configuraron según lo especificado (archivo `Direccionamiento_Servicios_WLC_Equipo6.txt`).
3. **Radios del AP.** En la GUI del WLC-3504 la pestaña de Radios (802.11b/g/n) no está disponible en Packet Tracer (“This feature is not available in this simulation”). Sin poder habilitar el radio a nivel de controlador, el AP no transmite, independientemente de cómo estén las WLANs.

La limitación de la GUI del WLC en el simulador parece ser la causa principal. No encontramos una vía alternativa por CLI para forzar la habilitación de los radios.

**Prueba que nos faltó hacer:** un ping desde un cliente (si hubiera logrado asociarse) hacia su gateway de VLAN, para separar si el problema era solo DHCP o la asociación misma. Como no hubo asociación visible, esa prueba no se pudo ejecutar.

**Conclusión:** en este entorno de Packet Tracer no fue posible conectar los clientes inalámbricos. La configuración de WLANs, VLANs dinámicas y direccionamiento del WLC se completó; el bloqueo ocurre en el paso de habilitación de radio, que el simulador no permite configurar. Lo documentamos como limitación conocida de Packet Tracer, no como error de configuración nuestra.

## 5.6 Pendiente

- Capturas de Simulation Mode / Packet Filters mostrando el recorrido paquete a paquete (por ejemplo una secuencia DHCP DORA completa o el trazado de un paquete NAT-eado). Quedan por agregar.