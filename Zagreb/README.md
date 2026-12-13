# Zagreb – HQ

Devices: **RT1-Zg**, **MLS1-Zg**, **MLS2-Zg**, **SW1-Zg**, **SW2-Zg**, **DHCP-Server** (CUCME), **WLC**.
Addressing and parameters: root [`README.md`](../README.md). Only `<PUB_xx>` (DHCP IPs of the Gig0/2 interfaces) and the phones' MAC addresses still need filling in.
Common commands (time zone, NTP, SNMP, Syslog and SSH ACL): section 6 of the root README, to apply on every device.

> Reminder (physical equipment): on the MLS the interfaces may be `FastEthernet0/X` instead of `GigabitEthernet`. Adjust the names to match `show ip interface brief`.

---

## RT1-Zg

### Part 2 – Base configuration (RT1-Zg)

First apply the common base (root README, section 6) with `hostname RT1-Zg`. In that block, replace the `ntp server` line with the one from Part 8 below.

```
configure terminal
interface GigabitEthernet0/0
 description Link to MLS1-Zg Gig0/1
 ip address 10.1.255.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 description Link to MLS2-Zg Gig0/1
 ip address 10.1.255.5 255.255.255.252
 no shutdown
end
```

### Part 3 – Internet interface (DHCP)

```
configure terminal
interface GigabitEthernet0/2
 description Internet Connection
 no ip address
 ip address dhcp
 no cdp enable
 no ip proxy-arp
 no ip redirects
 no ip unreachables
 no shutdown
exit
end
show ip interface brief
show dhcp lease
```

Write down the IP received (`<PUB_ZG>`). Pula and Split use this IP for their tunnel and crypto map.

### Part 4 – IPSec VPN (GRE over IPSec)

```
configure terminal
! ---- ISAKMP (phase 1) ----
crypto isakmp policy 100
 encryption aes 128
 hash sha
 authentication pre-share
 group 5
exit
crypto isakmp key z4gr3bPvl4 address <PUB_PL>
crypto isakmp key z4gr3b$pl1t address <PUB_ST>
!
! ---- IPSec (phase 2) ----
crypto ipsec transform-set TSET esp-aes 128 esp-sha-hmac
exit
!
! ---- Traffic to encrypt (GRE between public IPs) ----
ip access-list extended VPN-ZG-PL
 permit gre host <PUB_ZG> host <PUB_PL>
 deny ip any any
exit
ip access-list extended VPN-ZG-ST
 permit gre host <PUB_ZG> host <PUB_ST>
 deny ip any any
exit
!
! ---- Crypto map ----
crypto map CROATIA 10 ipsec-isakmp
 description VPN Zagreb-Pula
 set peer <PUB_PL>
 set transform-set TSET
 match address VPN-ZG-PL
exit
crypto map CROATIA 20 ipsec-isakmp
 description VPN Zagreb-Split
 set peer <PUB_ST>
 set transform-set TSET
 match address VPN-ZG-ST
exit
!
! ---- Tunnels ----
interface Tunnel0
 description VPN Zagreb-Pula
 ip address 10.0.0.1 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/2
 tunnel destination <PUB_PL>
exit
interface Tunnel1
 description VPN Zagreb-Split
 ip address 10.0.0.5 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/2
 tunnel destination <PUB_ST>
exit
!
interface GigabitEthernet0/2
 crypto map CROATIA
exit
end
```

> The Annex 1 template uses `esp-3des`. The assignment requires **AES 128**, so it is `esp-aes 128 esp-sha-hmac`.

### Part 5 – Routing (OSPF 100)

```
configure terminal
! Part 5c: make sure no old static routes are left
do show running-config | include ip route
!
! Part 5d: default route to the gateway received via DHCP
ip route 0.0.0.0 0.0.0.0 dhcp
!
! ---- OSPF ----
router ospf 100
 router-id 1.1.1.1
 network 10.0.0.1 0.0.0.0 area 0
 network 10.0.0.5 0.0.0.0 area 0
 network 10.1.255.1 0.0.0.0 area 0
 network 10.1.255.5 0.0.0.0 area 0
 default-information originate
exit
end
```

