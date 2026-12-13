# CCNAv7-ENSA-Final-Exam

# CCNAv7 ENSA – Final Exam (Zagreb · Pula · Split)

Continuação do projeto SRWE. A empresa croata tem a sede em **Zagreb (HQ)** e duas filiais, **Pula** e **Split**.
Neste projeto as ligações entre localizações passam a ser **túneis GRE sobre IPSec**. Cada RT1 recebe o endereço público por **DHCP da rede ISEP ACADEMY** (Gig0/2).

| Pasta / ficheiro | Conteúdo |
|---|---|
| `README.md` | Endereçamento, variáveis, parâmetros globais, comandos comuns a todos os equipamentos, Partes 1, 2 e 11 |
| `Zagreb/` | RT1-Zg, MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, DHCP-Server (CUCME), WLC |
| `Pula/` | RT1-Pl (CUCME), SW1-Pl |
| `Split/` | RT1-St (CUCME), SW1-St |

> **Como usar:** os comandos têm *placeholders* `<ASSIM>`. Preenche primeiro a tabela de variáveis com os valores do SRWE e depois faz *Find & Replace* (Ctrl+H no VS Code) nos ficheiros. Tudo o resto pode ser colado diretamente na CLI.

---

## 1. Topologia (resumo)

```
                      ISEP ACADEMY (Internet / DHCP)
              Gig0/2 │           Gig0/2 │           Gig0/2 │
                  RT1-Zg            RT1-Pl             RT1-St
   Túneis GRE/IPSec: Zg–Pl (Tunnel0)  ·  Zg–St (Tunnel1)  ·  Pl–St (Tunnel1 em Pula / Split)

   Zagreb:  RT1-Zg Gig0/0 ── Gig0/1 MLS1-Zg ══ Po1 (Gig0/2-3) ══ MLS2-Zg Gig0/1 ── Gig0/1 RT1-Zg
            MLS1/MLS2 ── SW1-Zg (servers, PCA, 1001)   MLS1/MLS2 ── SW2-Zg (PCB, 1002, AP, WLC)
   Pula:    RT1-Pl Gig0/1 ── Fa0/2 SW1-Pl  (Lo0, Lo2 no router)
   Split:   RT1-St Gig0/1 ── Fa0/2 SW1-St  (Lo0, Lo2 no router)
```

| Local | Router | Switch de acesso | Portas relevantes |
|---|---|---|---|
| Zagreb | RT1-Zg (Gig0/0→MLS1 Gig0/1, Gig0/1→MLS2 Gig0/1) | SW1-Zg, SW2-Zg | SW1 Fa0/2 Server1, Fa0/2 DHCP-SRV, Fa0/10 PCA+telefone 1001 · SW2 Fa0/20 PCB+telefone 1002, Fa0/21 AP, Fa0/23 WLC |
| Pula | RT1-Pl (Gig0/1→SW1-Pl Fa0/2) | SW1-Pl | Fa0/1 PCC, Fa0/16 telefone 2001, Fa0/21 AP1-Pl |
| Split | RT1-St (Gig0/1→SW1-St Fa0/2) | SW1-St | Fa0/1 PCD, Fa0/16 telefone 3001, Fa0/21 AP1-St |

---

## 2. Endereçamento

### 2.1 Túneis IPSec (fixos, enunciado)

| Ligação | Sub-rede | Lado A | Lado B |
|---|---|---|---|
| Zagreb–Pula | 10.0.0.0/30 | RT1-Zg Tunnel0 **10.0.0.1** | RT1-Pl Tunnel0 **10.0.0.2** |
| Zagreb–Split | 10.0.0.4/30 | RT1-Zg Tunnel1 **10.0.0.5** | RT1-St Tunnel0 **10.0.0.6** |
| Pula–Split | 10.0.0.8/30 | RT1-Pl Tunnel1 **10.0.0.9** | RT1-St Tunnel1 **10.0.0.10** |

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

