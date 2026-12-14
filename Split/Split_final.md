# Split – Branch · Configuração final (SRWE → ENSA)

**Equipamentos:** RT1-St (router + DHCP + CUCME) · SW1-St · AP1-St · PCD · telefone 3001

**Como está feito:** cada equipamento tem primeiro a **base SRWE** (ENSA Part 2) e depois as alterações do **ENSA** (Parts 3 a 10).
- 📘 = pedido no **SRWE**
- 📗 = pedido no **ENSA**
- ⚠️ = o enunciado tem uma incoerência ou não define o valor; diz-se o que se fez e porquê

> ⚠️ **Nomes e portas:**
> - O enunciado chama ao router **RT1-St** (é esse o `hostname`). No lab está com o nome Grila-ST.
> - A tabela da ENSA Part 3 põe a Internet na **Gig0/2**, mas o router do lab só tem **Gig0/0 e Gig0/1**. A Internet vai na **Gig0/0** e o switch na Gig0/1.
> - O desenho do ENSA liga o router à **Fa0/2** do SW1-St e o PCD à **Fa0/1**. No SRWE o router estava na Fa0/1. Segue-se o desenho do ENSA, com as mesmas regras do SRWE.

---

## 0. Valores do dia

| Placeholder | Onde ver | Último valor visto no lab |
|---|---|---|
| `<PUB_ZG>` / `<PUB_PL>` / `<PUB_ST>` | `show ip interface brief` em cada router | 172.16.201.81 / .87 / .85 |
| `<GW_ISP_ST>` | RT1-St `show dhcp lease` | 172.16.201.254 |
| `<MAC_TEL_3001>` | RT1-St `show ephone` | 0016.9D7A.206B (7912) |

---

## 1. Endereçamento de Split (SRWE Part 1: 172.20.12.0/23 · 2001:C::/61)

| Rede (SRWE) | Utilizadores | Interface no RT1-St | IPv4 | Máscara | Gateway | IPv6 |
|---|---|---|---|---|---|---|
| Staff (VLAN 30) | 100 | Gig0/1.30 | 172.20.12.0/25 | 255.255.255.128 | 172.20.12.1 | 2001:C:0:0::/64 |
| Wireless-St (VLAN 50) | 100 | Gig0/1.50 | 172.20.12.128/25 | 255.255.255.128 | 172.20.12.129 | 2001:C:0:1::/64 |
| Multimedia | 50 | Loopback0 | 172.20.13.0/26 | 255.255.255.192 | 172.20.13.1 | 2001:C:0:2::/64 |
| Design → VOIP (VLAN 40, ENSA) | 50 | Loopback1 → Gig0/1.40 | 172.20.13.64/26 | 255.255.255.192 | 172.20.13.65 | 2001:C:0:3::/64 |
| Communication | 50 | Loopback2 | 172.20.13.128/26 | 255.255.255.192 | 172.20.13.129 | 2001:C:0:4::/64 |
| Guests-St (VLAN 60) | 30 | Gig0/1.60 | 172.20.13.192/27 | 255.255.255.224 | 172.20.13.193 | 2001:C:0:5::/64 |
| APs (VLAN 5) | 6 IPs | Gig0/1.5 | 172.20.13.224/29 | 255.255.255.248 | 172.20.13.225 | 2001:C:0:6::/64 |
| Management (VLAN 6) | 6 IPs | Gig0/1.6 | 172.20.13.232/29 | 255.255.255.248 | 172.20.13.233 | 2001:C:0:7::/64 |
| Free Space | – | – | 172.20.13.240 – 172.20.13.255 | – | – | – (as 8 /64 estão usadas) |