> `ip route 0.0.0.0 0.0.0.0 dhcp` points to the gateway received via DHCP. To check it: `show dhcp lease`.
> Gig0/2 is **not** added to OSPF. If it were, the tunnels would hit *recursive routing*.

### Part 6 – NAT (dynamic/PAT + port forwarding)

```
configure terminal
ip access-list standard NAT-INSIDE
 permit 10.1.0.0 0.0.255.255
 permit 10.2.0.0 0.0.255.255
 permit 10.3.0.0 0.0.255.255
 permit 10.0.0.0 0.0.0.15
exit
!
interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat inside
interface GigabitEthernet0/2
 ip nat outside
exit
!
ip nat inside source list NAT-INSIDE interface GigabitEthernet0/2 overload
!
! ---- Port forwarding to the DHCP-Server (http, https, ssh) ----
ip nat inside source static tcp 10.1.10.20 80  interface GigabitEthernet0/2 80
ip nat inside source static tcp 10.1.10.20 443 interface GigabitEthernet0/2 443
ip nat inside source static tcp 10.1.10.20 22  interface GigabitEthernet0/2 22
end
```

Test (Part 6e): from a PC on the ISEP ACADEMY network, `http://<PUB_ZG>`, `https://<PUB_ZG>` and `ssh admin@<PUB_ZG>`.

### Part 8 – NTP (network time server)

```
configure terminal
ip domain-lookup
ip name-server 8.8.8.8
ntp server pt.pool.ntp.org prefer
ntp update-calendar
! (optional, if the external NTP server is not reachable in the lab)
! ntp master 3
end
```

### RT1-Zg verification

```
show crypto isakmp sa
show crypto ipsec sa
show interfaces tunnel 0
show ip ospf neighbor
show ip route
show ip nat translations
show ip nat statistics
show ntp status
ping 10.0.0.2
ping 10.0.0.6
```

---

## MLS1-Zg / MLS2-Zg

### Part 2 – Base configuration

First apply the common base (root README, section 6) with `hostname MLS1-Zg`/`MLS2-Zg` and `ntp server 10.1.255.1` (MLS1) / `10.1.255.5` (MLS2).

> On the physical equipment the MLS interfaces may be `FastEthernet0/X`. Check with `show ip interface brief` and adjust the names.

**Common to both MLS (VLANs, EtherChannel and trunks)**
```
configure terminal
ip routing
vlan 5
 name AP
vlan 10
 name SERVERS
vlan 20
 name ADMIN
vlan 30
 name STAFF
vlan 40
 name VOIP
vlan 50
 name WIRELESS
vlan 60
 name GUEST
vlan 99
 name MGMT
vlan 888
 name NATIVE
vlan 999
 name PARKING
exit
!
! ---- EtherChannel MLS1 <-> MLS2 (LACP) ----
interface range GigabitEthernet0/2 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 888
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 channel-group 1 mode active
 no shutdown
exit
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 888
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
!
! ---- Trunks to SW1-Zg and SW2-Zg ----
interface range GigabitEthernet0/4 - 5
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 888
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 no shutdown
end
```

> Security on the MLS: trunks use native VLAN 888 (unused), static mode (`nonegotiate`, no DTP) and an explicit list of allowed VLANs. Shut down every unused MLS port and put it in VLAN 999 (`switchport access vlan 999` + `shutdown`). The range depends on the model, so check it with `show interfaces status`.

