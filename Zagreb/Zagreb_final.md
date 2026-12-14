# Zagreb – HQ · Configuração final (SRWE → ENSA)

**Equipamentos:** RT1-Zg · MLS1-Zg · MLS2-Zg · SW1-Zg · SW2-Zg · DHCP-SRV (DHCP + CUCME + HTTP) · WLC1-Zg · AP1-Zg · Server 1 (LibreNMS)

**Como está feito:** cada equipamento tem primeiro a **base SRWE** (ENSA Part 2 = recarregar o SRWE) e depois as alterações do **ENSA** (Parts 3 a 11), pela ordem do enunciado.
- 📘 = pedido no **SRWE**
- 📗 = pedido no **ENSA**
- ⚠️ = o enunciado tem uma incoerência ou não define o valor; diz-se o que se fez e porquê

Os valores vêm todos dos enunciados. Os IPs de cada host foram escolhidos dentro das sub-redes, porque o SRWE manda "record your assigned addresses". Estão no Word `SRWE_final_preenchido.docx`.

---

## 0. Valores do dia (anotar e substituir)

| Placeholder | Onde ver | Último valor visto no lab |
|---|---|---|
| `<PUB_ZG>` | RT1-Zg `show ip interface brief` (Gig0/2) | 172.16.201.81 |
| `<PUB_PL>` | RT1-Pl `show ip interface brief` | 172.16.201.87 |
| `<PUB_ST>` | RT1-St `show ip interface brief` | 172.16.201.85 |
| `<GW_ISP_ZG>` | RT1-Zg `show dhcp lease` | 172.16.201.254 |
| `<NTP_EXTERNO>` | professor | `pt.pool.ntp.org` (só se não houver outro) |
| `<MAC_DHCP_SRV>` / `<MAC_SRV1_VM>` / `<MAC_SRV1_PC>` | SW1-Zg `show mac address-table interface fa0/1` / `fa0/2` | – |

> Os IPs públicos vêm por DHCP da ISEP. Se um router reiniciar, o IP pode mudar e é preciso atualizar os túneis nos outros dois routers.

---

## 1. Endereçamento de Zagreb (SRWE Part 1: 172.20.0.0/21 · 2001:A::/61)

VLSM da maior para a menor rede. O /61 só tem 8 redes /64, uma por cada LAN. As ligações entre routers usam só link-local (SRWE Part 1 Step 2b).

| VLAN | Rede (SRWE) | Utilizadores | IPv4 | Máscara | Gateway (HSRP vIP) | MLS1 / MLS2 | IPv6 |
|---|---|---|---|---|---|---|---|
| 40 | VOIP | 500 | 172.20.0.0/23 | 255.255.254.0 | 172.20.0.1 | .2 / .3 | 2001:A:0:0::/64 |
| 50 | WIRELESS (Wireless-Zg) | 500 | 172.20.2.0/23 | 255.255.254.0 | 172.20.2.1 | .2 / .3 | 2001:A:0:1::/64 |
| 20 | ADMINISTRATION | 250 | 172.20.4.0/24 | 255.255.255.0 | 172.20.4.1 | .2 / .3 | 2001:A:0:2::/64 |
| 30 | STAFF | 250 | 172.20.5.0/24 | 255.255.255.0 | 172.20.5.1 | .2 / .3 | 2001:A:0:3::/64 |
| 60 | GUESTS (Guests-Zg) | 250 | 172.20.6.0/24 | 255.255.255.0 | 172.20.6.1 | .2 / .3 | 2001:A:0:4::/64 |
| 6 | MANAGEMENT | 30 IPs | 172.20.7.0/27 | 255.255.255.224 | 172.20.7.1 | .2 / .3 | 2001:A:0:5::/64 |
| 10 | SERVERS | 30 IPs | 172.20.7.32/27 | 255.255.255.224 | 172.20.7.33 | .34 / .35 | 2001:A:0:6::/64 |
| 5 | APs | 30 IPs | 172.20.7.64/27 | 255.255.255.224 | 172.20.7.65 | .66 / .67 | 2001:A:0:7::/64 |
| – | To MLS1 (RT1-Zg Gig0/0 ↔ MLS1) | 2 | 172.20.7.96/30 | 255.255.255.252 | – | RT1 .97 · MLS1 .98 | link-local |
| – | To MLS2 (RT1-Zg Gig0/1 ↔ MLS2) | 2 | 172.20.7.100/30 | 255.255.255.252 | – | RT1 .101 · MLS2 .102 | link-local |
| – | Free Space | – | 172.20.7.104 – 172.20.7.255 | – | – | – | – (as 8 /64 estão usadas) |

| Equipamento | Interface | IPv4 | IPv6 | Gateway |
|---|---|---|---|---|
| RT1-Zg | Gig0/2 | DHCP da ISEP ACADEMY (ENSA Part 3) | – | – |
| RT1-Zg | Tunnel0 / Tunnel1 | 10.0.0.1/30 · 10.0.0.5/30 (ENSA Part 3) | FE80::1 | – |
| SW1-Zg / SW2-Zg | VLAN 6 | 172.20.7.11 / 172.20.7.12 /27 | 2001:A:0:5::11 / ::12 | 172.20.7.1 |
| WLC1-Zg | management (untagged) | 172.20.7.10/27 | – | 172.20.7.1 |
| WLC1-Zg | wireless-Zg (VLAN 50) / guests-Zg (VLAN 60) | 172.20.2.10/23 · 172.20.6.10/24 | – | .1 de cada rede |
| AP1-Zg | Fa1 (VLAN 5) | 172.20.7.70/27 | – | 172.20.7.65 |
| DHCP-SRV | Gig0/0 (VLAN 10) | 172.20.7.40/27 | 2001:A:0:6::40/64 | 172.20.7.33 |
| Server 1 | VM LibreNMS / PC | 172.20.7.50 / 172.20.7.51 /27 | 2001:A:0:6::50 | 172.20.7.33 |
| PCA / PCB / telefones | – | DHCP (VLAN 20 / 30 / 40) | DHCPv6 | – |

