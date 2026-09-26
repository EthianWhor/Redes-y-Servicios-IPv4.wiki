# Actas de reuniones — Equipo 6

**Curso:** Redes y Comunicación de Datos 2026-2  
**Proyecto:** Laboratorio 2 — Redes SOHO y Servicios IPv4  
**Equipo:** 6 (X = 6)

**Integrantes:**

| Integrante | Rol |
|---|---|
| Juan David Gualteros Plazas | Enrutamiento, WAN y NAT |
| Camal Rafael Redondo Nessi | Switching, VLANs y cableado estructurado |
| Ethian Daniel White Ortiz | Servidores, DMZ y red inalámbrica |

---

## Resumen de sesiones

| # | Fecha | Horario | Duración | Modalidad | Tema principal |
|---|---|---|---|---|---|
| 1 | Lunes 14/09/2026 | 18:00 – 20:30 | 2 h 30 min | Presencial (biblioteca) | Lectura del enunciado, reparto de roles |
| 2 | Miércoles 16/09/2026 | 19:00 – 22:00 | 3 h | Virtual (Teams) | Direccionamiento IPv4 y VLSM |
| 3 | Viernes 18/09/2026 | 14:00 – 18:00 | 4 h | Presencial (sala de cómputo) | Montaje de topología y switching |
| 4 | Sábado 19/09/2026 | 09:00 – 13:30 | 4 h 30 min | Presencial | Routers, OSPF y NAT |
| 5 | Lunes 21/09/2026 | 18:30 – 22:00 | 3 h 30 min | Virtual | Servidores, DHCP, DNS y Web |
| 6 | Miércoles 23/09/2026 | 18:00 – 21:30 | 3 h 30 min | Presencial | Red inalámbrica (WLC + LAP) |
| 7 | Jueves 24/09/2026 | 19:00 – 22:30 | 3 h 30 min | Virtual | Validación y capturas |
| 8 | Viernes 25/09/2026 | 15:00 – 19:00 | 4 h | Presencial | Redacción de la wiki y revisión final |
| | | | **28 h 30 min** | | |

---

## Acta N.º 1 — Arranque y reparto de roles

- **Fecha:** lunes 14/09/2026
- **Hora:** 18:00 – 20:30 (2 h 30 min)
- **Lugar:** Biblioteca, sala de estudio grupal
- **Asistentes:** Juan David Gualteros Plazas, Camal Rafael Redondo Nessi, Ethian Daniel White Ortiz
- **Ausentes:** ninguno
- **Moderador / relator:** Camal Rafael Redondo Nessi

**Orden del día**
1. Lectura conjunta del enunciado del Laboratorio 2.
2. Identificación de indicadores de evaluación.
3. Reparto de roles y responsabilidades.
4. Definición de herramientas y canales de trabajo.
5. Cronograma tentativo.

**Desarrollo**
- 18:00 – 18:50: leímos el enunciado completo y marcamos los requisitos obligatorios: VLSM sobre 172.16+X.0.0/16, cuatro VLANs, router-on-a-stick, NAT/PAT, OSPF entre routers ISP, DMZ con IP pública, DHCP/DNS/Web y WLAN con WLC.
- 18:50 – 19:20: hicimos una tabla con los indicadores de evaluación y la sección de la wiki que cubre cada uno.
- 19:20 – 20:00: discutimos cómo repartir el trabajo. Se decidió dividir por dominio técnico para que cada uno pudiera avanzar sin bloquear a los demás, con revisión cruzada al final.
- 20:00 – 20:30: acordamos usar un solo archivo `.pkt` compartido en la nube, con una copia por fecha para no perder avances, y la wiki de GitHub para la documentación.

**Decisiones**
- Base de direccionamiento: 172.22.0.0/16 (X = 6).
- Roles asignados según la tabla de integrantes.
- El archivo `.pkt` solo lo modifica una persona a la vez; se avisa por el chat del grupo antes de abrirlo.

**Compromisos**

| Tarea | Responsable | Fecha límite |
|---|---|---|
| Borrador de la tabla VLSM | Juan David | 16/09 |
| Lista de puertos por switch y plan de patch panels | Camal | 16/09 |
| Revisar cómo se configura el WLC-3504 en Packet Tracer | Ethian | 16/09 |
| Crear el repositorio y la wiki | Juan David | 15/09 |

---

## Acta N.º 2 — Direccionamiento IPv4 y VLSM

- **Fecha:** miércoles 16/09/2026
- **Hora:** 19:00 – 22:00 (3 h)
- **Lugar:** Reunión virtual (Teams)
- **Asistentes:** los tres integrantes
- **Relator:** Juan David Gualteros Plazas

**Orden del día**
1. Revisión de compromisos de la sesión 1.
2. Revisión de la tabla VLSM.
3. Subred de la DMZ.
4. Enlaces punto a punto.

