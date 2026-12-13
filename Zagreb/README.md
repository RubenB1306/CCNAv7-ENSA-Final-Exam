# Zagreb – HQ

Devices: **RT1-Zg**, **MLS1-Zg**, **MLS2-Zg**, **SW1-Zg**, **SW2-Zg**, **DHCP-SRV** (DHCPv4/v6 + CUCME), **WLC1-Zg**, **AP1-Zg**.
Addressing and parameters: root [`README.md`](../README.md). Common commands (SRWE Part 3, time zone, NTP, SNMP, Syslog, SSH ACL): section 6 of the root README, on every IOS device first.

> Physical equipment: the MLS ports may be `FastEthernet0/X` instead of `GigabitEthernet0/X`, and an ISR 4221 uses `GigabitEthernet0/0/X`. Check with `show ip interface brief` and adjust the names.

---

## RT1-Zg

### Part 2 – SRWE base

Common base (root README, section 6) with `hostname RT1-Zg`. In that block, replace the `ntp server` line with the one from Part 8 below.

```
configure terminal
ipv6 unicast-routing
interface GigabitEthernet0/0
 description Link to MLS1-Zg Gig0/1
 ip address 172.20.7.97 255.255.255.252
 ipv6 address FE80::1 link-local
 ipv6 enable
 no shutdown
interface GigabitEthernet0/1
 description Link to MLS2-Zg Gig0/1
 ip address 172.20.7.101 255.255.255.252
 ipv6 address FE80::1 link-local
 ipv6 enable
 no shutdown
end
```

### Part 3 – Internet interface (DHCP)

The SRWE inter-site subinterfaces are removed (their addresses move to the tunnels) and Gig0/2 gets its address from ISEP ACADEMY.

```
configure terminal
no interface GigabitEthernet0/2.102
no interface GigabitEthernet0/2.103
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

Write down the IP received (`<PUB_ZG>`). Pula and Split use it for their tunnels and crypto maps.

### Part 4 – IPSec VPN (GRE over IPSec)

```
configure terminal
crypto isakmp policy 100
 encryption aes 128
 hash sha
 authentication pre-share
 group 5
exit
crypto isakmp key z4gr3bPvl4 address <PUB_PL>
crypto isakmp key z4gr3b$pl1t address <PUB_ST>
!
crypto ipsec transform-set TSET esp-aes 128 esp-sha-hmac
exit
!
ip access-list extended VPN-ZG-PL
 permit gre host <PUB_ZG> host <PUB_PL>
 deny ip any any
exit
ip access-list extended VPN-ZG-ST
 permit gre host <PUB_ZG> host <PUB_ST>
 deny ip any any
exit
!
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
interface Tunnel0
 description VPN Zagreb-Pula
 ip address 10.0.0.1 255.255.255.252
 ipv6 address FE80::1 link-local
 ipv6 enable
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/2
 tunnel destination <PUB_PL>
exit
interface Tunnel1
 description VPN Zagreb-Split
 ip address 10.0.0.5 255.255.255.252
 ipv6 address FE80::1 link-local
 ipv6 enable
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

> Annex 1 uses `esp-3des`. The assignment requires **AES 128**, so it is `esp-aes 128 esp-sha-hmac`. IPv6 also travels inside the GRE tunnels, so it is encrypted too.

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
 router-id 1.1.1.1
 network 10.0.0.1 0.0.0.0 area 0
 network 10.0.0.5 0.0.0.0 area 0
 network 172.20.7.97 0.0.0.0 area 0
 network 172.20.7.101 0.0.0.0 area 0
 default-information originate
exit
!
ipv6 router ospf 100
 router-id 1.1.1.1
exit
interface GigabitEthernet0/0
 ipv6 ospf 100 area 0
interface GigabitEthernet0/1
 ipv6 ospf 100 area 0
interface Tunnel0
 ipv6 ospf 100 area 0
interface Tunnel1
 ipv6 ospf 100 area 0
exit
end
```

> - `ip route 0.0.0.0 0.0.0.0 dhcp` points to the gateway received via DHCP (`show dhcp lease`). Part 5e is `default-information originate`.
> - Gig0/2 is **not** in OSPF. If it were, the tunnels would hit *recursive routing*.
> - OSPFv3 carries the IPv6 networks of the three sites (SRWE used static IPv6 routes; ENSA removes static routing).

### Part 6 – NAT (dynamic/PAT + port forwarding)

```
configure terminal
ip access-list standard NAT-INSIDE
 permit 172.20.0.0 0.0.15.255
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
! ---- Port forwarding to DHCP-SRV (http, https, ssh) ----
ip nat inside source static tcp 172.20.7.40 80  interface GigabitEthernet0/2 80
ip nat inside source static tcp 172.20.7.40 443 interface GigabitEthernet0/2 443
ip nat inside source static tcp 172.20.7.40 22  interface GigabitEthernet0/2 22
end
```

Test (Part 6e): from a PC on the ISEP ACADEMY network, `http://<PUB_ZG>`, `https://<PUB_ZG>` and `ssh -l cisco <PUB_ZG>`.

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
show ip interface brief
show ipv6 interface brief
show crypto isakmp sa
show crypto ipsec sa
show interfaces tunnel 0
show ip ospf neighbor
show ipv6 ospf neighbor
show ip route
show ipv6 route
show ip nat translations
show ip nat statistics
show ntp status
ping 10.0.0.2
ping 10.0.0.6
```

---

## MLS1-Zg / MLS2-Zg

### Part 2 – SRWE base

Common base (root README, section 6) with `hostname MLS1-Zg`/`MLS2-Zg` and `ntp server 172.20.7.97`. The SDM template must already be `dual-ipv4-and-ipv6 routing` (root README, Part 1).

**Common to both MLS (SRWE Parts 4, 5, 7)**
```
configure terminal
ip routing
ipv6 unicast-routing
spanning-tree mode rapid-pvst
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
! ---- SRWE Part 4 – EtherChannel Po1, static (no PAgP / LACP) ----
interface range GigabitEthernet0/2 - 3
 description EtherChannel to the other MLS
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 7
 switchport trunk allowed vlan except 99
 channel-group 1 mode on
 no shutdown
