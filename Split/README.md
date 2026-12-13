# Split – Branch

Devices: **Grila-ST** (router, DHCPv4/v6, CUCME), **SW1-St**, **AP1-St**.
Addressing and parameters: root [`README.md`](../README.md). Common commands (SRWE Part 3, time zone, NTP → `10.0.0.5`, SNMP, Syslog, SSH ACL): section 6 of the root README, on every IOS device first.

---

## Grila-ST

### Part 2 – SRWE base (SRWE Parts 6 and 8b)

Common base (root README, section 6) with `hostname Grila-ST` and `ntp server 10.0.0.5`.

```
configure terminal
ipv6 unicast-routing
interface GigabitEthernet0/1
 description Trunk to SW1-St Fa0/2
 no ip address
 no shutdown
exit
!
! ---- SRWE Part 8b – DHCPv4 and DHCPv6 for STAFF, WIRELESS, GUESTS ----
ip dhcp excluded-address 172.20.12.1
ip dhcp pool STAFF
 network 172.20.12.0 255.255.255.128
 default-router 172.20.12.1
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
exit
ip dhcp excluded-address 172.20.12.129
ip dhcp pool WIRELESS
 network 172.20.12.128 255.255.255.128
 default-router 172.20.12.129
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
exit
ip dhcp excluded-address 172.20.13.193
ip dhcp pool GUESTS
 network 172.20.13.192 255.255.255.224
 default-router 172.20.13.193
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
exit
ipv6 dhcp pool STAFF-V6
 address prefix 2001:C:0:0::/64
 dns-server 2001:4860:4860::8888
 domain-name isepacademy.ccna.itn.com
exit
ipv6 dhcp pool WIRELESS-V6
 address prefix 2001:C:0:1::/64
 dns-server 2001:4860:4860::8888
 domain-name isepacademy.ccna.itn.com
exit
ipv6 dhcp pool GUESTS-V6
 address prefix 2001:C:0:5::/64
 dns-server 2001:4860:4860::8888
 domain-name isepacademy.ccna.itn.com
exit
!
! ---- Subinterfaces (router-on-a-stick) ----
interface GigabitEthernet0/1.5
 description VLAN 5 - APs
 encapsulation dot1Q 5
 ip address 172.20.13.225 255.255.255.248
 ipv6 address 2001:C:0:6::1/64
 ipv6 address FE80::30 link-local
interface GigabitEthernet0/1.6
 description VLAN 6 - MANAGEMENT
 encapsulation dot1Q 6
 ip address 172.20.13.233 255.255.255.248
 ipv6 address 2001:C:0:7::1/64
 ipv6 address FE80::30 link-local
interface GigabitEthernet0/1.30
 description VLAN 30 - STAFF
 encapsulation dot1Q 30
 ip address 172.20.12.1 255.255.255.128
 ipv6 address 2001:C:0:0::1/64
 ipv6 address FE80::30 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp server STAFF-V6
interface GigabitEthernet0/1.50
 description VLAN 50 - WIRELESS
 encapsulation dot1Q 50
 ip address 172.20.12.129 255.255.255.128
 ipv6 address 2001:C:0:1::1/64
 ipv6 address FE80::30 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp server WIRELESS-V6
interface GigabitEthernet0/1.60
 description VLAN 60 - GUESTS
 encapsulation dot1Q 60
 ip address 172.20.13.193 255.255.255.224
 ipv6 address 2001:C:0:5::1/64
 ipv6 address FE80::30 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp server GUESTS-V6
exit
!
! ---- Loopbacks (SRWE: Lo0, Lo1 Design, Lo2) ----
interface Loopback0
 description Multimedia - 50 users
 ip address 172.20.13.1 255.255.255.192
 ipv6 address 2001:C:0:2::1/64
 ipv6 address FE80::30 link-local
 ip ospf network point-to-point
 ipv6 ospf network point-to-point
interface Loopback1
 description Design - 50 users
 ip address 172.20.13.65 255.255.255.192
 ipv6 address 2001:C:0:3::1/64
 ipv6 address FE80::30 link-local
 ip ospf network point-to-point
 ipv6 ospf network point-to-point
interface Loopback2
 description Communication - 50 users
 ip address 172.20.13.129 255.255.255.192
 ipv6 address 2001:C:0:4::1/64
 ipv6 address FE80::30 link-local
 ip ospf network point-to-point
 ipv6 ospf network point-to-point
exit
end
```

### Part 3 – Internet interface (DHCP)

The SRWE inter-site subinterfaces are removed (their addresses move to the tunnels). In the lab, the link to ISEP ACADEMY is on **Gig0/0** (Gig0/1 goes to the switch), so Gig0/0 gets its address by DHCP. If the router has no Gig0/2, the two `no interface GigabitEthernet0/2.x` lines just return an error: ignore it.