Link-local (SRWE Part 6d): RT1-Zg FE80::1 · MLS1 FE80::2 · MLS2 FE80::3 · DHCP-SRV FE80::4 · SW1-Zg FE80::11 · SW2-Zg FE80::12.

> ⚠️ **Nomes das interfaces no lab:**
> - As MLS do lab são **C3750E**: a `Gig0/X` do enunciado é a **`Gi1/0/X`** e é preciso `switchport trunk encapsulation dot1q`.
> - O RT1-Zg é um 2911, com Gig0/0, Gig0/1 e Gig0/2 como no desenho.

---

## 2. Bloco comum – todos os equipamentos IOS (SRWE Part 3 + ENSA Parts 8, 9, 10c/d)

Em **RT1-Zg, MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg e DHCP-SRV**. Troca `<NOME>` e `<NTP>`:
- RT1-Zg: sem `ntp server` aqui (usa o servidor externo, Part 8);
- todos os outros de Zagreb: `ntp server 172.20.7.97` (RT1-Zg).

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
! ---------- 📘 SRWE Part 3k – tabela de hosts ----------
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
! ---------- 📗 ENSA Annex 2 – fuso horário ----------
clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00
! ---------- 📗 ENSA Part 8 – NTP ----------
ntp server <NTP>
! ---------- 📗 ENSA Part 9a + 10c – SNMPv2c RO "cisco", só a partir do Server 1 ----------
ip access-list standard SNMP-SRV1
 permit host 172.20.7.50
exit
snmp-server community cisco RO SNMP-SRV1
! ---------- 📗 ENSA Part 9b – Syslog ----------
logging host 172.20.7.50
logging trap informational
! ---------- 📗 ENSA Part 10d – SSH só a partir de ADMIN e STAFF ----------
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
> 📘 `exec-timeout 0 30` = 30 segundos (SRWE 3h). Fecha qualquer sessão SSH parada mais de 30 s, por isso configurem pela **consola**.
> ⚠️ **ENSA 10d** diz "ADMIN and STAFF networks" sem dizer de que cidade. ADMINISTRATION só existe em Zagreb; STAFF existe nas três, por isso entram as três.
> ⚠️ **Annex 2:** o fuso é WET (Portugal), apesar de a empresa ser croata. Usa-se o que o enunciado dá.

---

## 3. RT1-Zg

### Part 2 – 📘 base SRWE
```
configure terminal
ipv6 unicast-routing
interface GigabitEthernet0/0
 description To MLS1-Zg
 ip address 172.20.7.97 255.255.255.252
 ipv6 address FE80::1 link-local
 no shutdown
interface GigabitEthernet0/1
 description To MLS2-Zg
 ip address 172.20.7.101 255.255.255.252
 ipv6 address FE80::1 link-local
 no shutdown
end
```
> 📘 No SRWE o RT1-Zg tinha também a **Gig0/2.102** (10.0.0.1/30, Connection to RT1-Pl), a **Gig0/2.103** (10.0.0.5/30, Connection to RT1-St) e as rotas estáticas da Part 11.
> - O ENSA passa esses endereços para os túneis (Part 3) e manda tirar as estáticas (Part 5c), por isso não se configuram aqui.
> - Se tiverem sido carregadas do SRWE, os comandos para as tirar estão nos passos Part 3 e Part 5.

### Part 3 – 📗 Internet por DHCP
```
configure terminal
no interface GigabitEthernet0/2.102
no interface GigabitEthernet0/2.103
interface GigabitEthernet0/2
 description Internet Connection
 ip address dhcp
 no shutdown
end
show ip interface brief
show dhcp lease
```
Anotar `<PUB_ZG>` e `<GW_ISP_ZG>` e enviar a Pula e Split.

### Part 4 – 📗 túneis GRE sobre IPsec (Annex 1)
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
crypto ipsec transform-set TSET esp-aes 128 esp-sha-hmac
exit
ip access-list extended VPN-ZG-PL
 permit gre host <PUB_ZG> host <PUB_PL>
 deny ip any any
exit
ip access-list extended VPN-ZG-ST
 permit gre host <PUB_ZG> host <PUB_ST>
 deny ip any any
exit
crypto map CROATIA 10 ipsec-isakmp
 set peer <PUB_PL>
 set transform-set TSET
 match address VPN-ZG-PL
exit
crypto map CROATIA 20 ipsec-isakmp
 set peer <PUB_ST>
 set transform-set TSET
 match address VPN-ZG-ST
exit
interface Tunnel0
 description Zagreb-Pula
 ip address 10.0.0.1 255.255.255.252
 ipv6 address FE80::1 link-local
 tunnel source GigabitEthernet0/2
 tunnel destination <PUB_PL>
exit
interface Tunnel1
 description Zagreb-Split
 ip address 10.0.0.5 255.255.255.252
 ipv6 address FE80::1 link-local
 tunnel source GigabitEthernet0/2
 tunnel destination <PUB_ST>
exit
interface GigabitEthernet0/2
 crypto map CROATIA
