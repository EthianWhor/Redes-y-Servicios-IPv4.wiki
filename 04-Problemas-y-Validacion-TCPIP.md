# 4. Problemas de Configuración y Validación (por capas TCP/IP)

_(Indicador: argumentar los problemas de configuración y validación presentados durante el desarrollo del laboratorio, distinguiéndolos por capas TCP/IP.)_

## 4.1 Capa de Acceso a la Red (física / enlace)

**Problema — cableado estructurado y patch panels.**  
Las PCs 13 a 18 no van directo al switch. Pasan por los patch panels de interconexión (IC1, IC2 e IC3). Eso obliga a revisar dos cosas: que el puerto del switch tenga la VLAN correcta y que el cableado físico panel → panel esté bien. Si solo miramos el running-config y el puerto dice `switchport access vlan 40`, pero no hay link, el fallo puede ser un mapeo mal hecho en el patch panel. Lo resolvimos revisando ambos extremos: la configuración lógica en SW2 y SW3 (Fa0/17–20 en VLAN 40) y la ruta física que habíamos definido en el diseño de interconexión.

**Validación — Spanning Tree y troncales.**  
Confirmamos que SW1 quedó como raíz (prioridad 4096) y que los troncales hacia SW2, SW3, R_SOHO y el WLC están en Designated/Forwarding. No había lazos físicos, así que no se bloqueó ningún enlace.

## 4.2 Capa de Internet (IP / enrutamiento)

**Problema — subred DMZ inválida en la guía.**  
La guía original ponía 203.0.119.0/23 para la LAN de servidores. Esa dirección no es un límite válido de /23 (los bloques /23 empiezan en números pares del tercer octeto: .118, .120, etc.). Corregimos usando el bloque real que contiene ese espacio (203.0.118.0/23) y tomamos el primer /28 (203.0.118.0/28) para la LAN de servidores. Es un error de direccionamiento IP, no de cableado.

**Validación — NAT y direccionamiento.**  
Revisamos el running-config de R_SOHO y confirmamos que traduce el espacio privado 172.22.0.0/16 (ACL 1) hacia Serial0/0/0 con `ip nat inside source list 1 interface Serial0/0/0 overload`. R_Servers no tiene NAT; expone 203.0.118.0/28 directamente hacia el lado de Internet simulado.

**Nota sobre la herramienta de configuración.**  
En un momento el bridge que usábamos para enviar comandos a Packet Tracer se desconectó (`PT is NOT connected`). El servidor seguía escuchando, pero Packet Tracer dejó de hacer polling. Lo solucionamos re-pegando el script de bootstrap. Esto no es un fallo de la red del laboratorio, sino de la herramienta que estábamos usando para configurar.

## 4.3 Capa de Transporte

**Validación — acceso Telnet a la gestión.**  
Probamos Telnet contra SW1 (172.22.9.2). Las líneas `vty 0 4` y `vty 5 15` aceptan `transport input telnet`, aparece el banner de acceso restringido y el login con password (con `service password-encryption`) funciona. Captura en la sección 5.

## 4.4 Capa de Aplicación

**Problema — limitación de la GUI del WLC en Packet Tracer.**  
La pestaña de configuración de Radios del AP (802.11b/g/n) dentro de la GUI del WLC-3504 no está disponible en el simulador (“This feature is not available in this simulation”). Es una limitación conocida de Packet Tracer, no un error de configuración nuestra. Intentamos ver si podíamos configurarlo por otra vía, pero la única opción viable fue la configuración manual dentro del propio Packet Tracer.

**Validación — DNS y HTTP.**  
Desde un cliente de la red abrimos el navegador y comprobamos que `http://jdcr.net` resuelve contra el DNS_Server (203.0.118.3) y carga la página del Web_Server (203.0.118.2) en el puerto 80. Captura en la sección 5.