| Equipamento | Interface | IPv4 | IPv6 | Gateway |
|---|---|---|---|---|
| RT1-St | Gig0/0 (Internet) | DHCP da ISEP ACADEMY (ENSA Part 3) | – | – |
| RT1-St | Tunnel0 (→ Zagreb) | 10.0.0.6/30 | FE80::30 | – |
| RT1-St | Tunnel1 (→ Pula) | 10.0.0.10/30 | FE80::30 | – |
| SW1-St | VLAN 6 | 172.20.13.234 /29 | 2001:C:0:7::2/64 | 172.20.13.233 |
| AP1-St | Fa1 (VLAN 5) | 172.20.13.226 /29 | – | 172.20.13.225 |
| PCD / telefone 3001 / portáteis | – | DHCP do RT1-St | DHCPv6 | – |

Link-local (SRWE 6d): RT1-St **FE80::30** em todas as interfaces · SW1-St **FE80::31**.

> ⚠️ **Communication:** o quadro do SRWE diz 50 utilizadores e os desenhos dizem 100. O /23 de Split (512 endereços) não chega para três /25 e as outras redes, por isso segue-se o quadro: /26. **Guests-St** (30 users) fica com /27, que dá exatamente 30 hosts.

---

## 2. Bloco comum – RT1-St e SW1-St (SRWE Part 3 + ENSA Parts 8, 9, 10c/d)

`hostname RT1-St` ou `hostname SW1-St`. O NTP é o RT1-Zg pelo túnel: **`ntp server 10.0.0.5`**.
```
enable
configure terminal
! ---------- 📘 SRWE Part 3 ----------
no ip domain-lookup
hostname <NOME>
ip domain-name isepacademy.ccna.itn.com
security passwords min-length 10
service password-encryption
enable secret classclass
username cisco privilege 15 secret classclass
banner motd # AVISO: acesso restrito a pessoal autorizado. Toda a atividade e registada. #
line console 0
 password classclass
 login
 logging synchronous
exit
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
login block-for 300 attempts 3 within 120
line vty 0 15
 login local
 transport input ssh
 exec-timeout 0 30
exit
ip host RT1-Zg 172.20.7.97
ip host MLS1-Zg 172.20.7.2
ip host MLS2-Zg 172.20.7.3
ip host SW1-Zg 172.20.7.11
ip host SW2-Zg 172.20.7.12
ip host WLC1-Zg 172.20.7.10
ip host DHCP-SRV 172.20.7.40
ip host SERVER1 172.20.7.50
ip host RT1-Pl 10.0.0.2
ip host SW1-Pl 172.20.11.138
ip host RT1-St 10.0.0.6
ip host SW1-St 172.20.13.234
! ---------- 📗 ENSA Annex 2 / Parts 8, 9, 10c/d ----------
clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00
ntp server 10.0.0.5
ip access-list standard SNMP-SRV1
 permit host 172.20.7.50
exit
snmp-server community cisco RO SNMP-SRV1
logging host 172.20.7.50
logging trap informational
ip access-list standard SSH-ADMIN-STAFF
 permit 172.20.4.0 0.0.0.255
 permit 172.20.5.0 0.0.0.255
 permit 172.20.10.128 0.0.0.127
 permit 172.20.12.0 0.0.0.127
exit
line vty 0 15
 access-class SSH-ADMIN-STAFF in
exit
end
copy running-config startup-config
```
> 📘 `exec-timeout 0 30` (SRWE 3h) fecha o SSH ao fim de 30 s parado: configurem pela **consola**.
> ⚠️ ENSA 10d "ADMIN and STAFF": ADMINISTRATION (só existe em Zagreb) + STAFF das três cidades.
> ⚠️ Annex 2: fuso WET, tal como o enunciado dá.

---

## 3. RT1-St