```
configure terminal
no interface GigabitEthernet0/2.103
no interface GigabitEthernet0/2.203
interface GigabitEthernet0/0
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

Write down the IP received (`<PUB_ST>`). The other two routers use it for their tunnels and crypto maps.

### Part 3 (Step 3) – New voice network: Design (Lo1) → VLAN 40 VOIP

The Design network (172.20.13.64/26) moves from Loopback1 to the new voice subinterface.

```
configure terminal
no interface Loopback1
!
interface GigabitEthernet0/1.40
 description VLAN 40 - VOIP
 encapsulation dot1Q 40
 ip address 172.20.13.65 255.255.255.192
 ipv6 address 2001:C:0:3::1/64
 ipv6 address FE80::30 link-local
exit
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
 ipv6 address FE80::30 link-local
 ipv6 enable
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/0
 tunnel destination <PUB_ZG>
exit
interface Tunnel1
 description VPN Split-Pula
 ip address 10.0.0.10 255.255.255.252
 ipv6 address FE80::30 link-local
 ipv6 enable
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/0
 tunnel destination <PUB_PL>
exit
!
interface GigabitEthernet0/0
 crypto map CROATIA
exit
end
```

### Part 5 – Routing (OSPF 100 + OSPFv3)

```
configure terminal
! Part 5c: remove the SRWE static routes if they were loaded (repeat "no" + each line shown)
do show running-config | include ip route|ipv6 route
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
 network 172.20.13.1 0.0.0.0 area 0
 network 172.20.13.129 0.0.0.0 area 0
 network 172.20.13.225 0.0.0.0 area 0
 network 172.20.13.233 0.0.0.0 area 0
 network 172.20.12.1 0.0.0.0 area 0
 network 172.20.13.65 0.0.0.0 area 0
 network 172.20.12.129 0.0.0.0 area 0
 network 172.20.13.193 0.0.0.0 area 0
 default-information originate
exit
!
ipv6 router ospf 100
 router-id 3.3.3.3
 passive-interface default
 no passive-interface Tunnel0
 no passive-interface Tunnel1
exit
interface Tunnel0
 ipv6 ospf 100 area 0
interface Tunnel1
 ipv6 ospf 100 area 0
interface Loopback0
 ipv6 ospf 100 area 0
interface Loopback2
 ipv6 ospf 100 area 0
interface GigabitEthernet0/1.5
 ipv6 ospf 100 area 0
interface GigabitEthernet0/1.6
 ipv6 ospf 100 area 0
interface GigabitEthernet0/1.30
 ipv6 ospf 100 area 0
interface GigabitEthernet0/1.40
 ipv6 ospf 100 area 0
interface GigabitEthernet0/1.50
 ipv6 ospf 100 area 0
interface GigabitEthernet0/1.60
 ipv6 ospf 100 area 0
exit
end
```

> `ip route 0.0.0.0 0.0.0.0 dhcp` points to the gateway received via DHCP (`show dhcp lease`).

### Part 6 – NAT (PAT)

```
configure terminal
ip access-list standard NAT-INSIDE
 permit 172.20.0.0 0.0.15.255
 permit 10.0.0.0 0.0.0.15
exit
!
interface GigabitEthernet0/1.5
 ip nat inside
interface GigabitEthernet0/1.6
 ip nat inside
interface GigabitEthernet0/1.30
 ip nat inside
interface GigabitEthernet0/1.40
 ip nat inside
interface GigabitEthernet0/1.50
 ip nat inside
interface GigabitEthernet0/1.60
 ip nat inside
interface GigabitEthernet0/0
 ip nat outside
exit
!
ip nat inside source list NAT-INSIDE interface GigabitEthernet0/0 overload
end
```

### Part 7 – Telephony (CUCME Split)

```
copy http://172.16.208.100/Materiais/Files/CCNA4/CP7912080004SCCP080108A.sbin flash:
!
configure terminal
tftp-server flash:CP7912080004SCCP080108A.sbin
!
ip dhcp excluded-address 172.20.13.65
ip dhcp pool VOICE
 network 172.20.13.64 255.255.255.192
 default-router 172.20.13.65
 dns-server 8.8.8.8
 option 150 ip 172.20.13.65
 lease 7
exit
!
telephony-service
 max-ephones 64
 max-dn 128
 ip source-address 172.20.13.65 port 2000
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
 session-target ipv4:172.20.7.40
exit
dial-peer voice 2000 voip
 description OUTGOING CALLS PULA
 destination-pattern 2...
 session-target ipv4:172.20.11.65
exit
end
```

### Part 10a/b – GUEST Internet only, VoIP no Internet

```
configure terminal
ip access-list extended GUEST-IN
 remark DHCP and DNS
 permit udp any any eq bootps
 permit udp any any eq domain
 remark Block every company network and the tunnels
 deny ip any 172.20.0.0 0.0.15.255
 deny ip any 10.0.0.0 0.0.0.15
 remark Everything else = Internet
 permit ip any any
exit
!
ip access-list extended VOIP-IN
 remark DHCP
 permit udp any any eq bootps
 remark Company networks only (CUCME, phones at the other sites)
 permit ip any 172.20.0.0 0.0.15.255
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