**MLS1-Zg (HSRP active, primary root)**
```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree vlan 5,10,20,30,40,50,60,99 root primary
!
interface GigabitEthernet0/1
 description Link to RT1-Zg Gig0/0
 no switchport
 ip address 10.1.255.2 255.255.255.252
 no shutdown
!
interface Vlan5
 description AP
 ip address 10.1.5.2 255.255.255.0
 standby 5 ip 10.1.5.1
 standby 5 priority 110
 standby 5 preempt
 ip helper-address 10.1.10.20
 no shutdown
interface Vlan10
 description SERVERS
 ip address 10.1.10.2 255.255.255.0
 standby 10 ip 10.1.10.1
 standby 10 priority 110
 standby 10 preempt
 no shutdown
interface Vlan20
 description ADMIN
 ip address 10.1.20.2 255.255.255.0
 standby 20 ip 10.1.20.1
 standby 20 priority 110
 standby 20 preempt
 ip helper-address 10.1.10.20
 no shutdown
interface Vlan30
 description STAFF
 ip address 10.1.30.2 255.255.255.0
 standby 30 ip 10.1.30.1
 standby 30 priority 110
 standby 30 preempt
 ip helper-address 10.1.10.20
 no shutdown
interface Vlan40
 description VOIP
 ip address 10.1.40.2 255.255.255.0
 standby 40 ip 10.1.40.1
 standby 40 priority 110
 standby 40 preempt
 ip helper-address 10.1.10.20
 no shutdown
interface Vlan50
 description WIRELESS
 ip address 10.1.50.2 255.255.255.0
 standby 50 ip 10.1.50.1
 standby 50 priority 110
 standby 50 preempt
 ip helper-address 10.1.10.20
 no shutdown
interface Vlan60
 description GUEST
 ip address 10.1.60.2 255.255.255.0
 standby 60 ip 10.1.60.1
 standby 60 priority 110
 standby 60 preempt
 ip helper-address 10.1.10.20
 no shutdown
interface Vlan99
 description MGMT
 ip address 10.1.99.2 255.255.255.0
 standby 99 ip 10.1.99.1
 standby 99 priority 110
 standby 99 preempt
 no shutdown
end
```

**MLS2-Zg (HSRP standby, secondary root)**
```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree vlan 5,10,20,30,40,50,60,99 root secondary
!
interface GigabitEthernet0/1
 description Link to RT1-Zg Gig0/1
 no switchport
 ip address 10.1.255.6 255.255.255.252
 no shutdown
!
interface Vlan5
 description AP
 ip address 10.1.5.3 255.255.255.0
 standby 5 ip 10.1.5.1
 standby 5 preempt
 ip helper-address 10.1.10.20
 no shutdown
interface Vlan10
 description SERVERS
 ip address 10.1.10.3 255.255.255.0
 standby 10 ip 10.1.10.1
 standby 10 preempt
 no shutdown
interface Vlan20
 description ADMIN
 ip address 10.1.20.3 255.255.255.0
 standby 20 ip 10.1.20.1
 standby 20 preempt
 ip helper-address 10.1.10.20
 no shutdown
interface Vlan30
 description STAFF
 ip address 10.1.30.3 255.255.255.0
 standby 30 ip 10.1.30.1
 standby 30 preempt
 ip helper-address 10.1.10.20
 no shutdown
interface Vlan40
 description VOIP
 ip address 10.1.40.3 255.255.255.0
 standby 40 ip 10.1.40.1
 standby 40 preempt
 ip helper-address 10.1.10.20
 no shutdown
interface Vlan50
 description WIRELESS
 ip address 10.1.50.3 255.255.255.0
 standby 50 ip 10.1.50.1
 standby 50 preempt
 ip helper-address 10.1.10.20
 no shutdown
interface Vlan60
 description GUEST
 ip address 10.1.60.3 255.255.255.0
 standby 60 ip 10.1.60.1
 standby 60 preempt
 ip helper-address 10.1.10.20
 no shutdown
interface Vlan99
 description MGMT
 ip address 10.1.99.3 255.255.255.0
 standby 99 ip 10.1.99.1
 standby 99 preempt
 no shutdown
end
```

### Part 5 – Routing (OSPF 100)