end
show crypto isakmp sa
show crypto ipsec sa
```
> ⚠️ **Annex 1:** o template usa `esp-3des`, mas a Part 4 pede **ESP + AES 128 + SHA**, por isso fica `esp-aes 128 esp-sha-hmac`.
> 📗 IP dos túneis: Zagreb fica com o 1.º IP útil de cada /30 (10.0.0.1, 10.0.0.5). Pula e Split ficam com o 2.º.

### Part 5 – 📗 OSPF 100 e rota por defeito
```
configure terminal
! 5c – tirar as estáticas do SRWE (se existirem; ver o que há com: do show running-config | include route)
no ip route 172.20.8.0 255.255.252.0 10.0.0.2
no ip route 172.20.8.0 255.255.252.0 10.0.0.6 10
no ip route 172.20.12.0 255.255.254.0 10.0.0.6
no ip route 172.20.12.0 255.255.254.0 10.0.0.2 10
no ip route 172.20.7.64 255.255.255.224 172.20.7.98
no ip route 172.20.7.0 255.255.255.224 172.20.7.98
no ip route 172.20.7.32 255.255.255.224 172.20.7.98
no ip route 172.20.4.0 255.255.255.0 172.20.7.98
no ip route 172.20.5.0 255.255.255.0 172.20.7.98
no ip route 172.20.0.0 255.255.254.0 172.20.7.98 10
no ip route 172.20.2.0 255.255.254.0 172.20.7.98 10
no ip route 172.20.6.0 255.255.255.0 172.20.7.98 10
no ip route 172.20.0.0 255.255.254.0 172.20.7.102
no ip route 172.20.2.0 255.255.254.0 172.20.7.102
no ip route 172.20.6.0 255.255.255.0 172.20.7.102
no ip route 172.20.7.64 255.255.255.224 172.20.7.102 10
no ip route 172.20.7.0 255.255.255.224 172.20.7.102 10
no ip route 172.20.7.32 255.255.255.224 172.20.7.102 10
no ip route 172.20.4.0 255.255.255.0 172.20.7.102 10
no ip route 172.20.5.0 255.255.255.0 172.20.7.102 10
no ipv6 route 2001:B::/61 GigabitEthernet0/2.102 FE80::20
no ipv6 route 2001:B::/61 GigabitEthernet0/2.103 FE80::30 10
no ipv6 route 2001:C::/61 GigabitEthernet0/2.103 FE80::30
no ipv6 route 2001:C::/61 GigabitEthernet0/2.102 FE80::20 10
no ipv6 route 2001:A:0:7::/64 GigabitEthernet0/0 FE80::2
no ipv6 route 2001:A:0:5::/64 GigabitEthernet0/0 FE80::2
no ipv6 route 2001:A:0:6::/64 GigabitEthernet0/0 FE80::2
no ipv6 route 2001:A:0:2::/64 GigabitEthernet0/0 FE80::2
no ipv6 route 2001:A:0:3::/64 GigabitEthernet0/0 FE80::2
no ipv6 route 2001:A:0:0::/64 GigabitEthernet0/0 FE80::2 10
no ipv6 route 2001:A:0:1::/64 GigabitEthernet0/0 FE80::2 10
no ipv6 route 2001:A:0:4::/64 GigabitEthernet0/0 FE80::2 10
no ipv6 route 2001:A:0:0::/64 GigabitEthernet0/1 FE80::3
no ipv6 route 2001:A:0:1::/64 GigabitEthernet0/1 FE80::3
no ipv6 route 2001:A:0:4::/64 GigabitEthernet0/1 FE80::3
no ipv6 route 2001:A:0:7::/64 GigabitEthernet0/1 FE80::3 10
no ipv6 route 2001:A:0:5::/64 GigabitEthernet0/1 FE80::3 10
no ipv6 route 2001:A:0:6::/64 GigabitEthernet0/1 FE80::3 10
no ipv6 route 2001:A:0:2::/64 GigabitEthernet0/1 FE80::3 10
no ipv6 route 2001:A:0:3::/64 GigabitEthernet0/1 FE80::3 10
! 5d – rota estática para o gateway recebido por DHCP
ip route 0.0.0.0 0.0.0.0 <GW_ISP_ZG>
! 5a/5b/5e
router ospf 100
 network 10.0.0.1 0.0.0.0 area 0
 network 10.0.0.5 0.0.0.0 area 0
 network 172.20.7.97 0.0.0.0 area 0
 network 172.20.7.101 0.0.0.0 area 0
 default-information originate
end
show ip ospf neighbor
show ip route
```
> 📗 A Gig0/2 (Internet) **não** entra no OSPF: os túneis usam-na como origem.
> ⚠️ **IPv6 entre cidades:** o ENSA só pede OSPF (IPv4) e manda tirar as estáticas, também as IPv6. Sem mais nada, o IPv6 só funciona dentro de cada cidade. Se o professor quiser IPv6 entre cidades, o bloco opcional está no fim do ficheiro (secção 12). Não é pedido.

### Part 6 – 📗 NAT (6a/6b) e port forwarding (6d)
```
configure terminal
ip access-list standard NAT-INSIDE
 permit 172.20.0.0 0.0.15.255
 permit 10.0.0.0 0.0.0.15
exit
interface GigabitEthernet0/0
 ip nat inside
interface GigabitEthernet0/1
 ip nat inside
interface GigabitEthernet0/2
 ip nat outside
exit
ip nat inside source list NAT-INSIDE interface GigabitEthernet0/2 overload
ip nat inside source static tcp 172.20.7.40 80 interface GigabitEthernet0/2 80
ip nat inside source static tcp 172.20.7.40 443 interface GigabitEthernet0/2 443
ip nat inside source static tcp 172.20.7.40 22 interface GigabitEthernet0/2 22
end
```
> 📗 6a: `172.20.0.0 0.0.15.255` abrange as três cidades (172.20.0.0/21, 172.20.8.0/22 e 172.20.12.0/23) e `10.0.0.0 0.0.0.15` os túneis.
> ⚠️ 6b pede "dynamic NAT", mas só há um IP público (o da Gig0/2), por isso é NAT dinâmico com `overload` (PAT).
> 📗 6e: num PC da rede ISEP ACADEMY, abrir `http://<PUB_ZG>` e `https://<PUB_ZG>`.

### Part 8 – 📗 NTP externo
```
configure terminal
ip domain-lookup
ip name-server 8.8.8.8
ntp server <NTP_EXTERNO>
end
show ntp associations
```
> ⚠️ O enunciado diz "an external NTP server" sem dar qual. Usem o que o professor indicar. Sem indicação, `pt.pool.ntp.org`, que precisa do DNS acima.
> 📘 O `ip domain-lookup` só é preciso porque o servidor NTP é um nome. O SRWE 3a manda desligá-lo. Se o NTP for um IP, não ponham estas duas linhas.

---

## 4. MLS1-Zg e MLS2-Zg

### Part 1 – SDM com IPv6 (📘 SRWE Part 2)
```
configure terminal
sdm prefer dual-ipv4-and-ipv6 routing
end
reload
```

### Part 2 – 📘 base SRWE, igual nas duas MLS (Parts 4, 5, 7c, 10a)
Bloco comum (secção 2) com `hostname MLS1-Zg` / `MLS2-Zg` e `ntp server 172.20.7.97`. Depois:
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
! ---- SRWE Part 4 – Po1 sem PAgP/LACP ----
interface range GigabitEthernet1/0/2 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 7
 switchport trunk allowed vlan except 99
 channel-group 1 mode on
 no shutdown