### Part 2 – 📘 base SRWE (Parts 6 e 8b)
```
configure terminal
ipv6 unicast-routing
interface GigabitEthernet0/1
 description To SW1-St Fa0/2
 no ip address
 no shutdown
interface GigabitEthernet0/1.5
 description APs
 encapsulation dot1Q 5
 ip address 172.20.13.225 255.255.255.248
 ipv6 address 2001:C:0:6::1/64
 ipv6 address FE80::30 link-local
interface GigabitEthernet0/1.6
 description MANAGEMENT
 encapsulation dot1Q 6
 ip address 172.20.13.233 255.255.255.248
 ipv6 address 2001:C:0:7::1/64
 ipv6 address FE80::30 link-local
interface GigabitEthernet0/1.30
 description STAFF
 encapsulation dot1Q 30
 ip address 172.20.12.1 255.255.255.128
 ipv6 address 2001:C:0:0::1/64
 ipv6 address FE80::30 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp server STAFF-ST-V6
interface GigabitEthernet0/1.50
 description WIRELESS
 encapsulation dot1Q 50
 ip address 172.20.12.129 255.255.255.128
 ipv6 address 2001:C:0:1::1/64
 ipv6 address FE80::30 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp server WIRELESS-ST-V6
interface GigabitEthernet0/1.60
 description GUESTS
 encapsulation dot1Q 60
 ip address 172.20.13.193 255.255.255.224
 ipv6 address 2001:C:0:5::1/64
 ipv6 address FE80::30 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp server GUESTS-ST-V6
interface Loopback0
 description Multimedia - 50 users
 ip address 172.20.13.1 255.255.255.192
 ipv6 address 2001:C:0:2::1/64
 ipv6 address FE80::30 link-local
interface Loopback1
 description Design - 50 users
 ip address 172.20.13.65 255.255.255.192
 ipv6 address 2001:C:0:3::1/64
 ipv6 address FE80::30 link-local
interface Loopback2
 description Communication - 50 users
 ip address 172.20.13.129 255.255.255.192
 ipv6 address 2001:C:0:4::1/64
 ipv6 address FE80::30 link-local
exit
! ---- 📘 SRWE 8b – DHCPv4 e DHCPv6 para STAFF, WIRELESS e GUESTS ----
ip dhcp excluded-address 172.20.12.1
ip dhcp excluded-address 172.20.12.129
ip dhcp excluded-address 172.20.13.193
ip dhcp pool STAFF-ST
 network 172.20.12.0 255.255.255.128
 default-router 172.20.12.1
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
ip dhcp pool WIRELESS-ST
 network 172.20.12.128 255.255.255.128
 default-router 172.20.12.129
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
ip dhcp pool GUESTS-ST
 network 172.20.13.192 255.255.255.224
 default-router 172.20.13.193
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
exit
ipv6 dhcp pool STAFF-ST-V6
 address prefix 2001:C:0:0::/64
 dns-server 2001:4860:4860::8888
ipv6 dhcp pool WIRELESS-ST-V6
 address prefix 2001:C:0:1::/64
 dns-server 2001:4860:4860::8888
ipv6 dhcp pool GUESTS-ST-V6
 address prefix 2001:C:0:5::/64
 dns-server 2001:4860:4860::8888
end
copy running-config startup-config
```
> 📘 SRWE 6a: subinterfaces .5, .6, .30, .50, .60 e Loopbacks 0, 1, 2 (o desenho do SRWE tem Lo0, Lo1 e Lo2).
> 📘 No SRWE o RT1-St tinha também a **Gig0/2.103** (10.0.0.6/30 → Zagreb), a **Gig0/2.203** (10.0.0.10/30 → Pula) e as rotas estáticas da Part 11. O ENSA passa esses endereços para os túneis e tira as estáticas. Os comandos para as tirar estão nas Parts 3 e 5.
> ⚠️ DNS 8.8.8.8: o enunciado não dá nenhum.

### Part 3 – 📗 Internet por DHCP e nova rede de voz
**Step 2 – Internet**
```
configure terminal
no interface GigabitEthernet0/2.103
no interface GigabitEthernet0/2.203
interface GigabitEthernet0/0
 description Internet Connection
 ip address dhcp
 no shutdown
end
show ip interface brief
show dhcp lease
```
Anotar `<PUB_ST>` e `<GW_ISP_ST>` e enviar a Zagreb e Pula.

