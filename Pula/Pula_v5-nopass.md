# Pula – Branch · Passo a passo por máquina

Ficheiro **completo** para Pula: tem tudo o que é preciso para configurar as máquinas desta cidade, incluindo os comandos comuns (fuso, NTP, SNMP, Syslog, SSH).
As presunções (**P#**) e as inconsistências do enunciado (**E#**) estão explicadas no [`Decisoes_e_Presuncoes_v5.md`](../Decisoes_e_Presuncoes_v5.md).

**Máquinas:** 4Fun-Pl (router + CUCME) · SW1-Pl · AP1-Pl · PCC · telefone 2001

> **Legenda:** 🔎 **PRESUMIDO** (confirma) · ⚠️ **ENUNCIADO** (inconsistência e o que foi feito) · ✅ **BOA PRÁTICA**
> 🔎 **(P16)** Num 4221 as interfaces são `Gig0/0/X`. Ajusta pelo `show ip interface brief`.
> 🔎 **(P21)** Este router só tem **Gig0/0 e Gig0/1**. A Internet ISEP (que no desenho do enunciado é a Gig0/2) está na **Gig0/0**; a Gig0/1 continua a ir para o switch. Na tabela da Part 3 Step 2 escreve Gig0/0.

---

## 0. Topologia de Pula

```
              ISEP ACADEMY
                   │ Gig0/0 (DHCP)
                4Fun-Pl ──── Tunnel0 → Zagreb (10.0.0.2/30)
     Lo0 Engineering │  └── Tunnel1 → Split  (10.0.0.9/30)
     Lo2 Communication│ Gig0/1 (subinterfaces .5 .30 .40 .50 .60)
                     │
                Fa0/2│ (trunk)
                  SW1-Pl
     Fa0/1  PCC (VLAN 30 STAFF)
     Fa0/16 telefone 2001 (voice VLAN 40)
     Fa0/21 AP1-Pl (VLAN 5 · SSID 50 WIRELESS / 60 GUEST)
```

VLANs: 5 AP · 30 STAFF · **40 VOIP (nova, ex-Lo1 Design)** · 50 WIRELESS · 60 GUEST (+ gestão, se existir no SRWE)

> 🔎 **(P3)** Portas confirmadas: router Fa0/2, PC Fa0/1, telefone Fa0/16, AP Fa0/21.

---

## 1. Endereçamento de Pula (plano v5 – já está nos comandos)

**Redes (bloco 10.2.0.0/16 · sumário `10.2.0.0 0.0.255.255`)**

| Rede | Interface no 4Fun-Pl | Rede / máscara | Wildcard | Gateway |
|---|---|---|---|---|
| Engineering (250 users) | Loopback0 | 10.2.100.0 /24 (255.255.255.0) | 0.0.0.255 | 10.2.100.1 |
| ~~Design~~ (Lo1) → **VOIP** | Loopback1 → **Gig0/1.40** | 10.2.40.0 /24 (255.255.255.0) | 0.0.0.255 | 10.2.40.1 |
| Communication (100 users) | Loopback2 | 10.2.102.0 /25 (255.255.255.128) | 0.0.0.127 | 10.2.102.1 |
| AP | Gig0/1.5 | 10.2.5.0 /24 | 0.0.0.255 | 10.2.5.1 |
| STAFF | Gig0/1.30 | 10.2.30.0 /24 | 0.0.0.255 | 10.2.30.1 |
| WIRELESS | Gig0/1.50 | 10.2.50.0 /24 | 0.0.0.255 | 10.2.50.1 |
| GUEST | Gig0/1.60 | 10.2.60.0 /24 | 0.0.0.255 | 10.2.60.1 |
| MGMT (native) | Gig0/1.99 | 10.2.99.0 /24 | 0.0.0.255 | 10.2.99.1 |

**Interfaces e equipamentos**

| Equipamento | Interface | IP / máscara | Gateway / ligação |
|---|---|---|---|
| 4Fun-Pl | Gig0/0 | DHCP (ISEP) | Internet Connection |
| 4Fun-Pl | Tunnel0 | 10.0.0.2 /30 | → Zagreb 10.0.0.1 |
| 4Fun-Pl | Tunnel1 | 10.0.0.9 /30 | → Split 10.0.0.10 |
| 4Fun-Pl | Gig0/1 | trunk (subinterfaces acima) | → SW1-Pl Fa0/2 |
| SW1-Pl | Vlan99 | 10.2.99.11 /24 | gw 10.2.99.1 |
| PCC / telefone 2001 / AP1-Pl / portáteis | – | DHCP (pools no 4Fun-Pl) | V30 / V40 / V5 / V50-60 |

**Outros valores usados**

| O quê | Valor |
|---|---|
| Sumários Zagreb / Split (NAT, ACLs) | `10.1.0.0 0.0.255.255` · `10.3.0.0 0.0.255.255` |
| ACL de SSH | ADMIN `10.1.20.0 0.0.0.255` · STAFF `10.1.30.0` / `10.2.30.0` / `10.3.30.0` `0.0.0.255` |
| Dial-peers | 1... → 10.1.10.10 (Zagreb) · 3... → 10.3.40.1 (Split) |
| Router-ID OSPF | 2.2.2.2 |
| NTP / SNMP-Syslog | 10.0.0.1 (RT1-Zg) / 10.1.10.20 (Server 1) |
| WLC (option 43) | 10.1.10.30 → `f1040a010a1e` |
| Extensão | 2001 |
| DNS | 8.8.8.8 |
| Passwords | `cisco` / `classclass` · enable `classclass` |

**No dia – anota aqui e substitui nos comandos (Ctrl+H)**

| Placeholder | Onde ver | Valor no dia |
|---|---|---|
| `<PUB_PL>` | 4Fun-Pl: `show ip interface brief` | ________ |
| `<GW_ISP_PL>` | 4Fun-Pl: `show dhcp lease` | ________ |
| `<PUB_ZG>` | pedir a Zagreb | ________ |
| `<PUB_ST>` | pedir a Split | ________ |
| `<MAC_TEL_2001>` | 4Fun-Pl: `show ephone` | ________ |

---

## 2. Ordem geral (as 3 cidades em paralelo)

| Fase | O quê | Depende de |
|---|---|---|
| A | Passos 1–4 (limpar, colar SRWE, Gig0/0 DHCP, VLAN 40) | – |
| B | **Trocar entre cidades** `<PUB_ZG>`, `<PUB_PL>`, `<PUB_ST>` | Fase A nos 3 RT1 |
| C | Túneis IPsec | Fase B |
| D | OSPF; só depois de FULL, remover as estáticas | Fase C |
| E | NAT → telefonia → comandos comuns | Fase D |
| F | ACLs **por último** → guardar | Tudo testado |

---

## 3. 4Fun-Pl – passo a passo

### Passo 1 – Limpar (Part 1)
```
enable
erase startup-config
reload
! responder "no" a "save?"
```

### Passo 2 – Configuração base + pools DHCP (Part 2 – plano v5)
> Se tiveres a config do SRWE, cola-a em vez deste bloco (e usa os ficheiros v2).
```
enable
configure terminal
hostname 4Fun-Pl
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
interface GigabitEthernet0/1
 description Trunk to SW1-Pl Fa0/2
 no ip address
 no shutdown
interface GigabitEthernet0/1.5
 description VLAN 5 - AP
 encapsulation dot1Q 5
 ip address 10.2.5.1 255.255.255.0
interface GigabitEthernet0/1.30
 description VLAN 30 - STAFF
 encapsulation dot1Q 30
 ip address 10.2.30.1 255.255.255.0
interface GigabitEthernet0/1.50
 description VLAN 50 - WIRELESS
 encapsulation dot1Q 50
 ip address 10.2.50.1 255.255.255.0
interface GigabitEthernet0/1.60
 description VLAN 60 - GUEST
 encapsulation dot1Q 60
 ip address 10.2.60.1 255.255.255.0
interface GigabitEthernet0/1.99
 description VLAN 99 - MGMT (native)
 encapsulation dot1Q 99 native
 ip address 10.2.99.1 255.255.255.0
!
interface Loopback0
 description Engineering - 250 users
 ip address 10.2.100.1 255.255.255.0
interface Loopback1
 description Design
 ip address 10.2.40.1 255.255.255.0
interface Loopback2
 description Communication - 100 users
 ip address 10.2.102.1 255.255.255.128
exit
!
ip dhcp excluded-address 10.2.5.1 10.2.5.10
ip dhcp excluded-address 10.2.30.1 10.2.30.10
ip dhcp excluded-address 10.2.50.1 10.2.50.10
ip dhcp excluded-address 10.2.60.1 10.2.60.10
ip dhcp pool AP-PL
 network 10.2.5.0 255.255.255.0
 default-router 10.2.5.1
 option 43 hex f1040a010a1e
ip dhcp pool STAFF-PL
 network 10.2.30.0 255.255.255.0
 default-router 10.2.30.1
 dns-server 8.8.8.8
ip dhcp pool WIRELESS-PL
 network 10.2.50.0 255.255.255.0
 default-router 10.2.50.1
 dns-server 8.8.8.8
ip dhcp pool GUEST-PL
 network 10.2.60.0 255.255.255.0
 default-router 10.2.60.1
 dns-server 8.8.8.8
end
copy running-config startup-config
show ip interface brief
```
> A **Loopback1 (Design)** fica com a rede 10.2.40.0/24, que o passo 4 passa para a VLAN 40 (é o que a Part 3 pede).
> ✅ Loopbacks com VLSM: 250 users → /24, 100 users → /25. ✅ **Option 43** = IP do WLC (10.1.10.30): o AP de Pula descobre o WLC de Zagreb pelo túnel.
> ✅ Nesta base **não há rotas estáticas**, por isso no passo 6 não há nada a remover.

### Passo 3 – Gig0/0 por DHCP (Part 3)
```
configure terminal
interface GigabitEthernet0/0
 description Internet Connection
 no ip address
 ip address dhcp
 no shutdown
end
show ip interface brief
show dhcp lease
```
Anotar `<PUB_PL>` e `<GW_ISP_PL>` e enviá-los a Zagreb e Split.

### Passo 4 – Nova rede de voz: Lo1 → VLAN 40 (Part 3 Step 3)
```
configure terminal
no interface Loopback1
!
interface GigabitEthernet0/1.40
 description VLAN 40 - VOIP
 encapsulation dot1Q 40
 ip address 10.2.40.1 255.255.255.0
exit
!
interface Loopback0
 description Engineering - 250 users
 ip ospf network point-to-point
interface Loopback2
 description Communication - 100 users
 ip ospf network point-to-point
end
show ip interface brief
```
> ⚠️ **E12** "Make the necessary changes" inclui: subinterface .40, VLAN 40 no switch e no trunk, porta de voz, pool VOICE, OSPF, NAT e ACL VoIP. Estão todos nos passos seguintes.
> ✅ `ip ospf network point-to-point` faz o OSPF anunciar a loopback com a máscara real e não como /32.

### Passo 5 – Túneis GRE sobre IPsec (Part 4)
Pré-requisito: ter `<PUB_ZG>` e `<PUB_ST>`.
```
configure terminal
crypto isakmp policy 100
 encryption aes 128
 hash sha
 authentication pre-share
 group 5
exit
crypto isakmp key z4gr3bPvl4 address <PUB_ZG>
crypto isakmp key Pvl4$pl1t address <PUB_ST>
!
crypto ipsec transform-set TSET esp-aes 128 esp-sha-hmac
exit
!
ip access-list extended VPN-PL-ZG
 permit gre host <PUB_PL> host <PUB_ZG>
 deny ip any any
exit
ip access-list extended VPN-PL-ST
 permit gre host <PUB_PL> host <PUB_ST>
 deny ip any any
exit
!
crypto map CROATIA 10 ipsec-isakmp
 description VPN Pula-Zagreb
 set peer <PUB_ZG>
 set transform-set TSET
 match address VPN-PL-ZG
exit
crypto map CROATIA 20 ipsec-isakmp
 description VPN Pula-Split
 set peer <PUB_ST>
 set transform-set TSET
 match address VPN-PL-ST
exit
!
interface Tunnel0
 description VPN Pula-Zagreb
 ip address 10.0.0.2 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/0
 tunnel destination <PUB_ZG>
exit
interface Tunnel1
 description VPN Pula-Split
 ip address 10.0.0.9 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/0
 tunnel destination <PUB_ST>
exit
interface GigabitEthernet0/0
 crypto map CROATIA
end
```
**Verificar:** `ping 10.0.0.1`, `ping 10.0.0.10`, `show crypto isakmp sa` (QM_IDLE), `show crypto ipsec sa`.
> ⚠️ **E1** `esp-aes 128` e não o `esp-3des` do Annex 1. · ⚠️ **E2** DH group 5 mantido, porque é o pedido.
> 🔎 Chaves: Zagreb–Pula `z4gr3bPvl4`, Pula–Split `Pvl4$pl1t`. Têm de ser iguais às do RT1-Zg e do Grila-ST.

### Passo 6 – OSPF e rota por defeito (Part 5)
```
configure terminal
ip route 0.0.0.0 0.0.0.0 <GW_ISP_PL>
router ospf 100
 router-id 2.2.2.2
 passive-interface default
 no passive-interface Tunnel0
 no passive-interface Tunnel1
 network 10.0.0.2 0.0.0.0 area 0
 network 10.0.0.9 0.0.0.0 area 0
 network 10.2.100.1 0.0.0.0 area 0
 network 10.2.102.1 0.0.0.0 area 0
 network 10.2.5.1 0.0.0.0 area 0
 network 10.2.30.1 0.0.0.0 area 0
 network 10.2.40.1 0.0.0.0 area 0
 network 10.2.50.1 0.0.0.0 area 0
 network 10.2.60.1 0.0.0.0 area 0
 ! se existir subinterface de gestão:
 network 10.2.99.1 0.0.0.0 area 0
 default-information originate
end
show ip ospf neighbor
```
**Só quando o RT1-Zg (Tunnel0) e o Grila-ST (Tunnel1) estiverem FULL** (com a base v5 não há estáticas, por isso salta este bloco):
```
configure terminal
do show running-config | include ip route
! no ip route <REDE> <MASK> <NEXT-HOP>   <- todas as do SRWE, MENOS a 0.0.0.0 para <GW_ISP_PL>
end
show ip route
```
> ⚠️ **E13/E14** Estáticas só saem depois de FULL; alternativa `ip route 0.0.0.0 0.0.0.0 dhcp`. ✅ A Gig0/0 **não** entra no OSPF.

### Passo 7 – NAT/PAT (Part 6)
```
configure terminal
ip access-list standard NAT-INSIDE
 permit 10.1.0.0 0.0.255.255
 permit 10.2.0.0 0.0.255.255
 permit 10.3.0.0 0.0.255.255
 permit 10.0.0.0 0.0.0.15
exit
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
! se existir subinterface de gestão:
interface GigabitEthernet0/1.99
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
**Verificar:** `ping 8.8.8.8 source Loopback0`, `ping 8.8.8.8` a partir do PCC, `show ip nat translations`.
> ⚠️ **E4** "Dynamic NAT" com um único IP DHCP → **PAT**. ✅ As loopbacks também são "redes" a traduzir (Part 6a).

### Passo 8 – Telefonia CUCME (Part 7)
> ⚠️ **Hardware:** o router de Pula tem de suportar CUCME (`telephony-service`). Um **Cisco 1941 (série 1900) NÃO serve**: só tem os pacotes `datak9` e `securityk9`, sem `uck9`. Em 14/12 o 4Fun-Pl passou para um **Cisco 2851** (IOS 15.1 ADVENTERPRISEK9, já traz voz e cripto, sem licenças a ativar). Com a troca, o IP da Gig0/0 passou a **172.16.201.91** (ver `LAB_VALUES.md`) e Zagreb/Split tiveram de atualizar o peer de Pula.
> 🔎 No 2851: `max-ephones` aceita no máximo **110** (ver com `max-ephones ?`); o ficheiro `CP7912080004SCCP080108A.sbin` já estava no flash (`dir flash: | include 7912`), por isso o `copy http` (que dava `I/O error`) não foi preciso. Se o `create cnf-files` disser "re-issue later", repetir passado um minuto.
```
copy http://172.16.208.100/Materiais/Files/CCNA4/CP7912080004SCCP080108A.sbin flash:
!
configure terminal
tftp-server flash:CP7912080004SCCP080108A.sbin
ip dhcp excluded-address 10.2.40.1
ip dhcp pool VOICE
 network 10.2.40.0 255.255.255.0
 default-router 10.2.40.1
 dns-server 8.8.8.8
 option 150 ip 10.2.40.1
 lease 7
exit
telephony-service
 max-ephones 64
 max-dn 128
 ip source-address 10.2.40.1 port 2000
 system message CROATIA - PULA
 cnf-file location flash:
 load 7912 CP7912080004SCCP080108A.sbin
 create cnf-files
exit
ephone-dn 1
 number 2001
end
```
Ligar o telefone (depois do passo 3 do SW1-Pl), ver o MAC com `show ephone` e completar:
```
configure terminal
ephone 1
 mac-address <MAC_TEL_2001>
 type 7912
 button 1:1
!
dial-peer voice 1000 voip
 description OUTGOING CALLS ZAGREB
 destination-pattern 1...
 session target ipv4:10.1.10.10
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
**Verificar:** `show ephone registered`, `show ip dhcp binding`; ligar 2001 → 1001 e 2001 → 3001.
> Aqui o template do Annex 2 serve tal como está, porque o 4Fun-Pl **é** o gateway da VLAN 40. ⚠️ **E8/E9/E11** 2 dial-peers, `tftp-server`, `lease 7`.

### Passo 9 – Comandos comuns (NTP → `10.0.0.1`) (Parts 7/8/9/10c/10d)
```
configure terminal
clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00
service timestamps log datetime msec localtime show-timezone
service timestamps debug datetime msec localtime show-timezone
ntp server 10.0.0.1
!
ip access-list standard SNMP-SRV1
 permit host 10.1.10.20
 deny any log
exit
snmp-server community cisco RO SNMP-SRV1
snmp-server location Pula-BR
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
> ⚠️ **E10** Fuso WET (template), apesar de a Croácia usar CET. · 🔎 **P11** NTP aponta para o RT1-Zg pelo túnel (10.0.0.1).

### Passo 10 – ACLs GUEST e VoIP (Part 10a/b)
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
ip access-list extended VOIP-IN
 permit udp any any eq bootps
 permit ip any 10.1.0.0 0.0.255.255
 permit ip any 10.2.0.0 0.0.255.255
 permit ip any 10.3.0.0 0.0.255.255
 permit ip any 10.0.0.0 0.0.0.15
 deny ip any any log
exit
interface GigabitEthernet0/1.60
 ip access-group GUEST-IN in
interface GigabitEthernet0/1.40
 ip access-group VOIP-IN in
end
```
> A VOIP-IN deixa o tráfego chegar ao próprio router (está em `<PL_SUM>`), por isso o TFTP e o SCCP para o CUCME funcionam. Não há HSRP aqui, por isso não são precisas as linhas HSRP de Zagreb.

### Passo 11 – Verificação final e guardar
```
show crypto isakmp sa
show crypto ipsec sa
show ip ospf neighbor
show ip route ospf
show ip nat translations
show telephony-service
show ephone registered
show ntp associations
show access-lists
ping 10.0.0.1
ping 10.0.0.10
copy running-config startup-config
```

---

## 4. SW1-Pl – passo a passo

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
hostname SW1-Pl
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
vlan 30
 name STAFF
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
interface FastEthernet0/2
 description Trunk to 4Fun-Pl Gig0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 5,30,50,60,99
 no shutdown
interface FastEthernet0/1
 description PCC (STAFF)
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
interface FastEthernet0/21
 description AP1-Pl (FlexConnect)
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 5
 switchport trunk allowed vlan 5,50,60
 spanning-tree portfast trunk
 no shutdown
interface range FastEthernet0/3 - 15 , FastEthernet0/17 - 20 , FastEthernet0/22 - 24
 description Unused
 switchport mode access
 switchport access vlan 999
 shutdown
!
interface Vlan99
 description MGMT
 ip address 10.2.99.11 255.255.255.0
 no shutdown
exit
ip default-gateway 10.2.99.1
end
copy running-config startup-config
```
> 🔎 Neste switch (modelo com ISL/dot1Q) o `switchport trunk encapsulation dot1q` é obrigatório antes do `switchport mode trunk`; sem ele aparece *"trunk encapsulation is Auto"* e o trunk não é criado. Num 2960 a linha dá erro e pode ser ignorada.
> A VLAN 40 e a Fa0/16 (telefone) ficam para o passo 3, porque são a alteração pedida na Part 3.
> ✅ A porta do AP é **trunk com native 5**: o AP recebe o IP na VLAN 5 (sem tag) e, em FlexConnect, entrega o tráfego wireless nas VLAN 50/60 (com tag).

### Passo 3 – VLAN 40, trunk e porta do telefone (Part 3 Step 3)
```
configure terminal
vlan 40
 name VOIP
exit
interface FastEthernet0/2
 description Trunk to 4Fun-Pl Gig0/1
 switchport trunk allowed vlan add 40
exit
interface FastEthernet0/16
 description IP Phone 2001
 switchport mode access
 switchport access vlan 30
 switchport voice vlan 40
 mls qos trust cos
 spanning-tree portfast
end
show vlan brief
show interfaces trunk
show interfaces fa0/16 switchport
```
> ✅ O `allowed vlan add 40` só é preciso se o SRWE limitava as VLANs do trunk. Se não limitava, o comando não faz mal.
> 🔎 O telefone 2001 não tem PC atrás. `access vlan 30` + `voice vlan 40` permite ligar um PC ao telefone; só `access vlan 40` também funciona.

### Passo 4 – Confirmar as outras portas (vêm do SRWE)
```
show interfaces status
show running-config interface fa0/1
show running-config interface fa0/21
```
- Fa0/1 → PCC, access VLAN 30
- Fa0/21 → AP1-Pl: 🔎 **P8** trunk native 5, allowed 5,50,60 (FlexConnect)

### Passo 5 – Comandos comuns (NTP → `10.0.0.1`)
É o bloco do passo 9 do 4Fun-Pl, tal como está (com `snmp-server location Pula-BR`).
> 🔎 **P6** O SW1-Pl precisa de IP de gestão e de `ip default-gateway` (vêm do SRWE). A rede de gestão tem de estar no OSPF (passo 6 do 4Fun-Pl), senão o NTP, o SNMP e o Syslog não chegam a Zagreb.

### Passo 5b – Segurança de camada 2 (SRWE Part 10)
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
ip dhcp snooping vlan 5,30,40,50,60
no ip dhcp snooping information option
ip arp inspection vlan 30
ip arp inspection validate src-mac dst-mac
!
! ---- Fa0/2 trunk para o router (é o servidor DHCP): confiável ----
interface FastEthernet0/2
 switchport nonegotiate
 ip dhcp snooping trust
 ip arp inspection trust
!
! ---- Fa0/1 PC · Fa0/16 telefone (VLAN 30) ----
interface FastEthernet0/1
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 5
 switchport port-security violation shutdown
 switchport port-security aging time 5
 switchport port-security aging type inactivity
 ip dhcp snooping limit rate 5
interface FastEthernet0/16
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 5
 switchport port-security violation shutdown
 switchport port-security aging time 5
 switchport port-security aging type inactivity
 ip dhcp snooping limit rate 5
!
! ---- Fa0/21 AP (trunk FlexConnect): sem port security, só limite de DHCP ----
interface FastEthernet0/21
 switchport nonegotiate
 ip dhcp snooping limit rate 5
end
copy running-config startup-config
```
> ✅ `no ip dhcp snooping information option`: sem isto o switch acrescenta a option 82 e o servidor DHCP do router recusa os pedidos (os PCs deixam de receber IP).

**Verificar:**
```
show port-security
show port-security interface fa0/1
show ip dhcp snooping
show ip dhcp snooping binding
show ip arp inspection vlan 30
show ip arp inspection statistics
show interfaces status err-disabled
```

### Passo 6 – Guardar
```
show ntp associations
copy running-config startup-config
```

---

## 5. AP1-Pl – passo a passo

### Passo 1 – Limpar (Part 1)
```
debug capwap console cli
! password por defeito: Cisco
clear capwap private-config
reload
```

### Passo 2 – Confirmar no WLC de Zagreb
`show ap summary` no WLC1-Zg: o AP1-Pl tem de estar registado (chega lá pelo túnel), em modo **FlexConnect**.
> 🔎 **P8** O pool DHCP da VLAN 5 de Pula precisa de forma de chegar ao WLC (option 43 com o IP do WLC, ou AP *primed*). Confirma que já vem do SRWE.

---

## 6. Testes finais de Pula

| Teste | De → Para | Resultado esperado |
|---|---|---|
| Túneis | 4Fun-Pl → 10.0.0.1 / 10.0.0.10 | OK |
| Conectividade | PCC → PCA (Zagreb) / PCD (Split) | OK |
| Internet | PCC → 8.8.8.8 · 4Fun-Pl `ping 8.8.8.8 source Lo0` | OK |
| GUEST | portátil GUEST → 8.8.8.8 / → PCC | OK / falha |
| VoIP | VLAN 40 → Internet / chamada 2001 → 1001 / 3001 | falha / OK |
| SSH | PCC (STAFF) → 4Fun-Pl / portátil GUEST → 4Fun-Pl | OK / recusado |
| NTP | `show ntp associations` | `*` sincronizado |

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

**Só no router (4Fun-Pl)**: endurecer a interface virada para a ISEP ACADEMY:
```
configure terminal
interface GigabitEthernet0/0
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
| 4Fun-Pl | ☐ | ☐ |
| SW1-Pl | ☐ | ☐ |

> O WLC e os APs não entram aqui: o WLC já pede utilizador e password desde o wizard, e os APs são geridos pelo WLC.
