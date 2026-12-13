# CCNAv7 ENSA – Final Exam (Zagreb · Pula · Split)

Croatian company with its headquarters in **Zagreb (HQ)** and branches in **Pula** and **Split**.
Sites are interconnected through **GRE over IPSec tunnels**. Each RT1 gets its public address via **DHCP from the ISEP ACADEMY network** (Gig0/2).

| File | Contents |
|---|---|
| [`README.md`](README.md) | Addressing plan, parameters, common commands, L2 security policy, Parts 1, 9c and 11, test plan, notes |
| [`Zagreb/README.md`](Zagreb/README.md) | RT1-Zg, MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, DHCP-Server (CUCME), WLC |
| [`Pula/README.md`](Pula/README.md) | RT1-Pl (CUCME), SW1-Pl |
| [`Split/README.md`](Split/README.md) | RT1-St (CUCME), SW1-St |

**Recommended order:** Part 1 (wipe) → common base (section 6) on every device → Part 2 base of each site (switches first, then MLS/routers, then DHCP-Server and WLC) → Parts 3 to 10 per site → test plan (section 10).

> **Addressing designed from scratch.** Instead of reloading the SRWE configs (Part 2), each site has a **"Part 2 – Base configuration"** section with VLANs, trunks, SVIs/subinterfaces, HSRP and DHCP.
>
> The only values that can't be known in advance:
> - `<PUB_ZG>`, `<PUB_PL>`, `<PUB_ST>`: the IP each Gig0/2 receives via DHCP (`show ip interface brief`)
> - `<MAC_TEL_xxxx>`: each phone's MAC address (label under the phone, or `show cdp neighbors detail`)
> - `<CURRENT_NAME_AP_…>`: the APs' default names on the WLC (`show ap summary`)

---

## 1. Topology (summary)

```
                      ISEP ACADEMY (Internet / DHCP)
              Gig0/2 │           Gig0/2 │           Gig0/2 │
                  RT1-Zg            RT1-Pl             RT1-St
   GRE/IPSec tunnels: Zg–Pl (10.0.0.0/30) · Zg–St (10.0.0.4/30) · Pl–St (10.0.0.8/30)

   Zagreb:  RT1-Zg Gig0/0 ── Gig0/1 MLS1-Zg ══ Po1 (Gig0/2-3) ══ MLS2-Zg Gig0/1 ── Gig0/1 RT1-Zg
            MLS1 Gig0/5 ── Gig0/2 SW1-Zg     MLS2 Gig0/4 ── Gig0/1 SW1-Zg
            MLS1 Gig0/4 ── Gig0/1 SW2-Zg     MLS2 Gig0/5 ── Gig0/2 SW2-Zg
            SW1-Zg: Server 1, DHCP-Server, PCA + 1001 (Fa0/10)
            SW2-Zg: PCB + 1002 (Fa0/20), AP1-Zg (Fa0/21), WLC (Fa0/23)
   Pula:    RT1-Pl Gig0/1 ── Fa0/2 SW1-Pl: PCC (Fa0/1), 2001 (Fa0/16), AP1-Pl (Fa0/21)
   Split:   RT1-St Gig0/1 ── Fa0/2 SW1-St: PCD (Fa0/1), 3001 (Fa0/16), AP1-St (Fa0/21)
```

---

## 2. Addressing plan

**Logic:** `10.<site>.<VLAN>.0`, where site 1 = Zagreb, 2 = Pula and 3 = Split. Each site is a **/16**, which keeps the ACL and NAT summaries simple. `10.0.0.0/28` is reserved for the tunnels.

| Block | Use | Summary (ACL) |
|---|---|---|
| 10.0.0.0/28 | IPSec tunnels | `10.0.0.0 0.0.0.15` |
| 10.1.0.0/16 | Zagreb | `10.1.0.0 0.0.255.255` |
| 10.2.0.0/16 | Pula | `10.2.0.0 0.0.255.255` |
| 10.3.0.0/16 | Split | `10.3.0.0 0.0.255.255` |

> The 172.16.0.0/12 range is deliberately left out because the ISEP ACADEMY network uses 172.16.x.x (e.g. 172.16.208.100).