exit
interface Port-channel1
 description EtherChannel MLS1-Zg <-> MLS2-Zg
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 7
 switchport trunk allowed vlan except 99
exit
!
! ---- SRWE Part 5 – Trunks to SW1-Zg and SW2-Zg ----
interface range GigabitEthernet0/4 - 5
 description Trunks to SW1-Zg / SW2-Zg
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 7
 switchport trunk allowed vlan except 99
 no shutdown
exit
!
! ---- SRWE Part 10a – Unused ports (adjust the range to the model) ----
interface range GigabitEthernet0/6 - 24
 description UNUSED
 switchport mode access
 switchport access vlan 99
 switchport nonegotiate
 shutdown
end
```

**MLS1-Zg** (HSRP active + STP primary root for 5, 6, 10, 20, 30)
```
configure terminal
! ---- SRWE Part 7 – STP ----
spanning-tree vlan 5,6,10,20,30 root primary
spanning-tree vlan 40,50,60 root secondary
!
! ---- SRWE Part 6 – Routed uplink to RT1-Zg ----
interface GigabitEthernet0/1
 description Link to RT1-Zg Gig0/0
 no switchport
 ip address 172.20.7.98 255.255.255.252
 ipv6 address FE80::2 link-local
 ipv6 enable
 no shutdown
exit
!
! ---- SRWE Parts 6, 8, 9 – SVIs, DHCP relay, HSRP ----
interface Vlan5
 description APs
 ip address 172.20.7.66 255.255.255.224
 standby 5 ip 172.20.7.65
 standby 5 priority 110
 standby 5 preempt
 ipv6 address 2001:A:0:7::2/64
 ipv6 address FE80::2 link-local
 no shutdown
interface Vlan6
 description MANAGEMENT
 ip address 172.20.7.2 255.255.255.224
 standby 6 ip 172.20.7.1
 standby 6 priority 110
 standby 6 preempt
 ipv6 address 2001:A:0:5::2/64
 ipv6 address FE80::2 link-local
 no shutdown
interface Vlan10
 description SERVERS
 ip address 172.20.7.34 255.255.255.224
 standby 10 ip 172.20.7.33
 standby 10 priority 110
 standby 10 preempt
 ipv6 address 2001:A:0:6::2/64
 ipv6 address FE80::2 link-local
 no shutdown
interface Vlan20
 description ADMINISTRATION
 ip address 172.20.4.2 255.255.255.0
 standby 20 ip 172.20.4.1
 standby 20 priority 110
 standby 20 preempt
 ipv6 address 2001:A:0:2::2/64
 ipv6 address FE80::2 link-local
 ip helper-address 172.20.7.40
 ipv6 dhcp relay destination 2001:A:0:6::40
 ipv6 nd managed-config-flag
 no shutdown
interface Vlan30
 description STAFF
 ip address 172.20.5.2 255.255.255.0
 standby 30 ip 172.20.5.1
 standby 30 priority 110
 standby 30 preempt
 ipv6 address 2001:A:0:3::2/64
 ipv6 address FE80::2 link-local
 ip helper-address 172.20.7.40
 ipv6 dhcp relay destination 2001:A:0:6::40
 ipv6 nd managed-config-flag
 no shutdown
interface Vlan40
 description VOIP
 ip address 172.20.0.2 255.255.254.0
 standby 40 ip 172.20.0.1
 ipv6 address 2001:A:0:0::2/64
 ipv6 address FE80::2 link-local
 ip helper-address 172.20.7.40
 ipv6 dhcp relay destination 2001:A:0:6::40
 ipv6 nd managed-config-flag
 no shutdown
interface Vlan50
 description WIRELESS
 ip address 172.20.2.2 255.255.254.0
 standby 50 ip 172.20.2.1
 ipv6 address 2001:A:0:1::2/64
 ipv6 address FE80::2 link-local
 ip helper-address 172.20.7.40
 ipv6 dhcp relay destination 2001:A:0:6::40
 ipv6 nd managed-config-flag
 no shutdown
