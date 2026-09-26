# 7. Anexo — Running Configs Completos

Evidencia cruda (`show running-config`) de todos los equipos, como respaldo de las tablas resumidas en las secciones 2 y 3.

## SW1_Intranet

```
Building configuration...

Current configuration : 3583 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname SW1_Intranet
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
no ip domain-lookup
!
spanning-tree mode pvst
spanning-tree extend system-id
spanning-tree vlan 1,35,40,80,99 priority 4096
!
interface FastEthernet0/1
 switchport trunk native vlan 99
 switchport trunk allowed vlan 35,40,80,99
 switchport mode trunk
!
interface FastEthernet0/2
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/4
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/5
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/6
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/7
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/8
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/9
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/10
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/11
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/12
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/13
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/14
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/15
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/16
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/17
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/18
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/19
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/20
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/21
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/22
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/23
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/24
 switchport trunk native vlan 99
 switchport trunk allowed vlan 35,40,80,99
 switchport mode trunk
!
interface GigabitEthernet0/1
 switchport trunk native vlan 99
 switchport trunk allowed vlan 35,40,80,99
 switchport mode trunk
!
interface GigabitEthernet0/2
 switchport trunk native vlan 99
 switchport trunk allowed vlan 35,40,80,99
 switchport mode trunk
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan99
 ip address 172.22.9.2 255.255.255.0
!
ip default-gateway 172.22.9.1
!
banner motd ^CAcceso restringido - Solo personal autorizado - LAB2 SOHO Equipo 6^C
!
line con 0
 password 7 0822455D0A16
 logging synchronous
 login
 exec-timeout 0 0
!
line vty 0 4
 password 7 0822455D0A16
 login
 transport input telnet
line vty 5 15
 password 7 0822455D0A16
 login
 transport input telnet
!
end
```

## SW2_Intranet

```
Building configuration...

Current configuration : 3389 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname SW2_Intranet
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
no ip domain-lookup
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/2
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/4
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/5
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/6
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/7
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/8
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/9
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/10
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/11
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/12
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/13
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/14
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/15
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/16
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/17
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/18
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/19
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/20
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/21
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/22
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/23
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/24
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface GigabitEthernet0/1
 switchport trunk native vlan 99
 switchport trunk allowed vlan 35,40,80,99
 switchport mode trunk
!
interface GigabitEthernet0/2
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan99
 ip address 172.22.9.3 255.255.255.0
!
ip default-gateway 172.22.9.1
!
banner motd ^CAcceso restringido - Solo personal autorizado - LAB2 SOHO Equipo 6^C
!
line con 0
 password 7 0822455D0A16
 logging synchronous
 login
 exec-timeout 0 0
!
line vty 0 4
 password 7 0822455D0A16
 login
 transport input telnet
line vty 5 15
 password 7 0822455D0A16
 login
 transport input telnet
!
end
```

## SW3_Intranet

```
Building configuration...

Current configuration : 3389 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname SW3_Intranet
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
no ip domain-lookup
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/2
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/4
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/5
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/6
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/7
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/8
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/9
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/10
 switchport access vlan 35
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/11
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/12
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/13
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/14
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/15
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/16
 switchport access vlan 80
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/17
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/18
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/19
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/20
 switchport access vlan 40
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/21
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/22
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/23
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/24
 switchport access vlan 99
 switchport mode access
 spanning-tree portfast
!
interface GigabitEthernet0/1
 switchport trunk native vlan 99
 switchport trunk allowed vlan 35,40,80,99
 switchport mode trunk
!
interface GigabitEthernet0/2
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan99
 ip address 172.22.9.4 255.255.255.0
!
ip default-gateway 172.22.9.1
!
banner motd ^CAcceso restringido - Solo personal autorizado - LAB2 SOHO Equipo 6^C
!
line con 0
 password 7 0822455D0A16
 logging synchronous
 login
 exec-timeout 0 0
!
line vty 0 4
 password 7 0822455D0A16
 login
 transport input telnet
line vty 5 15
 password 7 0822455D0A16
 login
 transport input telnet
!
end
```