### 2.1 IPSec tunnels (from the assignment)

| Location | Subnet | Prefix | Side A | Side B |
|---|---|---|---|---|
| Zagreb-Pula (Tunnel) | 10.0.0.0 | /30 | RT1-Zg Tunnel0 10.0.0.1 | RT1-Pl Tunnel0 10.0.0.2 |
| Zagreb-Split (Tunnel) | 10.0.0.4 | /30 | RT1-Zg Tunnel1 10.0.0.5 | RT1-St Tunnel0 10.0.0.6 |
| Pula-Split (Tunnel) | 10.0.0.8 | /30 | RT1-Pl Tunnel1 10.0.0.9 | RT1-St Tunnel1 10.0.0.10 |

### 2.2 Zagreb – HQ (10.1.0.0/16)

Gateways use **HSRP**: `.1` = virtual IP, `.2` = MLS1-Zg (active), `.3` = MLS2-Zg. DHCP is provided by the DHCP-Server (10.1.10.20) through `ip helper-address`.

| VLAN | Name | Network | Gateway (VIP) | MLS1 / MLS2 | DHCP pool |
|---|---|---|---|---|---|
| 5 | AP | 10.1.5.0/24 | 10.1.5.1 | .2 / .3 | .11 – .254 |
| 10 | SERVERS | 10.1.10.0/24 | 10.1.10.1 | .2 / .3 | static |
| 20 | ADMIN | 10.1.20.0/24 | 10.1.20.1 | .2 / .3 | .11 – .254 |
| 30 | STAFF | 10.1.30.0/24 | 10.1.30.1 | .2 / .3 | .11 – .254 |
| 40 | VOIP | 10.1.40.0/24 | 10.1.40.1 | .2 / .3 | .11 – .254 |
| 50 | WIRELESS | 10.1.50.0/24 | 10.1.50.1 | .2 / .3 | .11 – .254 |
| 60 | GUEST | 10.1.60.0/24 | 10.1.60.1 | .2 / .3 | .11 – .254 |
| 99 | MGMT | 10.1.99.0/24 | 10.1.99.1 | .2 / .3 | static |
| 888 | NATIVE | – (no IP, native VLAN of the trunks) | – | – | – |
| 999 | PARKING | – (no IP, unused ports) | – | – | – |
| – | RT1-Zg ↔ MLS1-Zg | 10.1.255.0/30 | – | RT1 .1 / MLS1 .2 | – |
| – | RT1-Zg ↔ MLS2-Zg | 10.1.255.4/30 | – | RT1 .5 / MLS2 .6 | – |

### 2.3 Pula – BR (10.2.0.0/16)

Gateway = RT1-Pl subinterface (`.1`). DHCP is served by RT1-Pl itself.

| Network | Int. | Subnet | Gateway | Notes |
|---|---|---|---|---|
| Engineering (250 users) | Lo0 | 10.2.100.0/24 | 10.2.100.1 | 254 hosts ≥ 250 |
| ~~Design~~ → VOIP | Gig0/1.40 | 10.2.40.0/24 | 10.2.40.1 | new VLAN 40 (Step 3) |
| Communication (100 users) | Lo2 | 10.2.102.0/25 | 10.2.102.1 | 126 hosts ≥ 100 |
| AP | Gig0/1.5 | 10.2.5.0/24 | 10.2.5.1 | |
| STAFF | Gig0/1.30 | 10.2.30.0/24 | 10.2.30.1 | |
| WIRELESS | Gig0/1.50 | 10.2.50.0/24 | 10.2.50.1 | |
| GUEST | Gig0/1.60 | 10.2.60.0/24 | 10.2.60.1 | |
| MGMT | Gig0/1.99 | 10.2.99.0/24 | 10.2.99.1 | |

### 2.4 Split – BR (10.3.0.0/16)