interface Vlan60
 description GUESTS
 ip address 172.20.6.2 255.255.255.0
 standby 60 ip 172.20.6.1
 ipv6 address 2001:A:0:4::2/64
 ipv6 address FE80::2 link-local
 ip helper-address 172.20.7.40
 ipv6 dhcp relay destination 2001:A:0:6::40
 ipv6 nd managed-config-flag
 no shutdown
exit
end
copy running-config startup-config
```

**MLS2-Zg** (HSRP active + STP primary root for 40, 50, 60)
```
configure terminal
! ---- SRWE Part 7 – STP ----
spanning-tree vlan 40,50,60 root primary
spanning-tree vlan 5,6,10,20,30 root secondary
!
! ---- SRWE Part 6 – Routed uplink to RT1-Zg ----
interface GigabitEthernet0/1
 description Link to RT1-Zg Gig0/1
 no switchport
 ip address 172.20.7.102 255.255.255.252
 ipv6 address FE80::3 link-local
 ipv6 enable
 no shutdown
exit
!
! ---- SRWE Parts 6, 8, 9 – SVIs, DHCP relay, HSRP ----
interface Vlan5
 description APs
 ip address 172.20.7.67 255.255.255.224
 standby 5 ip 172.20.7.65
 ipv6 address 2001:A:0:7::3/64
 ipv6 address FE80::3 link-local
 no shutdown
interface Vlan6
 description MANAGEMENT
 ip address 172.20.7.3 255.255.255.224
 standby 6 ip 172.20.7.1
 ipv6 address 2001:A:0:5::3/64
 ipv6 address FE80::3 link-local
 no shutdown
interface Vlan10
 description SERVERS
 ip address 172.20.7.35 255.255.255.224
 standby 10 ip 172.20.7.33
 ipv6 address 2001:A:0:6::3/64
 ipv6 address FE80::3 link-local
 no shutdown
interface Vlan20
 description ADMINISTRATION
 ip address 172.20.4.3 255.255.255.0
 standby 20 ip 172.20.4.1
 ipv6 address 2001:A:0:2::3/64
 ipv6 address FE80::3 link-local
 ip helper-address 172.20.7.40
 ipv6 dhcp relay destination 2001:A:0:6::40
 ipv6 nd managed-config-flag
 no shutdown
interface Vlan30
 description STAFF
 ip address 172.20.5.3 255.255.255.0
 standby 30 ip 172.20.5.1
 ipv6 address 2001:A:0:3::3/64
 ipv6 address FE80::3 link-local
 ip helper-address 172.20.7.40
 ipv6 dhcp relay destination 2001:A:0:6::40
 ipv6 nd managed-config-flag
 no shutdown
interface Vlan40
 description VOIP
 ip address 172.20.0.3 255.255.254.0
 standby 40 ip 172.20.0.1
 standby 40 priority 110
 standby 40 preempt
 ipv6 address 2001:A:0:0::3/64
 ipv6 address FE80::3 link-local
 ip helper-address 172.20.7.40
 ipv6 dhcp relay destination 2001:A:0:6::40
 ipv6 nd managed-config-flag
 no shutdown
interface Vlan50
 description WIRELESS
 ip address 172.20.2.3 255.255.254.0
 standby 50 ip 172.20.2.1
 standby 50 priority 110
 standby 50 preempt
 ipv6 address 2001:A:0:1::3/64
 ipv6 address FE80::3 link-local
 ip helper-address 172.20.7.40
 ipv6 dhcp relay destination 2001:A:0:6::40
 ipv6 nd managed-config-flag
 no shutdown
interface Vlan60
 description GUESTS
 ip address 172.20.6.3 255.255.255.0
 standby 60 ip 172.20.6.1
 standby 60 priority 110
 standby 60 preempt
 ipv6 address 2001:A:0:4::3/64
 ipv6 address FE80::3 link-local
 ip helper-address 172.20.7.40
 ipv6 dhcp relay destination 2001:A:0:6::40
 ipv6 nd managed-config-flag
 no shutdown
exit
end
copy running-config startup-config
```

> - HSRP is IPv4 only (SRWE). For IPv6 the hosts receive RAs from both MLS.
> - The `ip helper-address` / `ipv6 dhcp relay destination` lines relay DHCPv4/v6 for ADMINISTRATION, STAFF, VOIP, WIRELESS and GUESTS to DHCP-SRV (SRWE Part 8a). VLANs 5, 6 and 10 are static.

### Part 5 – Routing (OSPF 100 + OSPFv3)

**MLS1-Zg**
```
configure terminal
! Part 5c: remove the SRWE default route if it was loaded
do show running-config | include ip route
! no ip route 0.0.0.0 0.0.0.0 172.20.7.97
! no ipv6 route ::/0 GigabitEthernet0/1 FE80::1
!
router ospf 100
 router-id 4.4.4.4
 passive-interface default
 no passive-interface GigabitEthernet0/1
 network 172.20.7.98 0.0.0.0 area 0
 network 172.20.7.66 0.0.0.0 area 0
 network 172.20.7.2 0.0.0.0 area 0
 network 172.20.7.34 0.0.0.0 area 0
 network 172.20.4.2 0.0.0.0 area 0
 network 172.20.5.2 0.0.0.0 area 0
 network 172.20.0.2 0.0.0.0 area 0
 network 172.20.2.2 0.0.0.0 area 0
 network 172.20.6.2 0.0.0.0 area 0