**MLS1-Zg**
```
configure terminal
do show running-config | include ip route
!
router ospf 100
 router-id 4.4.4.4
 passive-interface default
 no passive-interface GigabitEthernet0/1
 network 10.1.255.2 0.0.0.0 area 0
 network 10.1.5.2 0.0.0.0 area 0
 network 10.1.10.2 0.0.0.0 area 0
 network 10.1.20.2 0.0.0.0 area 0
 network 10.1.30.2 0.0.0.0 area 0
 network 10.1.40.2 0.0.0.0 area 0
 network 10.1.50.2 0.0.0.0 area 0
 network 10.1.60.2 0.0.0.0 area 0
 network 10.1.99.2 0.0.0.0 area 0
exit
end
```

**MLS2-Zg**
```
configure terminal
do show running-config | include ip route
!
router ospf 100
 router-id 5.5.5.5
 passive-interface default
 no passive-interface GigabitEthernet0/1
 network 10.1.255.6 0.0.0.0 area 0
 network 10.1.5.3 0.0.0.0 area 0
 network 10.1.10.3 0.0.0.0 area 0
 network 10.1.20.3 0.0.0.0 area 0
 network 10.1.30.3 0.0.0.0 area 0
 network 10.1.40.3 0.0.0.0 area 0
 network 10.1.50.3 0.0.0.0 area 0
 network 10.1.60.3 0.0.0.0 area 0
 network 10.1.99.3 0.0.0.0 area 0
exit
end
```

> The `network` statements use each SVI's **real** IP (.2 on MLS1, .3 on MLS2), not the HSRP virtual IP (.1).

### Part 10a/b – GUEST Internet only, VoIP no Internet (apply on BOTH MLS)

```
configure terminal
ip access-list extended GUEST-IN
 remark DHCP and DNS
 permit udp any any eq bootps
 permit udp any any eq domain
 remark Block company internal networks
 deny ip any 10.1.0.0 0.0.255.255
 deny ip any 10.2.0.0 0.0.255.255
 deny ip any 10.3.0.0 0.0.255.255
 deny ip any 10.0.0.0 0.0.0.15
 remark Everything else = Internet
 permit ip any any
exit
!
ip access-list extended VOIP-IN
 remark DHCP
 permit udp any any eq bootps
 remark Internal networks only (CUCME, phones at other sites)
 permit ip any 10.1.0.0 0.0.255.255
 permit ip any 10.2.0.0 0.0.255.255
 permit ip any 10.3.0.0 0.0.255.255
 permit ip any 10.0.0.0 0.0.0.15
 deny ip any any log
exit
!
interface Vlan60
 ip access-group GUEST-IN in
interface Vlan40
 ip access-group VOIP-IN in
end
```

> The SNMP-SRV1 and SSH-ADMIN-STAFF ACLs (Part 10c/d) are in the common commands.

---

## SW1-Zg / SW2-Zg

### Part 2 – Base configuration + Layer 2 security

First apply the common base (root README, section 6) with `hostname SW1-Zg`/`SW2-Zg` and `ntp server 10.1.255.1` (SW1) / `10.1.255.5` (SW2).

Security applied (same policy as SRWE, see root README section 7):

| Feature | Where |
|---|---|
| Port security (sticky, `restrict`) | all access ports (max 2 for one device, max 3 for PC + phone / PC + VM) |
| PortFast + BPDU Guard | all access ports |
| DHCP snooping | VLANs 5, 20, 30, 40, 50, 60. Trusted: uplinks + WLC |
| Dynamic ARP Inspection | same VLANs. Trusted: uplinks + WLC |
| DTP off, native VLAN 888 | all trunks |
| Unused ports | VLAN 999 + `shutdown` |

