# Split – Branch

Devices: **RT1-St** (router + CUCME), **SW1-St**.
Addressing and parameters: root [`README.md`](../README.md). Only `<PUB_xx>` (DHCP IPs of the Gig0/2 interfaces) and the phone's MAC address still need filling in.
Common commands (time zone, NTP → `10.0.0.5`, SNMP, Syslog and SSH ACL): section 6 of the root README.

---

## RT1-St

### Part 2 – Base configuration (RT1-St)

First apply the common base (root README, section 6) with `hostname RT1-St` and `ntp server 10.0.0.5`.

```
configure terminal
interface GigabitEthernet0/1
 description Trunk to SW1-St Fa0/2
 no ip address
 no shutdown
exit
interface GigabitEthernet0/1.5
 description VLAN 5 - AP
 encapsulation dot1Q 5
 ip address 10.3.5.1 255.255.255.0
interface GigabitEthernet0/1.30
 description VLAN 30 - STAFF
 encapsulation dot1Q 30
 ip address 10.3.30.1 255.255.255.0
interface GigabitEthernet0/1.50
 description VLAN 50 - WIRELESS
 encapsulation dot1Q 50
 ip address 10.3.50.1 255.255.255.0
interface GigabitEthernet0/1.60
 description VLAN 60 - GUEST
 encapsulation dot1Q 60
 ip address 10.3.60.1 255.255.255.0
interface GigabitEthernet0/1.99
 description VLAN 99 - MGMT
 encapsulation dot1Q 99
 ip address 10.3.99.1 255.255.255.0
exit
!
interface Loopback0
 description Multimedia - 50 users
 ip address 10.3.100.1 255.255.255.192
interface Loopback2
 description Communication - 100 users
 ip address 10.3.102.1 255.255.255.128
exit
!
! ---- Local DHCP ----
ip dhcp excluded-address 10.3.5.1 10.3.5.10
ip dhcp pool AP
 network 10.3.5.0 255.255.255.0
 default-router 10.3.5.1
 dns-server 8.8.8.8
! option 43 = WLC IP (10.1.5.10) so the APs can find it
 option 43 hex f104.0a01.050a
exit
ip dhcp excluded-address 10.3.30.1 10.3.30.10
ip dhcp pool STAFF
 network 10.3.30.0 255.255.255.0
 default-router 10.3.30.1
 dns-server 8.8.8.8
exit
ip dhcp excluded-address 10.3.50.1 10.3.50.10
ip dhcp pool WIRELESS
 network 10.3.50.0 255.255.255.0
 default-router 10.3.50.1
 dns-server 8.8.8.8
exit
ip dhcp excluded-address 10.3.60.1 10.3.60.10
ip dhcp pool GUEST
 network 10.3.60.0 255.255.255.0
 default-router 10.3.60.1
 dns-server 8.8.8.8
exit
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

Write down the IP received (`<PUB_ST>`). The other two routers use this IP for their tunnel and crypto map.

### Part 3 (Step 3) – New voice network: VLAN 40 VOIP

In SRWE the Design network was Loopback1. It now becomes the VLAN 40 voice network (10.3.40.0/24) and Lo1 is removed.

```
configure terminal
no interface Loopback1
!
interface GigabitEthernet0/1.40
 description VLAN 40 - VOIP
 encapsulation dot1Q 40
 ip address 10.3.40.1 255.255.255.0
exit
!
! Loopbacks are advertised in OSPF with their real mask (not /32)
interface Loopback0
 description Multimedia - 50 users
 ip ospf network point-to-point
interface Loopback2
 description Communication - 100 users
 ip ospf network point-to-point
end
```

### Part 4 – IPSec VPN (GRE over IPSec)

```
configure terminal
crypto isakmp policy 100
 encryption aes 128
 hash sha
 authentication pre-share
 group 5
exit
crypto isakmp key z4gr3b$pl1t address <PUB_ZG>
crypto isakmp key Pvl4$pl1t address <PUB_PL>
!
crypto ipsec transform-set TSET esp-aes 128 esp-sha-hmac
exit
!
ip access-list extended VPN-ST-ZG
 permit gre host <PUB_ST> host <PUB_ZG>
 deny ip any any