exit
!
ipv6 router ospf 100
 router-id 4.4.4.4
 passive-interface default
 no passive-interface GigabitEthernet0/1
exit
interface GigabitEthernet0/1
 ipv6 ospf 100 area 0
interface Vlan5
 ipv6 ospf 100 area 0
interface Vlan6
 ipv6 ospf 100 area 0
interface Vlan10
 ipv6 ospf 100 area 0
interface Vlan20
 ipv6 ospf 100 area 0
interface Vlan30
 ipv6 ospf 100 area 0
interface Vlan40
 ipv6 ospf 100 area 0
interface Vlan50
 ipv6 ospf 100 area 0
interface Vlan60
 ipv6 ospf 100 area 0
exit
end
```

**MLS2-Zg**
```
configure terminal
! Part 5c: remove the SRWE default route if it was loaded
do show running-config | include ip route
! no ip route 0.0.0.0 0.0.0.0 172.20.7.101
! no ipv6 route ::/0 GigabitEthernet0/1 FE80::1
!
router ospf 100
 router-id 5.5.5.5
 passive-interface default
 no passive-interface GigabitEthernet0/1
 network 172.20.7.102 0.0.0.0 area 0
 network 172.20.7.67 0.0.0.0 area 0
 network 172.20.7.3 0.0.0.0 area 0
 network 172.20.7.35 0.0.0.0 area 0
 network 172.20.4.3 0.0.0.0 area 0
 network 172.20.5.3 0.0.0.0 area 0
 network 172.20.0.3 0.0.0.0 area 0
 network 172.20.2.3 0.0.0.0 area 0
 network 172.20.6.3 0.0.0.0 area 0
exit
!
ipv6 router ospf 100
 router-id 5.5.5.5
 passive-interface default
 no passive-interface GigabitEthernet0/1
exit
interface GigabitEthernet0/1
 ipv6 ospf 100 area 0
interface Vlan5
 ipv6 ospf 100 area 0
interface Vlan6
 ipv6 ospf 100 area 0
interface Vlan10
 ipv6 ospf 100 area 0
interface Vlan20
 ipv6 ospf 100 area 0
interface Vlan30
 ipv6 ospf 100 area 0
interface Vlan40
 ipv6 ospf 100 area 0
interface Vlan50
 ipv6 ospf 100 area 0
interface Vlan60
 ipv6 ospf 100 area 0
exit
end
```

> The `network` statements use each SVI's **real** IP (.2 on MLS1, .3 on MLS2), not the HSRP virtual IP.

### Part 10a/b – GUEST Internet only, VoIP no Internet (apply on BOTH MLS)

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
interface Vlan60
 ip access-group GUEST-IN in
interface Vlan40
 ip access-group VOIP-IN in
end
```

> The SNMP-SRV1 and SSH-ADMIN-STAFF ACLs (Part 10c/d) are in the common commands.

### MLS verification

```
show etherchannel summary
show interfaces trunk
show spanning-tree root
show standby brief
show ip interface brief
show ipv6 interface brief
show ip ospf neighbor
show ipv6 ospf neighbor
show ip route
show access-lists
```

---

## SW1-Zg / SW2-Zg

### Part 2 – SRWE base (VLANs, ports, management, Layer 2 security)

Common base (root README, section 6) with `hostname SW1-Zg`/`SW2-Zg` and `ntp server 172.20.7.97`. The SDM template must already be `dual-ipv4-and-ipv6 default` (root README, Part 1). Security policy: root README, section 7.

**SW1-Zg** (Fa0/1-5 SERVERS · Fa0/6-13 ADMINISTRATION + voice · Fa0/14-20 STAFF + voice)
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
! ---- SRWE Part 10c – DHCP snooping ----
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,40,50,60
no ip dhcp snooping information option
!
! ---- SRWE Part 10d – Dynamic ARP Inspection (VLAN 10, 20, 30) ----
arp access-list STATIC-HOSTS
 permit ip host 172.20.7.40 mac host <MAC_DHCP_SRV>
 permit ip host 172.20.7.50 mac host <MAC_SRV1_VM>
 permit ip host 172.20.7.51 mac host <MAC_SRV1_PC>
exit
ip arp inspection vlan 10,20,30
ip arp inspection filter STATIC-HOSTS vlan 10
ip arp inspection validate src-mac dst-mac ip
!
! ---- SRWE Part 5 – Trunks to MLS1-Zg / MLS2-Zg ----
interface range GigabitEthernet0/1 - 2
 description Trunks to MLS1-Zg / MLS2-Zg
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 7
 switchport trunk allowed vlan except 99
 ip dhcp snooping trust
 ip arp inspection trust
 no shutdown