exit
interface Port-channel1
 description EtherChannel MLS1-Zg - MLS2-Zg
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 7
 switchport trunk allowed vlan except 99
exit
! ---- SRWE Part 5b – trunks para SW1-Zg e SW2-Zg ----
interface range GigabitEthernet1/0/4 - 5
 description Trunk to SW1-Zg / SW2-Zg
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 7
 switchport trunk allowed vlan except 99
 no shutdown
exit
! ---- SRWE Part 5b / 10a – portas não usadas ----
interface range GigabitEthernet1/0/6 - 24
 description UNUSED
 switchport mode access
 switchport access vlan 99
 switchport nonegotiate
 shutdown
exit
end
```
> ⚠️ A gama `Gi1/0/6 - 24` é a do 3750E-24. Se o modelo tiver mais portas (ex.: Te1/0/1-2), ponham-nas também em VLAN 99 com `shutdown`.

**MLS1-Zg** – root primário e HSRP ativo em 5, 6, 10, 20, 30; secundário em 40, 50, 60 (📘 SRWE Parts 6, 7, 8, 9)
```
configure terminal
spanning-tree vlan 5,6,10,20,30 root primary
spanning-tree vlan 40,50,60 root secondary
interface GigabitEthernet1/0/1
 description To RT1-Zg
 no switchport
 ip address 172.20.7.98 255.255.255.252
 ipv6 address FE80::2 link-local
 no shutdown
interface Vlan5
 description APs
 ip address 172.20.7.66 255.255.255.224
 ipv6 address 2001:A:0:7::2/64
 ipv6 address FE80::2 link-local
 standby 5 ip 172.20.7.65
 standby 5 priority 110
 standby 5 preempt
 no shutdown
interface Vlan6
 description MANAGEMENT
 ip address 172.20.7.2 255.255.255.224
 ipv6 address 2001:A:0:5::2/64
 ipv6 address FE80::2 link-local
 standby 6 ip 172.20.7.1
 standby 6 priority 110
 standby 6 preempt
 no shutdown
interface Vlan10
 description SERVERS
 ip address 172.20.7.34 255.255.255.224
 ipv6 address 2001:A:0:6::2/64
 ipv6 address FE80::2 link-local
 standby 10 ip 172.20.7.33
 standby 10 priority 110
 standby 10 preempt
 no shutdown
interface Vlan20
 description ADMINISTRATION
 ip address 172.20.4.2 255.255.255.0
 ipv6 address 2001:A:0:2::2/64
 ipv6 address FE80::2 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp relay destination 2001:A:0:6::40
 ip helper-address 172.20.7.40
 standby 20 ip 172.20.4.1
 standby 20 priority 110
 standby 20 preempt
 no shutdown
interface Vlan30
 description STAFF
 ip address 172.20.5.2 255.255.255.0
 ipv6 address 2001:A:0:3::2/64
 ipv6 address FE80::2 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp relay destination 2001:A:0:6::40
 ip helper-address 172.20.7.40
 standby 30 ip 172.20.5.1
 standby 30 priority 110
 standby 30 preempt
 no shutdown
interface Vlan40
 description VOIP
 ip address 172.20.0.2 255.255.254.0
 ipv6 address 2001:A:0:0::2/64
 ipv6 address FE80::2 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp relay destination 2001:A:0:6::40
 ip helper-address 172.20.7.40
 standby 40 ip 172.20.0.1
 no shutdown
interface Vlan50
 description WIRELESS
 ip address 172.20.2.2 255.255.254.0
 ipv6 address 2001:A:0:1::2/64
 ipv6 address FE80::2 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp relay destination 2001:A:0:6::40
 ip helper-address 172.20.7.40
 standby 50 ip 172.20.2.1
 no shutdown
interface Vlan60
 description GUESTS
 ip address 172.20.6.2 255.255.255.0
 ipv6 address 2001:A:0:4::2/64
 ipv6 address FE80::2 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp relay destination 2001:A:0:6::40
 ip helper-address 172.20.7.40
 standby 60 ip 172.20.6.1
 no shutdown
end
copy running-config startup-config
```

**MLS2-Zg** – root primário e HSRP ativo em 40, 50, 60; secundário em 5, 6, 10, 20, 30
```
configure terminal
spanning-tree vlan 40,50,60 root primary
spanning-tree vlan 5,6,10,20,30 root secondary
interface GigabitEthernet1/0/1
 description To RT1-Zg
 no switchport
 ip address 172.20.7.102 255.255.255.252
 ipv6 address FE80::3 link-local
 no shutdown
interface Vlan5
 description APs
 ip address 172.20.7.67 255.255.255.224
 ipv6 address 2001:A:0:7::3/64
 ipv6 address FE80::3 link-local
 standby 5 ip 172.20.7.65
 no shutdown
interface Vlan6
 description MANAGEMENT
 ip address 172.20.7.3 255.255.255.224
 ipv6 address 2001:A:0:5::3/64
 ipv6 address FE80::3 link-local
 standby 6 ip 172.20.7.1
 no shutdown
interface Vlan10
 description SERVERS
 ip address 172.20.7.35 255.255.255.224
 ipv6 address 2001:A:0:6::3/64
 ipv6 address FE80::3 link-local
 standby 10 ip 172.20.7.33
 no shutdown
interface Vlan20
 description ADMINISTRATION
 ip address 172.20.4.3 255.255.255.0
 ipv6 address 2001:A:0:2::3/64
 ipv6 address FE80::3 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp relay destination 2001:A:0:6::40
 ip helper-address 172.20.7.40
 standby 20 ip 172.20.4.1
 no shutdown
interface Vlan30
 description STAFF
 ip address 172.20.5.3 255.255.255.0
 ipv6 address 2001:A:0:3::3/64
 ipv6 address FE80::3 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp relay destination 2001:A:0:6::40
 ip helper-address 172.20.7.40
 standby 30 ip 172.20.5.1
 no shutdown