**SW1-Zg** (Server 1, DHCP-Server, PCA ADMIN + phone 1001)
```
configure terminal
vlan 5
 name AP
vlan 10
 name SERVERS
vlan 20
 name ADMIN
vlan 30
 name STAFF
vlan 40
 name VOIP
vlan 50
 name WIRELESS
vlan 60
 name GUEST
vlan 99
 name MGMT
vlan 888
 name NATIVE
vlan 999
 name PARKING
exit
!
! ---- DHCP snooping (VLAN 10 excluded: static servers + DHCP-Server) ----
ip dhcp snooping
ip dhcp snooping vlan 5,20,30,40,50,60
no ip dhcp snooping information option
!
! ---- Dynamic ARP Inspection ----
ip arp inspection vlan 5,20,30,40,50,60
ip arp inspection validate src-mac dst-mac ip
!
interface range GigabitEthernet0/1 - 2
 description Trunks to MLS1-Zg / MLS2-Zg
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 888
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 ip dhcp snooping trust
 ip arp inspection trust
 no shutdown
exit
!
! ---- Access ports ----
interface FastEthernet0/1
 description Server 1 (Syslog/SNMP/LibreNMS)
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 3
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 ip dhcp snooping limit rate 15
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
interface FastEthernet0/2
 description DHCP-Server / CUCME
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 ip dhcp snooping limit rate 15
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
interface FastEthernet0/10
 description PCA + IP Phone 1001
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 40
 mls qos trust cos
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 3
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 ip dhcp snooping limit rate 15
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
!
! ---- Unused ports -> parking VLAN, shut down ----
interface range FastEthernet0/3 - 9 , FastEthernet0/11 - 24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface Vlan99
 description Management
 ip address 10.1.99.11 255.255.255.0
 no shutdown
exit
ip default-gateway 10.1.99.1
end
copy running-config startup-config
```

> In the topology, Server 1 and the DHCP-Server are both shown connected to an "Fa0/2". Check which ports they use in the lab and adjust (both go in VLAN 10).
> VLAN 10 is left out of DHCP snooping and DAI on purpose: its devices have static IPs and the DHCP-Server replies come from an access port. Enabling it there would drop the DHCP offers.

**SW2-Zg** (PCB STAFF + phone 1002, AP, WLC)
```
configure terminal
vlan 5
 name AP
vlan 10
 name SERVERS
vlan 20
 name ADMIN
vlan 30
 name STAFF
vlan 40
 name VOIP
vlan 50
 name WIRELESS
vlan 60
 name GUEST
vlan 99
 name MGMT
vlan 888
 name NATIVE
vlan 999
 name PARKING
exit
!
! ---- DHCP snooping (VLAN 10 excluded: static servers + DHCP-Server) ----
ip dhcp snooping
ip dhcp snooping vlan 5,20,30,40,50,60
no ip dhcp snooping information option
!
! ---- Dynamic ARP Inspection ----
ip arp inspection vlan 5,20,30,40,50,60
ip arp inspection validate src-mac dst-mac ip
!
interface range GigabitEthernet0/1 - 2
 description Trunks to MLS1-Zg / MLS2-Zg
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 888
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 ip dhcp snooping trust
 ip arp inspection trust
 no shutdown
exit
!
! ---- Access ports ----
interface FastEthernet0/20
 description PCB + IP Phone 1002
 switchport mode access
 switchport access vlan 30
 switchport voice vlan 40
 mls qos trust cos
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 3
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 ip dhcp snooping limit rate 15
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
interface FastEthernet0/21
 description AP1-Zg (local mode)
 switchport mode access
 switchport access vlan 5
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 ip dhcp snooping limit rate 15
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
!
! ---- WLC (trunk, trusted: the WLC relays wireless clients' DHCP) ----
interface FastEthernet0/23
 description WLC Port 1
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 888
 switchport trunk allowed vlan 5,50,60
 ip dhcp snooping trust
 ip arp inspection trust
 spanning-tree portfast trunk
 no shutdown
!
! ---- Unused ports -> parking VLAN, shut down ----
interface range FastEthernet0/1 - 19 , FastEthernet0/22 , FastEthernet0/24
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface Vlan99
 description Management
 ip address 10.1.99.12 255.255.255.0
 no shutdown
exit
ip default-gateway 10.1.99.1
end
copy running-config startup-config
```

### Security verification

```
show port-security
show port-security interface fa0/10
show ip dhcp snooping
show ip dhcp snooping binding
show ip arp inspection
show ip arp inspection statistics
show interfaces trunk
show spanning-tree summary
show interfaces status
```