exit
!
! ---- SERVERS (VLAN 10): Fa0/1 Server 1, Fa0/2 DHCP-SRV ----
interface range FastEthernet0/1 - 5
 description SERVERS
 switchport mode access
 switchport access vlan 10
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
! The DHCP-SRV port is the only access port trusted for DHCP snooping
interface FastEthernet0/2
 description DHCP-SRV
 no ip dhcp snooping limit rate
 ip dhcp snooping trust
exit
!
! ---- ADMINISTRATION + VoIP (PCA + phone 1001 on Fa0/10) ----
interface range FastEthernet0/6 - 13
 description ADMINISTRATION + VOIP
 switchport mode access
 switchport access vlan 20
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
exit
!
! ---- STAFF + VoIP ----
interface range FastEthernet0/14 - 20
 description STAFF + VOIP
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
exit
!
! ---- SRWE Part 10a – Unused ports ----
interface range FastEthernet0/21 - 24
 description UNUSED
 switchport mode access
 switchport access vlan 99
 switchport nonegotiate
 shutdown
exit
!
interface Vlan6
 description MANAGEMENT
 ip address 172.20.7.11 255.255.255.224
 ipv6 address 2001:A:0:5::11/64
 ipv6 address FE80::11 link-local
 no shutdown
exit
ip default-gateway 172.20.7.1
end
copy running-config startup-config
```

> - Fill in `<MAC_DHCP_SRV>`, `<MAC_SRV1_VM>` and `<MAC_SRV1_PC>` (`show mac address-table interface fa0/1`, `fa0/2`) **before** enabling DAI, or the servers lose connectivity.
> - In the drawing both servers appear on "Fa0/2": the config assumes Server 1 on Fa0/1 and DHCP-SRV on Fa0/2. If it's the other way round, move the `ip dhcp snooping trust` to the DHCP-SRV port.

**SW2-Zg** (Fa0/1-10 ADMINISTRATION + voice · Fa0/11-20 STAFF + voice · Fa0/21-22 APs · Fa0/23 WLC)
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
! ---- SRWE Part 10c – DHCP snooping ----
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,40,50,60
no ip dhcp snooping information option
!
! ---- SRWE Part 10d – Dynamic ARP Inspection (VLAN 10, 20, 30) ----
arp access-list STATIC-HOSTS
 permit ip host 172.20.7.40 mac host <MAC_DHCP_SRV>
 permit ip host 172.20.7.50 mac host <MAC_SRV1_VM>
 permit ip host 172.20.7.51 mac host <MAC_SRV1_PC>
exit
ip arp inspection vlan 10,20,30
ip arp inspection filter STATIC-HOSTS vlan 10
ip arp inspection validate src-mac dst-mac ip
!
! ---- SRWE Part 5 – Trunks to MLS1-Zg / MLS2-Zg ----
interface range GigabitEthernet0/1 - 2
 description Trunks to MLS1-Zg / MLS2-Zg
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 7
 switchport trunk allowed vlan except 99
 ip dhcp snooping trust
 ip arp inspection trust
 no shutdown
exit
!
! ---- ADMINISTRATION + VoIP ----
interface range FastEthernet0/1 - 10
 description ADMINISTRATION + VOIP
 switchport mode access
 switchport access vlan 20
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
exit
!
! ---- STAFF + VoIP (PCB + phone 1002 on Fa0/20) ----
interface range FastEthernet0/11 - 20
 description STAFF + VOIP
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
! ---- WLC1-Zg: trunk 5,6,50,60 native 6 ----
interface FastEthernet0/23
 description WLC1-Zg Port 1
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 6
 switchport trunk allowed vlan 5,6,50,60
 ip dhcp snooping trust
 ip arp inspection trust
 no shutdown
exit
!
! ---- SRWE Part 10a – Unused ports ----
interface FastEthernet0/24
 description UNUSED
 switchport mode access
 switchport access vlan 99
 switchport nonegotiate
 shutdown
exit
!
interface Vlan6
 description MANAGEMENT
 ip address 172.20.7.12 255.255.255.224
 ipv6 address 2001:A:0:5::12/64
 ipv6 address FE80::12 link-local
 no shutdown
exit
ip default-gateway 172.20.7.1
end
copy running-config startup-config
```

### Switch verification

```
show vlan brief
show interfaces trunk
show port-security
show port-security interface fa0/10
show ip dhcp snooping
show ip dhcp snooping binding
show ip arp inspection
show ip arp inspection statistics
show spanning-tree summary
show interfaces status err-disabled
```

> If a port goes **err-disabled** (port security or BPDU guard): fix the cause, then `shutdown` / `no shutdown` on the port.

---

## DHCP-SRV (router emulating a server: DHCPv4/v6 + CUCME + HTTP)

### Part 2 – SRWE base (SRWE Part 8a: DHCPv4 and DHCPv6 for Zagreb)

Common base (root README, section 6) with `hostname DHCP-SRV` and `ntp server 172.20.7.97`.