exit
ip access-list extended VPN-ST-PL
 permit gre host <PUB_ST> host <PUB_PL>
 deny ip any any
exit
!
crypto map CROATIA 10 ipsec-isakmp
 description VPN Split-Zagreb
 set peer <PUB_ZG>
 set transform-set TSET
 match address VPN-ST-ZG
exit
crypto map CROATIA 20 ipsec-isakmp
 description VPN Split-Pula
 set peer <PUB_PL>
 set transform-set TSET
 match address VPN-ST-PL
exit
!
interface Tunnel0
 description VPN Split-Zagreb
 ip address 10.0.0.6 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/2
 tunnel destination <PUB_ZG>
exit
interface Tunnel1
 description VPN Split-Pula
 ip address 10.0.0.10 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/2
 tunnel destination <PUB_PL>
exit
!
interface GigabitEthernet0/2
 crypto map CROATIA
exit
end
```

### Part 5 – Routing (OSPF 100)

```
configure terminal
! Part 5c: make sure no old static routes are left
do show running-config | include ip route
!
! Part 5d: default route to the gateway received via DHCP
ip route 0.0.0.0 0.0.0.0 dhcp
!
router ospf 100
 router-id 3.3.3.3
 passive-interface default
 no passive-interface Tunnel0
 no passive-interface Tunnel1
 network 10.0.0.6 0.0.0.0 area 0
 network 10.0.0.10 0.0.0.0 area 0
 network 10.3.100.1 0.0.0.0 area 0
 network 10.3.102.1 0.0.0.0 area 0
 network 10.3.5.1 0.0.0.0 area 0
 network 10.3.30.1 0.0.0.0 area 0
 network 10.3.40.1 0.0.0.0 area 0
 network 10.3.50.1 0.0.0.0 area 0
 network 10.3.60.1 0.0.0.0 area 0
 network 10.3.99.1 0.0.0.0 area 0
 default-information originate
exit
end
```

> `ip route 0.0.0.0 0.0.0.0 dhcp` points to the gateway received via DHCP. To check it: `show dhcp lease`.

### Part 6 – NAT (PAT)

```
configure terminal
ip access-list standard NAT-INSIDE
 permit 10.1.0.0 0.0.255.255
 permit 10.2.0.0 0.0.255.255
 permit 10.3.0.0 0.0.255.255
 permit 10.0.0.0 0.0.0.15
exit
!
interface GigabitEthernet0/1.5
 ip nat inside
interface GigabitEthernet0/1.30
 ip nat inside
interface GigabitEthernet0/1.40
 ip nat inside
interface GigabitEthernet0/1.50
 ip nat inside
interface GigabitEthernet0/1.60
 ip nat inside
interface GigabitEthernet0/1.99
 ip nat inside
interface GigabitEthernet0/2
 ip nat outside
exit
!
ip nat inside source list NAT-INSIDE interface GigabitEthernet0/2 overload
end
```

### Part 7 – Telephony (CUCME Split)

```
copy http://172.16.208.100/Materiais/Files/CCNA4/CP7912080004SCCP080108A.sbin flash:
!
configure terminal
tftp-server flash:CP7912080004SCCP080108A.sbin
!
ip dhcp excluded-address 10.3.40.1 10.3.40.10
ip dhcp pool VOICE
 network 10.3.40.0 255.255.255.0
 default-router 10.3.40.1
 dns-server 8.8.8.8
 option 150 ip 10.3.40.1
 lease 7
exit
!
telephony-service
 max-ephones 64
 max-dn 128
 ip source-address 10.3.40.1 port 2000
 system message CROATIA - SPLIT
 cnf-file location flash:
 load 7912 CP7912080004SCCP080108A.sbin
 create cnf-files
exit
!
ephone-dn 1
 number 3001
!
ephone 1
 mac-address <MAC_TEL_3001>
 type 7912
 button 1:1
!
dial-peer voice 1000 voip
 description OUTGOING CALLS ZAGREB
 destination-pattern 1...
 session-target ipv4:10.1.10.20
exit
dial-peer voice 2000 voip
 description OUTGOING CALLS PULA
 destination-pattern 2...
 session-target ipv4:10.2.40.1