**Desarrollo**
- 19:00 – 19:20: repaso de compromisos. El repositorio ya estaba creado; Camal y Ethian compartieron sus avances.
- 19:20 – 20:30: Juan David presentó la tabla VLSM. Se ordenaron las VLANs de mayor a menor número de hosts (Guest y Internal con /22; Servers_TI y Native_Mgmt con /24). Revisamos juntos rangos, broadcast y gateways.
- 20:30 – 21:15: al revisar la DMZ vimos que 203.0.119.0/23 no es una red válida, porque un /23 debe empezar en un tercer octeto par. Discutimos las opciones y quedamos en usar 203.0.118.0/23 y tomar el primer /28 para la LAN de servidores.
- 21:15 – 22:00: definimos los /30 de los enlaces seriales y quién es DCE en cada uno.

**Decisiones**
- Tabla VLSM aprobada (Guest 172.22.0.0/22, Internal 172.22.4.0/22, Servers_TI 172.22.8.0/24, Native_Mgmt 172.22.9.0/24).
- DMZ: 203.0.118.0/28; enlace ISP_TX–R_Servers: 203.0.118.16/30.
- Los gateways siempre usan la primera IP útil de cada subred.

**Compromisos**

| Tarea | Responsable | Fecha límite |
|---|---|---|
| Pasar la tabla final a la wiki (sección 2) | Juan David | 18/09 |
| Poner los dispositivos en el `.pkt` y cablear | Camal | 18/09 |
| Definir pools DHCP y exclusiones | Ethian | 18/09 |

---

## Acta N.º 3 — Montaje de topología y switching

- **Fecha:** viernes 18/09/2026
- **Hora:** 14:00 – 18:00 (4 h)
- **Lugar:** Sala de cómputo
- **Asistentes:** los tres integrantes
- **Relator:** Camal Rafael Redondo Nessi

**Orden del día**
1. Revisión del cableado y los patch panels.
2. Configuración de VLANs y troncales.
3. Spanning Tree.
4. Seguridad básica de los switches.

**Desarrollo**
- 14:00 – 15:00: Camal mostró el montaje. Revisamos el recorrido de PC13–PC18 por las interconexiones 1, 2 y 3, toma por toma.
- 15:00 – 16:30: configuramos las VLANs 35, 40, 80 y 99 en SW1, SW2 y SW3, los puertos de acceso con portfast y los troncales con nativa 99. Un PC quedó sin conexión por un salto mal hecho en el patch panel; se corrigió en la sesión.
- 16:30 – 17:15: fijamos SW1 como raíz STP con prioridad 4096 y lo verificamos con `show spanning-tree`.
- 17:15 – 18:00: configuramos contraseñas, banner, `service password-encryption` y las líneas vty en los cuatro switches.

**Decisiones**
- SW1 es la raíz STP para todas las VLANs.
- La VLAN 99 se usa como nativa y de gestión.

**Compromisos**

| Tarea | Responsable | Fecha límite |
|---|---|---|
| Documentar la sección 3 de la wiki | Camal | 21/09 |
| Configurar R_SOHO y routers ISP | Juan David | 19/09 |

---

## Acta N.º 4 — Routers, OSPF y NAT

- **Fecha:** sábado 19/09/2026
- **Hora:** 09:00 – 13:30 (4 h 30 min)
- **Lugar:** Presencial, casa de uno de los integrantes
- **Asistentes:** los tres integrantes
- **Relator:** Juan David Gualteros Plazas

**Orden del día**
1. Subinterfaces 802.1Q en R_SOHO.
2. Enlaces seriales y OSPF.
3. NAT/PAT.
4. Pruebas de conectividad.

**Desarrollo**
- 09:00 – 10:00: configuramos las subinterfaces de R_SOHO (una por VLAN, con la 99 como nativa) y los `ip helper-address`.
- 10:00 – 11:30: configuramos los enlaces seriales con clock rate en los DCE y OSPF área 0 con router-id fijo en los cinco routers. Una adyacencia no subía por un wildcard mal escrito; se revisó con `show ip ospf neighbor` y se corrigió.
- 11:30 – 12:30: configuramos NAT overload con la ACL 1. Discutimos por qué R_SOHO no debe anunciar las redes internas por OSPF.
- 12:30 – 13:30: pruebas de ping desde cada VLAN hacia los routers ISP y la DMZ, y captura de la adyacencia FULL.

**Decisiones**
- R_SOHO solo anuncia su enlace WAN en OSPF.
- R_Servers no hace NAT y deja su LAN como interfaz pasiva.

**Compromisos**

| Tarea | Responsable | Fecha límite |
|---|---|---|
| Configurar DHCP, DNS y Web | Ethian | 21/09 |
| Guardar los running-config de los routers | Juan David | 21/09 |