| Network | Int. | Subnet | Gateway | Notes |
|---|---|---|---|---|
| Multimedia (50 users) | Lo0 | 10.3.100.0/26 | 10.3.100.1 | 62 hosts ≥ 50 |
| ~~Design~~ → VOIP | Gig0/1.40 | 10.3.40.0/24 | 10.3.40.1 | new VLAN 40 (Step 3) |
| Communication (100 users) | Lo2 | 10.3.102.0/25 | 10.3.102.1 | 126 hosts ≥ 100 |
| AP | Gig0/1.5 | 10.3.5.0/24 | 10.3.5.1 | |
| STAFF | Gig0/1.30 | 10.3.30.0/24 | 10.3.30.1 | |
| WIRELESS | Gig0/1.50 | 10.3.50.0/24 | 10.3.50.1 | |
| GUEST | Gig0/1.60 | 10.3.60.0/24 | 10.3.60.1 | |
| MGMT | Gig0/1.99 | 10.3.99.0/24 | 10.3.99.1 | |

### 2.5 Interface table (Part 3 – Step 2)

| Device | Interface | IP address | Prefix | Description | Gateway |
|---|---|---|---|---|---|
| RT1-Zg | Gig0/2 | DHCP from ISEP ACADEMY | – | Internet Connection | N/A |
| RT1-Zg | Gig0/0 | 10.1.255.1 | /30 | Link to MLS1-Zg | N/A |
| RT1-Zg | Gig0/1 | 10.1.255.5 | /30 | Link to MLS2-Zg | N/A |
| RT1-Zg | Tunnel0 | 10.0.0.1 | /30 | VPN Zagreb-Pula | N/A |
| RT1-Zg | Tunnel1 | 10.0.0.5 | /30 | VPN Zagreb-Split | N/A |
| MLS1-Zg | Gig0/1 | 10.1.255.2 | /30 | Link to RT1-Zg | N/A |
| MLS1-Zg | VLAN 99 | 10.1.99.2 | /24 | Management | N/A |
| MLS2-Zg | Gig0/1 | 10.1.255.6 | /30 | Link to RT1-Zg | N/A |
| MLS2-Zg | VLAN 99 | 10.1.99.3 | /24 | Management | N/A |
| SW1-Zg | VLAN 99 | 10.1.99.11 | /24 | Management | 10.1.99.1 |
| SW2-Zg | VLAN 99 | 10.1.99.12 | /24 | Management | 10.1.99.1 |
| WLC | Management (VLAN 5) | 10.1.5.10 | /24 | WLC Management | 10.1.5.1 |
| Server 1 | NIC | 10.1.10.10 | /24 | Syslog / SNMP / LibreNMS | 10.1.10.1 |
| DHCP-Server | Gig0/0 | 10.1.10.20 | /24 | DHCP / CUCME / HTTP | 10.1.10.1 |
| RT1-Pl | Gig0/2 | DHCP from ISEP ACADEMY | – | Internet Connection | N/A |
| RT1-Pl | Tunnel0 | 10.0.0.2 | /30 | VPN Pula-Zagreb | N/A |
| RT1-Pl | Tunnel1 | 10.0.0.9 | /30 | VPN Pula-Split | N/A |
| SW1-Pl | VLAN 99 | 10.2.99.11 | /24 | Management | 10.2.99.1 |
| RT1-St | Gig0/2 | DHCP from ISEP ACADEMY | – | Internet Connection | N/A |
| RT1-St | Tunnel0 | 10.0.0.6 | /30 | VPN Split-Zagreb | N/A |
| RT1-St | Tunnel1 | 10.0.0.10 | /30 | VPN Split-Pula | N/A |
| SW1-St | VLAN 99 | 10.3.99.11 | /24 | Management | 10.3.99.1 |

### 2.6 End devices

| Device | Site | VLAN | Port | IP configuration |
|---|---|---|---|---|
| Server 1 (PC + LibreNMS VM) | Zagreb | 10 | SW1-Zg Fa0/1 | static: PC 10.1.10.11/24, VM **10.1.10.10/24**, gw 10.1.10.1, DNS 8.8.8.8 |
| DHCP-Server (router) | Zagreb | 10 | SW1-Zg Fa0/2 | static: 10.1.10.20/24, gw 10.1.10.1 |
| PCA | Zagreb | 20 ADMIN | via phone 1001 → SW1-Zg Fa0/10 | DHCP (10.1.20.11+) |
| PCB | Zagreb | 30 STAFF | via phone 1002 → SW2-Zg Fa0/20 | DHCP (10.1.30.11+) |
| PCC | Pula | 30 STAFF | SW1-Pl Fa0/1 | DHCP (10.2.30.11+) |
| PCD | Split | 30 STAFF | SW1-St Fa0/1 | DHCP (10.3.30.11+) |
| Laptops | all | 50 WIRELESS / 60 GUEST | SSID `WIRELESS` / `GUEST` | DHCP |
| APs | all | 5 AP | Fa0/21 | DHCP (+ option 43 → WLC 10.1.5.10) |
| WLC | Zagreb | 5 (mgmt) | SW2-Zg Fa0/23 | static: 10.1.5.10/24, gw 10.1.5.1 |