interface Vlan40
 description VOIP
 ip address 172.20.0.3 255.255.254.0
 ipv6 address 2001:A:0:0::3/64
 ipv6 address FE80::3 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp relay destination 2001:A:0:6::40
 ip helper-address 172.20.7.40
 standby 40 ip 172.20.0.1
 standby 40 priority 110
 standby 40 preempt
 no shutdown
interface Vlan50
 description WIRELESS
 ip address 172.20.2.3 255.255.254.0
 ipv6 address 2001:A:0:1::3/64
 ipv6 address FE80::3 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp relay destination 2001:A:0:6::40
 ip helper-address 172.20.7.40
 standby 50 ip 172.20.2.1
 standby 50 priority 110
 standby 50 preempt
 no shutdown
interface Vlan60
 description GUESTS
 ip address 172.20.6.3 255.255.255.0
 ipv6 address 2001:A:0:4::3/64
 ipv6 address FE80::3 link-local
 ipv6 nd managed-config-flag
 ipv6 dhcp relay destination 2001:A:0:6::40
 ip helper-address 172.20.7.40
 standby 60 ip 172.20.6.1
 standby 60 priority 110
 standby 60 preempt
 no shutdown
end
copy running-config startup-config
```
> 📘 SRWE Part 8a: o DHCP-SRV serve ADMINISTRATION, STAFF, VOIP, WIRELESS-ZG e GUESTS-ZG. Por isso só essas SVIs têm `ip helper-address` / relay DHCPv6. VLAN 5, 6 e 10 usam IP fixo.
> 📘 SRWE Part 9: HSRP só em IPv4; `priority 110` + `preempt` no membro ativo.

### Part 5 – 📗 OSPF (e 5c: tirar a rota por defeito do SRWE 11b)
**MLS1-Zg**
```
configure terminal
no ip route 0.0.0.0 0.0.0.0 172.20.7.97
no ipv6 route ::/0 GigabitEthernet1/0/1 FE80::1
router ospf 100
 network 172.20.7.98 0.0.0.0 area 0
 network 172.20.7.66 0.0.0.0 area 0
 network 172.20.7.2 0.0.0.0 area 0
 network 172.20.7.34 0.0.0.0 area 0
 network 172.20.4.2 0.0.0.0 area 0
 network 172.20.5.2 0.0.0.0 area 0
 network 172.20.0.2 0.0.0.0 area 0
 network 172.20.2.2 0.0.0.0 area 0
 network 172.20.6.2 0.0.0.0 area 0
end
```
**MLS2-Zg**
```
configure terminal
no ip route 0.0.0.0 0.0.0.0 172.20.7.101
no ipv6 route ::/0 GigabitEthernet1/0/1 FE80::1
router ospf 100
 network 172.20.7.102 0.0.0.0 area 0
 network 172.20.7.67 0.0.0.0 area 0
 network 172.20.7.3 0.0.0.0 area 0
 network 172.20.7.35 0.0.0.0 area 0
 network 172.20.4.3 0.0.0.0 area 0
 network 172.20.5.3 0.0.0.0 area 0
 network 172.20.0.3 0.0.0.0 area 0
 network 172.20.2.3 0.0.0.0 area 0
 network 172.20.6.3 0.0.0.0 area 0
end
```
> 📗 5b "use the interface address": `network <IP real da interface> 0.0.0.0`. É o IP .2/.3 de cada SVI, não o IP virtual do HSRP.

### Part 10a/b – 📗 GUESTS só Internet · VoIP sem Internet (nas duas MLS)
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
 permit udp any host 224.0.0.2 eq 1985
 permit ip any 172.20.0.0 0.0.15.255
 permit ip any 10.0.0.0 0.0.0.15
 deny ip any any
exit
interface Vlan60
 ip access-group GUEST-IN in
interface Vlan40
 ip access-group VOIP-IN in
end
```
> ⚠️ A linha `224.0.0.2 eq 1985` deixa passar os hellos do HSRP que a outra MLS envia na VLAN 40. Sem ela as duas MLS ficavam *active* ao mesmo tempo.

---

## 5. SW1-Zg e SW2-Zg

### Part 1 – SDM com IPv6 (📘 SRWE Part 2)
```
configure terminal
sdm prefer dual-ipv4-and-ipv6 default
end
reload
```

### Part 2 – 📘 base SRWE (Parts 5, 6c, 7c, 10)
Bloco comum (secção 2) com `hostname SW1-Zg` / `SW2-Zg` e `ntp server 172.20.7.97`. As **VLANs** são as mesmas das MLS (bloco `vlan 5` … `name BLACKHOLE`), mais `spanning-tree mode rapid-pvst`.

**SW1-Zg** (Fa0/1-5 SERVERS · Fa0/6-13 ADMINISTRATION + voz · Fa0/14-20 STAFF + voz)
```
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,40,50,60
no ip dhcp snooping information option
arp access-list STATIC-HOSTS
 permit ip host 172.20.7.40 mac host <MAC_DHCP_SRV>
 permit ip host 172.20.7.50 mac host <MAC_SRV1_VM>
 permit ip host 172.20.7.51 mac host <MAC_SRV1_PC>
exit
ip arp inspection vlan 10,20,30
ip arp inspection filter STATIC-HOSTS vlan 10
interface range GigabitEthernet0/1 - 2
 description Trunk to MLS1-Zg / MLS2-Zg
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 7
 switchport trunk allowed vlan except 99
 ip dhcp snooping trust
 ip arp inspection trust
 no shutdown
exit
interface range FastEthernet0/1 - 5
 description SERVERS (Fa0/1 DHCP-SRV, Fa0/2 Server 1)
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
interface FastEthernet0/1
 no ip dhcp snooping limit rate
 ip dhcp snooping trust
exit
interface range FastEthernet0/6 - 13
 description ADMINISTRATION + VOIP (Fa0/10 PCA + 1001)
 switchport mode access
 switchport access vlan 20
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
exit
interface range FastEthernet0/14 - 20
 description STAFF + VOIP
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
exit
interface range FastEthernet0/21 - 24
 description UNUSED
 switchport mode access
 switchport access vlan 99
 switchport nonegotiate
 shutdown
exit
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
> 📘 10c: só são *trusted* as portas que precisam: os uplinks para as MLS e a porta do DHCP-SRV (Fa0/1). As outras ficam com `limit rate 5`.
> 📘 10d: DAI nas VLANs 10, 20, 30. O DHCP-SRV e o Server 1 têm IP fixo e não aparecem na tabela do DHCP snooping. Sem a ARP ACL `STATIC-HOSTS`, o DAI cortava-os. **Preencham os MACs antes de ligar o DAI.**
> ⚠️ `no ip dhcp snooping information option`: sem isto o switch acrescenta a option 82 e o relay das MLS deita fora os pedidos.

**SW2-Zg** (Fa0/1-10 ADMINISTRATION + voz · Fa0/11-20 STAFF + voz · Fa0/21-22 APs · Fa0/23 WLC)
```
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,40,50,60
no ip dhcp snooping information option
ip arp inspection vlan 10,20,30
interface range GigabitEthernet0/1 - 2
 description Trunk to MLS1-Zg / MLS2-Zg
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 7
 switchport trunk allowed vlan except 99
 ip dhcp snooping trust
 ip arp inspection trust
 no shutdown