exit
end
```

### Part 10a/b – GUEST Internet only, VoIP no Internet

```
configure terminal
ip access-list extended GUEST-IN
 permit udp any any eq bootps
 permit udp any any eq domain
 deny ip any 10.1.0.0 0.0.255.255
 deny ip any 10.2.0.0 0.0.255.255
 deny ip any 10.3.0.0 0.0.255.255
 deny ip any 10.0.0.0 0.0.0.15
 permit ip any any
exit
!
ip access-list extended VOIP-IN
 permit udp any any eq bootps
 permit ip any 10.1.0.0 0.0.255.255
 permit ip any 10.2.0.0 0.0.255.255
 permit ip any 10.3.0.0 0.0.255.255
 permit ip any 10.0.0.0 0.0.0.15
 deny ip any any log
exit
!
interface GigabitEthernet0/1.60
 ip access-group GUEST-IN in
interface GigabitEthernet0/1.40
 ip access-group VOIP-IN in
end
```

> VOIP-IN still allows traffic to the router itself, because the voice gateway is inside 10.3.0.0/16. That is what lets TFTP and SCCP reach the CUCME.

### RT1-St verification

```
show crypto isakmp sa
show crypto ipsec sa
show ip ospf neighbor
show ip route ospf
show ip nat translations
show telephony-service
show ephone registered
show ntp associations
ping 10.0.0.5
ping 10.0.0.9
```

---

## SW1-St

### Part 2 + Step 3 – Base configuration (with VLAN 40) + Layer 2 security

First apply the common base (root README, section 6) with `hostname SW1-St` and `ntp server 10.0.0.5`.

| Feature | Where |
|---|---|
| Port security (sticky, `restrict`) | Fa0/1 (max 2), Fa0/16 (max 3: phone + PC) |
| PortFast + BPDU Guard | access ports + AP port |
| DHCP snooping | VLANs 5, 30, 40, 50, 60. Trusted: Fa0/2 (router, which is the DHCP server) |
| Dynamic ARP Inspection | same VLANs. Trusted: Fa0/2 and Fa0/21 (FlexConnect AP) |
| DTP off, native VLAN 888 | trunk to RT1-St |
| Unused ports | VLAN 999 + `shutdown` |

```
configure terminal
vlan 5
 name AP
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
! ---- DHCP snooping + DAI ----
ip dhcp snooping
ip dhcp snooping vlan 5,30,40,50,60
no ip dhcp snooping information option
ip arp inspection vlan 5,30,40,50,60
ip arp inspection validate src-mac dst-mac ip
!
! ---- Trunk to RT1-St (router-on-a-stick) ----
interface FastEthernet0/2
 description Trunk to RT1-St Gig0/1
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 888
 switchport trunk allowed vlan 5,30,40,50,60,99
 ip dhcp snooping trust
 ip arp inspection trust
 no shutdown
!
! ---- PCD (STAFF) ----
interface FastEthernet0/1
 description PCD - STAFF
 switchport mode access
 switchport access vlan 30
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
! ---- IP phone 3001 (+ PC behind it) ----
interface FastEthernet0/16
 description IP Phone 3001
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
!
! ---- AP1-St in FlexConnect: trunk, native VLAN 5 (AP management) ----
interface FastEthernet0/21
 description AP1-St (FlexConnect)
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 5
 switchport trunk allowed vlan 5,50,60
 ip arp inspection trust
 ip dhcp snooping limit rate 30
 spanning-tree portfast trunk
 spanning-tree bpduguard enable
 no shutdown
!
! ---- Unused ports -> parking VLAN, shut down ----
interface range FastEthernet0/3 - 15 , FastEthernet0/17 - 20 , FastEthernet0/22 - 24 , GigabitEthernet0/1 - 2
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface Vlan99
 description Management
 ip address 10.3.99.11 255.255.255.0
 no shutdown
exit
ip default-gateway 10.3.99.1
end
copy running-config startup-config
```

> The AP port is the only trunk with native VLAN 5. A FlexConnect AP talks to the WLC untagged (VLAN 5) and sends the wireless clients tagged in VLAN 50 / 60.

### SW1-St verification

```
show vlan brief
show interfaces trunk
show interfaces fa0/16 switchport
show port-security
show ip dhcp snooping binding
show ip arp inspection statistics
show interfaces status err-disabled
```