---

## Acta N.º 5 — Servidores, DHCP, DNS y Web

- **Fecha:** lunes 21/09/2026
- **Hora:** 18:30 – 22:00 (3 h 30 min)
- **Lugar:** Reunión virtual
- **Asistentes:** los tres integrantes
- **Relator:** Ethian Daniel White Ortiz

**Orden del día**
1. Pools DHCP por VLAN.
2. Registros DNS del dominio.
3. Página del Web_Server.
4. Pruebas desde los clientes.

**Desarrollo**
- 18:30 – 19:45: Ethian mostró los pools DHCP con sus exclusiones. Probamos que los PC de cada VLAN recibieran IP a través del helper-address.
- 19:45 – 20:30: elegimos el nombre del dominio con las iniciales del equipo y creamos los registros en DNS_Server.
- 20:30 – 21:15: armamos la página del Web_Server con los datos del equipo.
- 21:15 – 22:00: probamos la navegación al dominio desde varios clientes y tomamos la captura.

**Decisiones**
- Dominio: `jdcred.net`.
- Todos los pools DHCP entregan como DNS 203.0.118.3.

**Compromisos**

| Tarea | Responsable | Fecha límite |
|---|---|---|
| Configurar WLC1 y LAP1 | Ethian | 23/09 |
| Revisar el texto de la página web | Camal | 23/09 |

---

## Acta N.º 6 — Red inalámbrica

- **Fecha:** miércoles 23/09/2026
- **Hora:** 18:00 – 21:30 (3 h 30 min)
- **Lugar:** Presencial
- **Asistentes:** los tres integrantes
- **Relator:** Ethian Daniel White Ortiz

**Orden del día**
1. Management e interfaces dinámicas del WLC.
2. WLANs y seguridad.
3. Asociación de clientes.
4. Diagnóstico de fallas.

**Desarrollo**
- 18:00 – 19:15: configuramos la IP de management del WLC y las interfaces dinámicas para las VLANs 35, 80 y 40.
- 19:15 – 20:00: creamos las tres WLANs con WPA2-PSK y el mapeo de VLAN en LAP1.
- 20:00 – 21:30: los clientes no se asociaron. Encontramos que la pestaña Radios del WLC no está disponible en el simulador. Discutimos otras posibles causas, como el modo del puerto del AP, y dejamos pendiente una prueba de ping con IP estática.

**Decisiones**
- Documentar la falla en la wiki con las causas probables y las pruebas pendientes.

**Compromisos**

| Tarea | Responsable | Fecha límite |
|---|---|---|
| Probar el puerto de LAP1 en modo troncal | Camal | 24/09 |
| Prueba de ping con IP estática desde un cliente inalámbrico | Ethian | 24/09 |

---

## Acta N.º 7 — Validación y capturas

- **Fecha:** jueves 24/09/2026
- **Hora:** 19:00 – 22:30 (3 h 30 min)
- **Lugar:** Reunión virtual
- **Asistentes:** los tres integrantes
- **Relator:** Camal Rafael Redondo Nessi

**Orden del día**
1. Resultados de las pruebas pendientes.
2. Capturas por cada indicador.
3. Clasificación de problemas por capas TCP/IP.

**Desarrollo**
- 19:00 – 19:45: revisamos los resultados de las pruebas de la sesión anterior.
- 19:45 – 21:00: tomamos las capturas de STP, OSPF, Telnet y DNS/Web, y en modo Simulación el proceso DHCP y un paquete pasando por NAT.
- 21:00 – 22:30: clasificamos los problemas encontrados por capa (acceso a la red, Internet, transporte y aplicación) y repartimos la redacción de la sección 4.

**Compromisos**

| Tarea | Responsable | Fecha límite |
|---|---|---|
| Redactar la sección 4.1 | Camal | 25/09 |
| Redactar las secciones 4.2 y 4.3 | Juan David | 25/09 |
| Redactar la sección 4.4 | Ethian | 25/09 |

---

## Acta N.º 8 — Redacción final, revisión cruzada y reparto de trabajo

- **Fecha:** viernes 25/09/2026
- **Hora:** 15:00 – 19:00 (4 h)
- **Lugar:** Presencial
- **Asistentes:** los tres integrantes
- **Relator:** Juan David Gualteros Plazas

**Orden del día**
1. Revisión de cada sección de la wiki.
2. Referencias en formato IEEE.
3. Anexo de running-configs.
4. Formalización del reparto de trabajo por roles.
5. Revisión final y entrega.

**Desarrollo**
- 15:00 – 16:30: cada integrante leyó en voz alta su sección y los demás hicieron correcciones.
- 16:30 – 17:15: armamos las referencias en formato IEEE y pusimos las citas en el texto.
- 17:15 – 18:15: revisamos cruzado los running-config de los nueve equipos contra las tablas de las secciones 2 y 3.
- 18:15 – 19:00: se consolidó el detalle del trabajo por rol y los entregables asociados. Revisión final de enlaces, imágenes y ortografía.