```
configure terminal
ipv6 unicast-routing
interface GigabitEthernet0/0
 description SERVERS (VLAN 10)
 ip address 172.20.7.40 255.255.255.224
 ipv6 address 2001:A:0:6::40/64
 ipv6 address FE80::4 link-local
 ipv6 dhcp server automatic
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 172.20.7.33
ipv6 route ::/0 GigabitEthernet0/0 FE80::2
!
! ---- DHCPv4 pools ----
ip dhcp excluded-address 172.20.4.1 172.20.4.10
ip dhcp pool ADMINISTRATION
 network 172.20.4.0 255.255.255.0
 default-router 172.20.4.1
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
exit
ip dhcp excluded-address 172.20.5.1 172.20.5.10
ip dhcp pool STAFF
 network 172.20.5.0 255.255.255.0
 default-router 172.20.5.1
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
exit
ip dhcp excluded-address 172.20.0.1 172.20.0.10
ip dhcp pool VOICE
 network 172.20.0.0 255.255.254.0
 default-router 172.20.0.1
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
exit
ip dhcp excluded-address 172.20.2.1 172.20.2.10
ip dhcp pool WIRELESS
 network 172.20.2.0 255.255.254.0
 default-router 172.20.2.1
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
exit
ip dhcp excluded-address 172.20.6.1 172.20.6.10
ip dhcp pool GUESTS
 network 172.20.6.0 255.255.255.0
 default-router 172.20.6.1
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
exit
!
! ---- DHCPv6 pools (stateful, chosen by the relay's link-address) ----
ipv6 dhcp pool ADMINISTRATION-V6
 address prefix 2001:A:0:2::/64
 link-address 2001:A:0:2::/64
 dns-server 2001:4860:4860::8888
 domain-name isepacademy.ccna.itn.com
exit
ipv6 dhcp pool STAFF-V6
 address prefix 2001:A:0:3::/64
 link-address 2001:A:0:3::/64
 dns-server 2001:4860:4860::8888
 domain-name isepacademy.ccna.itn.com
exit
ipv6 dhcp pool VOICE-V6
 address prefix 2001:A:0:0::/64
 link-address 2001:A:0:0::/64
 dns-server 2001:4860:4860::8888
 domain-name isepacademy.ccna.itn.com
exit
ipv6 dhcp pool WIRELESS-V6
 address prefix 2001:A:0:1::/64
 link-address 2001:A:0:1::/64
 dns-server 2001:4860:4860::8888
 domain-name isepacademy.ccna.itn.com
exit
ipv6 dhcp pool GUESTS-V6
 address prefix 2001:A:0:4::/64
 link-address 2001:A:0:4::/64
 dns-server 2001:4860:4860::8888
 domain-name isepacademy.ccna.itn.com
exit
end
```

> The first ten addresses of each pool are excluded (HSRP .1/.2/.3 and the WLC interfaces .10). In the /23 networks this still leaves about 500 addresses.

### Part 6d – HTTP/HTTPS/SSH servers

```
configure terminal
ip http server
ip http secure-server
ip http authentication local
end
```

> **Part 6d vs 10d conflict:** static NAT only translates the destination, so forwarded SSH arrives with the source IP of the ISEP ACADEMY PC, and the SSH-ADMIN-STAFF ACL would refuse it. On **DHCP-SRV only** (it is a published server), allow the ISEP network as well. Network devices keep the strict 10d rule.
> ```
> ip access-list standard SSH-ADMIN-STAFF
>  45 permit <ISEP_NET> <ISEP_WILDCARD>
> ```
> `<ISEP_NET>` is the network RT1 learns on Gig0/2 (`show ip interface brief`, `show dhcp lease`). Don't use `permit any`: it would open SSH to GUEST and VoIP too.

### Part 7 – Telephony (CUCME Zagreb)

```
! ---- Phone firmware (from the ISEP ACADEMY network) ----
copy http://172.16.208.100/Materiais/Files/CCNA4/CP7912080004SCCP080108A.sbin flash:
!
configure terminal
tftp-server flash:CP7912080004SCCP080108A.sbin
!
! ---- Add option 150 to the SRWE VOICE pool ----
ip dhcp pool VOICE
 option 150 ip 172.20.7.40
exit
!
telephony-service
 max-ephones 64
 max-dn 128
 ip source-address 172.20.7.40 port 2000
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
dial-peer voice 2000 voip
 description OUTGOING CALLS PULA
 destination-pattern 2...
 session-target ipv4:172.20.11.65
exit
dial-peer voice 3000 voip
 description OUTGOING CALLS SPLIT
 destination-pattern 3...
 session-target ipv4:172.20.13.65
exit
end
```

> If `load` returns an error, try it without the extension: `load 7912 CP7912080004SCCP080108A`.

### DHCP-SRV verification

```
show ip dhcp pool
show ip dhcp binding
show ipv6 dhcp pool
show ipv6 dhcp binding
show telephony-service
show ephone registered
show dial-peer voice summary
```

---

## WLC1-Zg and APs (SRWE Part 12)

### Part 2 – SRWE base

**1. Clear and run the wizard** (console; reboot, `Esc` → option 5 *Clear Configuration*):

