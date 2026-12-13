# Zagreb – HQ · Passo a passo por máquina

Ficheiro **completo** para Zagreb: tem tudo o que é preciso para configurar as máquinas desta cidade, incluindo os comandos comuns (fuso, NTP, SNMP, Syslog, SSH).
As presunções (**P#**) e as inconsistências do enunciado (**E#**) estão explicadas no [`Decisoes_e_Presuncoes_v2.md`](../Decisoes_e_Presuncoes_v2.md).

**Máquinas:** RT1-Zg · MLS1-Zg · MLS2-Zg · SW1-Zg · SW2-Zg · DHCP-Server (CUCME) · WLC1-Zg · AP1-Zg · Server 1 (LibreNMS) · PC ADMIN (Ansible)

> **Legenda:** 🔎 **PRESUMIDO** (confirma) · ⚠️ **ENUNCIADO** (inconsistência e o que foi feito) · ✅ **BOA PRÁTICA**
> 🔎 **(P16)** Nas MLS as interfaces podem ser `FastEthernet0/X`; no 4221 são `Gig0/0/X`. Ajusta pelo `show ip interface brief`.

---

## 0. Topologia de Zagreb

```
                    ISEP ACADEMY
                         │ Gig0/2 (DHCP)
                      RT1-Zg ──── Tunnel0 → Pula (10.0.0.1/30)
                   Gig0/0│ │Gig0/1  └─ Tunnel1 → Split (10.0.0.5/30)
                 Gig0/1  │ │  Gig0/1
               MLS1-Zg ══Po1 (Gig0/2-3)══ MLS2-Zg
           Gig0/5 │   Gig0/4 ╲   ╱ Gig0/4   │ Gig0/5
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

## 1. Valores a preencher para Zagreb

**Do SRWE (antes do lab):**

| Placeholder | Valor |
|---|---|
| `<ZG_Vnn_NET> <ZG_Vnn_MASK> <ZG_Vnn_WC>` (nn = 5,10,20,30,40,50,60) | |
| `<ZG_Vnn_GW>` (IP virtual HSRP) | |
| `<ZG_Vnn_GW_MLS1>` / `<ZG_Vnn_GW_MLS2>` (IPs reais das SVIs) | |
| `<ZG_VMGMT>` e `<ZG_VMGMT_GW_MLS1/2>` (se existir gestão) | |
| `<ZG_RT1_G00>` / `<ZG_MLS1_UP>` (link RT1–MLS1) | |
| `<ZG_RT1_G01>` / `<ZG_MLS2_UP>` (link RT1–MLS2) | |
| `<ZG_SUM_NET> <ZG_SUM_WC>` · `<PL_SUM_NET> <PL_SUM_WC>` · `<ST_SUM_NET> <ST_SUM_WC>` | |
| `<PL_V30_NET/WC>` · `<ST_V30_NET/WC>` (para a ACL de SSH) | |
| `<PL_V40_GW>` · `<ST_V40_GW>` (para os dial-peers) | |
| `<IP_SRV1>` · `<IP_DHCP_SRV>` · `<DNS>` · `<PASSWORD>` · `<ENABLE_PASSWORD>` | |

**No dia:**

| Placeholder | Onde ver |
|---|---|
| `<PUB_ZG>`, `<GW_ISP_ZG>` | RT1-Zg: `show ip interface brief`, `show dhcp lease` |
| `<PUB_PL>`, `<PUB_ST>` | pedir a quem está em Pula/Split (ou `show ip int brief` lá) |
| `<ISEP_NET> <ISEP_WC>` | rede da Gig0/2 do RT1-Zg |
| `<NTP_EXTERNO>` | professor (ou `pt.pool.ntp.org`) |
| `<MAC_TEL_1001>`, `<MAC_TEL_1002>` | DHCP-Server: `show ephone` |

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

### Passo 2 – Colar a config do SRWE (Part 2)
Colar a running-config do SRWE e depois `copy running-config startup-config`.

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
 network <ZG_RT1_G00> 0.0.0.0 area 0
 network <ZG_RT1_G01> 0.0.0.0 area 0
 default-information originate
end
show ip ospf neighbor
```
**Só quando os 4 vizinhos (MLS1, MLS2, RT1-Pl, RT1-St) estiverem FULL:**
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
 permit <ZG_SUM_NET> <ZG_SUM_WC>
 permit <PL_SUM_NET> <PL_SUM_WC>
 permit <ST_SUM_NET> <ST_SUM_WC>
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
ip nat inside source static tcp <IP_DHCP_SRV> 80  interface GigabitEthernet0/2 80
ip nat inside source static tcp <IP_DHCP_SRV> 443 interface GigabitEthernet0/2 443
ip nat inside source static tcp <IP_DHCP_SRV> 22  interface GigabitEthernet0/2 22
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
> 🔎 Se `<NTP_EXTERNO>` for um nome: `ip domain lookup` + `ip name-server <DNS>`.

### Passo 8 – Comandos comuns (fuso, SNMP, Syslog, SSH) (Parts 7/9/10c/10d)
```
configure terminal
clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00
service timestamps log datetime msec localtime show-timezone
service timestamps debug datetime msec localtime show-timezone
!
ip access-list standard SNMP-SRV1
 permit host <IP_SRV1>
 deny any log
exit
snmp-server community cisco RO SNMP-SRV1
snmp-server location Zagreb-HQ
snmp-server contact admin@croatia.local
snmp-server enable traps
snmp-server host <IP_SRV1> version 2c cisco
logging host <IP_SRV1>
logging trap informational
logging on
!
ip access-list standard SSH-ADMIN-STAFF
 remark ADMIN Zagreb
 10 permit <ZG_V20_NET> <ZG_V20_WC>
 remark STAFF Zagreb / Pula / Split
 20 permit <ZG_V30_NET> <ZG_V30_WC>
 30 permit <PL_V30_NET> <PL_V30_WC>
 40 permit <ST_V30_NET> <ST_V30_WC>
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
> ✅ O template SDM tem de suportar routing. Se não suportar: `sdm prefer default` (3560) / `sdm prefer advanced` (3650) + `reload`.

### Passo 2 – Colar a config do SRWE (Part 2)
Colar e `copy running-config startup-config`. Confirmar: `show etherchannel summary`, `show standby brief`, `show interfaces trunk`.

### Passo 3 – Confirmar o DHCP relay da VLAN 40 (Part 7)
```
show running-config interface Vlan40
! tem de ter: ip helper-address <IP_DHCP_SRV>   (se não tiver:)
configure terminal
interface Vlan40
 ip helper-address <IP_DHCP_SRV>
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
 no passive-interface GigabitEthernet0/1
 network <ZG_MLS1_UP> 0.0.0.0 area 0
 network <ZG_V5_GW_MLS1> 0.0.0.0 area 0
 network <ZG_V10_GW_MLS1> 0.0.0.0 area 0
 network <ZG_V20_GW_MLS1> 0.0.0.0 area 0
 network <ZG_V30_GW_MLS1> 0.0.0.0 area 0
 network <ZG_V40_GW_MLS1> 0.0.0.0 area 0
 network <ZG_V50_GW_MLS1> 0.0.0.0 area 0
 network <ZG_V60_GW_MLS1> 0.0.0.0 area 0
 ! se existir VLAN de gestão:
 network <ZG_VMGMT_GW_MLS1> 0.0.0.0 area 0
end
show ip ospf neighbor
```
**Só depois de FULL com o RT1-Zg:**
```
configure terminal
do show running-config | include ip route
! no ip route 0.0.0.0 0.0.0.0 <ZG_RT1_G00>
end
show ip route
```
> 🔎 **P4** Gig0/1 é uma porta L3 (`no switchport`). · ✅ Usam-se os IPs **reais** das SVIs, não o IP virtual HSRP.

### Passo 5 – Comandos comuns (NTP → `<ZG_RT1_G00>`)
```
configure terminal
clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00
service timestamps log datetime msec localtime show-timezone
service timestamps debug datetime msec localtime show-timezone
ntp server <ZG_RT1_G00>
!
ip access-list standard SNMP-SRV1
 permit host <IP_SRV1>
 deny any log
exit
snmp-server community cisco RO SNMP-SRV1
snmp-server location Zagreb-HQ
snmp-server contact admin@croatia.local
snmp-server enable traps
snmp-server host <IP_SRV1> version 2c cisco
logging host <IP_SRV1>
logging trap informational
logging on
!
ip access-list standard SSH-ADMIN-STAFF
 10 permit <ZG_V20_NET> <ZG_V20_WC>
 20 permit <ZG_V30_NET> <ZG_V30_WC>
 30 permit <PL_V30_NET> <PL_V30_WC>
 40 permit <ST_V30_NET> <ST_V30_WC>
 100 deny any log
exit
line vty 0 15
 transport input ssh
 login local
 access-class SSH-ADMIN-STAFF in
end
```

### Passo 6 – ACLs GUEST e VoIP (Part 10a/b)
```
configure terminal
ip access-list extended GUEST-IN
 remark DHCP e DNS
 permit udp any any eq bootps
 permit udp any any eq domain
 remark Bloquear redes internas
 deny ip any <ZG_SUM_NET> <ZG_SUM_WC>
 deny ip any <PL_SUM_NET> <PL_SUM_WC>
 deny ip any <ST_SUM_NET> <ST_SUM_WC>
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
 permit ip any <ZG_SUM_NET> <ZG_SUM_WC>
 permit ip any <PL_SUM_NET> <PL_SUM_WC>
 permit ip any <ST_SUM_NET> <ST_SUM_WC>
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

### Passo 1 – Limpar · Passo 2 – Colar SRWE · Passo 3 – Confirmar o helper da VLAN 40
Iguais aos da MLS1 (passos 1, 2 e 3).

### Passo 4 – OSPF (Part 5)
```
configure terminal
ip routing
router ospf 100
 router-id 5.5.5.5
 passive-interface default
 no passive-interface GigabitEthernet0/1
 network <ZG_MLS2_UP> 0.0.0.0 area 0
 network <ZG_V5_GW_MLS2> 0.0.0.0 area 0
 network <ZG_V10_GW_MLS2> 0.0.0.0 area 0
 network <ZG_V20_GW_MLS2> 0.0.0.0 area 0
 network <ZG_V30_GW_MLS2> 0.0.0.0 area 0
 network <ZG_V40_GW_MLS2> 0.0.0.0 area 0
 network <ZG_V50_GW_MLS2> 0.0.0.0 area 0
 network <ZG_V60_GW_MLS2> 0.0.0.0 area 0
 ! se existir VLAN de gestão:
 network <ZG_VMGMT_GW_MLS2> 0.0.0.0 area 0
end
show ip ospf neighbor
```
**Só depois de FULL com o RT1-Zg:**
```
configure terminal
do show running-config | include ip route
! no ip route 0.0.0.0 0.0.0.0 <ZG_RT1_G01>
end
```

### Passo 5 – Comandos comuns (NTP → `<ZG_RT1_G01>`)
É o bloco do passo 5 da MLS1, trocando **apenas** a linha do NTP:
```
ntp server <ZG_RT1_G01>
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

### Passo 2 – Colar a config do SRWE (Part 2)
Colar e `copy running-config startup-config`.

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

### Passo 4 – Comandos comuns (NTP → `<ZG_RT1_G00>`)
É o bloco do passo 5 da MLS1-Zg, tal como está (o NTP também é `<ZG_RT1_G00>`).

### Passo 5 – Guardar
```
show ntp associations
copy running-config startup-config
```

---

## 7. SW2-Zg – passo a passo

### Passo 1 – Limpar · Passo 2 – Colar SRWE
Iguais aos do SW1-Zg.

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

### Passo 4 – Comandos comuns (NTP → `<ZG_RT1_G01>`)
É o bloco do passo 5 da MLS1-Zg, com `ntp server <ZG_RT1_G01>`.

### Passo 5 – Guardar
`copy running-config startup-config`

---

## 8. DHCP-Server (CUCME) – passo a passo

### Passo 1 – Limpar · Passo 2 – Colar SRWE
```
enable
erase startup-config
reload
```
Colar a config do SRWE e fazer `copy running-config startup-config`.

### Passo 3 – Confirmar a rota por defeito (NÃO remover na Part 5)
```
show running-config | include ip route
! tem de existir:  ip route 0.0.0.0 0.0.0.0 <ZG_V10_GW>   (se não existir:)
configure terminal
ip route 0.0.0.0 0.0.0.0 <ZG_V10_GW>
end
```
> ⚠️ **E13** O DHCP-Server não corre OSPF. Sem esta rota não responde ao port forwarding nem às outras cidades.

### Passo 4 – HTTP / HTTPS / SSH (Part 6d)
```
configure terminal
ip domain-name croatia.local
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
username admin privilege 15 secret <PASSWORD>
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
ip dhcp excluded-address <ZG_V40_GW>
ip dhcp excluded-address <ZG_V40_GW_MLS1>
ip dhcp excluded-address <ZG_V40_GW_MLS2>
ip dhcp pool VOICE
 network <ZG_V40_NET> <ZG_V40_MASK>
 default-router <ZG_V40_GW>
 dns-server <DNS>
 option 150 ip <IP_DHCP_SRV>
 lease 7
exit
telephony-service
 max-ephones 64
 max-dn 128
 ip source-address <IP_DHCP_SRV> port 2000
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
 session-target ipv4:<PL_V40_GW>
exit
dial-peer voice 3000 voip
 description OUTGOING CALLS SPLIT
 destination-pattern 3...
 session-target ipv4:<ST_V40_GW>
exit
telephony-service
 create cnf-files
end
```
**Verificar:** `show ephone registered`, `show ip dhcp binding`, `show dial-peer voice summary`; ligar 1001 → 1002 e 1001 → 2001 / 3001.
> ⚠️ **E7** Em Zagreb o CME não é o gateway da VLAN 40, por isso `default-router` = `<ZG_V40_GW>` e `option 150` / `ip source-address` = `<IP_DHCP_SRV>`.
> ⚠️ **E8/E9/E11** 2 dial-peers, `tftp-server` acrescentado, `lease 7`. · ✅ Exclui também os IPs reais das duas MLS.
> 🔎 Se o SRWE já tinha um pool para a VLAN 40, acrescenta só `option 150` a esse pool. Se o `load` falhar, tira a extensão `.sbin`.

### Passo 6 – Testar o port forwarding (Part 6e) – ANTES das ACLs
A partir de um PC na rede ISEP ACADEMY: abrir `http://<PUB_ZG>` e `https://<PUB_ZG>`, e fazer `ssh admin@<PUB_ZG>`.

### Passo 7 – Comandos comuns (NTP → `<ZG_RT1_G00>`) + exceção de SSH da ISEP
É o bloco do passo 5 da MLS1-Zg (NTP `<ZG_RT1_G00>`), e **depois**:
```
configure terminal
ip access-list standard SSH-ADMIN-STAFF
 remark ISEP ACADEMY - so para o port forwarding da Part 6
 50 permit <ISEP_NET> <ISEP_WC>
end
show access-lists SSH-ADMIN-STAFF
```
> ⚠️ **E5** A Parte 6e (SSH de fora) e a 10d (SSH só de ADMIN/STAFF) contradizem-se, porque o NAT estático não muda a origem. Exceção **só** para a rede da ISEP e **só** neste equipamento (não `permit any`). 🔎 **P14** Confirma `<ISEP_NET>`.
> Repete o teste do passo 6: o `ssh admin@<PUB_ZG>` tem de continuar a funcionar.

### Passo 8 – Guardar
`copy running-config startup-config`

---

## 9. WLC1-Zg – passo a passo

### Passo 1 – Limpar (Part 1)
CLI: `clear config` → `reset system` (ou "Recover-Config" no boot). Depois, configuração inicial / colar a config do SRWE.

### Passo 2 – SNMP, Syslog e NTP (Parts 8/9/10c)
```
config snmp version v2c enable
config snmp community delete public
config snmp community delete private
config snmp community create cisco
config snmp community accessmode ro cisco
config snmp community ipaddr <IP_SRV1> 255.255.255.255 cisco
config snmp community mode enable cisco
config syslog <IP_SRV1>
config logging syslog level informational
config time ntp server 1 <ZG_RT1_G01>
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
2. Placa da VM em **Bridged Adapter** na placa ligada ao SW1-Zg Fa0/2. **IP da VM = `<IP_SRV1>`**, gateway `<ZG_V10_GW>`.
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
RT1-Zg ansible_host=<ZG_RT1_G00>
RT1-Pl ansible_host=10.0.0.2
RT1-St ansible_host=10.0.0.6
DHCP-SRV ansible_host=<IP_DHCP_SRV>

[switches]
MLS1-Zg ansible_host=<ZG_MLS1_MGMT>
MLS2-Zg ansible_host=<ZG_MLS2_MGMT>
SW1-Zg ansible_host=<ZG_SW1_MGMT>
SW2-Zg ansible_host=<ZG_SW2_MGMT>
SW1-Pl ansible_host=<PL_SW1_MGMT>
SW1-St ansible_host=<ST_SW1_MGMT>

[cisco:children]
routers
switches

[cisco:vars]
ansible_connection=ansible.netcommon.network_cli
ansible_network_os=cisco.ios.ios
ansible_user=admin
ansible_password=<PASSWORD>
ansible_become=yes
ansible_become_method=enable
ansible_become_password=<ENABLE_PASSWORD>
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
| GUEST | portátil GUEST → 8.8.8.8 / → `<IP_DHCP_SRV>` | OK / falha |
| VoIP | VLAN 40 → Internet / chamada 1001 → 2001 | falha / OK |
| SSH | PCA (ADMIN) ou PCB (STAFF) → MLS1 / portátil GUEST → MLS1 | OK / recusado |
| Port forwarding | PC ISEP → `http(s)://<PUB_ZG>`, `ssh admin@<PUB_ZG>` | OK |
| HSRP | `show standby brief` nas MLS | 1 Active + 1 Standby por VLAN |
| NTP | `show ntp associations` em todos | `*` sincronizado |
| SNMP/Syslog | LibreNMS | todos os equipamentos visíveis e com logs |