exit
interface range FastEthernet0/1 - 10
 description ADMINISTRATION + VOIP
 switchport mode access
 switchport access vlan 20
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
exit
interface range FastEthernet0/11 - 20
 description STAFF + VOIP (Fa0/20 PCB + 1002)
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
exit
interface range FastEthernet0/21 - 22
 description APs (Fa0/21 AP1-Zg)
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 5
 switchport trunk allowed vlan 5,50,60
 ip dhcp snooping limit rate 5
 no shutdown
exit
interface FastEthernet0/23
 description WLC1-Zg Port 1
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 6
 switchport trunk allowed vlan 5,6,50,60
 ip dhcp snooping limit rate 5
 no shutdown
exit
interface FastEthernet0/24
 description UNUSED
 switchport mode access
 switchport access vlan 99
 switchport nonegotiate
 shutdown
exit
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
> 📘 5b: as portas dos APs são trunk 5, 50, 60 com native 5, e a do WLC é trunk 5, 6, 50, 60 com native 6. São as exceções à native 7 (5c).
> 📘 10e/10f: `portfast` + `bpduguard` só nas portas de acesso; nos trunks não.

---

## 6. DHCP-SRV (router que faz de servidor)

### Part 2 – 📘 base SRWE (Part 8a: DHCPv4 e DHCPv6 de Zagreb)
Bloco comum (secção 2) com `hostname DHCP-SRV` e `ntp server 172.20.7.97`. Depois:
```
configure terminal
ipv6 unicast-routing
interface GigabitEthernet0/0
 description SERVERS - DHCP / CUCME / HTTP
 ip address 172.20.7.40 255.255.255.224
 ipv6 address 2001:A:0:6::40/64
 ipv6 address FE80::4 link-local
 ipv6 dhcp server automatic
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 172.20.7.33
ipv6 route ::/0 GigabitEthernet0/0 FE80::2
ip dhcp excluded-address 172.20.4.1 172.20.4.10
ip dhcp excluded-address 172.20.5.1 172.20.5.10
ip dhcp excluded-address 172.20.0.1 172.20.0.10
ip dhcp excluded-address 172.20.2.1 172.20.2.10
ip dhcp excluded-address 172.20.6.1 172.20.6.10
ip dhcp pool ADMINISTRATION
 network 172.20.4.0 255.255.255.0
 default-router 172.20.4.1
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
ip dhcp pool STAFF
 network 172.20.5.0 255.255.255.0
 default-router 172.20.5.1
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
ip dhcp pool VOICE
 network 172.20.0.0 255.255.254.0
 default-router 172.20.0.1
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
ip dhcp pool WIRELESS-ZG
 network 172.20.2.0 255.255.254.0
 default-router 172.20.2.1
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
ip dhcp pool GUESTS-ZG
 network 172.20.6.0 255.255.255.0
 default-router 172.20.6.1
 dns-server 8.8.8.8
 domain-name isepacademy.ccna.itn.com
exit
ipv6 dhcp pool ADMINISTRATION-V6
 address prefix 2001:A:0:2::/64
 link-address 2001:A:0:2::/64
 dns-server 2001:4860:4860::8888
ipv6 dhcp pool STAFF-V6
 address prefix 2001:A:0:3::/64
 link-address 2001:A:0:3::/64
 dns-server 2001:4860:4860::8888
ipv6 dhcp pool VOICE-V6
 address prefix 2001:A:0:0::/64
 link-address 2001:A:0:0::/64
 dns-server 2001:4860:4860::8888
ipv6 dhcp pool WIRELESS-ZG-V6
 address prefix 2001:A:0:1::/64
 link-address 2001:A:0:1::/64
 dns-server 2001:4860:4860::8888
ipv6 dhcp pool GUESTS-ZG-V6
 address prefix 2001:A:0:4::/64
 link-address 2001:A:0:4::/64
 dns-server 2001:4860:4860::8888
end
copy running-config startup-config
```
> ⚠️ O DHCP-SRV fica com a rota por defeito para o gateway da VLAN 10, mesmo depois da ENSA 5c. É um router a fazer de **servidor** e não entra no OSPF; sem esta rota deixava de responder às outras redes.
> ⚠️ Os 10 primeiros IPs de cada rede ficam reservados: .1 a .3 para o HSRP e .10 para as interfaces do WLC. DNS 8.8.8.8: o enunciado não dá nenhum.

### Part 6d – 📗 servidor HTTP/HTTPS
```
configure terminal
ip http server
ip http secure-server
ip http authentication local
end
```
> ⚠️ **6d vs 10d:** o SSH reencaminhado pelo port forwarding chega com o IP do PC da ISEP ACADEMY. A ACL de SSH (10d) recusa-o. Testem o SSH externo **antes** da Part 10, ou acrescentem só no DHCP-SRV `ip access-list standard SSH-ADMIN-STAFF` → `permit 172.16.201.0 0.0.0.255` (rede da ISEP vista no lab).