| Prompt | Value |
|---|---|
| Terminate autoinstall | yes |
| System Name | WLC1-Zg |
| Administrative User Name / Password | cisco / Cisco12345 |
| Service interface IP | DHCP (Enter) |
| Management Interface IP Address | 172.20.7.10 |
| Management Interface Netmask | 255.255.255.224 |
| Management Interface Default Router | 172.20.7.1 |
| Management Interface VLAN Identifier | 0 (untagged → native VLAN 6 on SW2-Zg Fa0/23) |
| Management Interface Port Num | 1 |
| Management Interface DHCP Server IP Address | 172.20.7.40 |
| Virtual Gateway IP Address | 1.1.1.1 |
| Mobility/RF Group Name | cisco |
| Network Name (SSID) | WIRELESS-ZG |
| DHCP Bridging Mode / Allow Static IP | NO / YES |
| RADIUS Server | NO |
| Country Code | PT |
| 802.11b / a / g, Auto-RF | YES |
| NTP server / system time / IPv6 | NO / NO / NO |

GUI: from PCA or PCB, `http://172.20.7.10`.

**2. AP1-Zg** (console, hold MODE for 30 s at power-on, login `Cisco`/`Cisco`, enable `Cisco`):
```
capwap ap ip address 172.20.7.70 255.255.255.224
capwap ap ip default-gateway 172.20.7.65
capwap ap controller ip address 172.20.7.10
```
The Pula and Split APs are configured the same way (see their files). Check that they join: **Wireless** tab, or `show ap summary`.

**3. Interfaces, WLANs, AP Groups and FlexConnect.** SRWE does this in the GUI. The CLI below is the equivalent. AireOS has no `!` comments, so paste each block on its own.

Dynamic interfaces (Controller → Interfaces):
```
config interface create wireless-zg 50
config interface address dynamic-interface wireless-zg 172.20.2.10 255.255.254.0 172.20.2.1
config interface port wireless-zg 1
config interface dhcp dynamic-interface wireless-zg primary 172.20.7.40
config interface create guests-zg 60
config interface address dynamic-interface guests-zg 172.20.6.10 255.255.255.0 172.20.6.1
config interface port guests-zg 1
config interface dhcp dynamic-interface guests-zg primary 172.20.7.40
```

WLAN 1 (WIRELESS-ZG, created by the wizard) → interface wireless-zg, PSK, FlexConnect local switching:
```
config wlan disable 1
config wlan interface 1 wireless-zg
config wlan security wpa akm 802.1x disable 1
config wlan security wpa akm psk set-key ascii ciscocisco 1
config wlan security wpa akm psk enable 1
config wlan flexconnect local-switching 1 enable
config wlan enable 1
```

New WLANs:
```
config wlan create 2 GUESTS-ZG GUESTS-ZG
config wlan interface 2 guests-zg
config wlan security wpa akm 802.1x disable 2
config wlan security wpa akm psk set-key ascii ciscocisco 2
config wlan security wpa akm psk enable 2
config wlan flexconnect local-switching 2 enable
config wlan enable 2
config wlan create 3 WIRELESS-PL WIRELESS-PL
config wlan interface 3 management
config wlan security wpa akm 802.1x disable 3
config wlan security wpa akm psk set-key ascii ciscocisco 3
config wlan security wpa akm psk enable 3
config wlan flexconnect local-switching 3 enable
config wlan enable 3
config wlan create 4 GUESTS-PL GUESTS-PL
config wlan interface 4 management
config wlan security wpa akm 802.1x disable 4
config wlan security wpa akm psk set-key ascii ciscocisco 4
config wlan security wpa akm psk enable 4
config wlan flexconnect local-switching 4 enable
config wlan enable 4
config wlan create 5 WIRELESS-ST WIRELESS-ST
config wlan interface 5 management
config wlan security wpa akm 802.1x disable 5
config wlan security wpa akm psk set-key ascii ciscocisco 5
config wlan security wpa akm psk enable 5
config wlan flexconnect local-switching 5 enable
config wlan enable 5
config wlan create 6 GUESTS-ST GUESTS-ST
config wlan interface 6 management
config wlan security wpa akm 802.1x disable 6
config wlan security wpa akm psk set-key ascii ciscocisco 6
config wlan security wpa akm psk enable 6
config wlan flexconnect local-switching 6 enable
config wlan enable 6
save config
```

AP Groups (WLANs → Advanced → AP Groups):
```
config wlan apgroup add Zagreb-APs Zagreb-HQ
config wlan apgroup add Pula-APs Pula-BR
config wlan apgroup add Split-APs Split-BR
config wlan apgroup interface-mapping add Zagreb-APs 1 wireless-zg
config wlan apgroup interface-mapping add Zagreb-APs 2 guests-zg
config wlan apgroup interface-mapping add Pula-APs 3 management
config wlan apgroup interface-mapping add Pula-APs 4 management
config wlan apgroup interface-mapping add Split-APs 5 management
config wlan apgroup interface-mapping add Split-APs 6 management
save config
```