Wi-Fi keys: `WIRELESS` → `Cr0at1a2026` · `GUEST` → `Gu3st2026`.

On Windows, a PC can be renewed with `ipconfig /release` + `ipconfig /renew` and checked with `ipconfig /all`.

### 2.7 IP phones

| Site | Phone | Extension | Port | CUCME (option 150) |
|---|---|---|---|---|
| Zagreb | PCA | 1001 | SW1-Zg Fa0/10 | 10.1.10.20 (DHCP-Server) |
| Zagreb | PCB | 1002 | SW2-Zg Fa0/20 | 10.1.10.20 (DHCP-Server) |
| Pula | – | 2001 | SW1-Pl Fa0/16 | 10.2.40.1 (RT1-Pl) |
| Split | – | 3001 | SW1-St Fa0/16 | 10.3.40.1 (RT1-St) |

---

## 3. Global parameters

| Item | Value |
|---|---|
| ISAKMP policy | **100** · AES 128 · SHA · pre-share · DH group 5 |
| Key Zagreb–Pula | `z4gr3bPvl4` |
| Key Zagreb–Split | `z4gr3b$pl1t` |
| Key Pula–Split | `Pvl4$pl1t` |
| Transform set | **TSET** · ESP · AES 128 · SHA |
| Crypto map | **CROATIA** (seq 10 and 20 on each router) |
| OSPF | process **100**, area 0, `network <interface-IP> 0.0.0.0` |
| Router-IDs | RT1-Zg 1.1.1.1 · RT1-Pl 2.2.2.2 · RT1-St 3.3.3.3 · MLS1-Zg 4.4.4.4 · MLS2-Zg 5.5.5.5 |
| NAT | standard ACL `NAT-INSIDE` + PAT (overload) on Gig0/2 |
| Port forwarding (RT1-Zg) | TCP 80, 443, 22 → 10.1.10.20 |
| NTP | RT1-Zg ← `pt.pool.ntp.org`; all other devices ← RT1-Zg |
| SNMP | v2c, community `cisco` RO, only from 10.1.10.10 |
| Syslog | 10.1.10.10, trap informational |
| SSH | only from ADMIN (10.1.20.0/24) and STAFF (10.1.30, 10.2.30, 10.3.30) |
| DNS | 8.8.8.8 |
| Local user | `admin` / `cisco` (enable secret `class`). Change if the instructor defines other credentials |

### NTP server for each device

| Devices | `ntp server` |
|---|---|
| RT1-Zg | `pt.pool.ntp.org` (see Zagreb) |
| MLS1-Zg, SW1-Zg, DHCP-Server | 10.1.255.1 |
| MLS2-Zg, SW2-Zg, WLC | 10.1.255.5 |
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
| Clear the WLC Config | `clear config` + `reset system` |
| Clear the APs Config | `clear capwap private-config` + `reload` (or hold the MODE button at boot) |

```
enable
erase startup-config
delete flash:vlan.dat
reload
! (answer "no" to "save?")
show sdm prefer
```

> On the APs, `clear capwap private-config` usually requires `debug capwap console cli` first (default password: `Cisco`).

## 5. Part 2 – Base configuration

Since the addressing is new, instead of reloading the SRWE configs use the **"Part 2 – Base configuration"** section of each site.

---

## 6. Base + commands common to ALL IOS devices

Apply on RT1-Zg, MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, DHCP-Server, RT1-Pl, SW1-Pl, RT1-St and SW1-St.
Only change the `hostname` and the `ntp server` (table in section 3).