### Part 7 – 📗 CUCME de Zagreb (Annex 2)
```
copy http://172.16.208.100/Materiais/Files/CCNA4/CP7912080004SCCP080108A.sbin flash:
configure terminal
tftp-server flash:CP7912080004SCCP080108A.sbin
ip dhcp pool VOICE
 option 150 ip 172.20.7.40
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
 ip source-address 172.20.7.40 port 2000
 system message CROATIA - ZAGREB
 cnf-file location flash:
 load 7912 CP7912080004SCCP080108A.sbin
 create cnf-files
exit
ephone-dn 1
 number 1001
ephone-dn 2
 number 1002
ephone 1
 mac-address 0015.638A.CBDD
 type 7912
 button 1:1
ephone 2
 mac-address 0023.5EB8.6AB6
 type 7942
 button 1:2
exit
dial-peer voice 2000 voip
 description OUTGOING CALLS PULA
 destination-pattern 2...
 session target ipv4:172.20.11.65
exit
dial-peer voice 3000 voip
 description OUTGOING CALLS SPLIT
 destination-pattern 3...
 session target ipv4:172.20.13.65
end
```
> ⚠️ **Annex 2 vs lab:**
> - O template escreve `session-target`. No IOS do lab o comando é **`session target`** (com espaço).
> - No 2911 do lab o `max-ephones 64` dá erro: o máximo aceite foi **58** (`max-ephones ?`).
> - O telefone 1002 do lab é um **7942**, não um 7912. Os MACs são os lidos no lab com `show ephone`.
> - A `ip address trusted list` foi precisa no lab para aceitar chamadas vindas dos outros CUCME.
> ⚠️ "Option 150 = voice-gateway-address" no Annex: em Zagreb o CUCME é o DHCP-SRV (ENSA 7a), por isso a option 150 e o `ip source-address` são 172.20.7.40, e não o gateway da VLAN 40.
> ⚠️ `lease 7` e DNS 8.8.8.8: o Annex 2 deixa estes valores em aberto (`lease x`, `xxx.xxx.xxx.xxx`).

---

## 7. WLC1-Zg (📘 SRWE Part 12)

### 12a/12b – limpar e wizard
Consola, reiniciar e carregar **ESC** → opção **5 (Clear Configuration)**. Wizard:

| Pergunta | Valor |
|---|---|
| Terminate autoinstall | yes |
| System Name | WLC1-Zg |
| Administrative User Name / Password | cisco / Cisco12345 |
| Service interface | DHCP (Enter) |
| Management Interface IP Address / Netmask | 172.20.7.10 / 255.255.255.224 |
| Management Interface Default Router | 172.20.7.1 |
| Management Interface VLAN Identifier | 0 (untagged → native 6 na SW2-Zg Fa0/23) |
| Management Interface Port Num | 1 |
| Management Interface DHCP Server | 172.20.7.40 |
| Virtual Gateway IP | 1.1.1.1 |
| Mobility/RF Group Name | cisco |
| Network Name (SSID) | WIRELESS-ZG |
| DHCP Bridging / Allow Static IP / RADIUS | NO / YES / NO |
| Country Code | PT |
| 802.11b / a / g / Auto-RF | YES |
| NTP / system time / IPv6 | NO / NO / NO |

> 📘 A password do WLC é **Cisco12345**, como no SRWE 12b (não é `classclass`).

12c: GUI em `http://172.20.7.10` a partir do PCA ou PCB.

### 12i – interfaces wireless-Zg e guests-Zg
```
config interface create wireless-Zg 50
config interface address dynamic-interface wireless-Zg 172.20.2.10 255.255.254.0 172.20.2.1
config interface port wireless-Zg 1
config interface dhcp dynamic-interface wireless-Zg primary 172.20.7.40
config interface create guests-Zg 60
config interface address dynamic-interface guests-Zg 172.20.6.10 255.255.255.0 172.20.6.1
config interface port guests-Zg 1
config interface dhcp dynamic-interface guests-Zg primary 172.20.7.40
```

### 12j – WLANs (PSK `ciscocisco`, FlexConnect Local Switching)
```
config wlan disable 1
config wlan interface 1 wireless-Zg
config wlan security wpa akm 802.1x disable 1
config wlan security wpa akm psk set-key ascii ciscocisco 1
config wlan security wpa akm psk enable 1
config wlan flexconnect local-switching 1 enable
config wlan enable 1
config wlan create 2 GUESTS-ZG GUESTS-ZG
config wlan interface 2 guests-Zg
config wlan security wpa akm 802.1x disable 2
config wlan security wpa akm psk set-key ascii ciscocisco 2
config wlan security wpa akm psk enable 2
config wlan flexconnect local-switching 2 enable
config wlan enable 2
config wlan create 3 WIRELESS-Pl WIRELESS-Pl
config wlan create 4 GUESTS-Pl GUESTS-Pl
config wlan create 5 WIRELESS-ST WIRELESS-ST
config wlan create 6 GUESTS-St GUESTS-St
```
Para **cada** WLAN 3, 4, 5 e 6 (troca `N`; a interface fica `management`):
```
config wlan interface N management
config wlan security wpa akm 802.1x disable N
config wlan security wpa akm psk set-key ascii ciscocisco N
config wlan security wpa akm psk enable N
config wlan flexconnect local-switching N enable
config wlan enable N
```

### 12h/12k – AP Groups e WLANs associadas
```
config wlan apgroup add Zagreb-APs
config wlan apgroup add Pula-APs
config wlan apgroup add Split-APs
config wlan apgroup interface-mapping add Zagreb-APs 1 wireless-Zg
config wlan apgroup interface-mapping add Zagreb-APs 2 guests-Zg
config wlan apgroup interface-mapping add Pula-APs 3 management
config wlan apgroup interface-mapping add Pula-APs 4 management
config wlan apgroup interface-mapping add Split-APs 5 management
config wlan apgroup interface-mapping add Split-APs 6 management
save config
```