APs: name, FlexConnect mode and group (Wireless → AP → General / Advanced). Each AP reboots:
```
config ap name AP1-Zg <CURRENT_NAME_AP_ZAGREB>
config ap name AP1-Pl <CURRENT_NAME_AP_PULA>
config ap name AP1-St <CURRENT_NAME_AP_SPLIT>
config ap mode flexconnect AP1-Zg
config ap mode flexconnect AP1-Pl
config ap mode flexconnect AP1-St
config ap group-name Zagreb-APs AP1-Zg
config ap group-name Pula-APs AP1-Pl
config ap group-name Split-APs AP1-St
```

After they rejoin: FlexConnect tab → VLAN Support, native VLAN 5, VLAN Mapping per SSID:
```
config ap flexconnect vlan enable AP1-Zg
config ap flexconnect vlan native 5 AP1-Zg
config ap flexconnect vlan wlan 1 50 AP1-Zg
config ap flexconnect vlan wlan 2 60 AP1-Zg
config ap flexconnect vlan enable AP1-Pl
config ap flexconnect vlan native 5 AP1-Pl
config ap flexconnect vlan wlan 3 50 AP1-Pl
config ap flexconnect vlan wlan 4 60 AP1-Pl
config ap flexconnect vlan enable AP1-St
config ap flexconnect vlan native 5 AP1-St
config ap flexconnect vlan wlan 5 50 AP1-St
config ap flexconnect vlan wlan 6 60 AP1-St
save config
```

> With FlexConnect local switching, each site's clients leave the AP tagged in VLAN 50 / 60 and get their address from the local DHCP server (Zagreb: DHCP-SRV, Pula/Split: RT1).

### Part 8/9 – SNMP, Syslog and NTP

```
config snmp version v2c enable
config snmp community delete public
config snmp community delete private
config snmp community create cisco
config snmp community accessmode ro cisco
config snmp community ipaddr 172.20.7.50 255.255.255.255 cisco
config snmp community mode enable cisco
config syslog 172.20.7.50
config logging syslog level informational
config time ntp server 1 172.20.7.97
save config
```

### Part 10c/d – Management access restriction (CPU ACL)

SSH only from ADMINISTRATION/STAFF, SNMP only from Server 1, everything else (CAPWAP, HTTP/HTTPS, ping…) allowed.
```
config acl create MGMT-ACL
config acl rule add MGMT-ACL 1
config acl rule source address MGMT-ACL 1 172.20.4.0 255.255.255.0
config acl rule destination address MGMT-ACL 1 172.20.7.10 255.255.255.255
config acl rule protocol MGMT-ACL 1 6
config acl rule destination port range MGMT-ACL 1 22 22
config acl rule direction MGMT-ACL 1 in
config acl rule action MGMT-ACL 1 permit
config acl rule add MGMT-ACL 2
config acl rule source address MGMT-ACL 2 172.20.5.0 255.255.255.0
config acl rule destination address MGMT-ACL 2 172.20.7.10 255.255.255.255
config acl rule protocol MGMT-ACL 2 6
config acl rule destination port range MGMT-ACL 2 22 22
config acl rule direction MGMT-ACL 2 in
config acl rule action MGMT-ACL 2 permit
config acl rule add MGMT-ACL 3
config acl rule source address MGMT-ACL 3 172.20.10.128 255.255.255.128
config acl rule destination address MGMT-ACL 3 172.20.7.10 255.255.255.255
config acl rule protocol MGMT-ACL 3 6
config acl rule destination port range MGMT-ACL 3 22 22
config acl rule direction MGMT-ACL 3 in
config acl rule action MGMT-ACL 3 permit
config acl rule add MGMT-ACL 4
config acl rule source address MGMT-ACL 4 172.20.12.0 255.255.255.128
config acl rule destination address MGMT-ACL 4 172.20.7.10 255.255.255.255
config acl rule protocol MGMT-ACL 4 6
config acl rule destination port range MGMT-ACL 4 22 22
config acl rule direction MGMT-ACL 4 in
config acl rule action MGMT-ACL 4 permit
config acl rule add MGMT-ACL 5
config acl rule destination address MGMT-ACL 5 172.20.7.10 255.255.255.255
config acl rule protocol MGMT-ACL 5 6
config acl rule destination port range MGMT-ACL 5 22 22
config acl rule direction MGMT-ACL 5 in
config acl rule action MGMT-ACL 5 deny
config acl rule add MGMT-ACL 6
config acl rule source address MGMT-ACL 6 172.20.7.50 255.255.255.255
config acl rule destination address MGMT-ACL 6 172.20.7.10 255.255.255.255
config acl rule protocol MGMT-ACL 6 17
config acl rule destination port range MGMT-ACL 6 161 161
config acl rule direction MGMT-ACL 6 in
config acl rule action MGMT-ACL 6 permit
config acl rule add MGMT-ACL 7
config acl rule destination address MGMT-ACL 7 172.20.7.10 255.255.255.255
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

### WLC verification

```
show ap summary
show wlan summary
show wlan apgroups
show ap config general AP1-Pl
show client summary
show snmpcommunity
show acl cpu
show acl detailed MGMT-ACL
```
