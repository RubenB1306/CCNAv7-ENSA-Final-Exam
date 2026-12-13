# CCNAv7 ENSA – Final Exam (Zagreb · Pula · Split)

Continuação do projeto SRWE. A empresa croata tem a sede em **Zagreb (HQ)** e duas filiais, **Pula** e **Split**.
Neste projeto as ligações entre localizações passam a ser **túneis GRE sobre IPSec**. Cada RT1 recebe o endereço público por **DHCP da rede ISEP ACADEMY** (Gig0/2).

| Pasta / ficheiro | Conteúdo |
|---|---|
| `README_v2.md` | Endereçamento, variáveis, parâmetros globais, comandos comuns, Partes 1, 2 e 11 e o que preencher antes de começar (2.5) |
| `Zagreb/Zagreb_v2.md` | RT1-Zg, MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, DHCP-Server (CUCME), WLC, AP, Server 1, Ansible |
| `Pula/Pula_v2.md` | RT1-Pl (CUCME), SW1-Pl, AP1-Pl |
| `Split/Split_v2.md` | RT1-St (CUCME), SW1-St, AP1-St |
| `Decisoes_e_Presuncoes_v2.md` | Inconsistências (E#), boas práticas (B#), presunções (P#) |

> **Como usar:** os comandos têm *placeholders* `<ASSIM>`. Preenche primeiro a tabela de variáveis com os valores do SRWE e depois faz *Find & Replace* (Ctrl+H no VS Code) nos ficheiros. Tudo o resto pode ser colado diretamente na CLI.

> **Legenda dos avisos ao longo dos ficheiros:**
> 🔎 **PRESUMIDO** – não está no enunciado ou não se lê bem no desenho; confirma antes de aplicar.
> ⚠️ **ENUNCIADO** – o enunciado (ou um anexo) é inconsistente ou está tecnicamente errado; diz o que foi feito e porquê.
> ✅ **BOA PRÁTICA** – não é pedido explicitamente, mas é necessário para funcionar bem.
>
> O enunciado pode ter erros **de propósito**. Nesses casos segue-se sempre a forma tecnicamente correta da CCNA, e a decisão fica explicada (`Decisoes_e_Presuncoes_v2.md`).

---

## 1. Topologia (resumo)

```
                      ISEP ACADEMY (Internet / DHCP)
              Gig0/2 │           Gig0/2 │           Gig0/2 │
                  RT1-Zg            RT1-Pl             RT1-St
   Túneis GRE/IPSec: Zg–Pl (Tunnel0)  ·  Zg–St (Tunnel1)  ·  Pl–St (Tunnel1 em Pula / Split)

   Zagreb:  RT1-Zg Gig0/0 ── Gig0/1 MLS1-Zg ══ Po1 (Gig0/2-3) ══ MLS2-Zg Gig0/1 ── Gig0/1 RT1-Zg
            MLS1 Gig0/5 ── Gig0/2 SW1-Zg   MLS2 Gig0/4 ── Gig0/1 SW1-Zg
            MLS1 Gig0/4 ── Gig0/1 SW2-Zg   MLS2 Gig0/5 ── Gig0/2 SW2-Zg
   Pula:    RT1-Pl Gig0/1 ── Fa0/2 SW1-Pl  (Lo0, Lo2 no router)
   Split:   RT1-St Gig0/1 ── Fa0/2 SW1-St  (Lo0, Lo2 no router)
```

| Local | Router | Switch de acesso | Portas relevantes |
|---|---|---|---|
| Zagreb | RT1-Zg (Gig0/0→MLS1 Gig0/1, Gig0/1→MLS2 Gig0/1) | SW1-Zg, SW2-Zg | SW1 **Fa0/1 DHCP-SRV**, **Fa0/2 Server 1**, Fa0/10 PCA + telefone 1001 · SW2 Fa0/20 PCB + telefone 1002, Fa0/21 AP1-Zg, Fa0/23 WLC |
| Pula | RT1-Pl (Gig0/1→SW1-Pl Fa0/2) | SW1-Pl | Fa0/1 PCC, Fa0/16 telefone 2001, Fa0/21 AP1-Pl |
| Split | RT1-St (Gig0/1→SW1-St Fa0/2) | SW1-St | Fa0/1 PCD, Fa0/16 telefone 3001, Fa0/21 AP1-St |

> 🔎 **PRESUMIDO – portas:** as portas de Zagreb foram lidas do desenho do enunciado (resolução baixa). As portas de Pula e Split foram confirmadas. Verifica tudo no lab com `show cdp neighbors` e `show mac address-table`.

---

## 2. Endereçamento

### 2.1 Túneis IPSec (fixos, enunciado)

| Ligação | Sub-rede | Lado A | Lado B |
|---|---|---|---|
| Zagreb–Pula | 10.0.0.0/30 | RT1-Zg Tunnel0 **10.0.0.1** | RT1-Pl Tunnel0 **10.0.0.2** |
| Zagreb–Split | 10.0.0.4/30 | RT1-Zg Tunnel1 **10.0.0.5** | RT1-St Tunnel0 **10.0.0.6** |
| Pula–Split | 10.0.0.8/30 | RT1-Pl Tunnel1 **10.0.0.9** | RT1-St Tunnel1 **10.0.0.10** |

> 🔎 **PRESUMIDO – que lado fica com o 1.º IP:** o enunciado só dá as sub-redes. O primeiro IP ficou com a sede (Zagreb) e, no par Pula–Split, com Pula. Se no SRWE estava ao contrário, mantém o do SRWE.

### 2.2 Interfaces dos routers de fronteira

| Dispositivo | Interface | Endereço IP | Prefixo | Descrição | Gateway |
|---|---|---|---|---|---|
| RT1-Zg | Gig0/2 | DHCP from ISEP ACADEMY (`<PUB_ZG>`) | (DHCP) | Internet Connection | `<GW_ISP_ZG>` |
| RT1-Zg | Tunnel0 | 10.0.0.1 | /30 | VPN Zagreb-Pula | N/A |
| RT1-Zg | Tunnel1 | 10.0.0.5 | /30 | VPN Zagreb-Split | N/A |
| RT1-Pl | Gig0/2 | DHCP from ISEP ACADEMY (`<PUB_PL>`) | (DHCP) | Internet Connection | `<GW_ISP_PL>` |
| RT1-Pl | Tunnel0 | 10.0.0.2 | /30 | VPN Pula-Zagreb | N/A |
| RT1-Pl | Tunnel1 | 10.0.0.9 | /30 | VPN Pula-Split | N/A |
| RT1-St | Gig0/2 | DHCP from ISEP ACADEMY (`<PUB_ST>`) | (DHCP) | Internet Connection | `<GW_ISP_ST>` |
| RT1-St | Tunnel0 | 10.0.0.6 | /30 | VPN Split-Zagreb | N/A |
| RT1-St | Tunnel1 | 10.0.0.10 | /30 | VPN Split-Pula | N/A |

> ⚠️ **ENUNCIADO – IPs públicos por DHCP:** os túneis dependem destes IPs. Se a concessão DHCP mudar (por exemplo, depois de um reload), tens de atualizar `tunnel destination`, `crypto isakmp key … address`, `set peer` e as ACLs de crypto. Regista-os com `show ip interface brief` e `show dhcp lease`. Pergunta ao professor se os IPs estão reservados.

### 2.3 Redes internas (vêm do SRWE, preencher)

**Zagreb – HQ**

| Rede | VLAN / Int. | Rede / máscara | Gateway | Placeholders |
|---|---|---|---|---|
| AP | VLAN 5 | | | `<ZG_V5_*>` |
| SERVERS | VLAN 10 | | | `<ZG_V10_*>` |
| ADMIN | VLAN 20 | | | `<ZG_V20_*>` |
| STAFF | VLAN 30 | | | `<ZG_V30_*>` |
| VOIP | VLAN 40 | | | `<ZG_V40_*>` |
| WIRELESS | VLAN 50 | | | `<ZG_V50_*>` |
| GUEST | VLAN 60 | | | `<ZG_V60_*>` |
| Gestão / native (se existir no SRWE) | VLAN `<ZG_VMGMT>` | | | `<ZG_VMGMT_*>` |
| RT1-Zg ↔ MLS1 | Gig0/0 ↔ Gig0/1 | | RT1: `<ZG_RT1_G00>` · MLS1: `<ZG_MLS1_UP>` | |
| RT1-Zg ↔ MLS2 | Gig0/1 ↔ Gig0/1 | | RT1: `<ZG_RT1_G01>` · MLS2: `<ZG_MLS2_UP>` | |

Com HSRP, cada VLAN de Zagreb tem três IPs: `<ZG_Vxx_GW>` (IP virtual HSRP, o gateway dos PCs), `<ZG_Vxx_GW_MLS1>` e `<ZG_Vxx_GW_MLS2>` (IPs reais das SVIs).

**Pula – BR**

| Rede | VLAN / Int. | Rede / máscara | Gateway (RT1-Pl) | Placeholders |
|---|---|---|---|---|
| Engineering (250 users) | Lo0 | | | `<PL_LO0_*>` |
| ~~Design~~ → **VOIP** | ~~Lo1~~ → **Gig0/1.40** | (o endereço antigo da Lo1) | | `<PL_V40_*>` |
| Communication (100 users) | Lo2 | | | `<PL_LO2_*>` |
| AP | VLAN 5 | | | `<PL_V5_*>` |
| STAFF | VLAN 30 | | | `<PL_V30_*>` |
| WIRELESS | VLAN 50 | | | `<PL_V50_*>` |
| GUEST | VLAN 60 | | | `<PL_V60_*>` |
| Gestão / native (se existir) | Gig0/1.`<PL_VMGMT>` | | | `<PL_VMGMT_*>` |

**Split – BR**

| Rede | VLAN / Int. | Rede / máscara | Gateway (RT1-St) | Placeholders |
|---|---|---|---|---|
| Multimedia (50 users) | Lo0 | | | `<ST_LO0_*>` |
| ~~Design~~ → **VOIP** | ~~Lo1~~ → **Gig0/1.40** | (o endereço antigo da Lo1) | | `<ST_V40_*>` |
| Communication (100 users) | Lo2 | | | `<ST_LO2_*>` |
| AP | VLAN 5 | | | `<ST_V5_*>` |
| STAFF | VLAN 30 | | | `<ST_V30_*>` |
| WIRELESS | VLAN 50 | | | `<ST_V50_*>` |
| GUEST | VLAN 60 | | | `<ST_V60_*>` |
| Gestão / native (se existir) | Gig0/1.`<ST_VMGMT>` | | | `<ST_VMGMT_*>` |

> 🔎 **PRESUMIDO – VLAN de gestão:** não aparece no desenho do ENSA. Se o SRWE tinha uma VLAN de gestão/native (onde estão os IPs dos switches), ela tem de entrar no OSPF e no NAT, senão o SNMP, o Syslog, o NTP e o Ansible não chegam aos switches. As linhas correspondentes estão marcadas como "(se existir)".

> 🔎 **PRESUMIDO – VLAN 40 de Pula/Split:** usa a rede **exata** da antiga Lo1 (Design). Confirma que tem endereços suficientes para os telefones.

### 2.4 Convenção dos placeholders

Para cada rede `X`:

| Placeholder | Significado | Exemplo |
|---|---|---|
| `<X_GW>` | IP da interface gateway (router/SVI; em Zagreb, o IP virtual HSRP) | 192.168.30.1 |
| `<X_NET>` | endereço de rede | 192.168.30.0 |
| `<X_MASK>` | máscara | 255.255.255.0 |
| `<X_WC>` | wildcard | 0.0.0.255 |

Variáveis globais:

| Placeholder | Valor |
|---|---|
| `<IP_SRV1>` | Server 1 (Syslog / SNMP / LibreNMS), VLAN 10 Zagreb |
| `<IP_DHCP_SRV>` | DHCP-Server / CUCME de Zagreb, VLAN 10 |
| `<NTP_EXTERNO>` | servidor NTP externo (ex.: o da rede ISEP ACADEMY) |
| `<DNS>` | DNS usado nos pools DHCP |
| `<ISEP_NET> <ISEP_WC>` | rede da ISEP ACADEMY (vê o IP/máscara da Gig0/2 do RT1-Zg) – usada só na exceção de SSH do DHCP-Server |
| `<ZG_SUM_NET> <ZG_SUM_WC>` | sumário de **todas** as redes de Zagreb |
| `<PL_SUM_NET> <PL_SUM_WC>` | sumário de todas as redes de Pula (inclui Lo0/Lo2/VLANs) |
| `<ST_SUM_NET> <ST_SUM_WC>` | sumário de todas as redes de Split |
| `<PASSWORD>` | password do utilizador local usada no projeto |
| `<ENABLE_PASSWORD>` | `enable secret` (pode ser igual a `<PASSWORD>`) |
| `<ZG_VMGMT>`, `<PL_VMGMT>`, `<ST_VMGMT>` | número da VLAN de gestão/native de cada local (se existir no SRWE) |
| `<ZG_MLS1_MGMT>`, `<ZG_MLS2_MGMT>` | IP usado para gerir cada MLS (SVI de gestão ou `<ZG_MLS1_UP>` / `<ZG_MLS2_UP>`) |
| `<ZG_SW1_MGMT>`, `<ZG_SW2_MGMT>`, `<PL_SW1_MGMT>`, `<ST_SW1_MGMT>` | IP da SVI de gestão de cada switch de acesso |

### 2.5 Antes de começar – o que tens de preencher

**Com a config do SRWE (antes do lab):**
- Todas as redes da secção 2.3: `<XX_Vnn_NET/MASK/WC/GW>`, `<ZG_Vnn_GW_MLS1/2>`, `<XX_LO0/LO2_GW>`, gestão
- Links RT1-Zg ↔ MLS: `<ZG_RT1_G00>`, `<ZG_RT1_G01>`, `<ZG_MLS1_UP>`, `<ZG_MLS2_UP>`
- Sumários: `<ZG/PL/ST_SUM_NET>` e `<..._WC>`
- `<IP_SRV1>`, `<IP_DHCP_SRV>`, IPs de gestão (`<..._MGMT>`), `<PASSWORD>`, `<ENABLE_PASSWORD>`, `<DNS>`

**Só no dia (depois da Part 3):**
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
| Router-IDs | RT1-Zg 1.1.1.1 · RT1-Pl 2.2.2.2 · RT1-St 3.3.3.3 · MLS1-Zg 4.4.4.4 · MLS2-Zg 5.5.5.5 |
| NAT | ACL standard `NAT-INSIDE` + PAT (overload) na Gig0/2 |
| Port forwarding (RT1-Zg) | TCP 80, 443, 22 → DHCP-Server |
| CUCME | Zagreb: DHCP-Server · Pula: RT1-Pl · Split: RT1-St |
| Extensões | Zagreb **1001, 1002** · Pula **2001** · Split **3001** |
| NTP | RT1-Zg ← `<NTP_EXTERNO>`; todos os outros ← RT1-Zg |
| SNMP | v2c, comunidade `cisco` RO, só a partir do Server 1 |
| Syslog | `<IP_SRV1>`, trap informational |
| SSH | só a partir de ADMIN (ZG V20) e STAFF (V30 dos 3 locais); exceção ISEP **só** no DHCP-Server |

> 🔎 **PRESUMIDO – router-IDs:** o enunciado não os define. Foram fixados para a verificação ser previsível e para não mudarem quando o IP DHCP muda.

### Servidor NTP de cada equipamento (`<NTP_ZG>`)

| Equipamentos | `<NTP_ZG>` |
|---|---|
| RT1-Zg | `<NTP_EXTERNO>` |
| MLS1-Zg, SW1-Zg, DHCP-Server | `<ZG_RT1_G00>` |
| MLS2-Zg, SW2-Zg, WLC | `<ZG_RT1_G01>` |
| RT1-Pl, SW1-Pl | 10.0.0.1 |
| RT1-St, SW1-St | 10.0.0.5 |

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

> ✅ **BOA PRÁTICA – SDM nas MLS:** o template tem de suportar routing (unicast routes). Se não suportar: `sdm prefer default` (3560) / `sdm prefer advanced` (3650) e `reload`.

> Nas APs, o acesso a `clear capwap private-config` exige normalmente `debug capwap console cli` primeiro (password por defeito: `Cisco`).

## 5. Part 2 – Reload Configurations From the Previous Deployment (SRWE)

Colar em cada equipamento a `running-config` final do SRWE (do repositório antigo) e depois:

```
copy running-config startup-config
```

As alterações das Partes 3 a 10 estão em cada pasta de zona.

---

## 6. Comandos comuns a TODOS os equipamentos IOS (Partes 8, 9 e 10)

Aplicar em RT1-Zg, MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, DHCP-Server, RT1-Pl, SW1-Pl, RT1-St e SW1-St, substituindo `<NTP_ZG>` segundo a tabela da secção 3.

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
 permit host <IP_SRV1>
 deny any log
exit
snmp-server community cisco RO SNMP-SRV1
snmp-server location Croatia
snmp-server contact admin@croatia.local
snmp-server enable traps
snmp-server host <IP_SRV1> version 2c cisco
!
! ---------- Part 9 – Syslog ----------
logging host <IP_SRV1>
logging trap informational
logging on
!
! ---------- Part 10d – SSH só a partir de ADMIN e STAFF ----------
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
exit
end
copy running-config startup-config
```

> Se o SRWE já tinha SSH configurado (hostname, `ip domain-name`, `crypto key generate rsa`, `username`), só falta a `access-class`. Se não tinha:
> ```
> ip domain-name croatia.local
> crypto key generate rsa general-keys modulus 2048
> ip ssh version 2
> username admin privilege 15 secret <PASSWORD>
> ```
> ✅ **BOA PRÁTICA:** 2048 bits em vez de 1024 (1024 já é considerado fraco). Se o IOS for antigo e demorar muito, 1024 também funciona para SSH v2.

> 🔎 **PRESUMIDO – "ADMIN and STAFF networks":** ADMIN só existe em Zagreb. STAFF existe nos 3 locais e incluí os 3. Se o professor quiser só o STAFF de Zagreb, apaga as linhas 30 e 40.

> ✅ **BOA PRÁTICA – números de sequência na ACL:** a linha `deny` fica com o n.º 100, para o DHCP-Server poder receber uma exceção (n.º 50) **antes** do `deny` (ver `Zagreb/Zagreb_v2.md`).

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

1. Importar a imagem OVA do LibreNMS para o VirtualBox (https://docs.librenms.org/Installation/Images/), com a placa de rede em **bridge** na VLAN 10 e IP = `<IP_SRV1>`.
2. Na UI: **Devices → Add Device**, hostname = IP de gestão do equipamento, SNMP v2c, community `cisco`.
3. Syslog: ativar `$config['enable_syslog'] = 1;` e configurar o rsyslog/syslog-ng a encaminhar para o LibreNMS (https://docs.librenms.org/Extensions/Syslog/). Os equipamentos já apontam para `<IP_SRV1>` (secção 6).
4. WLC: secção SNMP/Syslog em `Zagreb/Zagreb_v2.md`.

> ⚠️ **ENUNCIADO – "IP address configured in Server 1":** o LibreNMS corre numa **VM** dentro do PC Server 1, e em *bridge* a VM tem **IP próprio**. A solução é dar à **VM** o IP `<IP_SRV1>` e pôr o Windows noutro IP (ou sem IP nessa placa). Assim "Server 1" = LibreNMS, e as ACLs SNMP, o `logging host` e o `snmp-server host` ficam corretos. Confirma com `ping <IP_SRV1>` e abrindo a UI no browser.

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

> Se o SSH falhar com erros de algoritmo (IOS antigos), acrescenta em `~/.ssh/config`: `KexAlgorithms +diffie-hellman-group14-sha1` e `HostKeyAlgorithms +ssh-rsa`.

> 🔎 **PRESUMIDO – "intermediate devices":** routers e switches (IOS). O WLC não usa IOS e precisa de outro módulo, por isso ficou de fora. Se o professor o quiser, guarda a config à parte (GUI: *Commands > Upload File*).

---

## 9. Ordem de execução recomendada

1. Parte 1 (limpar) → Parte 2 (colar SRWE).
2. Parte 3: Gig0/2 em DHCP em todos os RT1; **anotar** `<PUB_*>` e `<GW_ISP_*>`; VLAN 40 em Pula/Split.
3. Parte 4: túneis IPsec. Testar `ping` entre os IPs dos túneis e `show crypto isakmp sa`.
4. Parte 5: OSPF e rota por defeito. **Só depois** de os vizinhos estarem FULL, remover as rotas estáticas do SRWE (⚠️ menos a rota por defeito do DHCP-Server).
5. Parte 6: NAT. Testar o port forwarding **antes** de aplicar as ACLs.
6. Parte 7 (telefonia) → Parte 8 (NTP) → Parte 9 (SNMP/Syslog/LibreNMS).
7. Parte 10: ACLs **por último**, para não ficares sem acesso enquanto configuras.
8. Parte 11 (Ansible) → `copy running-config startup-config` em tudo.

---

## 10. Presunções, inconsistências e boas práticas

Estão todas em **[Decisoes_e_Presuncoes_v2.md](Decisoes_e_Presuncoes_v2.md)**:
- **E1–E17**: inconsistências do enunciado e o que foi feito
- **B1–B26**: boas práticas CCNA aplicadas
- **P1–P20**: o que foi presumido, porquê e como confirmar
- Perguntas para o professor

## 11. Ficheiros por cidade (passo a passo por máquina)

- [Zagreb/Zagreb_v2.md](Zagreb/Zagreb_v2.md)
- [Pula/Pula_v2.md](Pula/Pula_v2.md)
- [Split/Split_v2.md](Split/Split_v2.md)