## SW_DMZ

```
Building configuration...

Current configuration : 1444 bytes
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname SW_DMZ
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
no ip domain-lookup
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface Vlan1
 ip address 203.0.118.4 255.255.255.240
!
ip default-gateway 203.0.118.1
!
banner motd ^CAcceso restringido - Solo personal autorizado - LAB2 SOHO Equipo 6^C
!
line con 0
 password 7 0822455D0A16
 logging synchronous
 login
 exec-timeout 0 0
!
line vty 0 4
 password 7 0822455D0A16
 login
 transport input telnet
line vty 5 15
 password 7 0822455D0A16
 login
 transport input telnet
!
end
```

## R_SOHO

```
Building configuration...

Current configuration : 1912 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname R_SOHO
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
no ip cef
no ipv6 cef
!
license udi pid CISCO2811/K9 sn FTX1017F3D6-
!
no ip domain-lookup
!
spanning-tree mode pvst
!
interface FastEthernet0/0
 description Trunk-SW1_Intranet
 no ip address
 duplex auto
 speed auto
!
interface FastEthernet0/0.35
 description VLAN35-Guest
 encapsulation dot1Q 35
 ip address 172.22.0.1 255.255.252.0
 ip helper-address 172.22.8.2
 ip nat inside
!
interface FastEthernet0/0.40
 description VLAN40-Servers_TI
 encapsulation dot1Q 40
 ip address 172.22.8.1 255.255.255.0
 ip nat inside
!
interface FastEthernet0/0.80
 description VLAN80-Internal
 encapsulation dot1Q 80
 ip address 172.22.4.1 255.255.252.0
 ip helper-address 172.22.8.2
 ip nat inside
!
interface FastEthernet0/0.99
 description VLAN99-Native_Mgmt
 encapsulation dot1Q 99 native
 ip address 172.22.9.1 255.255.255.0
 ip helper-address 172.22.8.2
 ip nat inside
!
interface FastEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface Serial0/0/0
 description WAN-ISP_BOG
 ip address 201.250.6.2 255.255.255.252
 ip nat outside
!
interface Serial0/0/1
 no ip address
 clock rate 2000000
 shutdown
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 network 201.250.6.0 0.0.0.3 area 0
!
ip nat inside source list 1 interface Serial0/0/0 overload
ip classless
!
ip flow-export version 9
!
access-list 1 permit 172.22.0.0 0.0.255.255
!
banner motd ^CAcceso restringido - Solo personal autorizado - LAB2 SOHO Equipo 6^C
!
line con 0
 exec-timeout 0 0
 password 7 0822455D0A16
 logging synchronous
 login
!
line aux 0
!
line vty 0 4
 password 7 0822455D0A16
 login
 transport input telnet
!
end
```

## R_Servers

```
Building configuration...

Current configuration : 1252 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname R_Servers
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
no ip cef
no ipv6 cef
!
license udi pid CISCO2811/K9 sn FTX1017S203-
!
no ip domain-lookup
!
spanning-tree mode pvst
!
interface FastEthernet0/0
 description LAN-Servers-SW_DMZ
 ip address 203.0.118.1 255.255.255.240
 duplex auto
 speed auto
!
interface FastEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface Serial0/0/0
 description Link-ISP_TX
 ip address 203.0.118.18 255.255.255.252
!
interface Serial0/0/1
 no ip address
 clock rate 2000000
 shutdown
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 router-id 5.5.5.5
 log-adjacency-changes
 passive-interface FastEthernet0/0
 network 203.0.118.16 0.0.0.3 area 0
 network 203.0.118.0 0.0.0.15 area 0
!
ip classless
!
ip flow-export version 9
!
banner motd ^CAcceso restringido - Solo personal autorizado - LAB2 SOHO Equipo 6^C
!
line con 0
 exec-timeout 0 0
 password 7 0822455D0A16
 logging synchronous
 login
!
line aux 0
!
line vty 0 4
 password 7 0822455D0A16
 login
 transport input telnet
!
end
```