> VOIP-IN still allows traffic to the router itself, because the voice gateway is inside 172.20.0.0/20. That is what lets TFTP and SCCP reach the CUCME.

### Grila-ST verification

```
show ip interface brief
show ipv6 interface brief
show crypto isakmp sa
show crypto ipsec sa
show ip ospf neighbor
show ipv6 ospf neighbor
show ip route ospf
show ipv6 route ospf
show ip dhcp binding
show ipv6 dhcp binding
show ip nat translations
show telephony-service
show ephone registered
show ntp associations
ping 10.0.0.5
ping 10.0.0.9
```

---

## SW1-St

### Part 2 – SRWE base + ENSA Step 3 (VLAN 40) + Layer 2 security

Common base (root README, section 6) with `hostname SW1-St` and `ntp server 10.0.0.5`. The SDM template must already be `dual-ipv4-and-ipv6 default` (root README, Part 1). Security policy: root README, section 7.

Ports (ENSA topology): **Fa0/2 trunk to Grila-ST Gig0/1** · **Fa0/1 PCD** (STAFF) · Fa0/3-15 STAFF · Fa0/16 phone 3001 (next block) · Fa0/21-22 APs (AP1-St on Fa0/21) · everything else unused.

```
configure terminal
vlan 5
 name APs
vlan 6
 name MANAGEMENT
vlan 7
 name NATIVE
vlan 10
 name SERVERS
vlan 20
 name ADMINISTRATION
vlan 30
 name STAFF
vlan 40
 name VOIP
vlan 50
 name WIRELESS
vlan 60
 name GUESTS
vlan 99
 name BLACKHOLE
exit
!
! ---- SRWE Part 10c – DHCP snooping (the router on Fa0/2 is the DHCP server) ----
ip dhcp snooping
ip dhcp snooping vlan 30,40,50,60
no ip dhcp snooping information option
!
! ---- SRWE Part 10d – Dynamic ARP Inspection (STAFF) ----
ip arp inspection vlan 30
ip arp inspection validate src-mac dst-mac ip
!
! ---- Trunk to Grila-ST on Fa0/2 (ENSA topology) · VLANs 5,6,30,50,60 + 40 (ENSA) ----
interface FastEthernet0/2
 description Trunk to Grila-ST Gig0/1
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 7
 switchport trunk allowed vlan 5,6,30,40,50,60
 ip dhcp snooping trust
 ip arp inspection trust
 no shutdown
exit
!
! ---- STAFF access ports: PCD on Fa0/1 (ENSA) + Fa0/3-15 ----
interface range FastEthernet0/1 , FastEthernet0/3 - 15
 description STAFF
 switchport mode access
 switchport access vlan 30
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 5
 switchport port-security violation shutdown
 switchport port-security aging time 5
 switchport port-security aging type inactivity
 ip dhcp snooping limit rate 5
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
!
! ---- APs (FlexConnect): trunk 5,50,60 native 5 ----
interface range FastEthernet0/21 - 22
 description APs (FlexConnect)
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 5
 switchport trunk allowed vlan 5,50,60
 ip dhcp snooping limit rate 5
 no shutdown
exit
!
! ---- SRWE Part 10a – Unused ports ----
interface range FastEthernet0/16 - 20 , FastEthernet0/23 - 24 , GigabitEthernet0/1 - 2
 description UNUSED
 switchport mode access
 switchport access vlan 99
 switchport nonegotiate
 shutdown
exit
!
interface Vlan6
 description MANAGEMENT
 ip address 172.20.13.234 255.255.255.248
 ipv6 address 2001:C:0:7::2/64
 ipv6 address FE80::31 link-local
 no shutdown
exit
ip default-gateway 172.20.13.233
end
copy running-config startup-config
```

### ENSA Part 3 Step 3 – Phone 3001 on Fa0/16

```
configure terminal
interface FastEthernet0/16
 description IP Phone 3001 (+ PC behind it)
 switchport mode access
 switchport access vlan 30
 switchport voice vlan 40
 mls qos trust cos
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 5
 switchport port-security violation shutdown
 switchport port-security aging time 5
 switchport port-security aging type inactivity
 ip dhcp snooping limit rate 5
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
end
copy running-config startup-config
```

> Ports follow the ENSA topology (router on Fa0/2, PCD on Fa0/1). Check with `show cdp neighbors`: the router must show *Local Intrfce* **Fas 0/2**.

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

---

## AP1-St

Console, hold MODE for 30 s at power-on, login `Cisco`/`Cisco`, enable `Cisco`:
```
capwap ap ip address 172.20.13.226 255.255.255.248
capwap ap ip default-gateway 172.20.13.225
capwap ap controller ip address 172.20.7.10
```

The AP reaches the WLC in Zagreb through the tunnels. The WLC configuration (group **Split-APs**, FlexConnect, SSIDs **WIRELESS-ST** / **GUESTS-ST** → VLANs 50 / 60) is in [`Zagreb/README.md`](../Zagreb/README.md).
