# CCNAv7 ENSA – Final Exam (Zagreb · Pula · Split)

Continuação do projeto SRWE. A empresa croata tem a sede em **Zagreb (HQ)** e duas filiais, **Pula** e **Split**.
Neste projeto as ligações entre localizações passam a ser **túneis GRE sobre IPSec**. Cada RT1 recebe o endereço público por **DHCP da rede ISEP ACADEMY** (Gig0/2 no RT1-Zg; Gig0/0 no 4Fun-Pl e no Grila-ST, que só têm Gig0/0 e Gig0/1).

| Pasta / ficheiro | Conteúdo |
|---|---|
| `README_v5.md` | Endereçamento, variáveis, parâmetros globais, comandos comuns, Partes 1, 2 e 11 e o que preencher antes de começar (2.5) |
| `Zagreb/Zagreb_v5.md` | RT1-Zg, MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, DHCP-Server (CUCME), WLC, AP, Server 1, Ansible |
| `Pula/Pula_v5.md` | 4Fun-Pl (CUCME), SW1-Pl, AP1-Pl |
| `Split/Split_v5.md` | Grila-ST (CUCME, RT1-St na topologia), SW1-St, AP1-St |
| `Decisoes_e_Presuncoes_v5.md` | Inconsistências (E#), boas práticas (B#), presunções (P#) |

> **Como usar (v5):** o endereçamento já está preenchido com um plano de exemplo (secção 2.3). Só faltam os valores do dia (secção 2.5), que continuam como *placeholders* `<ASSIM>`. Faz *Find & Replace* (Ctrl+H no VS Code) e procura `<` para ver o que falta.

> **Legenda dos avisos ao longo dos ficheiros:**
> 🔎 **PRESUMIDO** – não está no enunciado ou não se lê bem no desenho; confirma antes de aplicar.
> ⚠️ **ENUNCIADO** – o enunciado (ou um anexo) é inconsistente ou está tecnicamente errado; diz o que foi feito e porquê.
> ✅ **BOA PRÁTICA** – não é pedido explicitamente, mas é necessário para funcionar bem.
>
> O enunciado pode ter erros **de propósito**. Nesses casos segue-se sempre a forma tecnicamente correta da CCNA, e a decisão fica explicada (`Decisoes_e_Presuncoes_v5.md`).

---

## 1. Topologia (resumo)

```
                      ISEP ACADEMY (Internet / DHCP)
              Gig0/2 │           Gig0/0 │           Gig0/0 │
                  RT1-Zg            4Fun-Pl             Grila-ST
   Túneis GRE/IPSec: Zg–Pl (Tunnel0)  ·  Zg–St (Tunnel1)  ·  Pl–St (Tunnel1 em Pula / Split)

   Zagreb:  RT1-Zg Gig0/0 ── Gi1/0/1 MLS1-Zg ══ Po1 (Gi1/0/2-3) ══ MLS2-Zg Gi1/0/1 ── Gig0/1 RT1-Zg
            MLS1 Gi1/0/5 ── Gig0/2 SW1-Zg   MLS2 Gi1/0/4 ── Gig0/1 SW1-Zg
            MLS1 Gi1/0/4 ── Gig0/1 SW2-Zg   MLS2 Gi1/0/5 ── Gig0/2 SW2-Zg
   Pula:    4Fun-Pl Gig0/1 ── Fa0/2 SW1-Pl  (Lo0, Lo2 no router)
   Split:   Grila-ST Gig0/1 ── Fa0/2 SW1-St  (Lo0, Lo2 no router)
```

| Local | Router | Switch de acesso | Portas relevantes |
|---|---|---|---|
| Zagreb | RT1-Zg (Gig0/0→MLS1 Gi1/0/1, Gig0/1→MLS2 Gi1/0/1) | SW1-Zg, SW2-Zg | SW1 **Fa0/1 DHCP-SRV**, **Fa0/2 Server 1**, Fa0/10 PCA + telefone 1001 · SW2 Fa0/20 PCB + telefone 1002, Fa0/21 AP1-Zg, Fa0/23 WLC |
| Pula | 4Fun-Pl (Gig0/1→SW1-Pl Fa0/2) | SW1-Pl | Fa0/1 PCC, Fa0/16 telefone 2001, Fa0/21 AP1-Pl |
| Split | Grila-ST (Gig0/1→SW1-St Fa0/2) | SW1-St | Fa0/1 PCD, Fa0/16 telefone 3001, Fa0/21 AP1-St |

> 🔎 **PRESUMIDO – portas:** as portas de Zagreb foram lidas do desenho do enunciado (resolução baixa). As portas de Pula e Split foram confirmadas. Verifica tudo no lab com `show cdp neighbors` e `show mac address-table`.

> 🔎 **(P22) MLS = C3750E-24PD (IOS 15.2(4)E10):** as portas das MLS chamam-se **Gi1/0/X** (GigabitEthernet1/0/1–24). A Gi0/X do desenho do enunciado = Gi1/0/X.

---

## 2. Endereçamento

### 2.1 Túneis IPSec (fixos, enunciado)

| Ligação | Sub-rede | Lado A | Lado B |
|---|---|---|---|
| Zagreb–Pula | 10.0.0.0/30 | RT1-Zg Tunnel0 **10.0.0.1** | 4Fun-Pl Tunnel0 **10.0.0.2** |
| Zagreb–Split | 10.0.0.4/30 | RT1-Zg Tunnel1 **10.0.0.5** | Grila-ST Tunnel0 **10.0.0.6** |
| Pula–Split | 10.0.0.8/30 | 4Fun-Pl Tunnel1 **10.0.0.9** | Grila-ST Tunnel1 **10.0.0.10** |

> 🔎 **PRESUMIDO – que lado fica com o 1.º IP:** o enunciado só dá as sub-redes. O primeiro IP ficou com a sede (Zagreb) e, no par Pula–Split, com Pula. Se no SRWE estava ao contrário, mantém o do SRWE.

### 2.2 Interfaces dos routers de fronteira

| Dispositivo | Interface | Endereço IP | Prefixo | Descrição | Gateway |
|---|---|---|---|---|---|
| RT1-Zg | Gig0/2 | DHCP from ISEP ACADEMY (`<PUB_ZG>`) | (DHCP) | Internet Connection | `<GW_ISP_ZG>` |
| RT1-Zg | Tunnel0 | 10.0.0.1 | /30 | VPN Zagreb-Pula | N/A |
| RT1-Zg | Tunnel1 | 10.0.0.5 | /30 | VPN Zagreb-Split | N/A |
| 4Fun-Pl | Gig0/0 | DHCP from ISEP ACADEMY (`<PUB_PL>`) | (DHCP) | Internet Connection | `<GW_ISP_PL>` |
| 4Fun-Pl | Tunnel0 | 10.0.0.2 | /30 | VPN Pula-Zagreb | N/A |
| 4Fun-Pl | Tunnel1 | 10.0.0.9 | /30 | VPN Pula-Split | N/A |
| Grila-ST | Gig0/0 | DHCP from ISEP ACADEMY (`<PUB_ST>`) | (DHCP) | Internet Connection | `<GW_ISP_ST>` |
| Grila-ST | Tunnel0 | 10.0.0.6 | /30 | VPN Split-Zagreb | N/A |
| Grila-ST | Tunnel1 | 10.0.0.10 | /30 | VPN Split-Pula | N/A |

> ⚠️ **ENUNCIADO – IPs públicos por DHCP:** os túneis dependem destes IPs. Se a concessão DHCP mudar (por exemplo, depois de um reload), tens de atualizar `tunnel destination`, `crypto isakmp key … address`, `set peer` e as ACLs de crypto. Regista-os com `show ip interface brief` e `show dhcp lease`. Pergunta ao professor se os IPs estão reservados.

### 2.3 Redes internas – plano de endereçamento (v5)

> 🔎 **PRESUMIDO (P1) – plano de exemplo, feito com as regras da CCNA:** os valores do SRWE não estavam disponíveis, por isso este plano foi criado de raiz:
> - **Redes privadas RFC 1918** em **10.0.0.0/8**, um bloco /16 por cidade: Zagreb **10.1.0.0/16**, Pula **10.2.0.0/16**, Split **10.3.0.0/16**. Cada cidade resume-se numa só linha (NAT, ACLs).
> - **Fácil de ler:** o 3.º octeto = n.º da VLAN (VLAN 30 → 10.x.**30**.0/24). O gateway é sempre o **.1**; em Zagreb .1 = IP virtual HSRP, .2 = MLS1, .3 = MLS2.
> - **Loopbacks com a máscara à medida do n.º de utilizadores (VLSM):** 250 users → /24 (254 hosts) · 100 users → /25 (126) · 50 users → /26 (62).
> - **Links ponto a ponto em /30** (2 hosts), no fim do bloco (10.1.255.x).
> - **Não se usa 172.16.0.0/12**, porque a rede da ISEP usa 172.16.x (o servidor do firmware é 172.16.208.100). Um sumário a incluir a rede da ISEP partia a Internet da GUEST.
> - **Os túneis 10.0.0.0/28 ficam fora dos três blocos.**
>
> ⚠️ **IMPORTANTE:** a Part 2 manda carregar a config do **SRWE**. Se o teu SRWE tinha outros endereços, usa os do SRWE (ficheiros **v2**, com placeholders). Se configurares tudo de raiz, usa este plano (ficheiros **v5**).

**Zagreb – HQ** (bloco 10.1.0.0/16)

| Rede | VLAN / Int. | Rede / máscara | Gateway (HSRP) | MLS1 | MLS2 |
|---|---|---|---|---|---|
| AP | VLAN 5 | 10.1.5.0 /24 | 10.1.5.1 | 10.1.5.2 | 10.1.5.3 |
| SERVERS | VLAN 10 | 10.1.10.0 /24 | 10.1.10.1 | 10.1.10.2 | 10.1.10.3 |
| ADMIN | VLAN 20 | 10.1.20.0 /24 | 10.1.20.1 | 10.1.20.2 | 10.1.20.3 |
| STAFF | VLAN 30 | 10.1.30.0 /24 | 10.1.30.1 | 10.1.30.2 | 10.1.30.3 |
| VOIP | VLAN 40 | 10.1.40.0 /24 | 10.1.40.1 | 10.1.40.2 | 10.1.40.3 |
| WIRELESS | VLAN 50 | 10.1.50.0 /24 | 10.1.50.1 | 10.1.50.2 | 10.1.50.3 |
| GUEST | VLAN 60 | 10.1.60.0 /24 | 10.1.60.1 | 10.1.60.2 | 10.1.60.3 |
| Gestão / native | VLAN 99 | 10.1.99.0 /24 | 10.1.99.1 | 10.1.99.2 | 10.1.99.3 |
| RT1-Zg ↔ MLS1 | Gig0/0 ↔ Gi1/0/1 | 10.1.255.0 /30 | – | RT1 10.1.255.1 · MLS1 10.1.255.2 | |
| RT1-Zg ↔ MLS2 | Gig0/1 ↔ Gi1/0/1 | 10.1.255.4 /30 | – | | RT1 10.1.255.5 · MLS2 10.1.255.6 |

| Equipamento | IP | Rede |
|---|---|---|
| DHCP-Server (CUCME) | 10.1.10.10 /24, gw 10.1.10.1 | VLAN 10 |
| Server 1 (LibreNMS, VM) | 10.1.10.20 /24, gw 10.1.10.1 | VLAN 10 |
| WLC1-Zg (gestão) | 10.1.10.30 /24, gw 10.1.10.1 | VLAN 10 |
| SW1-Zg | 10.1.99.11 /24, gw 10.1.99.1 | VLAN 99 |
| SW2-Zg | 10.1.99.12 /24, gw 10.1.99.1 | VLAN 99 |
| PCA / PCB, telefones, APs, wireless | DHCP | V20 / V30 / V40 / V5 / V50 / V60 |

**Pula – BR** (bloco 10.2.0.0/16)

| Rede | VLAN / Int. | Rede / máscara | Gateway (4Fun-Pl) |
|---|---|---|---|
| Engineering (250 users) | Lo0 | 10.2.100.0 /24 (255.255.255.0) | 10.2.100.1 |
| ~~Design~~ → **VOIP** | ~~Lo1~~ → **Gig0/1.40** | 10.2.40.0 /24 | 10.2.40.1 |
| Communication (100 users) | Lo2 | 10.2.102.0 /25 (255.255.255.128) | 10.2.102.1 |
| AP | Gig0/1.5 | 10.2.5.0 /24 | 10.2.5.1 |
| STAFF | Gig0/1.30 | 10.2.30.0 /24 | 10.2.30.1 |
| WIRELESS | Gig0/1.50 | 10.2.50.0 /24 | 10.2.50.1 |
| GUEST | Gig0/1.60 | 10.2.60.0 /24 | 10.2.60.1 |
| Gestão / native | Gig0/1.99 | 10.2.99.0 /24 | 10.2.99.1 (SW1-Pl = 10.2.99.11) |

**Split – BR** (bloco 10.3.0.0/16)

| Rede | VLAN / Int. | Rede / máscara | Gateway (Grila-ST) |
|---|---|---|---|
| Multimedia (50 users) | Lo0 | 10.3.100.0 /26 (255.255.255.192) | 10.3.100.1 |
| ~~Design~~ → **VOIP** | ~~Lo1~~ → **Gig0/1.40** | 10.3.40.0 /24 | 10.3.40.1 |
| Communication (100 users) | Lo2 | 10.3.102.0 /25 (255.255.255.128) | 10.3.102.1 |
| AP | Gig0/1.5 | 10.3.5.0 /24 | 10.3.5.1 |
| STAFF | Gig0/1.30 | 10.3.30.0 /24 | 10.3.30.1 |
| WIRELESS | Gig0/1.50 | 10.3.50.0 /24 | 10.3.50.1 |
| GUEST | Gig0/1.60 | 10.3.60.0 /24 | 10.3.60.1 |
| Gestão / native | Gig0/1.99 | 10.3.99.0 /24 | 10.3.99.1 (SW1-St = 10.3.99.11) |

> 🔎 **Split, Lo2 "Communication (100 users)":** não se lê bem no enunciado. Confirma o nome e o n.º de utilizadores; se for diferente, ajusta a máscara (VLSM).
> 🔎 **VLAN 40 de Pula/Split:** é a rede da antiga Lo1 (Design). Neste plano a Lo1 era 10.x.40.0/24, por isso a VLAN 40 fica com essa rede, e chega para os telefones.

### 2.4 Variáveis que continuam por preencher

| Placeholder | Valor | Quando |
|---|---|---|
| `<PUB_ZG>`, `<PUB_PL>`, `<PUB_ST>` | IP público de cada RT1 (Gig0/2 no Zg, Gig0/0 em Pula e Split; DHCP) | no dia |
| `<GW_ISP_ZG>`, `<GW_ISP_PL>`, `<GW_ISP_ST>` | gateway recebido por DHCP | no dia |
| `<ISEP_NET> <ISEP_WC>` | rede da ISEP ACADEMY (só para a linha opcional de SSH no DHCP-Server, E5) | no dia, se for preciso |
| `<NTP_EXTERNO>` | servidor NTP externo | no dia (professor) |
| `<MAC_TEL_1001>` … `<MAC_TEL_3001>` | MAC de cada telefone | no dia (`show ephone`) |

Já preenchidos neste plano: DNS dos pools = **8.8.8.8** · VLAN de gestão = **99** em todos os locais · passwords no padrão das aulas Cisco: utilizador `cisco` / **classclass**, enable secret **classclass**, Wi-Fi WIRELESS **cisco12345**, GUEST **guest12345** (o WPA2 exige mínimo 8 caracteres).

### 2.5 Antes de começar

- **Antes do lab:** nada a preencher (passwords já definidas: utilizador `cisco`, password e enable `classclass`). Se no SRWE usaste outras, troca-as com *Find & Replace*.
- **No dia (depois da Part 3):**
  - `<PUB_ZG>`, `<PUB_PL>`, `<PUB_ST>` → `show ip interface brief` em cada RT1
  - `<GW_ISP_ZG>`, `<GW_ISP_PL>`, `<GW_ISP_ST>` → `show dhcp lease`
  - `<ISEP_NET> <ISEP_WC>` → rede da Gig0/2 do RT1-Zg
  - `<NTP_EXTERNO>` → perguntar ao professor
  - `<MAC_TEL_1001>`, `<MAC_TEL_1002>`, `<MAC_TEL_2001>`, `<MAC_TEL_3001>` → `show ephone` depois de ligar os telefones

> ✅ Depois do Find & Replace, procura `<` nos ficheiros (Ctrl+F). Se ainda aparecer algum placeholder num bloco de comandos, falta preencher.

> Se as redes de um local não couberem num único sumário, troca a linha `<XX_SUM_…>` por uma linha por rede. Se o esquema inteiro couber num só bloco (ex.: 172.16.0.0/16), podes usar uma única linha.
> ⚠️ Confirma que nenhum sumário **inclui a rede da ISEP ACADEMY**. Se incluir, a GUEST deixa de ter Internet e a VoIP passa a ter.

---

## 3. Parâmetros globais

| Item | Valor |
|---|---|
| ISAKMP policy | **100** · AES 128 · SHA · pre-share · DH group 5 |
| Chave Zagreb–Pula | `z4gr3bPvl4` |
| Chave Zagreb–Split | `z4gr3b$pl1t` |
| Chave Pula–Split | `Pvl4$pl1t` |
| Transform set | **TSET** · ESP · AES 128 · SHA |
| Crypto map | **CROATIA** (seq 10 e 20 em cada router) |
| OSPF | processo **100**, área 0, `network <IP-interface> 0.0.0.0` |
| Router-IDs | RT1-Zg 1.1.1.1 · 4Fun-Pl 2.2.2.2 · Grila-ST 3.3.3.3 · MLS1-Zg 4.4.4.4 · MLS2-Zg 5.5.5.5 |
| NAT | ACL standard `NAT-INSIDE` + PAT (overload) na interface da ISEP (Gig0/2 no Zg, Gig0/0 em Pula e Split) |
| Port forwarding (RT1-Zg) | TCP 80, 443, 22 → DHCP-Server |
| CUCME | Zagreb: DHCP-Server · Pula: 4Fun-Pl · Split: Grila-ST |
| Extensões | Zagreb **1001, 1002** · Pula **2001** · Split **3001** |
| NTP | RT1-Zg ← `<NTP_EXTERNO>`; todos os outros ← RT1-Zg |
| SNMP | v2c, comunidade `cisco` RO, só a partir do Server 1 |
| Syslog | `10.1.10.20`, trap informational |
| SSH | só a partir de ADMIN (ZG V20) e STAFF (V30 dos 3 locais), à letra em todos os equipamentos (a Part 6e é testada antes das ACLs, E5) |

> 🔎 **PRESUMIDO – router-IDs:** o enunciado não os define. Foram fixados para a verificação ser previsível e para não mudarem quando o IP DHCP muda.

### Servidor NTP de cada equipamento (`<NTP_ZG>`)

| Equipamentos | `<NTP_ZG>` |
|---|---|
| RT1-Zg | `<NTP_EXTERNO>` |
| MLS1-Zg, SW1-Zg, DHCP-Server | `10.1.255.1` |
| MLS2-Zg, SW2-Zg, WLC | `10.1.255.5` |
| 4Fun-Pl, SW1-Pl | 10.0.0.1 |
| Grila-ST, SW1-St | 10.0.0.5 |

> 🔎 **PRESUMIDO – IP do RT1-Zg usado como servidor NTP:** cada equipamento aponta para o IP do RT1-Zg mais próximo de si. Todos esses IPs são o mesmo router, por isso a hora é a mesma em toda a rede. Se esse link cair, o NTP desse equipamento deixa de sincronizar.

---

## 4. Part 1 – Clear Configs and Reload

| Task | IOS Command |
|---|---|
| Erase the startup-config file on the Routers | `erase startup-config` |
| Reload the Routers | `reload` |
| Erase the startup-config file on the Switches | `erase startup-config` |
| Delete the vlan.dat file on the Switches | `delete flash:vlan.dat` |
| Reload the Switches | `reload` |
| Verify the Switches SDM Template | `show sdm prefer` |
| Clear the WLC Config | `clear config` + `reset system` (ou "Recover-Config" no boot) |
| Clear the APs Config | `clear capwap private-config` + `reload` (ou botão MODE ao ligar) |

**Routers**
```
enable
erase startup-config
reload
! (responder "no" a "save?")
```

**Switches e MLS**
```
enable
erase startup-config
delete flash:vlan.dat
reload
! (responder "no" a "save?")
show sdm prefer
```

> ✅ **BOA PRÁTICA – SDM nas MLS:** o template tem de suportar routing (unicast routes). Na **C3750E** do lab o template por defeito já suporta routing; se mostrar 0 unicast routes: `sdm prefer routing` e `reload` (3560: `sdm prefer default` · 3650: `sdm prefer advanced`).

> Nas APs, o acesso a `clear capwap private-config` exige normalmente `debug capwap console cli` primeiro (password por defeito: `Cisco`).

## 5. Part 2 – Reload Configurations From the Previous Deployment (SRWE)

Colar em cada equipamento a `running-config` final do SRWE (do repositório antigo) e depois:

```
copy running-config startup-config
```

As alterações das Partes 3 a 10 estão em cada pasta de zona.

---

## 6. Comandos comuns a TODOS os equipamentos IOS (Partes 8, 9 e 10)

Aplicar em RT1-Zg, MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, DHCP-Server, 4Fun-Pl, SW1-Pl, Grila-ST e SW1-St, substituindo `<NTP_ZG>` segundo a tabela da secção 3.

```
configure terminal
! ---------- Fuso horário (Annex 2) ----------
clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00
service timestamps log datetime msec localtime show-timezone
service timestamps debug datetime msec localtime show-timezone
!
! ---------- Part 8 – NTP ----------
ntp server <NTP_ZG>
!
! ---------- Part 9 – SNMP v2c RO só a partir do Server 1 (Part 10c) ----------
ip access-list standard SNMP-SRV1
 permit host 10.1.10.20
 deny any log
exit
snmp-server community cisco RO SNMP-SRV1
snmp-server location Croatia
snmp-server contact admin@croatia.local
snmp-server enable traps
snmp-server host 10.1.10.20 version 2c cisco
!
! ---------- Part 9 – Syslog ----------
logging host 10.1.10.20
logging trap informational
logging on
!
! ---------- Part 10d – SSH só a partir de ADMIN e STAFF ----------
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
exit
end
copy running-config startup-config
```

> Se o SRWE já tinha SSH configurado (hostname, `ip domain-name`, `crypto key generate rsa`, `username`), só falta a `access-class`. Se não tinha:
> ```
> ip domain-name croatia.local
> crypto key generate rsa general-keys modulus 2048
> ip ssh version 2
> username cisco privilege 15 secret classclass
> ```
> ✅ **BOA PRÁTICA:** 2048 bits em vez de 1024 (1024 já é considerado fraco). Se o IOS for antigo e demorar muito, 1024 também funciona para SSH v2.

> 🔎 **PRESUMIDO – "ADMIN and STAFF networks":** ADMIN só existe em Zagreb. STAFF existe nos 3 locais e incluí os 3. Se o professor quiser só o STAFF de Zagreb, apaga as linhas 30 e 40.

> ✅ **BOA PRÁTICA – números de sequência na ACL:** a linha `deny` fica com o n.º 100, para se poder inserir uma linha temporária (n.º 50) **antes** do `deny`, se for preciso (E5) (ver `Zagreb/Zagreb_v5.md`).

> ⚠️ **ENUNCIADO – fuso horário:** o Annex 2 manda configurar "o fuso correto" e dá **WET** (Portugal), mas a empresa é **croata** (CET/CEST). Usa-se o **WET do template**, porque é o valor escrito no enunciado e o que vai ser avaliado. O correto para a Croácia seria `clock timezone CET 1 0` + `clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00`. Pergunta ao professor.

### Verificação comum

```
show clock detail
show ntp status
show ntp associations
show snmp community
show logging
show access-lists
show line vty 0 4
```

---

## 7. Part 9c – LibreNMS no Server 1

1. Importar a imagem OVA do LibreNMS para o VirtualBox (https://docs.librenms.org/Installation/Images/), com a placa de rede em **bridge** na VLAN 10 e IP = `10.1.10.20`.
2. Na UI: **Devices → Add Device**, hostname = IP de gestão do equipamento, SNMP v2c, community `cisco`.
3. Syslog: ativar `$config['enable_syslog'] = 1;` e configurar o rsyslog/syslog-ng a encaminhar para o LibreNMS (https://docs.librenms.org/Extensions/Syslog/). Os equipamentos já apontam para `10.1.10.20` (secção 6).
4. WLC: secção SNMP/Syslog em `Zagreb/Zagreb_v5.md`.

> ⚠️ **ENUNCIADO – "IP address configured in Server 1":** o LibreNMS corre numa **VM** dentro do PC Server 1, e em *bridge* a VM tem **IP próprio**. A solução é dar à **VM** o IP `10.1.10.20` e pôr o Windows noutro IP (ou sem IP nessa placa). Assim "Server 1" = LibreNMS, e as ACLs SNMP, o `logging host` e o `snmp-server host` ficam corretos. Confirma com `ping 10.1.10.20` e abrindo a UI no browser.

---

## 8. Part 11 – Backup com Ansible (WSL)

> O PC com WSL tem de estar numa rede ADMIN/STAFF (por causa da ACL de SSH). Com o WSL2, o tráfego sai com o IP do Windows.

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

> Se o SSH falhar com erros de algoritmo (IOS antigos), acrescenta em `~/.ssh/config`: `KexAlgorithms +diffie-hellman-group14-sha1` e `HostKeyAlgorithms +ssh-rsa`.

> 🔎 **PRESUMIDO – "intermediate devices":** routers e switches (IOS). O WLC não usa IOS e precisa de outro módulo, por isso ficou de fora. Se o professor o quiser, guarda a config à parte (GUI: *Commands > Upload File*).

---

## 9. Ordem de execução recomendada

1. Parte 1 (limpar) → Parte 2 (colar SRWE).
2. Parte 3: interface da ISEP em DHCP em todos os RT1 (Gig0/2 no Zg, Gig0/0 em Pula e Split); **anotar** `<PUB_*>` e `<GW_ISP_*>`; VLAN 40 em Pula/Split.
3. Parte 4: túneis IPsec. Testar `ping` entre os IPs dos túneis e `show crypto isakmp sa`.
4. Parte 5: OSPF e rota por defeito. **Só depois** de os vizinhos estarem FULL, remover as rotas estáticas do SRWE (⚠️ menos a rota por defeito do DHCP-Server).
5. Parte 6: NAT. Testar o port forwarding **antes** de aplicar as ACLs.
6. Parte 7 (telefonia) → Parte 8 (NTP) → Parte 9 (SNMP/Syslog/LibreNMS).
7. Parte 10: ACLs **por último**, para não ficares sem acesso enquanto configuras.
8. Parte 11 (Ansible) → `copy running-config startup-config` em tudo.

---

## 10. Presunções, inconsistências e boas práticas

Estão todas em **[Decisoes_e_Presuncoes_v5.md](Decisoes_e_Presuncoes_v5.md)**:
- **E1–E17**: inconsistências do enunciado e o que foi feito
- **B1–B26**: boas práticas CCNA aplicadas
- **P1–P22**: o que foi presumido, porquê e como confirmar
- Perguntas para o professor

## 11. Ficheiros por cidade (passo a passo por máquina)

- [Zagreb/Zagreb_v5.md](Zagreb/Zagreb_v5.md)
- [Pula/Pula_v5.md](Pula/Pula_v5.md)
- [Split/Split_v5.md](Split/Split_v5.md)