## ISP_BOG

```
Building configuration...

Current configuration : 1437 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname ISP_BOG
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
no ip cef
no ipv6 cef
!
license udi pid CISCO2811/K9 sn FTX1017XKF0-
!
no ip domain-lookup
!
spanning-tree mode pvst
!
interface FastEthernet0/0
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface FastEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface Serial0/0/0
 description Link-R_SOHO
 ip address 201.250.6.1 255.255.255.252
 clock rate 128000
!
interface Serial0/0/1
 description Link-ISP_NET
 ip address 97.110.86.1 255.255.255.252
 clock rate 128000
!
interface Serial0/1/0
 description Link-ISP_TX
 ip address 97.110.86.5 255.255.255.252
 clock rate 128000
!
interface Serial0/1/1
 no ip address
 clock rate 2000000
 shutdown
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 router-id 2.2.2.2
 log-adjacency-changes
 network 201.250.6.0 0.0.0.3 area 0
 network 97.110.86.0 0.0.0.3 area 0
 network 97.110.86.4 0.0.0.3 area 0
!
ip classless
!
ip flow-export version 9
!
banner motd ^CAcceso restringido - Solo personal autorizado - LAB2 SOHO Equipo 6^C
!
line con 0
 exec-timeout 0 0
 password 7 0822455D0A16
 logging synchronous
 login
!
line aux 0
!
line vty 0 4
 password 7 0822455D0A16
 login
 transport input telnet
!
end
```

## ISP_NET

```
Building configuration...

Current configuration : 1205 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname ISP_NET
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
no ip cef
no ipv6 cef
!
license udi pid CISCO2811/K9 sn FTX101756OV-
!
no ip domain-lookup
!
spanning-tree mode pvst
!
interface FastEthernet0/0
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface FastEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface Serial0/0/0
 description Link-ISP_BOG
 ip address 97.110.86.2 255.255.255.252
!
interface Serial0/0/1
 description Link-ISP_TX
 ip address 97.110.86.9 255.255.255.252
 clock rate 128000
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 router-id 3.3.3.3
 log-adjacency-changes
 network 97.110.86.0 0.0.0.3 area 0
 network 97.110.86.8 0.0.0.3 area 0
!
ip classless
!
ip flow-export version 9
!
banner motd ^CAcceso restringido - Solo personal autorizado - LAB2 SOHO Equipo 6^C
!
line con 0
 exec-timeout 0 0
 password 7 0822455D0A16
 logging synchronous
 login
!
line aux 0
!
line vty 0 4
 password 7 0822455D0A16
 login
 transport input telnet
!
end
```

## ISP_TX

```
Building configuration...

Current configuration : 1405 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname ISP_TX
!
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
no ip cef
no ipv6 cef
!
license udi pid CISCO2811/K9 sn FTX1017UXA3-
!
no ip domain-lookup
!
spanning-tree mode pvst
!
interface FastEthernet0/0
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface FastEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface Serial0/0/0
 description Link-ISP_BOG
 ip address 97.110.86.6 255.255.255.252
!
interface Serial0/0/1
 description Link-ISP_NET
 ip address 97.110.86.10 255.255.255.252
!
interface Serial0/1/0
 description Link-R_Servers
 ip address 203.0.118.17 255.255.255.252
 clock rate 128000
!
interface Serial0/1/1
 no ip address
 clock rate 2000000
 shutdown
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 router-id 4.4.4.4
 log-adjacency-changes
 network 97.110.86.4 0.0.0.3 area 0
 network 97.110.86.8 0.0.0.3 area 0
 network 203.0.118.16 0.0.0.3 area 0
!
ip classless
!
ip flow-export version 9
!
banner motd ^CAcceso restringido - Solo personal autorizado - LAB2 SOHO Equipo 6^C
!
line con 0
 exec-timeout 0 0
 password 7 0822455D0A16
 logging synchronous
 login
!
line aux 0
!
line vty 0 4
 password 7 0822455D0A16
 login
 transport input telnet
!
end
```