> Os endereços DHCP mudam se a concessão mudar. Depois de as Gig0/2 receberem IP, regista-os com `show ip interface brief` e `show dhcp lease` (gateway). Se mudarem, é preciso atualizar `tunnel destination`, `crypto isakmp key … address`, `set peer` e as ACLs de crypto.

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
| RT1-Zg ↔ MLS1 | Gig0/0 ↔ Gig0/1 | | RT1: `<ZG_RT1_G00>` · MLS1: `<ZG_MLS1_UP>` | |
| RT1-Zg ↔ MLS2 | Gig0/1 ↔ Gig0/1 | | RT1: `<ZG_RT1_G01>` · MLS2: `<ZG_MLS2_UP>` | |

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

### 2.4 Convenção dos placeholders

Para cada rede `X`:

| Placeholder | Significado | Exemplo |
|---|---|---|
| `<X_GW>` | IP da interface gateway (router/SVI) | 192.168.30.1 |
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
| `<ZG_SUM_NET> <ZG_SUM_WC>` | sumário de **todas** as redes de Zagreb |
| `<PL_SUM_NET> <PL_SUM_WC>` | sumário de todas as redes de Pula (inclui Lo0/Lo2/VLANs) |
| `<ST_SUM_NET> <ST_SUM_WC>` | sumário de todas as redes de Split |
| `<PASSWORD>` | password local usada no projeto |

> Se as redes de um local não couberem num único sumário, troca a linha `<XX_SUM_…>` por uma linha por rede. Se o esquema inteiro couber num só bloco (ex.: 172.16.0.0/16), podes usar uma única linha.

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
| SSH | só a partir de ADMIN (ZG V20) e STAFF (V30 dos 3 locais) |

### Servidor NTP de cada equipamento (`<NTP_ZG>`)

| Equipamentos | `<NTP_ZG>` |
|---|---|
| RT1-Zg | `<NTP_EXTERNO>` |
| MLS1-Zg, SW1-Zg, DHCP-Server | `<ZG_RT1_G00>` |
| MLS2-Zg, SW2-Zg, WLC | `<ZG_RT1_G01>` |
| RT1-Pl, SW1-Pl | 10.0.0.1 |
| RT1-St, SW1-St | 10.0.0.5 |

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

```
! Routers / switches
enable
erase startup-config
delete flash:vlan.dat
reload
! (responder "no" a "save?")
show sdm prefer
```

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
 permit <ZG_V20_NET> <ZG_V20_WC>
 remark STAFF Zagreb / Pula / Split
 permit <ZG_V30_NET> <ZG_V30_WC>
 permit <PL_V30_NET> <PL_V30_WC>
 permit <ST_V30_NET> <ST_V30_WC>
 deny any log
exit
line vty 0 15
 transport input ssh
 login local
 access-class SSH-ADMIN-STAFF in
exit
end
copy running-config startup-config
```

> Se o SRWE já tinha SSH configurado (hostname, `ip domain-name`, `crypto key generate rsa`, `username`), só falta a `access-class`. Se não tinha: `ip domain-name croatia.local`, `crypto key generate rsa` (1024 bits) e `username admin privilege 15 secret <PASSWORD>`.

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

1. Importar a imagem OVA do LibreNMS para o VirtualBox (https://docs.librenms.org/Installation/Images/), placa de rede em **bridge** na VLAN 10, IP = `<IP_SRV1>`.
2. Na UI: **Devices → Add Device**, hostname = IP de gestão do equipamento, SNMP v2c, community `cisco`.
3. Syslog: ativar `$config['enable_syslog'] = 1;` e configurar o rsyslog/syslog-ng a encaminhar para o LibreNMS (https://docs.librenms.org/Extensions/Syslog/). Os equipamentos já apontam para `<IP_SRV1>` (secção 6).
4. WLC: secção SNMP/Syslog em `Zagreb/`.

---

## 8. Part 11 – Backup com Ansible (WSL)

> O PC com WSL tem de estar numa rede ADMIN/STAFF (por causa da ACL de SSH).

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
ansible_become_password=<PASSWORD>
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

> Se o SSH falhar com erros de algoritmo (IOS antigos), adicionar em `~/.ssh/config`: `KexAlgorithms +diffie-hellman-group14-sha1` e `HostKeyAlgorithms +ssh-rsa`.