> If a port goes into **err-disabled** (BPDU guard) or ARP traffic gets dropped: `show interfaces status err-disabled`, then `shutdown` / `no shutdown` on the port. To reset the sticky MACs: `clear port-security sticky interface fa0/X`.

---

## DHCP-Server (router emulating a server + CUCME)

### Part 2 – Base configuration + Zagreb DHCP

First apply the common base (root README, section 6) with `hostname DHCP-Server` and `ntp server 10.1.255.1`.

```
configure terminal
interface GigabitEthernet0/0
 description VLAN 10 - SERVERS
 ip address 10.1.10.20 255.255.255.0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.1.10.1
!
ip dhcp excluded-address 10.1.5.1 10.1.5.10
ip dhcp pool AP
 network 10.1.5.0 255.255.255.0
 default-router 10.1.5.1
 dns-server 8.8.8.8
 option 43 hex f104.0a01.050a
exit
ip dhcp excluded-address 10.1.20.1 10.1.20.10
ip dhcp pool ADMIN
 network 10.1.20.0 255.255.255.0
 default-router 10.1.20.1
 dns-server 8.8.8.8
exit
ip dhcp excluded-address 10.1.30.1 10.1.30.10
ip dhcp pool STAFF
 network 10.1.30.0 255.255.255.0
 default-router 10.1.30.1
 dns-server 8.8.8.8
exit
ip dhcp excluded-address 10.1.50.1 10.1.50.10
ip dhcp pool WIRELESS
 network 10.1.50.0 255.255.255.0
 default-router 10.1.50.1
 dns-server 8.8.8.8
exit
ip dhcp excluded-address 10.1.60.1 10.1.60.10
ip dhcp pool GUEST
 network 10.1.60.0 255.255.255.0
 default-router 10.1.60.1
 dns-server 8.8.8.8
exit
end
```

> The VLAN 40 pool (VOICE) is in Part 7. `option 43` gives the APs the WLC's IP (10.1.5.10).

### Part 6d – HTTP/HTTPS/SSH servers

```
configure terminal
ip domain-name croatia.local
ip http server
ip http secure-server
ip http authentication local
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
end
```

> **Part 6d vs 10d conflict:** the SSH-ADMIN-STAFF ACL on this device blocks SSH coming from outside (through port forwarding). To meet both, add `permit any` to the DHCP-Server's ACL **after** the ADMIN/STAFF lines, or check with the instructor.

### Part 7 – Telephony (CUCME Zagreb)

```
! ---- Phone firmware (from the ISEP ACADEMY network) ----
copy http://172.16.208.100/Materiais/Files/CCNA4/CP7912080004SCCP080108A.sbin flash:
!
configure terminal
tftp-server flash:CP7912080004SCCP080108A.sbin
!
ip dhcp excluded-address 10.1.40.1 10.1.40.10
ip dhcp pool VOICE
 network 10.1.40.0 255.255.255.0
 default-router 10.1.40.1
 dns-server 8.8.8.8
 option 150 ip 10.1.10.20
 lease 7
exit
!
telephony-service
 max-ephones 64
 max-dn 128
 ip source-address 10.1.10.20 port 2000
 system message CROATIA - ZAGREB HQ
 cnf-file location flash:
 load 7912 CP7912080004SCCP080108A.sbin
 create cnf-files
exit
!
ephone-dn 1
 number 1001
ephone-dn 2
 number 1002
!
ephone 1
 mac-address <MAC_TEL_1001>
 type 7912
 button 1:1
ephone 2
 mac-address <MAC_TEL_1002>
 type 7912
 button 1:2
!
! ---- Calls to the branches ----
dial-peer voice 2000 voip
 description OUTGOING CALLS PULA
 destination-pattern 2...
 session-target ipv4:10.2.40.1
exit
dial-peer voice 3000 voip
 description OUTGOING CALLS SPLIT
 destination-pattern 3...
 session-target ipv4:10.3.40.1
exit
end
```

> If `load` returns an error, try it without the extension: `load 7912 CP7912080004SCCP080108A`.

### Verification