**Step 3 – a rede da Loopback1 (Design) passa a ser a VLAN 40 VOIP**
```
configure terminal
no interface Loopback1
interface GigabitEthernet0/1.40
 description VOIP
 encapsulation dot1Q 40
 ip address 172.20.13.65 255.255.255.192
 ipv6 address 2001:C:0:3::1/64
 ipv6 address FE80::30 link-local
end
```
> 📗 "Make the necessary changes" (Step 3b) inclui:
> - esta subinterface;
> - a VLAN 40 no trunk e a porta do telefone no SW1-St (secção 4);
> - o pool VOICE (Part 7);
> - o OSPF (Part 5), o NAT (Part 6) e a ACL de VoIP (Part 10).

### Part 4 – 📗 túneis GRE sobre IPsec (Annex 1)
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
crypto ipsec transform-set TSET esp-aes 128 esp-sha-hmac
exit
ip access-list extended VPN-ST-ZG
 permit gre host <PUB_ST> host <PUB_ZG>
 deny ip any any
exit
ip access-list extended VPN-ST-PL
 permit gre host <PUB_ST> host <PUB_PL>
 deny ip any any
exit
crypto map CROATIA 10 ipsec-isakmp
 set peer <PUB_ZG>
 set transform-set TSET
 match address VPN-ST-ZG
exit
crypto map CROATIA 20 ipsec-isakmp
 set peer <PUB_PL>
 set transform-set TSET
 match address VPN-ST-PL
exit
interface Tunnel0
 description Split-Zagreb
 ip address 10.0.0.6 255.255.255.252
 ipv6 address FE80::30 link-local
 tunnel source GigabitEthernet0/0
 tunnel destination <PUB_ZG>
exit
interface Tunnel1
 description Split-Pula
 ip address 10.0.0.10 255.255.255.252
 ipv6 address FE80::30 link-local
 tunnel source GigabitEthernet0/0
 tunnel destination <PUB_PL>
exit
interface GigabitEthernet0/0
 crypto map CROATIA
end
show crypto isakmp sa
ping 10.0.0.5
ping 10.0.0.9
```
> ⚠️ Annex 1 usa `esp-3des`; a Part 4 pede **AES 128**. Chaves (Part 4b): Zagreb–Split `z4gr3b$pl1t`, Pula–Split `Pvl4$pl1t`.

### Part 5 – 📗 OSPF 100 e rota por defeito
```
configure terminal
! 5c – tirar as estáticas do SRWE (ver com: do show running-config | include route)
no ip route 172.20.0.0 255.255.248.0 10.0.0.5
no ip route 172.20.0.0 255.255.248.0 10.0.0.9 10
no ip route 172.20.8.0 255.255.252.0 10.0.0.9
no ip route 172.20.8.0 255.255.252.0 10.0.0.5 10
no ipv6 route 2001:A::/61 GigabitEthernet0/2.103 FE80::1
no ipv6 route 2001:A::/61 GigabitEthernet0/2.203 FE80::20 10
no ipv6 route 2001:B::/61 GigabitEthernet0/2.203 FE80::20
no ipv6 route 2001:B::/61 GigabitEthernet0/2.103 FE80::1 10
! 5d
ip route 0.0.0.0 0.0.0.0 <GW_ISP_ST>
! 5a/5b/5e
router ospf 100
 network 10.0.0.6 0.0.0.0 area 0
 network 10.0.0.10 0.0.0.0 area 0
 network 172.20.13.225 0.0.0.0 area 0
 network 172.20.13.233 0.0.0.0 area 0
 network 172.20.12.1 0.0.0.0 area 0
 network 172.20.13.65 0.0.0.0 area 0
 network 172.20.12.129 0.0.0.0 area 0
 network 172.20.13.193 0.0.0.0 area 0
 network 172.20.13.1 0.0.0.0 area 0
 network 172.20.13.129 0.0.0.0 area 0
 default-information originate