```
enable
configure terminal
hostname <DEVICE-NAME>
no ip domain-lookup
ip domain-name croatia.local
enable secret class
service password-encryption
username admin privilege 15 secret cisco
banner motd #Authorized personnel only#
line console 0
 logging synchronous
 exec-timeout 10 0
 login local
exit
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3
login block-for 120 attempts 3 within 60
!
! ---------- Time zone (Annex 2) ----------
clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00
service timestamps log datetime msec localtime show-timezone
service timestamps debug datetime msec localtime show-timezone
!
! ---------- Part 8 – NTP (see table) ----------
ntp server 10.1.255.1
!
! ---------- Part 9 – SNMP v2c RO, only from Server 1 (Part 10c) ----------
ip access-list standard SNMP-SRV1
 permit host 10.1.10.10
 deny any log
exit
snmp-server community cisco RO SNMP-SRV1
snmp-server location Croatia
snmp-server contact admin@croatia.local
snmp-server enable traps
snmp-server host 10.1.10.10 version 2c cisco
!
! ---------- Part 9 – Syslog ----------
logging host 10.1.10.10
logging trap informational
logging on
!
! ---------- Part 10d – SSH only from ADMIN and STAFF ----------
ip access-list standard SSH-ADMIN-STAFF
 remark ADMIN Zagreb
 permit 10.1.20.0 0.0.0.255
 remark STAFF Zagreb / Pula / Split
 permit 10.1.30.0 0.0.0.255
 permit 10.2.30.0 0.0.0.255
 permit 10.3.30.0 0.0.0.255
 deny any log
exit
line vty 0 15
 transport input ssh
 login local
 exec-timeout 10 0
 access-class SSH-ADMIN-STAFF in
exit
end
copy running-config startup-config
```

> If `crypto key generate rsa general-keys modulus 1024` is not accepted, use just `crypto key generate rsa` and type 1024 when prompted.

### Common verification

```
show clock detail
show ntp status
show ntp associations
show snmp community
show logging
show access-lists
show ip ssh
```

---

## 7. Layer 2 security policy (SRWE)

Applied on every access switch (SW1-Zg, SW2-Zg, SW1-Pl, SW1-St). The trunk part also applies to the MLS. The commands are in each site's file.

| Feature | Configuration | Why |
|---|---|---|
| Native VLAN | 888 (NATIVE, no IP) on every switch-to-switch / switch-to-router trunk | prevents VLAN hopping through the default native VLAN 1 |
| DTP | `switchport nonegotiate` on every port | ports never become trunks on their own |
| Allowed VLANs | explicit list on every trunk | only the VLANs that are needed cross each trunk |
| Unused ports | VLAN 999 (PARKING) + `shutdown` | nobody can just plug in |
| Port security | `sticky`, `violation restrict`; max 2 (one device), max 3 (PC + phone, or PC + VM) | limits MACs per port, without err-disabling the port |
| PortFast + BPDU Guard | every access port (and the AP trunk) | fast ports, and a port that receives a BPDU gets shut down |
| DHCP snooping | VLANs 5, 20, 30, 40, 50, 60 (not 10). Trusted: uplinks, WLC port | blocks rogue DHCP servers |
| `no ip dhcp snooping information option` | on the 2960s | otherwise the MLS relay drops requests with option 82 |
| Dynamic ARP Inspection | same VLANs, `validate src-mac dst-mac ip`. Trusted: uplinks, WLC, FlexConnect AP | blocks ARP spoofing using the snooping table |
| Rate limit | `ip dhcp snooping limit rate 15` on access ports | prevents DHCP starvation |
| Internet interface (RT1) | `no cdp enable`, `no ip proxy-arp`, `no ip redirects`, `no ip unreachables` | leaks less information to the outside network |
| Login | `login block-for 120 attempts 3 within 60`, `exec-timeout 10 0`, SSH v2 only | protects against brute force and idle sessions |

> **VLAN 10 and DAI:** VLAN 10 (servers) is left out of snooping/DAI because its devices are static and the DHCP-Server sits on an access port. In the previous project, DAI with static devices caused ping failures. If you want DAI on VLAN 10 anyway, create an ARP ACL with the IP-MAC pairs (`arp access-list STATIC` + `ip arp inspection filter STATIC vlan 10`).