```
show telephony-service
show ephone registered
show ip dhcp binding
show dial-peer voice summary
```

---

## WLC

### Part 2 – Base configuration

In the **startup wizard** (after `reset system`):

| Prompt | Value |
|---|---|
| System Name | WLC-Zg |
| Management Interface IP / Netmask / Gateway | 10.1.5.10 / 255.255.255.0 / 10.1.5.1 |
| Management Interface VLAN | 5 |
| Management Interface Port | 1 |
| Management Interface DHCP Server | 10.1.10.20 |
| Username / password | admin / Cisco123 (or whatever the instructor specifies) |

Then, in the CLI (AireOS has no `!` comments, so paste each block on its own):

**Dynamic interfaces**
```
config interface create wireless 50
config interface address dynamic-interface wireless 10.1.50.10 255.255.255.0 10.1.50.1
config interface port wireless 1
config interface dhcp dynamic-interface wireless primary 10.1.10.20
config interface create guest 60
config interface address dynamic-interface guest 10.1.60.10 255.255.255.0 10.1.60.1
config interface port guest 1
config interface dhcp dynamic-interface guest primary 10.1.10.20
```

**WLANs (WPA2-PSK)**
```
config wlan create 1 WIRELESS WIRELESS
config wlan interface 1 wireless
config wlan security wpa akm 802.1x disable 1
config wlan security wpa akm psk set-key ascii Cr0at1a2026 1
config wlan security wpa akm psk enable 1
config wlan flexconnect local-switching 1 enable
config wlan enable 1
config wlan create 2 GUEST GUEST
config wlan interface 2 guest
config wlan security wpa akm 802.1x disable 2
config wlan security wpa akm psk set-key ascii Gu3st2026 2
config wlan security wpa akm psk enable 2
config wlan flexconnect local-switching 2 enable
config wlan enable 2
save config
```

> `flexconnect local-switching` only affects APs in FlexConnect mode (Pula and Split). The Zagreb AP stays in *local* mode and sends its traffic to the WLC.

**AP names and AP Groups**

Check the current AP names with `show ap summary` and rename them (each AP reboots after joining a group):
```
config ap name AP1-Zg <CURRENT_NAME_AP_ZAGREB>
config ap name AP1-Pl <CURRENT_NAME_AP_PULA>
config ap name AP1-St <CURRENT_NAME_AP_SPLIT>
config wlan apgroup add Zagreb-APs Zagreb-HQ
config wlan apgroup add Pula-APs Pula-BR
config wlan apgroup add Split-APs Split-BR
config wlan apgroup interface-mapping add Zagreb-APs 1 wireless
config wlan apgroup interface-mapping add Zagreb-APs 2 guest
config wlan apgroup interface-mapping add Pula-APs 1 wireless
config wlan apgroup interface-mapping add Pula-APs 2 guest
config wlan apgroup interface-mapping add Split-APs 1 wireless
config wlan apgroup interface-mapping add Split-APs 2 guest
config ap group-name Zagreb-APs AP1-Zg
config ap group-name Pula-APs AP1-Pl
config ap group-name Split-APs AP1-St
save config
```

**FlexConnect on the branch APs** (wireless clients get local IPs: 10.2.50.x / 10.2.60.x in Pula, 10.3.x.x in Split)
```
config ap mode flexconnect AP1-Pl
config ap mode flexconnect AP1-St
```
Wait for both APs to rejoin (`show ap summary`), then:
```
config ap flexconnect vlan enable AP1-Pl
config ap flexconnect vlan native 5 AP1-Pl
config ap flexconnect vlan wlan 1 50 AP1-Pl
config ap flexconnect vlan wlan 2 60 AP1-Pl
config ap flexconnect vlan enable AP1-St
config ap flexconnect vlan native 5 AP1-St
config ap flexconnect vlan wlan 1 50 AP1-St
config ap flexconnect vlan wlan 2 60 AP1-St
save config
```

> For this to work the branch AP ports (SW1-Pl / SW1-St Fa0/21) are **trunks** with native VLAN 5. That is already in the Pula and Split files.