end
show ip ospf neighbor
```
> ⚠️ O OSPF anuncia as loopbacks como /32. Para anunciar a rede com a máscara real, acrescentem `ip ospf network point-to-point` na Lo0 e na Lo2 (opcional).
> ⚠️ IPv6 entre cidades: o ENSA só pede OSPF IPv4 (ver a secção 12 do Zagreb_final, opcional).

### Part 6 – 📗 NAT
```
configure terminal
ip access-list standard NAT-INSIDE
 permit 172.20.0.0 0.0.15.255
 permit 10.0.0.0 0.0.0.15
exit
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
interface Loopback0
 ip nat inside
interface Loopback2
 ip nat inside
interface GigabitEthernet0/0
 ip nat outside
exit
ip nat inside source list NAT-INSIDE interface GigabitEthernet0/0 overload
end
```
> ⚠️ 6b "dynamic NAT" com um só IP público → NAT dinâmico com `overload` (PAT).

### Part 7 – 📗 CUCME de Split (Annex 2)
```
copy http://172.16.208.100/Materiais/Files/CCNA4/CP7912080004SCCP080108A.sbin flash:
configure terminal
tftp-server flash:CP7912080004SCCP080108A.sbin
ip dhcp excluded-address 172.20.13.65
ip dhcp pool VOICE
 network 172.20.13.64 255.255.255.192
 default-router 172.20.13.65
 dns-server 8.8.8.8
 option 150 ip 172.20.13.65
 lease 7
exit
voice service voip
 ip address trusted list
  ipv4 10.0.0.0 255.0.0.0
  ipv4 172.20.0.0 255.255.240.0
exit
telephony-service
 max-ephones 64
 max-dn 128
 ip source-address 172.20.13.65 port 2000
 system message CROATIA - SPLIT
 cnf-file location flash:
 load 7912 CP7912080004SCCP080108A.sbin
 create cnf-files
exit
ephone-dn 1
 number 3001
ephone 1
 mac-address 0016.9D7A.206B
 type 7912
 button 1:1
exit
dial-peer voice 1000 voip
 description OUTGOING CALLS ZAGREB
 destination-pattern 1...
 session target ipv4:172.20.7.40
exit
dial-peer voice 2000 voip
 description OUTGOING CALLS PULA
 destination-pattern 2...
 session target ipv4:172.20.11.65
end
show ephone registered
```
> ⚠️ **Annex 2 vs lab:**
> - No IOS do lab o comando é **`session target`** (com espaço), não `session-target`.
> - Se o `max-ephones 64` der erro, usem o máximo que `max-ephones ?` mostrar.
> - A `ip address trusted list` foi precisa para aceitar as chamadas dos outros CUCME.
> - `lease 7` e DNS 8.8.8.8: o Annex 2 deixa estes valores em aberto.

### Part 10a/b – 📗 GUESTS só Internet · VoIP sem Internet
```
configure terminal
ip access-list extended GUEST-IN
 permit udp any any eq bootps
 permit udp any any eq domain
 deny ip any 172.20.0.0 0.0.15.255
 deny ip any 10.0.0.0 0.0.0.15
 permit ip any any
exit
ip access-list extended VOIP-IN
 permit udp any any eq bootps
 permit ip any 172.20.0.0 0.0.15.255
 permit ip any 10.0.0.0 0.0.0.15
 deny ip any any
exit
interface GigabitEthernet0/1.60
 ip access-group GUEST-IN in
interface GigabitEthernet0/1.40
 ip access-group VOIP-IN in
end
```

---

## 4. SW1-St

### Part 1 – SDM com IPv6 (📘 SRWE Part 2)
```
configure terminal
sdm prefer dual-ipv4-and-ipv6 default
end
reload
```

### Part 2 – 📘 base SRWE (Parts 5, 6c, 7c, 10)
Bloco comum (secção 2) com `hostname SW1-St`. Depois:
```
configure terminal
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
ip dhcp snooping
ip dhcp snooping vlan 30,40,50,60
no ip dhcp snooping information option
ip arp inspection vlan 30
interface FastEthernet0/2
 description Trunk to RT1-St Gig0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 7
 switchport trunk allowed vlan 5,6,30,50,60
 ip dhcp snooping trust
 ip arp inspection trust
 no shutdown