### 12l – APs: nome, FlexConnect, grupo, native 5 e VLAN mapping
Depois de os três APs estarem associados (`show ap summary` dá os nomes atuais):
```
config ap name AP1-Zg <NOME_ATUAL_AP_ZG>
config ap name AP1-Pl <NOME_ATUAL_AP_PL>
config ap name AP1-St <NOME_ATUAL_AP_ST>
config ap mode flexconnect AP1-Zg
config ap mode flexconnect AP1-Pl
config ap mode flexconnect AP1-St
config ap group-name Zagreb-APs AP1-Zg
config ap group-name Pula-APs AP1-Pl
config ap group-name Split-APs AP1-St
```
Quando voltarem a associar-se, depois do reboot:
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

### 📗 ENSA Parts 8, 9 e 10c/d no WLC
```
config time ntp server 1 172.20.7.97
config snmp version v2c enable
config snmp community delete public
config snmp community delete private
config snmp community create cisco
config snmp community accessmode ro cisco
config snmp community ipaddr 172.20.7.50 255.255.255.255 cisco
config snmp community mode enable cisco
config syslog 172.20.7.50
config logging syslog level informational
save config
```
> 📗 10c: no WLC, a restrição de SNMP faz-se na própria community (`ipaddr` = só o Server 1).
> 📗 10d: o acesso de gestão do WLC é pela GUI (SRWE 12c). Se o professor pedir a restrição de SSH também no WLC, faz-se com uma CPU ACL (*Security → Access Control Lists → CPU ACL*).

---

## 8. AP1-Zg (📘 SRWE 12d)
Consola; ligar o AP **com o botão MODE carregado 30 s**. Login `Cisco` / `Cisco`, enable `Cisco`:
```
capwap ap ip address 172.20.7.70 255.255.255.224
capwap ap ip default-gateway 172.20.7.65
capwap ap controller ip address 172.20.7.10
```
12e: na GUI do WLC, separador **Wireless**, o AP tem de aparecer associado.

---

## 9. Server 1 – LibreNMS (📗 ENSA Part 9c)
1. PC na SW1-Zg Fa0/2 (VLAN 10): 172.20.7.51/27, gateway 172.20.7.33.
2. VirtualBox com a imagem do LibreNMS (https://docs.librenms.org/Installation/Images/), placa em **bridge**, IP **172.20.7.50/27**, gateway 172.20.7.33, DNS 8.8.8.8.
3. *Devices → Add Device*: cada IP da tabela `ip host` (secção 2) e o WLC 172.20.7.10, SNMP v2c, community `cisco`.
4. Syslog: https://docs.librenms.org/Extensions/Syslog/ (os equipamentos já enviam para 172.20.7.50).

> ⚠️ "Logging server – IP address configured in Server 1": o LibreNMS corre numa VM. O IP usado como servidor (SNMP e Syslog) é o da **VM**, 172.20.7.50.

---

## 10. 📗 ENSA Part 11 – backup com Ansible (WSL, extra)
O PC tem de estar em ADMINISTRATION ou STAFF (ACL 10d).
```bash
sudo apt update && sudo apt install -y ansible python3-paramiko
ansible-galaxy collection install cisco.ios
mkdir -p ~/ensa-backup && cd ~/ensa-backup
```
`inventory.ini`
```ini
[cisco]
RT1-Zg ansible_host=172.20.7.97
MLS1-Zg ansible_host=172.20.7.2
MLS2-Zg ansible_host=172.20.7.3
SW1-Zg ansible_host=172.20.7.11
SW2-Zg ansible_host=172.20.7.12
DHCP-SRV ansible_host=172.20.7.40
RT1-Pl ansible_host=10.0.0.2
SW1-Pl ansible_host=172.20.11.138
RT1-St ansible_host=10.0.0.6
SW1-St ansible_host=172.20.13.234

[cisco:vars]
ansible_connection=ansible.netcommon.network_cli
ansible_network_os=cisco.ios.ios
ansible_user=cisco
ansible_password=classclass
ansible_become=yes
ansible_become_method=enable
ansible_become_password=classclass
```
`backup.yml`
```yaml
- name: Backup das configuracoes
  hosts: cisco
  gather_facts: no
  tasks:
    - name: Guardar running-config
      cisco.ios.ios_config:
        backup: yes
        backup_options:
          dir_path: ./backups
          filename: "{{ inventory_hostname }}.cfg"
```
```bash
ansible-playbook -i inventory.ini backup.yml
```

---

## 11. Testes (SRWE Part 13 + ENSA)

| Teste | Comando | Esperado |
|---|---|---|
| EtherChannel | `show etherchannel summary` | Po1 (SU), protocolo `-` |
| STP / HSRP | `show spanning-tree root` · `show standby brief` | MLS1: 5/6/10/20/30 · MLS2: 40/50/60 |
| DHCP | PCA/PCB `ipconfig /all` | IPv4 + IPv6 da rede certa |
| Túneis | `show crypto isakmp sa` · `ping 10.0.0.2` · `ping 10.0.0.6` | QM_IDLE · OK |
| OSPF | `show ip ospf neighbor` (RT1-Zg) | MLS1, MLS2, Tunnel0, Tunnel1 em FULL |
| Internet | PCA `ping 8.8.8.8` | OK |
| Port forwarding | PC da ISEP `http://<PUB_ZG>` | página do DHCP-SRV |
| Telefones | `show ephone registered` · ligar 1001 → 2001 / 3001 | registados · toca |
| NTP / SNMP / Syslog | `show ntp associations` · LibreNMS | sincronizado · equipamentos *up* |
| ACLs | portátil GUESTS-ZG → 172.20.7.50 / → 8.8.8.8 | falha / OK |
| SSH | PCA → `ssh -l cisco 172.20.7.11` · portátil WIRELESS → idem | OK / recusado |

---

## 12. (Opcional, **não pedido** pelo ENSA) IPv6 entre cidades
Só se o professor pedir conectividade IPv6 entre cidades depois de a ENSA 5c tirar as estáticas. Em RT1-Zg, MLS1, MLS2 (e o mesmo nos routers de Pula e Split):
```
configure terminal
ipv6 router ospf 100
 router-id <1.1.1.1 / 4.4.4.4 / 5.5.5.5>
exit
interface <cada interface com IPv6>
 ipv6 ospf 100 area 0
end
```