### Part 10c/d – Management access restriction (CPU ACL)

Same rules as the IOS devices: SSH only from ADMIN/STAFF, SNMP only from Server 1, everything else (CAPWAP, HTTPS, ping…) allowed.
```
config acl create MGMT-ACL
config acl rule add MGMT-ACL 1
config acl rule source address MGMT-ACL 1 10.1.20.0 255.255.255.0
config acl rule destination address MGMT-ACL 1 10.1.5.10 255.255.255.255
config acl rule protocol MGMT-ACL 1 6
config acl rule destination port range MGMT-ACL 1 22 22
config acl rule direction MGMT-ACL 1 in
config acl rule action MGMT-ACL 1 permit
config acl rule add MGMT-ACL 2
config acl rule source address MGMT-ACL 2 10.1.30.0 255.255.255.0
config acl rule destination address MGMT-ACL 2 10.1.5.10 255.255.255.255
config acl rule protocol MGMT-ACL 2 6
config acl rule destination port range MGMT-ACL 2 22 22
config acl rule direction MGMT-ACL 2 in
config acl rule action MGMT-ACL 2 permit
config acl rule add MGMT-ACL 3
config acl rule source address MGMT-ACL 3 10.2.30.0 255.255.255.0
config acl rule destination address MGMT-ACL 3 10.1.5.10 255.255.255.255
config acl rule protocol MGMT-ACL 3 6
config acl rule destination port range MGMT-ACL 3 22 22
config acl rule direction MGMT-ACL 3 in
config acl rule action MGMT-ACL 3 permit
config acl rule add MGMT-ACL 4
config acl rule source address MGMT-ACL 4 10.3.30.0 255.255.255.0
config acl rule destination address MGMT-ACL 4 10.1.5.10 255.255.255.255
config acl rule protocol MGMT-ACL 4 6
config acl rule destination port range MGMT-ACL 4 22 22
config acl rule direction MGMT-ACL 4 in
config acl rule action MGMT-ACL 4 permit
config acl rule add MGMT-ACL 5
config acl rule destination address MGMT-ACL 5 10.1.5.10 255.255.255.255
config acl rule protocol MGMT-ACL 5 6
config acl rule destination port range MGMT-ACL 5 22 22
config acl rule direction MGMT-ACL 5 in
config acl rule action MGMT-ACL 5 deny
config acl rule add MGMT-ACL 6
config acl rule source address MGMT-ACL 6 10.1.10.10 255.255.255.255
config acl rule destination address MGMT-ACL 6 10.1.5.10 255.255.255.255
config acl rule protocol MGMT-ACL 6 17
config acl rule destination port range MGMT-ACL 6 161 161
config acl rule direction MGMT-ACL 6 in
config acl rule action MGMT-ACL 6 permit
config acl rule add MGMT-ACL 7
config acl rule destination address MGMT-ACL 7 10.1.5.10 255.255.255.255
config acl rule protocol MGMT-ACL 7 17
config acl rule destination port range MGMT-ACL 7 161 161
config acl rule direction MGMT-ACL 7 in
config acl rule action MGMT-ACL 7 deny
config acl rule add MGMT-ACL 8
config acl rule action MGMT-ACL 8 permit
config acl apply MGMT-ACL
config acl cpu MGMT-ACL both
config network ssh enable
config network telnet disable
save config
```

### Part 8/9 – SNMP, Syslog and NTP

```
config snmp version v2c enable
config snmp community delete public
config snmp community delete private
config snmp community create cisco
config snmp community accessmode ro cisco
config snmp community ipaddr 10.1.10.10 255.255.255.255 cisco
config snmp community mode enable cisco
config syslog 10.1.10.10
config logging syslog level informational
config time ntp server 1 10.1.255.5
save config
```

### WLC verification

```
show ap summary
show wlan summary
show wlan apgroups
show ap config general AP1-Pl
show client summary
show acl cpu
show acl detailed MGMT-ACL
```

```
show snmpcommunity
show logging
show time
```