exit
interface range FastEthernet0/1 , FastEthernet0/3 - 15
 description STAFF (Fa0/1 = PCD)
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
interface range FastEthernet0/21 - 22
 description APs (Fa0/21 = AP1-St)
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 5
 switchport trunk allowed vlan 5,50,60
 ip dhcp snooping limit rate 5
 no shutdown
exit
interface range FastEthernet0/16 - 20 , FastEthernet0/23 - 24 , GigabitEthernet0/1 - 2
 description UNUSED
 switchport mode access
 switchport access vlan 99
 switchport nonegotiate
 shutdown
exit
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
> 📘 5b: o trunk para o router leva as VLANs **5, 6, 30, 50, 60** com native 7 (5c); as portas dos APs são trunk 5, 50, 60 com native 5.
> 📘 10c: só é *trusted* a porta do router, que é o servidor DHCP. As outras ficam com `limit rate 5`.
> 📘 10d: DAI na VLAN 30, a única de acesso desta cidade entre as VLANs 10, 20 e 30.
> 📘 Portas: o SRWE pede STAFF na F0/2-15 com o router na F0/1. No desenho do ENSA o router passou para a Fa0/2, por isso o STAFF fica na Fa0/1 e na Fa0/3-15.
> ⚠️ O SW1-St do lab é um **3560V2**: precisa de `switchport trunk encapsulation dot1q` antes de `switchport mode trunk`. Num 2960, essa linha não existe e pode ser ignorada.

### Part 3 Step 3 – 📗 VLAN 40 no trunk e porta do telefone (desenho ENSA: Fa0/16)
```
configure terminal
interface FastEthernet0/2
 switchport trunk allowed vlan add 40
interface FastEthernet0/16
 description IP Phone 3001
 switchport mode access
 switchport access vlan 30
 switchport voice vlan 40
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
show interfaces trunk
```
> ⚠️ O desenho põe o telefone 3001 na Fa0/16 (zona VLAN 40 VOIP). Usa-se `access vlan 30` + `voice vlan 40`, como nas portas com telefone de Zagreb (SRWE 5b). Por isso a porta leva também port-security e DAI, como as outras portas de acesso da VLAN 30.

---

## 5. AP1-St (📘 SRWE 12f/12g)
Consola; ligar o AP **com o botão MODE carregado 30 s**. Login `Cisco` / `Cisco`, enable `Cisco`:
```
capwap ap ip address 172.20.13.226 255.255.255.248
capwap ap ip default-gateway 172.20.13.225
capwap ap controller ip address 172.20.7.10
```
O resto é feito no WLC1-Zg (Zagreb_final, secção 7, 12h-12l):
- nome `AP1-St`, FlexConnect e AP Group **Split-APs**;
- native VLAN 5 e VLAN mapping: **WIRELESS-ST** → 50, **GUESTS-St** → 60.

---

## 6. Testes

| Teste | Comando | Esperado |
|---|---|---|
| Túneis | `show crypto isakmp sa` · `ping 10.0.0.5` · `ping 10.0.0.9` | QM_IDLE · OK |
| OSPF | `show ip ospf neighbor` | Zagreb e Pula em FULL |
| DHCP | PCD `ipconfig /all` | 172.20.12.0 (STAFF) + IPv6 2001:C:0:0:: |
| Conectividade | PCD → PCA / PCC | OK |
| Internet | PCD `ping 8.8.8.8` | OK |
| Wireless | portátil em WIRELESS-ST / GUESTS-St | IP de 172.20.12.128 / 172.20.13.192 |
| GUESTS | portátil GUESTS-St → 172.20.7.50 / → 8.8.8.8 | falha / OK |
| VoIP | ligar 3001 → 1001 / 2001 | toca |
| SSH | PCD → `ssh -l cisco 172.20.13.234` | OK |
| Gestão | PCA → `ping 172.20.13.234` | OK |
