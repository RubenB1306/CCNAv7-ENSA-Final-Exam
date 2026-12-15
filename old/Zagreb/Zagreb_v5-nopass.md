# Zagreb – HQ · Passo a passo por máquina

Ficheiro **completo** para Zagreb: tem tudo o que é preciso para configurar as máquinas desta cidade, incluindo os comandos comuns (fuso, NTP, SNMP, Syslog, SSH).
As presunções (**P#**) e as inconsistências do enunciado (**E#**) estão explicadas no [`Decisoes_e_Presuncoes_v5.md`](../Decisoes_e_Presuncoes_v5.md).

**Máquinas:** RT1-Zg · MLS1-Zg · MLS2-Zg · SW1-Zg · SW2-Zg · DHCP-Server (CUCME) · WLC1-Zg · AP1-Zg · Server 1 (LibreNMS) · PC ADMIN (Ansible)

> **Legenda:** 🔎 **PRESUMIDO** (confirma) · ⚠️ **ENUNCIADO** (inconsistência e o que foi feito) · ✅ **BOA PRÁTICA**
> 🔎 **(P16)** Nas MLS as interfaces podem ser `FastEthernet0/X`; no 4221 são `Gig0/0/X`. Ajusta pelo `show ip interface brief`.
> ✅ **(P23) Confirmado no lab:** as MLS (C3750E) têm licença **ipservices** (`show version`), por isso fazem routing completo: `ip routing`, SVIs com HSRP e OSPF 100.
> 🔎 **(P22)** As MLS do lab são **C3750E-24PD** (IOS 15.2(4)E10): as portas chamam-se **GigabitEthernet1/0/1–24** (mais TenGigabitEthernet1/0/1–2). A Gi0/X do desenho corresponde à **Gi1/0/X**. Se o switch estiver num *stack* e não for o membro 1, o número muda (ex.: Gi2/0/X). Antes da Part 5 vê a licença com `show version` (ipbase / ipservices): se `router ospf 100` der erro, falta a licença **ipservices** (pergunta ao professor).

---

## 0. Topologia de Zagreb

```
                    ISEP ACADEMY
                         │ Gig0/2 (DHCP)
                      RT1-Zg ──── Tunnel0 → Pula (10.0.0.1/30)
                   Gig0/0│ │Gig0/1  └─ Tunnel1 → Split (10.0.0.5/30)
                 Gi1/0/1 │ │ Gi1/0/1
               MLS1-Zg ══Po1 (Gi1/0/2-3)══ MLS2-Zg
           Gi1/0/5│  Gi1/0/4╲   ╱Gi1/0/4  │Gi1/0/5
                  │           ╳             │
           Gig0/2 │   Gig0/1 ╱   ╲ Gig0/1   │ Gig0/2
                SW1-Zg                    SW2-Zg
   Fa0/1 DHCP-Server (VLAN 10)        Fa0/20 PCB + tel. 1002 (V30 + V40)
   Fa0/2 Server 1    (VLAN 10)        Fa0/21 AP1-Zg (VLAN 5)
   Fa0/10 PCA + tel. 1001 (V20 + V40) Fa0/23 WLC1-Zg (trunk)
```

VLANs: 5 AP · 10 SERVERS · 20 ADMIN · 30 STAFF · 40 VOIP · 50 WIRELESS · 60 GUEST (+ gestão, se existir no SRWE)

> 🔎 **(P2)** Portas lidas do desenho (resolução baixa). Confirma com `show cdp neighbors` e `show mac address-table`.

---

## 1. Endereçamento de Zagreb (plano v5 – já está nos comandos)

**Redes (bloco 10.1.0.0/16 · sumário `10.1.0.0 0.0.255.255`)**

| Rede | VLAN | Rede / máscara | Wildcard | Gateway (HSRP) | MLS1 | MLS2 |
|---|---|---|---|---|---|---|
| AP | 5 | 10.1.5.0 /24 | 0.0.0.255 | 10.1.5.1 | 10.1.5.2 | 10.1.5.3 |
| SERVERS | 10 | 10.1.10.0 /24 | 0.0.0.255 | 10.1.10.1 | 10.1.10.2 | 10.1.10.3 |
| ADMIN | 20 | 10.1.20.0 /24 | 0.0.0.255 | 10.1.20.1 | 10.1.20.2 | 10.1.20.3 |
| STAFF | 30 | 10.1.30.0 /24 | 0.0.0.255 | 10.1.30.1 | 10.1.30.2 | 10.1.30.3 |
| VOIP | 40 | 10.1.40.0 /24 | 0.0.0.255 | 10.1.40.1 | 10.1.40.2 | 10.1.40.3 |
| WIRELESS | 50 | 10.1.50.0 /24 | 0.0.0.255 | 10.1.50.1 | 10.1.50.2 | 10.1.50.3 |
| GUEST | 60 | 10.1.60.0 /24 | 0.0.0.255 | 10.1.60.1 | 10.1.60.2 | 10.1.60.3 |
| MGMT (native) | 99 | 10.1.99.0 /24 | 0.0.0.255 | 10.1.99.1 | 10.1.99.2 | 10.1.99.3 |

**Interfaces e equipamentos**

| Equipamento | Interface | IP / máscara | Gateway / ligação |
|---|---|---|---|
| RT1-Zg | Gig0/0 | 10.1.255.1 /30 | → MLS1-Zg Gi1/0/1 (10.1.255.2) |
| RT1-Zg | Gig0/1 | 10.1.255.5 /30 | → MLS2-Zg Gi1/0/1 (10.1.255.6) |
| RT1-Zg | Gig0/2 | DHCP (ISEP) | Internet Connection |
| RT1-Zg | Tunnel0 / Tunnel1 | 10.0.0.1 /30 · 10.0.0.5 /30 | → Pula 10.0.0.2 · → Split 10.0.0.6 |
| DHCP-Server (CUCME) | Gig0/0 | 10.1.10.10 /24 | gw 10.1.10.1 |
| Server 1 (LibreNMS, VM) | – | 10.1.10.20 /24 | gw 10.1.10.1 |
| WLC1-Zg | management (VLAN 10) | 10.1.10.30 /24 | gw 10.1.10.1 · dinâmicas 10.1.50.4 / 10.1.60.4 |
| SW1-Zg | Vlan99 | 10.1.99.11 /24 | gw 10.1.99.1 |
| SW2-Zg | Vlan99 | 10.1.99.12 /24 | gw 10.1.99.1 |
| PCA / PCB / telefones / APs / portáteis | – | DHCP | V20 / V30 / V40 / V5 / V50-60 |

**Outros valores usados**

| O quê | Valor |
|---|---|
| Sumários Pula / Split (NAT, ACLs) | `10.2.0.0 0.0.255.255` · `10.3.0.0 0.0.255.255` |
| STAFF Pula / Split (ACL de SSH) | `10.2.30.0 0.0.0.255` · `10.3.30.0 0.0.0.255` |
| Dial-peers | 2... → 10.2.40.1 (Pula) · 3... → 10.3.40.1 (Split) |
| Router-IDs OSPF | RT1-Zg 1.1.1.1 · MLS1 4.4.4.4 · MLS2 5.5.5.5 |
| Extensões | 1001 (PCA) · 1002 (PCB) |
| DNS | 8.8.8.8 |
| Passwords | `cisco` / `classclass` · enable `classclass` · Wi-Fi `cisco12345` / `guest12345` |

**No dia – anota aqui e substitui nos comandos (Ctrl+H)**

| Placeholder | Onde ver | Valor no dia |
|---|---|---|
| `<PUB_ZG>` | RT1-Zg: `show ip interface brief` | ________ |
| `<GW_ISP_ZG>` | RT1-Zg: `show dhcp lease` | ________ |
| `<PUB_PL>` | pedir a Pula | ________ |
| `<PUB_ST>` | pedir a Split | ________ |
| `<NTP_EXTERNO>` | professor (ou `pt.pool.ntp.org`) | ________ |
| `<MAC_TEL_1001>` / `<MAC_TEL_1002>` | DHCP-Server: `show ephone` | ________ / ________ |
| `<ISEP_NET> <ISEP_WC>` | rede da Gig0/2 do RT1-Zg (só se usares a linha opcional do E5) | ________ |

> ⚠️ **ENUNCIADO** Os IPs públicos vêm por DHCP. Se mudarem, os túneis caem e tens de atualizar `tunnel destination`, `crypto isakmp key … address`, `set peer` e as ACLs VPN.

---

## 2. Ordem geral (as 3 cidades em paralelo)

| Fase | O quê | Depende de |
|---|---|---|
| A | Passos 1–3 de cada máquina (limpar, colar SRWE, Gig0/2 DHCP) | – |
| B | **Trocar entre cidades** `<PUB_ZG>`, `<PUB_PL>`, `<PUB_ST>` | Fase A nos 3 RT1 |
| C | Túneis IPsec (RT1) | Fase B, e os 3 RT1 configurados |
| D | OSPF; só depois de FULL, remover as estáticas | Fase C |
| E | NAT → telefonia → NTP → SNMP/Syslog | Fase D |
| F | ACLs (Part 10) **por último** → Ansible → guardar | Tudo testado |

---

## 3. RT1-Zg – passo a passo

### Passo 1 – Limpar (Part 1)
```
enable
erase startup-config
reload
! responder "no" a "save?"
```

### Passo 2 – Configuração base (Part 2 – plano v5)
> Se tiveres a config do SRWE, cola-a em vez deste bloco (e usa os ficheiros v2).
```
enable
configure terminal
hostname RT1-Zg
no ip domain-lookup
ip domain-name croatia.local
! (v5-nopass) enable secret, service password-encryption e login na consola: FAZER NO FINAL (secção "⏰ NO FINAL", no fim deste ficheiro)
username cisco privilege 15 secret classclass
banner motd #Acesso restrito a pessoal autorizado#
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
line console 0
 logging synchronous
 exec-timeout 0 0
line vty 0 15
 transport input ssh
 login local
exit
!
interface GigabitEthernet0/0
 description Link to MLS1-Zg Gi1/0/1
 ip address 10.1.255.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 description Link to MLS2-Zg Gi1/0/1
 ip address 10.1.255.5 255.255.255.252
 no shutdown
end
copy running-config startup-config
show ip interface brief
```
> A Gig0/2 fica para o passo 3. ✅ Nesta base **não há rotas estáticas**, por isso no passo 5 não há nada a remover; só se acrescenta a rota por defeito para o ISP.

### Passo 3 – Gig0/2 por DHCP (Part 3)
```
configure terminal
interface GigabitEthernet0/2
 description Internet Connection
 no ip address
 ip address dhcp
 no shutdown
end
show ip interface brief
show dhcp lease
```
Anotar `<PUB_ZG>` e `<GW_ISP_ZG>` e enviá-los a Pula e Split.
> ✅ O `no ip address` remove a rede antiga entre locais, que agora vai para os túneis. Se não fosse removida, o IOS dava erro de *overlap* no passo 4.

### Passo 4 – Túneis GRE sobre IPsec (Part 4)
Pré-requisito: ter `<PUB_PL>` e `<PUB_ST>`.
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
interface GigabitEthernet0/2
 crypto map CROATIA
end
```
**Verificar** (com Pula e Split também configurados): `ping 10.0.0.2`, `ping 10.0.0.6`, `show crypto isakmp sa` (QM_IDLE), `show crypto ipsec sa` (encaps/decaps a subir).
> ⚠️ **E1** O Annex 1 usa `esp-3des`, mas a Parte 4 pede AES 128, por isso fica `esp-aes 128`. · ⚠️ **E2** DH group 5 mantido, porque é o pedido.
> ✅ `ip mtu 1400` + `adjust-mss` evitam fragmentação. 🔎 Escreve as chaves com `$` exatamente iguais nos dois lados.

### Passo 5 – OSPF e rota por defeito (Part 5)
```
configure terminal
ip route 0.0.0.0 0.0.0.0 <GW_ISP_ZG>
router ospf 100
 router-id 1.1.1.1
 network 10.0.0.1 0.0.0.0 area 0
 network 10.0.0.5 0.0.0.0 area 0
 network 10.1.255.1 0.0.0.0 area 0
 network 10.1.255.5 0.0.0.0 area 0
 default-information originate
end
show ip ospf neighbor
```
**Só quando os 4 vizinhos (MLS1, MLS2, 4Fun-Pl, Grila-ST) estiverem FULL** (com a base v5 não há estáticas, por isso salta este bloco):
```
configure terminal
do show running-config | include ip route
! no ip route <REDE> <MASK> <NEXT-HOP>   <- todas as do SRWE, MENOS a 0.0.0.0 para <GW_ISP_ZG>
end
```
> ⚠️ **E13** Se as estáticas forem removidas antes do OSPF, perde-se a conectividade. · ⚠️ **E14** Alternativa: `ip route 0.0.0.0 0.0.0.0 dhcp`.
> ✅ A Gig0/2 **não** entra no OSPF (evita *recursive routing* nos túneis).

### Passo 6 – NAT/PAT e port forwarding (Part 6)
```
configure terminal
ip access-list standard NAT-INSIDE
 permit 10.1.0.0 0.0.255.255
 permit 10.2.0.0 0.0.255.255
 permit 10.3.0.0 0.0.255.255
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
ip nat inside source static tcp 10.1.10.10 80  interface GigabitEthernet0/2 80
ip nat inside source static tcp 10.1.10.10 443 interface GigabitEthernet0/2 443
ip nat inside source static tcp 10.1.10.10 22  interface GigabitEthernet0/2 22
end
```
**Verificar:** `ping 8.8.8.8` a partir do PCA; `show ip nat translations`. O teste HTTP/HTTPS/SSH de fora fica para o passo 6 do DHCP-Server.
> ⚠️ **E4** "Dynamic NAT" com um único IP DHCP só funciona como **PAT**. · ⚠️ **E6** O SSH para `<PUB_ZG>` passa a ir para o DHCP-Server (é o que o enunciado pede).

### Passo 7 – NTP (servidor da rede) (Part 8)
```
configure terminal
ntp server <NTP_EXTERNO> prefer
ntp update-calendar
! se o NTP externo não for acessível:  ntp master 3
end
show ntp associations
```
> 🔎 Se `<NTP_EXTERNO>` for um nome: `ip domain lookup` + `ip name-server 8.8.8.8`.

### Passo 8 – Comandos comuns (fuso, SNMP, Syslog, SSH) (Parts 7/9/10c/10d)
```
configure terminal
clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00
service timestamps log datetime msec localtime show-timezone
service timestamps debug datetime msec localtime show-timezone
!
ip access-list standard SNMP-SRV1
 permit host 10.1.10.20
 deny any log
exit
snmp-server community cisco RO SNMP-SRV1
snmp-server location Zagreb-HQ
snmp-server contact admin@croatia.local
snmp-server enable traps
snmp-server host 10.1.10.20 version 2c cisco
logging host 10.1.10.20
logging trap informational
logging on
!
ip access-list standard SSH-ADMIN-STAFF
 remark ADMIN Zagreb
 10 permit 10.1.20.0 0.0.0.255
 remark STAFF Zagreb / Pula / Split
 20 permit 10.1.30.0 0.0.0.255
 30 permit 10.2.30.0 0.0.0.255
 40 permit 10.3.30.0 0.0.0.255
 100 deny any log
exit
line vty 0 15
 transport input ssh
 login local
 access-class SSH-ADMIN-STAFF in
end
```
> ⚠️ **E10** Fuso WET (template). A Croácia usa CET, mas foi usado o valor do enunciado. · 🔎 **P13** STAFF dos 3 locais incluído na ACL.
> 🔎 Aplica a `access-class` só **depois** de testar o port forwarding (passo 6 do DHCP-Server) e com um PC ADMIN/STAFF à mão.

### Passo 9 – Verificação final e guardar
```
show crypto isakmp sa
show crypto ipsec sa
show ip ospf neighbor
show ip route
show ip nat translations
show ntp status
show access-lists
copy running-config startup-config
```

---

## 4. MLS1-Zg – passo a passo

### Passo 1 – Limpar (Part 1)
```
enable
erase startup-config
delete flash:vlan.dat
reload
show sdm prefer
```
> ✅ O template SDM tem de suportar routing. Na **C3750E** (15.2(4)E10) o template `desktop default` já suporta routing; se o `show sdm prefer` mostrar 0 unicast routes: `sdm prefer routing` + `reload`.

### Passo 2 – Configuração base (Part 2 – plano v5)
> Se tiveres a config do SRWE, cola-a em vez destes blocos (e usa os ficheiros v2).

**2a – Base comum, VLANs e STP**
```
enable
configure terminal
hostname MLS1-Zg
no ip domain-lookup
ip domain-name croatia.local
! (v5-nopass) enable secret, service password-encryption e login na consola: FAZER NO FINAL (secção "⏰ NO FINAL", no fim deste ficheiro)
username cisco privilege 15 secret classclass
banner motd #Acesso restrito a pessoal autorizado#
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
line console 0
 logging synchronous
 exec-timeout 0 0
line vty 0 15
 transport input ssh
 login local
exit
!
ip routing
spanning-tree mode rapid-pvst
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
vlan 999
 name BLACKHOLE
exit
spanning-tree vlan 5,10,20,30,40,50,60,99 root primary
```

**2b – Ligação L3 ao RT1-Zg, EtherChannel e trunks**
```
interface GigabitEthernet1/0/1
 description Link to RT1-Zg Gig0/0
 no switchport
 ip address 10.1.255.2 255.255.255.252
 no shutdown
!
interface range GigabitEthernet1/0/2 - 3
 description EtherChannel Po1 to MLS2-Zg
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 channel-group 1 mode active
 no shutdown
interface Port-channel1
 description EtherChannel to MLS2-Zg
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
!
interface GigabitEthernet1/0/5
 description Trunk to SW1-Zg Gig0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 no shutdown
interface GigabitEthernet1/0/4
 description Trunk to SW2-Zg Gig0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 no shutdown
```
> 🔎 `switchport trunk encapsulation dot1q` só existe nos 3560/3750. Nas **C3750E** do lab é **obrigatório** (sem ele o trunk não sobe).
> ✅ Native VLAN 99 (não a 1) e `allowed vlan` explícito: boa prática de segurança nos trunks. LACP (`mode active`) é o standard IEEE.

**2c – SVIs com HSRP e DHCP relay**
```
interface Vlan5
 description AP
 ip address 10.1.5.2 255.255.255.0
 standby version 2
 standby 5 ip 10.1.5.1
 standby 5 priority 110
 standby 5 preempt
 ip helper-address 10.1.10.10
 no shutdown
interface Vlan10
 description SERVERS
 ip address 10.1.10.2 255.255.255.0
 standby version 2
 standby 10 ip 10.1.10.1
 standby 10 priority 110
 standby 10 preempt
 no shutdown
interface Vlan20
 description ADMIN
 ip address 10.1.20.2 255.255.255.0
 standby version 2
 standby 20 ip 10.1.20.1
 standby 20 priority 110
 standby 20 preempt
 ip helper-address 10.1.10.10
 no shutdown
interface Vlan30
 description STAFF
 ip address 10.1.30.2 255.255.255.0
 standby version 2
 standby 30 ip 10.1.30.1
 standby 30 priority 110
 standby 30 preempt
 ip helper-address 10.1.10.10
 no shutdown
interface Vlan40
 description VOIP
 ip address 10.1.40.2 255.255.255.0
 standby version 2
 standby 40 ip 10.1.40.1
 standby 40 priority 110
 standby 40 preempt
 ip helper-address 10.1.10.10
 no shutdown
interface Vlan50
 description WIRELESS
 ip address 10.1.50.2 255.255.255.0
 standby version 2
 standby 50 ip 10.1.50.1
 standby 50 priority 110
 standby 50 preempt
 ip helper-address 10.1.10.10
 no shutdown
interface Vlan60
 description GUEST
 ip address 10.1.60.2 255.255.255.0
 standby version 2
 standby 60 ip 10.1.60.1
 standby 60 priority 110
 standby 60 preempt
 ip helper-address 10.1.10.10
 no shutdown
interface Vlan99
 description MGMT
 ip address 10.1.99.2 255.255.255.0
 standby version 2
 standby 99 ip 10.1.99.1
 standby 99 priority 110
 standby 99 preempt
 no shutdown
end
copy running-config startup-config
```
> ✅ MLS1 é **root STP** e **HSRP Active** (priority 110) em todas as VLANs, e a MLS2 é a reserva. Assim o caminho de camada 2 e o gateway coincidem.
> 🔎 As portas que sobram na MLS (`interface range GigabitEthernet1/0/6 - 24` e `TenGigabitEthernet1/0/1 - 2`) ficam `shutdown` + `switchport access vlan 999`. Ajusta o intervalo ao modelo.

**Verificar:** `show vlan brief`, `show etherchannel summary` (Po1 com flag **SU**), `show interfaces trunk`, `show standby brief` (só fica Active/Standby depois de a MLS2 estar configurada), `show ip interface brief`.

### Passo 3 – Confirmar o DHCP relay da VLAN 40 (Part 7)
```
show running-config interface Vlan40
! tem de ter: ip helper-address 10.1.10.10   (se não tiver:)
configure terminal
interface Vlan40
 ip helper-address 10.1.10.10
end
```
> 🔎 **P7** A VLAN 40 de Zagreb já vem do SRWE.

### Passo 4 – OSPF (Part 5)
```
configure terminal
ip routing
router ospf 100
 router-id 4.4.4.4
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 network 10.1.255.2 0.0.0.0 area 0
 network 10.1.5.2 0.0.0.0 area 0
 network 10.1.10.2 0.0.0.0 area 0
 network 10.1.20.2 0.0.0.0 area 0
 network 10.1.30.2 0.0.0.0 area 0
 network 10.1.40.2 0.0.0.0 area 0
 network 10.1.50.2 0.0.0.0 area 0
 network 10.1.60.2 0.0.0.0 area 0
 ! se existir VLAN de gestão:
 network 10.1.99.2 0.0.0.0 area 0
end
show ip ospf neighbor
```
**Só depois de FULL com o RT1-Zg** (com a base v5 não há estáticas, por isso salta este bloco):
```
configure terminal
do show running-config | include ip route
! no ip route 0.0.0.0 0.0.0.0 10.1.255.1
end
show ip route
```
> 🔎 **P4** Gi1/0/1 é uma porta L3 (`no switchport`). · ✅ Usam-se os IPs **reais** das SVIs, não o IP virtual HSRP.

### Passo 5 – Comandos comuns (NTP → `10.1.255.1`)
```
configure terminal
clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00
service timestamps log datetime msec localtime show-timezone
service timestamps debug datetime msec localtime show-timezone
ntp server 10.1.255.1
!
ip access-list standard SNMP-SRV1
 permit host 10.1.10.20
 deny any log
exit
snmp-server community cisco RO SNMP-SRV1
snmp-server location Zagreb-HQ
snmp-server contact admin@croatia.local
snmp-server enable traps
snmp-server host 10.1.10.20 version 2c cisco
logging host 10.1.10.20
logging trap informational
logging on
!
ip access-list standard SSH-ADMIN-STAFF
 10 permit 10.1.20.0 0.0.0.255
 20 permit 10.1.30.0 0.0.0.255
 30 permit 10.2.30.0 0.0.0.255
 40 permit 10.3.30.0 0.0.0.255
 100 deny any log
exit
line vty 0 15
 transport input ssh
 login local
 access-class SSH-ADMIN-STAFF in
end
```

### Passo 5b – DTP desligado nos trunks (SRWE Part 5d)
```
configure terminal
interface range GigabitEthernet1/0/2 - 5
 switchport nonegotiate
interface Port-channel1
 switchport nonegotiate
end
copy running-config startup-config
```
> As MLS não têm portas de acesso, por isso não levam port security, DHCP snooping nem DAI (isso fica nos SW de acesso). Na **MLS2-Zg** é o mesmo bloco.

### Passo 6 – ACLs GUEST e VoIP (Part 10a/b)
```
configure terminal
ip access-list extended GUEST-IN
 remark DHCP e DNS
 permit udp any any eq bootps
 permit udp any any eq domain
 remark Bloquear redes internas
 deny ip any 10.1.0.0 0.0.255.255
 deny ip any 10.2.0.0 0.0.255.255
 deny ip any 10.3.0.0 0.0.255.255
 deny ip any 10.0.0.0 0.0.0.15
 remark Resto = Internet
 permit ip any any
exit
ip access-list extended VOIP-IN
 remark DHCP
 permit udp any any eq bootps
 remark HSRP entre MLS1 e MLS2 (v1 e v2)
 permit udp any host 224.0.0.2 eq 1985
 permit udp any host 224.0.0.102 eq 1985
 remark So redes internas
 permit ip any 10.1.0.0 0.0.255.255
 permit ip any 10.2.0.0 0.0.255.255
 permit ip any 10.3.0.0 0.0.255.255
 permit ip any 10.0.0.0 0.0.0.15
 deny ip any any log
exit
interface Vlan60
 ip access-group GUEST-IN in
interface Vlan40
 ip access-group VOIP-IN in
end
show standby brief
```
> ⚠️ **E16** Sem as linhas HSRP, a `VOIP-IN` bloqueava as mensagens HSRP da outra MLS e ficavam **as duas Active** na VLAN 40. No `show standby brief`, a VLAN 40 tem de mostrar uma Active e uma Standby.

### Passo 7 – Verificação final e guardar
```
show ip ospf neighbor
show ip route
show standby brief
show ntp associations
show access-lists
copy running-config startup-config
```

---

## 5. MLS2-Zg – passo a passo

Igual à MLS1-Zg, com estas diferenças:

### Passo 1 – Limpar
Igual ao da MLS1.

### Passo 2 – Configuração base (Part 2 – plano v5)
Usa os blocos **2a, 2b e 2c da MLS1**, com estas trocas:

| Onde | MLS1-Zg | MLS2-Zg |
|---|---|---|
| `hostname` | MLS1-Zg | **MLS2-Zg** |
| STP | `root primary` | **`root secondary`** |
| Gi1/0/1 (link ao RT1) | `description Link to RT1-Zg Gig0/0` · `10.1.255.2` | **`description Link to RT1-Zg Gig0/1` · `ip address 10.1.255.6 255.255.255.252`** |
| Gi1/0/2-3 / Po1 | to MLS2-Zg | **to MLS1-Zg** |
| Gi1/0/4 | Trunk to SW2-Zg Gig0/1 | **Trunk to SW1-Zg Gig0/1** |
| Gi1/0/5 | Trunk to SW1-Zg Gig0/2 | **Trunk to SW2-Zg Gig0/2** |
| IP de cada SVI | 10.1.**x**.2 | **10.1.x.3** |
| `standby x priority` | 110 | **100** (mantém `standby x preempt`) |

Bloco **completo** da MLS2-Zg (já com as trocas da tabela). Cola de `enable` até ao fim:
```
enable
configure terminal
hostname MLS2-Zg
no ip domain-lookup
ip domain-name croatia.local
username cisco privilege 15 secret classclass
banner motd #Acesso restrito a pessoal autorizado#
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
line console 0
 logging synchronous
 exec-timeout 0 0
line vty 0 15
 transport input ssh
 login local
exit
!
ip routing
spanning-tree mode rapid-pvst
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
vlan 999
 name BLACKHOLE
exit
spanning-tree vlan 5,10,20,30,40,50,60,99 root secondary
interface GigabitEthernet1/0/1
 description Link to RT1-Zg Gig0/1
 no switchport
 ip address 10.1.255.6 255.255.255.252
 no shutdown
!
interface range GigabitEthernet1/0/2 - 3
 description EtherChannel Po1 to MLS1-Zg
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 channel-group 1 mode active
 no shutdown
interface Port-channel1
 description EtherChannel to MLS1-Zg
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
!
interface GigabitEthernet1/0/5
 description Trunk to SW2-Zg Gig0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 no shutdown
interface GigabitEthernet1/0/4
 description Trunk to SW1-Zg Gig0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 no shutdown
interface Vlan5
 description AP
 ip address 10.1.5.3 255.255.255.0
 standby version 2
 standby 5 ip 10.1.5.1
 standby 5 priority 100
 standby 5 preempt
 ip helper-address 10.1.10.10
 no shutdown
interface Vlan10
 description SERVERS
 ip address 10.1.10.3 255.255.255.0
 standby version 2
 standby 10 ip 10.1.10.1
 standby 10 priority 100
 standby 10 preempt
 no shutdown
interface Vlan20
 description ADMIN
 ip address 10.1.20.3 255.255.255.0
 standby version 2
 standby 20 ip 10.1.20.1
 standby 20 priority 100
 standby 20 preempt
 ip helper-address 10.1.10.10
 no shutdown
interface Vlan30
 description STAFF
 ip address 10.1.30.3 255.255.255.0
 standby version 2
 standby 30 ip 10.1.30.1
 standby 30 priority 100
 standby 30 preempt
 ip helper-address 10.1.10.10
 no shutdown
interface Vlan40
 description VOIP
 ip address 10.1.40.3 255.255.255.0
 standby version 2
 standby 40 ip 10.1.40.1
 standby 40 priority 100
 standby 40 preempt
 ip helper-address 10.1.10.10
 no shutdown
interface Vlan50
 description WIRELESS
 ip address 10.1.50.3 255.255.255.0
 standby version 2
 standby 50 ip 10.1.50.1
 standby 50 priority 100
 standby 50 preempt
 ip helper-address 10.1.10.10
 no shutdown
interface Vlan60
 description GUEST
 ip address 10.1.60.3 255.255.255.0
 standby version 2
 standby 60 ip 10.1.60.1
 standby 60 priority 100
 standby 60 preempt
 ip helper-address 10.1.10.10
 no shutdown
interface Vlan99
 description MGMT
 ip address 10.1.99.3 255.255.255.0
 standby version 2
 standby 99 ip 10.1.99.1
 standby 99 priority 100
 standby 99 preempt
 no shutdown
end
copy running-config startup-config
```

Exemplo de uma SVI na MLS2:
```
interface Vlan20
 description ADMIN
 ip address 10.1.20.3 255.255.255.0
 standby version 2
 standby 20 ip 10.1.20.1
 standby 20 priority 100
 standby 20 preempt
 ip helper-address 10.1.10.10
 no shutdown
```
**Verificar:** `show standby brief`. A MLS1 tem de estar **Active** e a MLS2 **Standby** em todas as VLANs.

### Passo 3 – Confirmar o helper da VLAN 40
Igual ao da MLS1.

### Passo 4 – OSPF (Part 5)
```
configure terminal
ip routing
router ospf 100
 router-id 5.5.5.5
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 network 10.1.255.6 0.0.0.0 area 0
 network 10.1.5.3 0.0.0.0 area 0
 network 10.1.10.3 0.0.0.0 area 0
 network 10.1.20.3 0.0.0.0 area 0
 network 10.1.30.3 0.0.0.0 area 0
 network 10.1.40.3 0.0.0.0 area 0
 network 10.1.50.3 0.0.0.0 area 0
 network 10.1.60.3 0.0.0.0 area 0
 ! se existir VLAN de gestão:
 network 10.1.99.3 0.0.0.0 area 0
end
show ip ospf neighbor
```
**Só depois de FULL com o RT1-Zg** (com a base v5 não há estáticas, por isso salta este bloco):
```
configure terminal
do show running-config | include ip route
! no ip route 0.0.0.0 0.0.0.0 10.1.255.5
end
```

### Passo 5 – Comandos comuns (NTP → `10.1.255.5`)
É o bloco do passo 5 da MLS1, trocando **apenas** a linha do NTP:
```
ntp server 10.1.255.5
```

### Passo 6 – ACLs GUEST e VoIP
É **exatamente** o bloco do passo 6 da MLS1 (as duas MLS têm as mesmas ACLs).

### Passo 7 – Verificação final e guardar
Igual ao da MLS1.

---

## 6. SW1-Zg – passo a passo

### Passo 1 – Limpar (Part 1)
```
enable
erase startup-config
delete flash:vlan.dat
reload
show sdm prefer
```

### Passo 2 – Configuração base (Part 2 – plano v5)
> Se tiveres a config do SRWE, cola-a em vez deste bloco (e usa os ficheiros v2).
```
enable
configure terminal
hostname SW1-Zg
no ip domain-lookup
ip domain-name croatia.local
! (v5-nopass) enable secret, service password-encryption e login na consola: FAZER NO FINAL (secção "⏰ NO FINAL", no fim deste ficheiro)
username cisco privilege 15 secret classclass
banner motd #Acesso restrito a pessoal autorizado#
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
line console 0
 logging synchronous
 exec-timeout 0 0
line vty 0 15
 transport input ssh
 login local
exit
!
spanning-tree mode rapid-pvst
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
vlan 999
 name BLACKHOLE
exit
!
interface GigabitEthernet0/2
 description Trunk to MLS1-Zg Gi1/0/5
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 no shutdown
interface GigabitEthernet0/1
 description Trunk to MLS2-Zg Gi1/0/4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 no shutdown
!
interface FastEthernet0/1
 description DHCP-Server / CUCME
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
interface FastEthernet0/2
 description Server 1 (LibreNMS / Syslog / SNMP)
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
interface FastEthernet0/10
 description PCA (ADMIN) + IP Phone 1001
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 40
 mls qos trust cos
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
interface range FastEthernet0/3 - 9 , FastEthernet0/11 - 24
 description Unused
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface Vlan99
 description MGMT
 ip address 10.1.99.11 255.255.255.0
 no shutdown
exit
ip default-gateway 10.1.99.1
end
copy running-config startup-config
```
> ✅ Portas não usadas em `shutdown` numa VLAN "buraco negro" (999); `portfast` + `bpduguard` só nas portas de acesso.
> 🔎 Se a `mls qos trust cos` der erro, faz antes `mls qos` em modo global (ou ignora a linha, no 2960 com o QoS desligado).

### Passo 3 – Confirmar as portas (vêm do SRWE)
```
configure terminal
interface FastEthernet0/1
 description DHCP-Server / CUCME
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface FastEthernet0/2
 description Server 1 (LibreNMS / Syslog / SNMP)
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface FastEthernet0/10
 description PCA (ADMIN) + IP Phone 1001
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 40
 mls qos trust cos
 spanning-tree portfast
end
show interfaces trunk
show vlan brief
```
> 🔎 **P2** DHCP-Server na Fa0/1, Server 1 na Fa0/2 e PCA na VLAN 20 (lido do desenho). ✅ A VLAN 40 tem de estar permitida nos trunks para as MLS.

### Passo 4 – Comandos comuns (NTP → `10.1.255.1`)
É o bloco do passo 5 da MLS1-Zg, tal como está (o NTP também é `10.1.255.1`).

### Passo 4b – Segurança de camada 2 (SRWE Part 10)
> **SRWE Part 10 (segurança de camada 2).** Não é pedida no ENSA, mas vem da configuração do SRWE.
> - **Port security** nas portas de acesso das VLANs 10/20/30: máx. 5 MACs, `shutdown`, aging de 5 min por inatividade
> - **DHCP snooping:** só confiam as portas que precisam (uplinks e servidor DHCP); as outras ficam limitadas a 5 pps
> - **DAI** nas VLANs 10/20/30 (no VLAN 10, os servidores com IP fixo entram por uma ARP ACL)
> - **DTP desligado** (`switchport nonegotiate`)
> - PortFast + BPDU guard (já estão na base)
>
> ⚠️ Faz este passo **depois** de o resto do switch estar a funcionar e com os PCs/telefones ligados. Se uma porta ficar *err-disabled*: `show interfaces status err-disabled` → resolver a causa → `shutdown` / `no shutdown` na porta.

> 🔎 Antes de colar, troca `<MAC_DHCP_SRV>` (DHCP-Server: `show interfaces g0/0` → *address is*) e `<MAC_SRV1>` (VM do LibreNMS: `show mac address-table interface fa0/2`). Formato `xxxx.xxxx.xxxx`. Sem isto, o DAI bloqueia o DHCP-Server e o Server 1 (têm IP fixo, não aparecem no DHCP snooping).
```
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 5,10,20,30,40,50,60
no ip dhcp snooping information option
!
arp access-list STATIC-HOSTS
 permit ip host 10.1.10.10 mac host <MAC_DHCP_SRV>
 permit ip host 10.1.10.20 mac host <MAC_SRV1>
exit
ip arp inspection vlan 10,20,30
ip arp inspection filter STATIC-HOSTS vlan 10
ip arp inspection validate src-mac dst-mac
!
! ---- Trunks para as MLS: confiáveis ----
interface range GigabitEthernet0/1 - 2
 switchport nonegotiate
 ip dhcp snooping trust
 ip arp inspection trust
!
! ---- Fa0/1 DHCP-Server: a única porta de acesso confiável para DHCP ----
interface FastEthernet0/1
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 5
 switchport port-security violation shutdown
 switchport port-security aging time 5
 switchport port-security aging type inactivity
 ip dhcp snooping trust
!
! ---- Fa0/2 Server 1 · Fa0/10 PCA + telefone ----
interface FastEthernet0/2
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 5
 switchport port-security violation shutdown
 switchport port-security aging time 5
 switchport port-security aging type inactivity
 ip dhcp snooping limit rate 5
interface FastEthernet0/10
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 5
 switchport port-security violation shutdown
 switchport port-security aging time 5
 switchport port-security aging type inactivity
 ip dhcp snooping limit rate 5
end
copy running-config startup-config
```
> ✅ `no ip dhcp snooping information option`: sem isto o switch acrescenta a option 82 e o relay das MLS deita fora os pedidos DHCP.

**Verificar:**
```
show port-security
show port-security interface fa0/10
show ip dhcp snooping
show ip dhcp snooping binding
show ip arp inspection vlan 20
show ip arp inspection statistics
show interfaces status err-disabled
```

### Passo 5 – Guardar
```
show ntp associations
copy running-config startup-config
```

---

## 7. SW2-Zg – passo a passo

### Passo 1 – Limpar
Igual ao do SW1-Zg.

### Passo 2 – Configuração base (Part 2 – plano v5)
Usa a **base comum e as VLANs do SW1-Zg** (de `enable` até `name BLACKHOLE` / `exit`) com `hostname SW2-Zg`, e depois:
```
interface GigabitEthernet0/1
 description Trunk to MLS1-Zg Gi1/0/4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 no shutdown
interface GigabitEthernet0/2
 description Trunk to MLS2-Zg Gi1/0/5
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,10,20,30,40,50,60,99
 no shutdown
!
interface FastEthernet0/20
 description PCB (STAFF) + IP Phone 1002
 switchport mode access
 switchport access vlan 30
 switchport voice vlan 40
 mls qos trust cos
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
interface FastEthernet0/21
 description AP1-Zg (Local mode)
 switchport mode access
 switchport access vlan 5
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
interface FastEthernet0/23
 description WLC1-Zg port 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,50,60
 spanning-tree portfast trunk
 no shutdown
interface range FastEthernet0/1 - 19 , FastEthernet0/22 , FastEthernet0/24
 description Unused
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface Vlan99
 description MGMT
 ip address 10.1.99.12 255.255.255.0
 no shutdown
exit
ip default-gateway 10.1.99.1
end
copy running-config startup-config
```
> 🔎 `switchport trunk encapsulation dot1q`: obrigatório nos switches com ISL/dot1Q (3560/3750, como o SW1-Pl). Num **2960** (como o SW2-Zg do lab) dá `Invalid input` e pode ser ignorado: o trunk fica bem configurado.
> 🔎 **P8** O AP1-Zg funciona em modo **Local**: o tráfego wireless vai pelo CAPWAP até ao WLC, e o WLC entrega-o nas VLAN 50/60 pelo trunk da Fa0/23. Por isso a porta do AP é access VLAN 5.

### Passo 3 – Confirmar as portas
```
configure terminal
interface FastEthernet0/20
 description PCB (STAFF) + IP Phone 1002
 switchport mode access
 switchport access vlan 30
 switchport voice vlan 40
 mls qos trust cos
 spanning-tree portfast
end
show interfaces status
show interfaces trunk
```
> 🔎 **P2** AP1-Zg na Fa0/21 (VLAN 5) e WLC na Fa0/23 (trunk) ficam como no SRWE.

### Passo 4 – Comandos comuns (NTP → `10.1.255.5`)
É o bloco do passo 5 da MLS1-Zg, com `ntp server 10.1.255.5`.

### Passo 4b – Segurança de camada 2 (SRWE Part 10)
> **SRWE Part 10 (segurança de camada 2).** Não é pedida no ENSA, mas vem da configuração do SRWE.
> - **Port security** nas portas de acesso das VLANs 10/20/30: máx. 5 MACs, `shutdown`, aging de 5 min por inatividade
> - **DHCP snooping:** só confiam as portas que precisam (uplinks e servidor DHCP); as outras ficam limitadas a 5 pps
> - **DAI** nas VLANs 10/20/30 (no VLAN 10, os servidores com IP fixo entram por uma ARP ACL)
> - **DTP desligado** (`switchport nonegotiate`)
> - PortFast + BPDU guard (já estão na base)
>
> ⚠️ Faz este passo **depois** de o resto do switch estar a funcionar e com os PCs/telefones ligados. Se uma porta ficar *err-disabled*: `show interfaces status err-disabled` → resolver a causa → `shutdown` / `no shutdown` na porta.

```
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 5,10,20,30,40,50,60
no ip dhcp snooping information option
ip arp inspection vlan 10,20,30
ip arp inspection validate src-mac dst-mac
!
! ---- Trunks para as MLS e para o WLC: confiáveis ----
interface range GigabitEthernet0/1 - 2
 switchport nonegotiate
 ip dhcp snooping trust
 ip arp inspection trust
interface FastEthernet0/23
 switchport nonegotiate
 ip dhcp snooping trust
 ip arp inspection trust
!
! ---- Fa0/20 PCB + telefone (VLAN 30) ----
interface FastEthernet0/20
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 5
 switchport port-security violation shutdown
 switchport port-security aging time 5
 switchport port-security aging type inactivity
 ip dhcp snooping limit rate 5
!
! ---- Fa0/21 AP1-Zg (VLAN 5: sem port security, só limite de DHCP) ----
interface FastEthernet0/21
 switchport nonegotiate
 ip dhcp snooping limit rate 5
end
copy running-config startup-config
```
> ✅ A Fa0/23 (WLC) é confiável: o WLC está na VLAN 10 com IP fixo e reencaminha o DHCP dos clientes wireless.

**Verificar:**
```
show port-security
show port-security interface fa0/20
show ip dhcp snooping
show ip dhcp snooping binding
show ip arp inspection vlan 30
show ip arp inspection statistics
show interfaces status err-disabled
```

### Passo 5 – Guardar
`copy running-config startup-config`

---

## 8. DHCP-Server (CUCME) – passo a passo

### Passo 1 – Limpar (Part 1)
```
enable
erase startup-config
reload
```

### Passo 2 – Configuração base + pools DHCP (Part 2 – plano v5)
> Se tiveres a config do SRWE, cola-a em vez deste bloco (e usa os ficheiros v2).
```
enable
configure terminal
hostname DHCP-Server
no ip domain-lookup
ip domain-name croatia.local
! (v5-nopass) enable secret, service password-encryption e login na consola: FAZER NO FINAL (secção "⏰ NO FINAL", no fim deste ficheiro)
username cisco privilege 15 secret classclass
banner motd #Acesso restrito a pessoal autorizado#
line console 0
 logging synchronous
 exec-timeout 0 0
exit
!
interface GigabitEthernet0/0
 description Link to SW1-Zg Fa0/1 (VLAN 10)
 ip address 10.1.10.10 255.255.255.0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.1.10.1
!
ip dhcp excluded-address 10.1.5.1 10.1.5.10
ip dhcp excluded-address 10.1.20.1 10.1.20.10
ip dhcp excluded-address 10.1.30.1 10.1.30.10
ip dhcp excluded-address 10.1.50.1 10.1.50.10
ip dhcp excluded-address 10.1.60.1 10.1.60.10
!
ip dhcp pool AP-ZG
 network 10.1.5.0 255.255.255.0
 default-router 10.1.5.1
 option 43 hex f1040a010a1e
ip dhcp pool ADMIN-ZG
 network 10.1.20.0 255.255.255.0
 default-router 10.1.20.1
 dns-server 8.8.8.8
ip dhcp pool STAFF-ZG
 network 10.1.30.0 255.255.255.0
 default-router 10.1.30.1
 dns-server 8.8.8.8
ip dhcp pool WIRELESS-ZG
 network 10.1.50.0 255.255.255.0
 default-router 10.1.50.1
 dns-server 8.8.8.8
ip dhcp pool GUEST-ZG
 network 10.1.60.0 255.255.255.0
 default-router 10.1.60.1
 dns-server 8.8.8.8
end
copy running-config startup-config
```
> ✅ Os primeiros 10 IPs de cada rede ficam reservados para gateways (HSRP .1, MLS .2/.3) e equipamentos com IP fixo (ex.: interfaces do WLC .4).
> ✅ **Option 43** = IP do WLC (10.1.10.30) em hexadecimal: `f1 04` (tipo e comprimento) + `0a 01 0a 1e`. É assim que os APs descobrem o WLC.
> O pool **VOICE** (VLAN 40) fica para o passo 5 (CUCME). O SSH é ativado no passo 4.

### Passo 3 – Confirmar a rota por defeito (NÃO remover na Part 5)
```
show running-config | include ip route
! tem de existir:  ip route 0.0.0.0 0.0.0.0 10.1.10.1   (se não existir:)
configure terminal
ip route 0.0.0.0 0.0.0.0 10.1.10.1
end
```
> ⚠️ **E13** O DHCP-Server não corre OSPF. Sem esta rota não responde ao port forwarding nem às outras cidades.

### Passo 4 – HTTP / HTTPS / SSH (Part 6d)
```
configure terminal
ip domain-name croatia.local
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
username cisco privilege 15 secret classclass
ip http server
ip http secure-server
ip http authentication local
line vty 0 15
 transport input ssh
 login local
end
```

### Passo 5 – Telefonia CUCME (Part 7)
```
copy http://172.16.208.100/Materiais/Files/CCNA4/CP7912080004SCCP080108A.sbin flash:
!
configure terminal
tftp-server flash:CP7912080004SCCP080108A.sbin
ip dhcp excluded-address 10.1.40.1
ip dhcp excluded-address 10.1.40.2
ip dhcp excluded-address 10.1.40.3
ip dhcp pool VOICE
 network 10.1.40.0 255.255.255.0
 default-router 10.1.40.1
 dns-server 8.8.8.8
 option 150 ip 10.1.10.10
 lease 7
exit
telephony-service
 max-ephones 64
 max-dn 128
 ip source-address 10.1.10.10 port 2000
 system message CROATIA - ZAGREB HQ
 cnf-file location flash:
 load 7912 CP7912080004SCCP080108A.sbin
 create cnf-files
exit
ephone-dn 1
 number 1001
ephone-dn 2
 number 1002
end
```
Ligar os telefones, ver os MACs com `show ephone` (aparecem como *unregistered*) e completar:
```
configure terminal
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
 session target ipv4:10.2.40.1
exit
dial-peer voice 3000 voip
 description OUTGOING CALLS SPLIT
 destination-pattern 3...
 session target ipv4:10.3.40.1
exit
telephony-service
 create cnf-files
end
```
**Verificar:** `show ephone registered`, `show ip dhcp binding`, `show dial-peer voice summary`; ligar 1001 → 1002 e 1001 → 2001 / 3001.
> ⚠️ **E7** Em Zagreb o CME não é o gateway da VLAN 40, por isso `default-router` = `10.1.40.1` e `option 150` / `ip source-address` = `10.1.10.10`.
> ⚠️ **E8/E9/E11** 2 dial-peers, `tftp-server` acrescentado, `lease 7`. · ✅ Exclui também os IPs reais das duas MLS.
> 🔎 Se o SRWE já tinha um pool para a VLAN 40, acrescenta só `option 150` a esse pool. Se o `load` falhar, tira a extensão `.sbin`.

### Passo 6 – Cumprir a Part 6e: testar o port forwarding ANTES das ACLs
A partir de um PC na rede ISEP ACADEMY:
- abrir `http://<PUB_ZG>` e `https://<PUB_ZG>` → tem de aparecer a página (login `cisco` / `classclass`)
- `ssh cisco@<PUB_ZG>` → tem de entrar no DHCP-Server

✅ **Mostra estes testes ao professor agora** (ou guarda prints), porque o passo 7 vai bloquear o SSH de fora.

### Passo 7 – Cumprir a Part 10d: comandos comuns (NTP → `10.1.255.1`) e ACL de SSH SEM exceção
É o bloco do passo 5 da MLS1-Zg, tal como está (NTP `10.1.255.1`, ACL `SSH-ADMIN-STAFF` só com ADMIN e STAFF).

**Verificar a Part 10d:**
- `ssh cisco@<PUB_ZG>` a partir da ISEP → **recusado** (aparece `%SEC-6-IPACCESSLOGS … denied` no log)
- `http(s)://<PUB_ZG>` → **continua a funcionar** (a ACL só se aplica ao SSH/VTY)
- SSH a partir do PCA (ADMIN) ou do PCB (STAFF) para 10.1.10.10 → **OK**

> ⚠️ **E5** A Parte 6e (SSH de fora) e a 10d (SSH só de ADMIN/STAFF) contradizem-se, porque o NAT estático não muda a origem do pacote. Cumprem-se **as duas, pela ordem do enunciado**: a 6e é testada no passo 6, antes das ACLs; a 10d é aplicada depois, à letra, e prevalece por ser o último requisito.

**Opcional – só se o professor pedir para repetir o SSH de fora depois da Part 10:**
```
configure terminal
ip access-list standard SSH-ADMIN-STAFF
 remark ISEP ACADEMY - so para demonstrar a Part 6e
 50 permit <ISEP_NET> <ISEP_WC>
end
```
E para voltar a cumprir a 10d à letra: `ip access-list standard SSH-ADMIN-STAFF` → `no 50`.
> 🔎 **P14** `<ISEP_NET> <ISEP_WC>` = rede da Gig0/2 do RT1-Zg. Nunca `permit any`.

### Passo 8 – Guardar
`copy running-config startup-config`

---

## 9. WLC1-Zg – passo a passo

### Passo 1 – Limpar (Part 1)
CLI: `clear config` → `reset system` (ou "Recover-Config" no boot).

### Passo 1b – Configuração base (Part 2 – plano v5)
**Assistente inicial (consola):**

| Pergunta | Resposta |
|---|---|
| System Name | `WLC1-Zg` |
| Administrative user / password | `cisco` / `classclass` |
| Management Interface IP / Netmask / Gateway | `10.1.10.30` / `255.255.255.0` / `10.1.10.1` |
| Management Interface VLAN | `10` |
| Management Interface Port | `1` |
| Management Interface DHCP Server | `10.1.10.10` |
| Virtual Gateway IP | `192.0.2.1` |
| Mobility / RF Group Name | `CROATIA` |
| Network Name (SSID) | `WIRELESS` (é reconfigurado abaixo) |
| Country / NTP | `HR` (ou `PT`) / o NTP é configurado no passo 2 |

**Depois, na CLI (interfaces das VLAN 50/60 e as duas redes wireless):**
```
config interface create wireless 50
config interface address dynamic-interface wireless 10.1.50.4 255.255.255.0 10.1.50.1
config interface port wireless 1
config interface dhcp dynamic-interface wireless primary 10.1.10.10
config interface create guest 60
config interface address dynamic-interface guest 10.1.60.4 255.255.255.0 10.1.60.1
config interface port guest 1
config interface dhcp dynamic-interface guest primary 10.1.10.10
!
config wlan disable 1
config wlan delete 1
config wlan create 1 WIRELESS WIRELESS
config wlan interface 1 wireless
config wlan security wpa akm psk set-key ascii cisco12345 1
config wlan security wpa akm psk enable 1
config wlan security wpa akm 802.1x disable 1
config wlan flexconnect local-switching 1 enable
config wlan enable 1
!
config wlan create 2 GUEST GUEST
config wlan interface 2 guest
config wlan security wpa akm psk set-key ascii guest12345 2
config wlan security wpa akm psk enable 2
config wlan security wpa akm 802.1x disable 2
config wlan flexconnect local-switching 2 enable
config wlan enable 2
save config
```
> ✅ WPA2-PSK nas duas redes. O `local-switching` só tem efeito nos APs em FlexConnect (Pula e Split): lá o tráfego sai diretamente na VLAN 50/60 da filial, sem passar pelo túnel.
> 🔎 Os nomes WIRELESS / GUEST e as chaves `cisco12345` / `guest12345` são presumidos. Usa os do SRWE, se existirem.

**Depois de o AP1-Pl e o AP1-St aparecerem em `show ap summary` (modo FlexConnect + VLANs das filiais):**
```
config ap disable AP1-Pl
config ap mode flexconnect AP1-Pl
config ap flexconnect vlan enable AP1-Pl
config ap flexconnect vlan native 5 AP1-Pl
config ap flexconnect vlan wlan 1 50 AP1-Pl
config ap flexconnect vlan wlan 2 60 AP1-Pl
config ap enable AP1-Pl
!
config ap disable AP1-St
config ap mode flexconnect AP1-St
config ap flexconnect vlan enable AP1-St
config ap flexconnect vlan native 5 AP1-St
config ap flexconnect vlan wlan 1 50 AP1-St
config ap flexconnect vlan wlan 2 60 AP1-St
config ap enable AP1-St
save config
```
> 🔎 O nome de cada AP em `show ap summary` pode ser o nome por defeito (ex.: `APxxxx.xxxx.xxxx`). Muda-o primeiro com `config ap name AP1-Pl <nome-atual>`. Mudar o modo faz o AP reiniciar.

### Passo 2 – SNMP, Syslog e NTP (Parts 8/9/10c)
```
config snmp version v2c enable
config snmp community delete public
config snmp community delete private
config snmp community create cisco
config snmp community accessmode ro cisco
config snmp community ipaddr 10.1.10.20 255.255.255.255 cisco
config snmp community mode enable cisco
config syslog 10.1.10.20
config logging syslog level informational
config time timezone 0 0
config time ntp server 1 10.1.255.5
save config
```

### Passo 3 – Verificar
```
show snmpcommunity
show logging
show time
show ap summary
```
> 🔎 **P8** Os 3 APs (Zagreb, Pula, Split) têm de aparecer *Registered*. Os de Pula e Split em **FlexConnect**, para os SSID saírem nas VLAN 50/60 de cada filial.

---

## 10. AP1-Zg – passo a passo

### Passo 1 – Limpar (Part 1)
```
debug capwap console cli
! password por defeito: Cisco
clear capwap private-config
reload
```
(ou segurar o botão MODE ao ligar)

### Passo 2 – Confirmar no WLC
`show ap summary`: o AP1-Zg tem de estar registado. A hora vem do WLC (Part 8).

---

## 11. Server 1 – LibreNMS (Part 9c)

1. VirtualBox → importar a OVA do LibreNMS (https://docs.librenms.org/Installation/Images/).
2. Placa da VM em **Bridged Adapter** na placa ligada ao SW1-Zg Fa0/2. **IP da VM = `10.1.10.20`**, gateway `10.1.10.1`.
3. UI → **Devices → Add Device**, para cada equipamento: IP de gestão, SNMP v2c, community `cisco`.
4. Syslog: `$config['enable_syslog'] = 1;` + rsyslog conforme https://docs.librenms.org/Extensions/Syslog/.
5. Testar: fazer `shutdown` / `no shutdown` numa porta livre de um switch e ver a mensagem em *Overview → Syslog*.

> ⚠️ **E15** A VM tem de ficar com o IP do Server 1. Senão, as ACLs SNMP e o `logging host` apontam para o sítio errado. 🔎 **P15**

---

## 12. PC ADMIN – Ansible em WSL (Part 11, extra)

> O PC tem de estar em ADMIN ou STAFF, por causa da ACL de SSH.

PowerShell (como administrador): `wsl --install -d Ubuntu`. Depois, no Ubuntu:
```bash
sudo apt update && sudo apt install -y ansible python3-paramiko
ansible-galaxy collection install cisco.ios
mkdir -p ~/ensa-backup && cd ~/ensa-backup
```
`inventory.ini`
```ini
[routers]
RT1-Zg ansible_host=10.1.255.1
4Fun-Pl ansible_host=10.0.0.2
Grila-ST ansible_host=10.0.0.6
DHCP-SRV ansible_host=10.1.10.10

[switches]
MLS1-Zg ansible_host=10.1.99.2
MLS2-Zg ansible_host=10.1.99.3
SW1-Zg ansible_host=10.1.99.11
SW2-Zg ansible_host=10.1.99.12
SW1-Pl ansible_host=10.2.99.11
SW1-St ansible_host=10.3.99.11

[cisco:children]
routers
switches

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
- name: Backup das configurações dos equipamentos intermédios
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
ls backups/
```
> Se o SSH der erro de algoritmo, acrescenta em `~/.ssh/config`: `KexAlgorithms +diffie-hellman-group14-sha1` e `HostKeyAlgorithms +ssh-rsa`. 🔎 **P17** O WLC fica de fora (não é IOS).

---

## 13. Testes finais de Zagreb

| Teste | De → Para | Resultado esperado |
|---|---|---|
| Túneis | RT1-Zg → 10.0.0.2 / 10.0.0.6 | OK |
| Conectividade | PCA → PCC (Pula) / PCD (Split) | OK |
| Internet | PCA → 8.8.8.8 | OK |
| GUEST | portátil GUEST → 8.8.8.8 / → `10.1.10.10` | OK / falha |
| VoIP | VLAN 40 → Internet / chamada 1001 → 2001 | falha / OK |
| SSH | PCA (ADMIN) ou PCB (STAFF) → MLS1 / portátil GUEST → MLS1 | OK / recusado |
| Port forwarding (antes das ACLs, Part 6e) | PC ISEP → `http(s)://<PUB_ZG>`, `ssh cisco@<PUB_ZG>` | OK |
| Port forwarding (depois das ACLs, Part 10d) | PC ISEP → `http(s)://<PUB_ZG>` / `ssh cisco@<PUB_ZG>` | OK / recusado |
| HSRP | `show standby brief` nas MLS | 1 Active + 1 Standby por VLAN |
| NTP | `show ntp associations` em todos | `*` sincronizado |
| SNMP/Syslog | LibreNMS | todos os equipamentos visíveis e com logs |

---

## ⏰ NO FINAL – Fechar a segurança e voltar a guardar (v5-nopass)

> **Faz isto só no fim**, depois de **tudo** configurado, testado e guardado (incluindo as ACLs da Part 10), e **antes do backup com Ansible (Part 11)**.
> Até aqui, a consola não pede password, não desliga por timeout e o `enable` não pede password, para poderes trabalhar sem stress. A configuração base já tem o hostname, o utilizador `cisco` (password `classclass`) e o SSH; aqui só se fecha a consola e o `enable`.

**Em cada equipamento desta lista**, pela consola:
```
enable
configure terminal
security passwords min-length 10
enable secret classclass
service password-encryption
login block-for 300 attempts 3 within 120
line console 0
 login local
 exec-timeout 5 0
end
copy running-config startup-config
```
> ✅ **SRWE Part 3:** `security passwords min-length 10` (o `classclass` tem exatamente 10 caracteres; tem de vir **antes** do `enable secret`) e `login block-for 300 attempts 3 within 120` (3 tentativas falhadas em 2 min → bloqueia o login durante 5 min). Aplica-se a **todos** os equipamentos desta lista.

**Só no router (RT1-Zg)**: endurecer a interface virada para a ISEP ACADEMY:
```
configure terminal
interface GigabitEthernet0/2
 no cdp enable
 no ip proxy-arp
 no ip redirects
 no ip unreachables
end
copy running-config startup-config
```
> ✅ A interface pública deixa de anunciar o router por CDP e de responder a pedidos desnecessários (proxy-ARP, redirects, unreachables).

> 🔎 **Opcional (SRWE Part 3h):** o SRWE pede `exec-timeout` de 30 segundos nas VTY. É muito curto para trabalhar, por isso aplica-o só no fim, se o professor o for verificar:
> ```
> line vty 0 15
>  exec-timeout 0 30
> ```

**Verificar:** `exit` e voltar a entrar na consola: tem de pedir `cisco` / `classclass`, e o `enable` tem de pedir `classclass`.

| Equipamento | Feito | Guardado de novo |
|---|---|---|
| RT1-Zg | ☐ | ☐ |
| MLS1-Zg | ☐ | ☐ |
| MLS2-Zg | ☐ | ☐ |
| SW1-Zg | ☐ | ☐ |
| SW2-Zg | ☐ | ☐ |
| DHCP-Server | ☐ | ☐ |

> O WLC e os APs não entram aqui: o WLC já pede utilizador e password desde o wizard, e os APs são geridos pelo WLC.