---

## 8. Part 9c – LibreNMS on Server 1

1. Server 1 (PC) with IP **10.1.10.10/24**, gateway 10.1.10.1, connected to SW1-Zg in VLAN 10.
2. Import the LibreNMS OVA image into VirtualBox (https://docs.librenms.org/Installation/Images/). Set the network adapter to **bridged** and give the VM the IP 10.1.10.10 (the physical PC then uses another VLAN 10 IP, e.g. 10.1.10.11).
3. In the UI: **Devices → Add Device**, using each device's management IP (table 2.5), SNMP v2c and community `cisco`.
4. Syslog: `$config['enable_syslog'] = 1;` and rsyslog/syslog-ng forwarding to LibreNMS (https://docs.librenms.org/Extensions/Syslog/).

---

## 9. Part 11 – Backup with Ansible (WSL)

> The WSL PC must be in VLAN 20 (ADMIN) or 30 (STAFF) because of the SSH ACL.

```bash
sudo apt update && sudo apt install -y ansible python3-paramiko
ansible-galaxy collection install cisco.ios
mkdir -p ~/ensa-backup && cd ~/ensa-backup
```

`inventory.ini`
```ini
[routers]
RT1-Zg   ansible_host=10.1.255.1
RT1-Pl   ansible_host=10.0.0.2
RT1-St   ansible_host=10.0.0.6
DHCP-SRV ansible_host=10.1.10.20

[switches]
MLS1-Zg ansible_host=10.1.99.2
MLS2-Zg ansible_host=10.1.99.3
SW1-Zg  ansible_host=10.1.99.11
SW2-Zg  ansible_host=10.1.99.12
SW1-Pl  ansible_host=10.2.99.11
SW1-St  ansible_host=10.3.99.11

[cisco:children]
routers
switches

[cisco:vars]
ansible_connection=ansible.netcommon.network_cli
ansible_network_os=cisco.ios.ios
ansible_user=admin
ansible_password=cisco
ansible_become=yes
ansible_become_method=enable
ansible_become_password=class
```

`backup.yml`
```yaml
- name: Back up the intermediate devices' configurations
  hosts: cisco
  gather_facts: no
  tasks:
    - name: Save running-config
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

> If SSH fails because of the algorithms (older IOS), add to `~/.ssh/config`: `KexAlgorithms +diffie-hellman-group14-sha1` and `HostKeyAlgorithms +ssh-rsa`.

---

## 10. Test plan (evidence for the report)

Run the tests in this order: each one depends on the previous ones.

| # | Part | Test | From | Command | Expected result |
|---|---|---|---|---|---|
| 1 | 3 | Public IP received | each RT1 | `show ip interface brief` | Gig0/2 up/up with an ISEP ACADEMY IP |
| 2 | 4 | IKE phase 1 | each RT1 | `show crypto isakmp sa` | 2 SAs in `QM_IDLE` state |
| 3 | 4 | IPSec phase 2 | each RT1 | `show crypto ipsec sa` | `#pkts encaps` / `#pkts decaps` increasing |
| 4 | 4 | Tunnels | RT1-Zg | `ping 10.0.0.2` · `ping 10.0.0.6` | 100 % |
| 5 | 5 | OSPF neighbours | RT1-Zg | `show ip ospf neighbor` | 4 neighbours (Tunnel0, Tunnel1, MLS1, MLS2) in `FULL` |
| 6 | 5 | OSPF routes | RT1-Pl | `show ip route ospf` | 10.1.x, 10.3.x, and `O*E2 0.0.0.0/0` |
| 7 | 5f | Full connectivity | PCC (Pula) | `ping 10.1.20.x` (PCA) · `ping 10.3.30.x` (PCD) | success |
| 8 | 5f | Full connectivity | PCA | `tracert 10.2.30.x` | goes through MLS → RT1-Zg → 10.0.0.2 |
| 9 | 6c | Internet | PCA, PCC, PCD | `ping 8.8.8.8` · `nslookup cisco.com` | success |
| 10 | 6 | NAT | each RT1 | `show ip nat translations` | inside addresses translated to Gig0/2 |
| 11 | 6e | Port forwarding | PC on the ISEP ACADEMY network | browser `http://<PUB_ZG>` · `https://<PUB_ZG>` · `ssh admin@<PUB_ZG>` | DHCP-Server login page / SSH prompt |
| 12 | 7 | Phone registration | DHCP-Server, RT1-Pl, RT1-St | `show ephone registered` | phones `REGISTERED` |
| 13 | 7 | Calls | phone 1001 | dial 1002, 2001, 3001 | all ring |
| 14 | 8 | NTP | each device | `show ntp status` | `Clock is synchronized`, stratum = RT1-Zg's + 1 |
| 15 | 9 | Syslog | any device | `conf t` → `exit`, then check LibreNMS → Syslog | `%SYS-5-CONFIG_I` message appears |
| 16 | 9 | SNMP | Server 1 | LibreNMS → Devices | all devices `up` with data |
| 17 | 10a | GUEST to the Internet | laptop on SSID GUEST | `ping 8.8.8.8` | success |
| 18 | 10a | GUEST to internal | laptop on SSID GUEST | `ping 10.1.10.10` | **fails** (`show access-lists GUEST-IN` matches increasing) |
| 19 | 10b | VoIP without Internet | DHCP-Server / RT1 | `show access-lists VOIP-IN` after phone traffic | phones work; `deny ip any any` only matches Internet-bound traffic |
| 20 | 10c | SNMP only from Server 1 | PCA | `snmpwalk -v2c -c cisco 10.1.99.11` (or a MIB browser) | **timeout**; from Server 1 it works |
| 21 | 10d | SSH allowed | PCA (ADMIN) / PCC (STAFF) | `ssh admin@10.1.99.11` | login prompt |
| 22 | 10d | SSH denied | laptop on SSID WIRELESS | `ssh admin@10.1.99.11` | **refused** (`show access-lists SSH-ADMIN-STAFF` matches) |
| 23 | L2 sec | Port security | SW1-Pl | `show port-security` | sticky MACs learned, violation count 0 |
| 24 | L2 sec | DHCP snooping / DAI | SW1-Zg | `show ip dhcp snooping binding` · `show ip arp inspection statistics` | bindings for the PCs/phones, no drops for legitimate hosts |
| 25 | 11 | Backup | WSL | `ansible-playbook -i inventory.ini backup.yml` | `ok=10`, one `.cfg` per device in `backups/` |

---

## 11. Notes and risks

- **Router interface names.** The commands use `GigabitEthernet0/0`, `0/1` and `0/2` (Cisco 2911). On an **ISR 4221** the names are `GigabitEthernet0/0/0`, `0/0/1`… (find and replace before pasting). The 4221 only has 2 onboard GE ports, so RT1-Zg (which needs 3) is most likely a 2911. On the physical **MLS**, interfaces may be `FastEthernet0/X`.
- **NTP.** `pt.pool.ntp.org` needs DNS and Internet from RT1-Zg. If the ISEP network blocks it, use the NTP server the instructor gives you, or `ntp master 3` on RT1-Zg as a last resort.
- **DH group 5.** Some recent IOS XE versions show a *deprecated* warning for group 5. It still works, and it is what the assignment asks for.
- **DHCP public IPs.** If an RT1 gets a different IP after a reload, update the `tunnel destination`, `set peer`, `crypto isakmp key … address` and the crypto ACLs on the other two routers.
- **Part 6d vs 10d.** The SSH ACL on the DHCP-Server also blocks the forwarded SSH coming from outside. See the note in `Zagreb/README.md`.
- **Phone firmware.** `copy http://172.16.208.100/...` only works when the router has Internet access through ISEP ACADEMY (Part 3 done).
- **IPv6** is not included. The ENSA assignment doesn't ask for it, and adding it would mean OSPFv3, IPv6 over the tunnels and IPv6 ACLs.
- **Not tested on real equipment.** Expect small syntax adjustments depending on the IOS version (e.g. `crypto key generate rsa`, `load 7912 …`). Check every block with the matching `show` commands before moving on.