**Decisiones**
- La wiki queda lista para entrega.
- Se formaliza el siguiente reparto de trabajo por rol, que refleja las responsabilidades asumidas a lo largo de las sesiones:

### 8.1 Rol: Juan David Gualteros Plazas — Enrutamiento, WAN y NAT

| Tarea | Detalle |
|---|---|
| Diseño de direccionamiento IPv4 (VLSM) | Cálculo de subredes por VLAN (35, 80, 40, 99) y enlaces punto a punto, corrección del bloque DMZ inválido (203.0.119.0/23 → 203.0.118.0/23) |
| Configuración de R_SOHO | Subinterfaces 802.1Q (router-on-a-stick), NAT/PAT overload, ACL 1, OSPF área 0 |
| Configuración de routers ISP (ISP_BOG, ISP_NET, ISP_TX) | Enlaces seriales punto a punto, clock rate en DCE, OSPF de tránsito entre los tres |
| Validación | show ip ospf neighbor (adyacencia FULL R_SOHO–ISP_BOG) |

### 8.2 Rol: Camal Rafael Redondo Nessi — Switching, VLANs y Cableado

| Tarea | Detalle |
|---|---|
| Configuración de switches de intranet | SW1/SW2/SW3_Intranet: VLANs 35/40/80/99, puertos de acceso con portfast, troncales, SW1 como raíz STP (prioridad 4096) |
| Cableado estructurado | Mapeo de patch panels (Interconexión 1/2/3, Panel A/B/C) para PC13–PC18 y equipos de gestión |
| Bridge de despliegue en vivo | Gestión del bridge HTTP MCP↔Packet Tracer, recuperación tras la caída de conexión |
| Validación | show spanning-tree (SW1 root en VLAN 35/40/80), sesión Telnet a la VLAN de gestión |

### 8.3 Rol: Ethian Daniel White Ortiz — Servidores, DMZ y Red Inalámbrica

| Tarea | Detalle |
|---|---|
| Configuración de R_Servers | IP pública directa (sin NAT), OSPF con interfaz LAN pasiva |
| SW_DMZ y DHCP_Server | Switch de servidores, pools DHCP por VLAN con exclusiones |
| Servicios de nombre y web | DNS_Server (registro A/CNAME de jdcred.net) y Web_Server (HTTP puerto 80) |
| Red inalámbrica (WLC1 + LAP1) | Direccionamiento de management del WLC, interfaces dinámicas por VLAN, SSIDs WPA2-PSK; diagnóstico y documentación de la limitación del simulador en la pestaña Radios |
| Validación | prueba de navegación a http://jdcred.net, intento de asociación de clientes inalámbricos |

### 8.4 Trabajo conjunto
- Redacción y estructuración de la documentación tipo wiki (topología, direccionamiento, VLANs, problemas por capas TCP/IP, resultados, referencias).
- Revisión cruzada de los running-config de los 9 equipos antes de darlos por definitivos.
- Discusión y resolución conjunta de los problemas de validación encontrados (ver sección 4).

### 8.5 Entregables por rol

| Entregable | Responsable principal |
|---|---|
| Tabla VLSM y direccionamiento (sección 2) | Juan David |
| Tabla de VLANs y puertos, STP (sección 3) | Camal |
| Argumentación de problemas capa Internet/Transporte (sección 4.2–4.3) | Juan David |
| Argumentación de problemas capa de Acceso a la Red (sección 4.1) | Camal |
| Argumentación de problemas capa de Aplicación — WLC/DNS (sección 4.4) | Ethian |
| Capturas de validación (STP, Telnet, DNS/Web, OSPF) | Los tres (sección 5) |
| Anexo de running-configs | Los tres (sección 7) |

**Compromisos finales**
- Entrega de la wiki completa con todas las secciones y anexos.
- Cada integrante mantiene la responsabilidad de su rol hasta el cierre del laboratorio.

---

## Horas por integrante

| Integrante | Sesiones asistidas | Horas en reunión | Horas de trabajo individual | Total |
|---|---|---|---|---|
| Juan David Gualteros Plazas | 8 / 8 | 28 h 30 min | 6 h | 34 h 30 min |
| Camal Rafael Redondo Nessi | 8 / 8 | 28 h 30 min | 6 h | 34 h 30 min |
| Ethian Daniel White Ortiz | 8 / 8 | 28 h 30 min | 6 h | 34 h 30 min |

## Firmas

| Integrante | Firma |
|---|---|
| Juan David Gualteros Plazas | |
| Camal Rafael Redondo Nessi | |
| Ethian Daniel White Ortiz | |

