# CCNAv7 ENSA – Final Exam (Zagreb · Pula · Split)

Croatian company with its headquarters in **Zagreb (HQ)** and branches in **Pula** and **Split**.
The ENSA lab continues the SRWE deployment: the SRWE addressing and configuration are kept, and the links between sites become **GRE over IPSec tunnels**. Each RT1 gets its public address via **DHCP from the ISEP ACADEMY network** (RT1-Zg on Gig0/2; Pula and Split routers on Gig0/0).

| File | Contents |
|---|---|
| [`README.md`](README.md) | Addressing plan (IPv4/IPv6), parameters, common commands, L2 security policy, Parts 1, 9c and 11, test plan, notes |
| [`Zagreb/README.md`](Zagreb/README.md) | RT1-Zg, MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, DHCP-SRV (CUCME), WLC1-Zg, AP1-Zg |
| [`Pula/README.md`](Pula/README.md) | 4Fun-Pl (CUCME), SW1-Pl, AP1-Pl |
| [`Split/README.md`](Split/README.md) | Grila-ST (CUCME, RT1-St in the topology), SW1-St, AP1-St |
| [`ccnav7_ensa_final_lab-2026.pdf`](ccnav7_ensa_final_lab-2026.pdf) | ENSA assignment (PDF) |

**Recommended order:** Part 1 (wipe + SDM) → common base (section 6) on every IOS device → **Part 2 (SRWE base)** of each site: switches first, then MLS/routers, then DHCP-SRV, WLC and APs → ENSA Parts 3 to 10 per site → test plan (section 10).

> Values that can only be read in the lab:
> - `<PUB_ZG>`, `<PUB_PL>`, `<PUB_ST>`: the IP each Internet interface receives via DHCP (`show ip interface brief`)
> - `<MAC_TEL_xxxx>`: each phone's MAC address (label under the phone, or `show cdp neighbors detail`)
> - `<CURRENT_NAME_AP_…>`: the APs' default names on the WLC (`show ap summary`)
> - `<MAC_DHCP_SRV>`, `<MAC_SRV1_VM>`, `<MAC_SRV1_PC>`: MACs of the static hosts in VLAN 10, for the DAI ARP ACL (`show mac address-table interface fa0/1` / `fa0/2`)

---

## 1. Topology (summary)

```
                      ISEP ACADEMY (Internet / DHCP)   (replaces SW0 from SRWE)
              Gig0/2 │           Gig0/0 │           Gig0/0 │
                  RT1-Zg            4Fun-Pl             Grila-ST
   GRE/IPSec tunnels: Zg–Pl (10.0.0.0/30) · Zg–St (10.0.0.4/30) · Pl–St (10.0.0.8/30)

   Zagreb:  RT1-Zg Gig0/0 ── Gig0/1 MLS1-Zg ══ Po1 (Gig0/2-3, static) ══ MLS2-Zg Gig0/1 ── Gig0/1 RT1-Zg
            MLS1/MLS2 Gig0/4-5 ── Gig0/1-2 SW1-Zg / SW2-Zg (trunks)
            SW1-Zg: Fa0/1-5 SERVERS (DHCP-SRV Fa0/1, Server 1 Fa0/2) · Fa0/6-13 ADMIN+VoIP (PCA + 1001 Fa0/10) · Fa0/14-20 STAFF+VoIP
            SW2-Zg: Fa0/1-10 ADMIN+VoIP · Fa0/11-20 STAFF+VoIP (PCB + 1002 Fa0/20) · Fa0/21-22 APs (AP1-Zg Fa0/21) · Fa0/23 WLC
   Pula:    4Fun-Pl Gig0/1 ── Fa0/2 SW1-Pl: PCC Fa0/1 · phone 2001 Fa0/16 · AP1-Pl Fa0/21
   Split:   Grila-ST Gig0/1 ── Fa0/2 SW1-St: PCD Fa0/1 · phone 3001 Fa0/16 · AP1-St Fa0/21
```

> **Router Internet ports (lab cabling):** RT1-Zg uses Gig0/2 (Gig0/0 and Gig0/1 go to the MLS). The Pula and Split routers only use two ports: **Gig0/1 → switch Fa0/2** and **Gig0/0 → ISEP ACADEMY**.
>
> **Ports and cabling follow the ENSA topology drawing.** Addressing and configuration come from SRWE. Where the two differ (the SRWE text puts the branch router on Fa0/1), the ENSA drawing wins: router on **Fa0/2**, PC on **Fa0/1**.

---

## 2. Addressing plan (SRWE Part 1)

### 2.1 Address blocks (from the SRWE assignment)

| Location | IPv4 | IPv6 |
|---|---|---|
| Zagreb | 172.20.0.0/21 | 2001:A::/61 |
| Pula | 172.20.8.0/22 | 2001:B::/61 |
| Split | 172.20.12.0/23 | 2001:C::/61 |
| Zagreb-Pula (Tunnel) | 10.0.0.0/30 | link-local |
| Zagreb-Split (Tunnel) | 10.0.0.4/30 | link-local |
| Pula-Split (Tunnel) | 10.0.0.8/30 | link-local |

VLSM, largest networks first. A /61 only holds eight /64s, so each site's eight LANs use all of them. The point-to-point links (RT1↔MLS and the tunnels) use **IPv6 link-local addresses only**, as SRWE asks for the inter-router connections.

All three sites fit in **172.20.0.0/20** (`172.20.0.0 0.0.15.255`), the summary used in the NAT and ENSA ACLs.

### 2.2 Zagreb – HQ (172.20.0.0/21 · 2001:A::/61)

HSRP (IPv4): `.1` of each subnet = virtual IP, `.2` = MLS1-Zg, `.3` = MLS2-Zg. IPv6: `::2` = MLS1-Zg, `::3` = MLS2-Zg (no HSRP for IPv6, hosts learn both routers via RA).

| VLAN | Network | IPv4 subnet | Mask | VIP (gateway) | MLS1 / MLS2 | IPv6 /64 |
|---|---|---|---|---|---|---|
| 5 | APs | 172.20.7.64/27 | 255.255.255.224 | 172.20.7.65 | 172.20.7.66 / 172.20.7.67 | 2001:A:0:7::/64 |
| 6 | MANAGEMENT | 172.20.7.0/27 | 255.255.255.224 | 172.20.7.1 | 172.20.7.2 / 172.20.7.3 | 2001:A:0:5::/64 |
| 10 | SERVERS | 172.20.7.32/27 | 255.255.255.224 | 172.20.7.33 | 172.20.7.34 / 172.20.7.35 | 2001:A:0:6::/64 |
| 20 | ADMINISTRATION | 172.20.4.0/24 | 255.255.255.0 | 172.20.4.1 | 172.20.4.2 / 172.20.4.3 | 2001:A:0:2::/64 |
| 30 | STAFF | 172.20.5.0/24 | 255.255.255.0 | 172.20.5.1 | 172.20.5.2 / 172.20.5.3 | 2001:A:0:3::/64 |
| 40 | VOIP | 172.20.0.0/23 | 255.255.254.0 | 172.20.0.1 | 172.20.0.2 / 172.20.0.3 | 2001:A:0:0::/64 |
| 50 | WIRELESS | 172.20.2.0/23 | 255.255.254.0 | 172.20.2.1 | 172.20.2.2 / 172.20.2.3 | 2001:A:0:1::/64 |
| 60 | GUESTS | 172.20.6.0/24 | 255.255.255.0 | 172.20.6.1 | 172.20.6.2 / 172.20.6.3 | 2001:A:0:4::/64 |
| – | RT1-Zg ↔ MLS1-Zg | 172.20.7.96/30 | 255.255.255.252 | – | RT1 .97 / MLS1 .98 | link-local |
| – | RT1-Zg ↔ MLS2-Zg | 172.20.7.100/30 | 255.255.255.252 | – | RT1 .101 / MLS2 .102 | link-local |
| – | Free space | 172.20.7.104 – 172.20.7.255 | – | – | – | – |

| Users per network (SRWE) | Prefix chosen | Usable hosts |
|---|---|---|
| VoIP 500, Wireless-Zg 500 | /23 | 510 |
| Administration 250, Staff 250, Guests-Zg 250 | /24 | 254 |
| Management 30, Servers 30, APs 30 | /27 | 30 |

### 2.3 Pula – BR (172.20.8.0/22 · 2001:B::/61)

| Network | Interface | IPv4 subnet | Mask | Gateway (4Fun-Pl) | IPv6 /64 (gateway `::1`) | Note |
|---|---|---|---|---|---|---|
| Engineering - 250 users | Lo0 | 172.20.8.0/24 | 255.255.255.0 | 172.20.8.1 | 2001:B:0:0::/64 |  |
| WIRELESS | Gig0/1.50 (VLAN 50) | 172.20.9.0/24 | 255.255.255.0 | 172.20.9.1 | 2001:B:0:1::/64 |  |
| Communication - 100 users | Lo2 | 172.20.10.0/25 | 255.255.255.128 | 172.20.10.1 | 2001:B:0:2::/64 |  |
| STAFF | Gig0/1.30 (VLAN 30) | 172.20.10.128/25 | 255.255.255.128 | 172.20.10.129 | 2001:B:0:3::/64 |  |
| GUESTS | Gig0/1.60 (VLAN 60) | 172.20.11.0/26 | 255.255.255.192 | 172.20.11.1 | 2001:B:0:4::/64 |  |
| Design - 25 users → **VOIP (VLAN 40)** | Lo1 → Gig0/1.40 | 172.20.11.64/26 | 255.255.255.192 | 172.20.11.65 | 2001:B:0:5::/64 | ENSA Part 3 Step 3 |
| APs | Gig0/1.5 (VLAN 5) | 172.20.11.128/29 | 255.255.255.248 | 172.20.11.129 | 2001:B:0:6::/64 |  |
| MANAGEMENT | Gig0/1.6 (VLAN 6) | 172.20.11.136/29 | 255.255.255.248 | 172.20.11.137 | 2001:B:0:7::/64 |  |
| Free space | – | 172.20.11.144 – 172.20.11.255 | – | – | – | |

> Design is 25 users in the SRWE worksheet and 50 in the drawing, so it gets a /26 (62 hosts), which covers both.

### 2.4 Split – BR (172.20.12.0/23 · 2001:C::/61)

| Network | Interface | IPv4 subnet | Mask | Gateway (Grila-ST) | IPv6 /64 (gateway `::1`) | Note |
|---|---|---|---|---|---|---|
| STAFF | Gig0/1.30 (VLAN 30) | 172.20.12.0/25 | 255.255.255.128 | 172.20.12.1 | 2001:C:0:0::/64 |  |
| WIRELESS | Gig0/1.50 (VLAN 50) | 172.20.12.128/25 | 255.255.255.128 | 172.20.12.129 | 2001:C:0:1::/64 |  |
| Multimedia - 50 users | Lo0 | 172.20.13.0/26 | 255.255.255.192 | 172.20.13.1 | 2001:C:0:2::/64 |  |
| Design - 50 users → **VOIP (VLAN 40)** | Lo1 → Gig0/1.40 | 172.20.13.64/26 | 255.255.255.192 | 172.20.13.65 | 2001:C:0:3::/64 | ENSA Part 3 Step 3 |
| Communication - 50 users | Lo2 | 172.20.13.128/26 | 255.255.255.192 | 172.20.13.129 | 2001:C:0:4::/64 |  |
| GUESTS | Gig0/1.60 (VLAN 60) | 172.20.13.192/27 | 255.255.255.224 | 172.20.13.193 | 2001:C:0:5::/64 |  |
| APs | Gig0/1.5 (VLAN 5) | 172.20.13.224/29 | 255.255.255.248 | 172.20.13.225 | 2001:C:0:6::/64 |  |
| MANAGEMENT | Gig0/1.6 (VLAN 6) | 172.20.13.232/29 | 255.255.255.248 | 172.20.13.233 | 2001:C:0:7::/64 |  |
| Free space | – | 172.20.13.240 – 172.20.13.255 | – | – | – | |

> Split's /23 (512 addresses) is tight: Guests-St (30 users) gets a /27 (30 hosts) because a /26 would not fit.

### 2.5 Interface table (ENSA Part 3 – Step 2)

| Device | Interface | IPv4 address | Prefix | IPv6 address | Description | Gateway |
|---|---|---|---|---|---|---|
| RT1-Zg | Gig0/2 | DHCP from ISEP ACADEMY | – | – | Internet Connection | N/A |
| RT1-Zg | Gig0/0 | 172.20.7.97 | /30 | FE80::1 | Link to MLS1-Zg | N/A |
| RT1-Zg | Gig0/1 | 172.20.7.101 | /30 | FE80::1 | Link to MLS2-Zg | N/A |
| RT1-Zg | Tunnel0 | 10.0.0.1 | /30 | FE80::1 | VPN Zagreb-Pula | N/A |
| RT1-Zg | Tunnel1 | 10.0.0.5 | /30 | FE80::1 | VPN Zagreb-Split | N/A |
| MLS1-Zg | Gig0/1 | 172.20.7.98 | /30 | FE80::2 | Link to RT1-Zg | N/A |
| MLS1-Zg | VLAN 5/6/10/20/30/40/50/60 | `.2` of each subnet | – | `::2` + FE80::2 | SVIs | N/A |
| MLS2-Zg | Gig0/1 | 172.20.7.102 | /30 | FE80::3 | Link to RT1-Zg | N/A |
| MLS2-Zg | VLAN 5/6/10/20/30/40/50/60 | `.3` of each subnet | – | `::3` + FE80::3 | SVIs | N/A |
| SW1-Zg | VLAN 6 | 172.20.7.11 | /27 | 2001:A:0:5::11 | Management | 172.20.7.1 |
| SW2-Zg | VLAN 6 | 172.20.7.12 | /27 | 2001:A:0:5::12 | Management | 172.20.7.1 |
| WLC1-Zg | management (untagged, VLAN 6) | 172.20.7.10 | /27 | – | WLC Management | 172.20.7.1 |
| WLC1-Zg | wireless-zg (VLAN 50) | 172.20.2.10 | /23 | – | Wireless Zagreb | 172.20.2.1 |
| WLC1-Zg | guests-zg (VLAN 60) | 172.20.6.10 | /24 | – | Guests Zagreb | 172.20.6.1 |
| AP1-Zg | Fa1 | 172.20.7.70 | /27 | – | AP Zagreb | 172.20.7.65 |
| DHCP-SRV | Gig0/0 | 172.20.7.40 | /27 | 2001:A:0:6::40 | DHCP / CUCME / HTTP | 172.20.7.33 |
| Server 1 (LibreNMS) | NIC | 172.20.7.50 | /27 | 2001:A:0:6::50 | Syslog / SNMP | 172.20.7.33 |
| 4Fun-Pl | Gig0/0 | DHCP from ISEP ACADEMY | – | – | Internet Connection | N/A |
| 4Fun-Pl | Tunnel0 | 10.0.0.2 | /30 | FE80::20 | VPN Pula-Zagreb | N/A |
| 4Fun-Pl | Tunnel1 | 10.0.0.9 | /30 | FE80::20 | VPN Pula-Split | N/A |
| SW1-Pl | VLAN 6 | 172.20.11.138 | /29 | 2001:B:0:7::2 | Management | 172.20.11.137 |
| AP1-Pl | Fa1 | 172.20.11.130 | /29 | – | AP Pula | 172.20.11.129 |
| Grila-ST | Gig0/0 | DHCP from ISEP ACADEMY | – | – | Internet Connection | N/A |
| Grila-ST | Tunnel0 | 10.0.0.6 | /30 | FE80::30 | VPN Split-Zagreb | N/A |
| Grila-ST | Tunnel1 | 10.0.0.10 | /30 | FE80::30 | VPN Split-Pula | N/A |
| SW1-St | VLAN 6 | 172.20.13.234 | /29 | 2001:C:0:7::2 | Management | 172.20.13.233 |
| AP1-St | Fa1 | 172.20.13.226 | /29 | – | AP Split | 172.20.13.225 |

Link-local addresses (SRWE Part 6d): RT1-Zg FE80::1 · MLS1-Zg FE80::2 · MLS2-Zg FE80::3 · DHCP-SRV FE80::4 · SW1-Zg FE80::11 · SW2-Zg FE80::12 · 4Fun-Pl FE80::20 · SW1-Pl FE80::21 · Grila-ST FE80::30 · SW1-St FE80::31.

### 2.6 End devices

| Device | Site | VLAN | Port | IP configuration |
|---|---|---|---|---|
| Server 1 (PC + LibreNMS VM) | Zagreb | 10 SERVERS | SW1-Zg Fa0/2 | static: VM **172.20.7.50/27**, PC 172.20.7.51/27, gw 172.20.7.33 · IPv6 2001:A:0:6::50/64 |
| DHCP-SRV (router) | Zagreb | 10 SERVERS | SW1-Zg Fa0/1 | static: 172.20.7.40/27, gw 172.20.7.33 · 2001:A:0:6::40/64 |
| PCA | Zagreb | 20 ADMINISTRATION | via phone 1001 → SW1-Zg Fa0/10 | DHCPv4 + DHCPv6 |
| PCB | Zagreb | 30 STAFF | via phone 1002 → SW2-Zg Fa0/20 | DHCPv4 + DHCPv6 |
| PCC | Pula | 30 STAFF | SW1-Pl Fa0/1 | DHCPv4 + DHCPv6 |
| PCD | Split | 30 STAFF | SW1-St Fa0/1 | DHCPv4 + DHCPv6 |
| Laptops | all | 50 WIRELESS / 60 GUESTS | SSIDs WIRELESS-xx / GUESTS-xx (PSK `ciscocisco`) | DHCP from the local site (FlexConnect) |
| APs | all | 5 APs | Fa0/21 | static via `capwap ap ip address` (table 2.5) |

On Windows: `ipconfig /release`, `ipconfig /renew`, `ipconfig /renew6`, `ipconfig /all`.

### 2.7 IP phones

| Site | Phone | Extension | Port | Voice network | CUCME (option 150) |
|---|---|---|---|---|---|
| Zagreb | with PCA | 1001 | SW1-Zg Fa0/10 | 172.20.0.0/23 | 172.20.7.40 (DHCP-SRV) |
| Zagreb | with PCB | 1002 | SW2-Zg Fa0/20 | 172.20.0.0/23 | 172.20.7.40 (DHCP-SRV) |
| Pula | – | 2001 | SW1-Pl Fa0/16 | 172.20.11.64/26 | 172.20.11.65 (4Fun-Pl) |
| Split | – | 3001 | SW1-St Fa0/16 | 172.20.13.64/26 | 172.20.13.65 (Grila-ST) |

---

## 3. Global parameters

| Item | Value |
|---|---|
| Domain | `isepacademy.ccna.itn.com` |
| Local user | `cisco` / `classclass` · enable secret `classclass` · console password `classclass` |
| Password policy | `security passwords min-length 10` + `service password-encryption` |
| VTY | SSH only, user `cisco`, `exec-timeout 0 30`, `login block-for 300 attempts 3 within 120` |
| WLC | `cisco` / `Cisco12345` · SSIDs PSK `ciscocisco` |
| VLANs | 5 APs · 6 MANAGEMENT · 7 NATIVE · 10 SERVERS · 20 ADMINISTRATION · 30 STAFF · 40 VOIP · 50 WIRELESS · 60 GUESTS · 99 BLACKHOLE |
| EtherChannel | Po1, MLS1/MLS2 Gig0/2-3, **static** (`mode on`) |
| HSRP / STP root | MLS1: active/primary root for 5, 6, 10, 20, 30 · MLS2: active/primary root for 40, 50, 60 · Rapid PVST+ |
| ISAKMP policy | **100** · AES 128 · SHA · pre-share · DH group 5 |
| Keys | Zagreb–Pula `z4gr3bPvl4` · Zagreb–Split `z4gr3b$pl1t` · Pula–Split `Pvl4$pl1t` |
| Transform set / crypto map | **TSET** (ESP AES 128 SHA) · **CROATIA** (seq 10 and 20) |
| OSPF | IPv4 process **100**, area 0, `network <interface-IP> 0.0.0.0` · IPv6: OSPFv3 process 100, area 0 |
| Router-IDs | RT1-Zg 1.1.1.1 · 4Fun-Pl 2.2.2.2 · Grila-ST 3.3.3.3 · MLS1-Zg 4.4.4.4 · MLS2-Zg 5.5.5.5 |
| NAT | standard ACL `NAT-INSIDE` (172.20.0.0/20 + tunnels) + PAT on the Internet interface · RT1-Zg: TCP 80/443/22 → 172.20.7.40 |
| NTP | RT1-Zg ← `pt.pool.ntp.org`; everything else ← RT1-Zg (table below) |
| SNMP / Syslog | v2c community `cisco` RO only from 172.20.7.50 · syslog 172.20.7.50, trap informational |
| SSH allowed from | ADMINISTRATION 172.20.4.0/24 · STAFF 172.20.5.0/24, 172.20.10.128/25, 172.20.12.0/25 |
| DNS | 8.8.8.8 · 2001:4860:4860::8888 |

### NTP server for each device

| Devices | `ntp server` |
|---|---|
| RT1-Zg | `pt.pool.ntp.org` (see Zagreb) |
| MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, DHCP-SRV, WLC1-Zg | 172.20.7.97 |
| 4Fun-Pl, SW1-Pl | 10.0.0.1 |
| Grila-ST, SW1-St | 10.0.0.5 |

### Management addresses (`ip host` table)

| Host | IP |
|---|---|
| RT1-Zg | 172.20.7.97 |
| MLS1-Zg | 172.20.7.2 |
| MLS2-Zg | 172.20.7.3 |
| SW1-Zg | 172.20.7.11 |
| SW2-Zg | 172.20.7.12 |
| WLC1-Zg | 172.20.7.10 |
| DHCP-SRV | 172.20.7.40 |
| SERVER1 | 172.20.7.50 |
| 4Fun-Pl | 10.0.0.2 |
| SW1-Pl | 172.20.11.138 |
| Grila-ST | 10.0.0.6 |
| SW1-St | 172.20.13.234 |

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
| Clear the WLC Config | reboot, press `Esc` at boot → option **5. Clear Configuration** (or `clear config` + `reset system`) |
| Clear the APs Config | hold the **MODE** button for 30 s while powering on (or `clear capwap private-config` + `reload`) |

```
enable
erase startup-config
delete flash:vlan.dat
reload
! (answer "no" to "save?")
show sdm prefer
```

SDM template for IPv6 (SRWE Part 2), then reload again:
```
! 2960 (SW1-Zg, SW2-Zg, SW1-Pl, SW1-St)
configure terminal
sdm prefer dual-ipv4-and-ipv6 default
end
reload
! 3560 (MLS1-Zg, MLS2-Zg)
configure terminal
sdm prefer dual-ipv4-and-ipv6 routing
end
reload
```

> On the APs, `clear capwap private-config` usually requires `debug capwap console cli` first (default password: `Cisco`).

## 5. Part 2 – Reload Configurations From the Previous Deployment (SRWE)

Each site file has a **"Part 2 – SRWE base"** section with the full SRWE configuration (Parts 3 to 12) for that site's devices, already using the addressing above:

| SRWE part | Where |
|---|---|
| 3 – Initial configuration | section 6 of this README (common to all devices) |
| 4 – EtherChannel | Zagreb → MLS |
| 5 – VLANs, trunks, access ports | each switch |
| 6 – IPv4 / IPv6 interfaces | each router, MLS and switch |
| 7 – STP | Zagreb → MLS |
| 8 – DHCPv4 / DHCPv6 | Zagreb → DHCP-SRV and MLS (relay) · Pula/Split → RT1 |
| 9 – HSRP | Zagreb → MLS |
| 10 – Security | each switch (policy in section 7) |
| 11 – Static routes | **not configured**: ENSA Part 5 replaces them with OSPF. If the old SRWE config was loaded, remove them as shown in Part 5 of each site |
| 12 – WLC / APs | Zagreb → WLC1-Zg and AP1-Zg · Pula/Split → AP |

The SRWE inter-site links (Gig0/2.102 / .103 / .203 through SW0) are not created either, because ENSA Part 3 replaces them with the DHCP Internet connection and the tunnels.

---

## 6. Common configuration for ALL IOS devices (SRWE Part 3 + ENSA Parts 8, 9, 10c/d)

Apply on RT1-Zg, MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, DHCP-SRV, 4Fun-Pl, SW1-Pl, Grila-ST and SW1-St.
Only change the `hostname` and the `ntp server` (table in section 3).

```
enable
configure terminal
! ---------- SRWE Part 3 – Initial configuration ----------
no ip domain-lookup
hostname <DEVICE-NAME>
ip domain-name isepacademy.ccna.itn.com
security passwords min-length 10
service password-encryption
enable secret classclass
username cisco privilege 15 secret classclass
banner motd #WARNING: Authorized access only. All activity is monitored and logged.#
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
!
! ---------- Host table ----------
ip host RT1-Zg 172.20.7.97
ip host MLS1-Zg 172.20.7.2
ip host MLS2-Zg 172.20.7.3
ip host SW1-Zg 172.20.7.11
ip host SW2-Zg 172.20.7.12
ip host WLC1-Zg 172.20.7.10
ip host DHCP-SRV 172.20.7.40
ip host SERVER1 172.20.7.50
ip host 4Fun-Pl 10.0.0.2
ip host SW1-Pl 172.20.11.138
ip host Grila-ST 10.0.0.6
ip host SW1-St 172.20.13.234
!
! ---------- Time zone (ENSA Annex 2) ----------
clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00
service timestamps log datetime msec localtime show-timezone
service timestamps debug datetime msec localtime show-timezone
!
! ---------- ENSA Part 8 – NTP (see table) ----------
ntp server 172.20.7.97
!
! ---------- ENSA Part 9 – SNMP v2c RO, only from Server 1 (Part 10c) ----------
ip access-list standard SNMP-SRV1
 permit host 172.20.7.50
 deny any log
exit
snmp-server community cisco RO SNMP-SRV1
snmp-server location Croatia
snmp-server contact admin@isepacademy.ccna.itn.com
snmp-server enable traps
snmp-server host 172.20.7.50 version 2c cisco
!
! ---------- ENSA Part 9 – Syslog ----------
logging host 172.20.7.50
logging trap informational
logging on
!
! ---------- ENSA Part 10d – SSH only from ADMINISTRATION and STAFF ----------
ip access-list standard SSH-ADMIN-STAFF
 remark ADMINISTRATION Zagreb
 permit 172.20.4.0 0.0.0.255
 remark STAFF Zagreb
 permit 172.20.5.0 0.0.0.255
 remark STAFF Pula
 permit 172.20.10.128 0.0.0.127
 remark STAFF Split
 permit 172.20.12.0 0.0.0.127
 deny any log
exit
line vty 0 15
 access-class SSH-ADMIN-STAFF in
exit
end
copy running-config startup-config
```

> - If `crypto key generate rsa general-keys modulus 1024` is not accepted, use just `crypto key generate rsa` and type 1024 when prompted.
> - `exec-timeout 0 30` (30 seconds) is what SRWE asks for. It is very short for configuring over SSH: use the console for long blocks.
> - The 2960s only accept `ip host` with IPv4 addresses, which is all this table uses.

### Common verification

```
show running-config | section line
show ip ssh
show login
show hosts
show clock detail
show ntp status
show ntp associations
show snmp community
show logging
show access-lists
```

---

## 7. Layer 2 security policy (SRWE Part 10)

Applied on SW1-Zg, SW2-Zg, SW1-Pl and SW1-St (trunk rules also on the MLS). The commands are in each site's file.

| SRWE requirement | Configuration |
|---|---|
| 10a – Shut down unused ports | access VLAN 99 (BLACKHOLE) + `shutdown` |
| 5c / 5d – Native VLAN, no DTP | native VLAN 7 on every trunk (except the AP and WLC trunks, which SRWE sets to 5 and 6) · `switchport nonegotiate` on every port |
| 10b – Port security on VLAN 10, 20, 30 access ports | `maximum 5`, `violation shutdown`, `aging time 5`, `aging type inactivity` |
| 10c – DHCP snooping | VLANs 10, 20, 30, 40, 50, 60 (branches: 30, 40, 50, 60) · trusted only: uplinks to MLS/router, the DHCP-SRV port and the WLC port · every other port `ip dhcp snooping limit rate 5` · `no ip dhcp snooping information option` (otherwise the relay/router drops the requests) |
| 10d – Dynamic ARP Inspection on VLAN 10, 20, 30 | `ip arp inspection vlan 10,20,30` (branches: 30) · uplinks trusted · VLAN 10 static hosts allowed through an ARP ACL (`STATIC-HOSTS`) |
| 10e – PortFast | every access port |
| 10f – BPDU Guard | every access port |
| ENSA hardening | RT1 Gig0/2: `no cdp enable`, `no ip proxy-arp`, `no ip redirects`, `no ip unreachables` |

> **DAI and static hosts:** without the ARP ACL, DAI drops the ARP from DHCP-SRV and Server 1 (they have no DHCP binding). That is what caused the ping failures in the previous project. Fill in their MACs (`<MAC_DHCP_SRV>`, `<MAC_SRV1_VM>`, `<MAC_SRV1_PC>`) before enabling DAI.

---

## 8. Part 9c – LibreNMS on Server 1

1. Server 1 (PC) on SW1-Zg Fa0/2, VLAN 10: PC 172.20.7.51/27, gateway 172.20.7.33.
2. Import the LibreNMS OVA image into VirtualBox (https://docs.librenms.org/Installation/Images/). Set the network adapter to **bridged** and give the VM **172.20.7.50/27**, gateway 172.20.7.33, DNS 8.8.8.8.
3. In the UI: **Devices → Add Device** with each management IP (section 3), SNMP v2c, community `cisco`. For the WLC use 172.20.7.10.
4. Syslog: `$config['enable_syslog'] = 1;` and rsyslog/syslog-ng forwarding to LibreNMS (https://docs.librenms.org/Extensions/Syslog/). The devices already send to 172.20.7.50 (section 6).

---

## 9. Part 11 – Backup with Ansible (WSL)

> The WSL PC must be in ADMINISTRATION or STAFF (SSH ACL). Because of the 30-second `exec-timeout`, the playbook must connect and finish quickly (it does).

```bash
sudo apt update && sudo apt install -y ansible python3-paramiko
ansible-galaxy collection install cisco.ios
mkdir -p ~/ensa-backup && cd ~/ensa-backup
```

`inventory.ini`
```ini
[routers]
RT1-Zg   ansible_host=172.20.7.97
4Fun-Pl   ansible_host=10.0.0.2
Grila-ST   ansible_host=10.0.0.6
DHCP-SRV ansible_host=172.20.7.40

[switches]
MLS1-Zg ansible_host=172.20.7.2
MLS2-Zg ansible_host=172.20.7.3
SW1-Zg  ansible_host=172.20.7.11
SW2-Zg  ansible_host=172.20.7.12
SW1-Pl  ansible_host=172.20.11.138
SW1-St  ansible_host=172.20.13.234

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
| 1 | SRWE | EtherChannel | MLS1-Zg | `show etherchannel summary` | Po1 (SU), Gig0/2-3 (P), protocol `-` |
| 2 | SRWE | HSRP | MLS1-Zg / MLS2-Zg | `show standby brief` | MLS1 Active for 5/6/10/20/30, MLS2 Active for 40/50/60 |
| 3 | SRWE | STP root | MLS1-Zg | `show spanning-tree root` | MLS1 root of 5/6/10/20/30, MLS2 root of 40/50/60 |
| 4 | SRWE | DHCPv4/v6 | PCA, PCB, PCC, PCD | `ipconfig /all` | IPv4 + IPv6 from the right pool |
| 5 | 3 | Public IP | each RT1 | `show ip interface brief` | Internet interface (Zg Gig0/2, Pl/St Gig0/0) up/up with an ISEP ACADEMY IP |
| 6 | 4 | IKE phase 1 | each RT1 | `show crypto isakmp sa` | 2 SAs in `QM_IDLE` |
| 7 | 4 | IPSec phase 2 | each RT1 | `show crypto ipsec sa` | `#pkts encaps` / `#pkts decaps` increasing |
| 8 | 5 | OSPF neighbours | RT1-Zg | `show ip ospf neighbor` · `show ipv6 ospf neighbor` | 4 neighbours (Tunnel0, Tunnel1, MLS1, MLS2) in `FULL` |
| 9 | 5 | OSPF routes | 4Fun-Pl | `show ip route ospf` · `show ipv6 route ospf` | Zagreb and Split networks + `O*E2 0.0.0.0/0` |
| 10 | 5f | Full connectivity | PCC | `ping <PCA IPv4>` · `ping <PCA IPv6>` · `ping <PCD IPv4>` | success |
| 11 | 5f | Management | PCA | `ping` each address in the `ip host` table | success |
| 12 | 6c | Internet | PCA, PCC, PCD | `ping 8.8.8.8` · `nslookup cisco.com` | success |
| 13 | 6 | NAT | each RT1 | `show ip nat translations` | inside 172.20.x.x translated to the Internet interface |
| 14 | 6e | Port forwarding | PC on the ISEP ACADEMY network | `http://<PUB_ZG>` · `https://<PUB_ZG>` · `ssh cisco@<PUB_ZG>` | DHCP-SRV login / SSH prompt |
| 15 | 7 | Phones | DHCP-SRV, 4Fun-Pl, Grila-ST | `show ephone registered` | phones `REGISTERED` |
| 16 | 7 | Calls | phone 1001 | dial 1002, 2001, 3001 | all ring |
| 17 | 8 | NTP | each device | `show ntp status` | `Clock is synchronized` |
| 18 | 9 | Syslog | any device | `conf t` → `exit`, then LibreNMS → Syslog | `%SYS-5-CONFIG_I` appears |
| 19 | 9 | SNMP | Server 1 | LibreNMS → Devices | every device `up` with data |
| 20 | SRWE 12 | Wireless | laptop on WIRELESS-PL | `ipconfig` | IP from 172.20.9.0/24 (local FlexConnect switching) |
| 21 | 10a | GUEST to Internet | laptop on GUESTS-xx | `ping 8.8.8.8` | success |
| 22 | 10a | GUEST to internal | laptop on GUESTS-xx | `ping 172.20.7.50` | **fails** (`show access-lists GUEST-IN`) |
| 23 | 10b | VoIP without Internet | RT1 / MLS | `show access-lists VOIP-IN` | phones work, `deny ip any any` only matches Internet-bound traffic |
| 24 | 10c | SNMP only from Server 1 | PCA | SNMP query to 172.20.7.11 | **timeout** (works from Server 1) |
| 25 | 10d | SSH allowed | PCA / PCC | `ssh -l cisco 172.20.7.11` | login prompt |
| 26 | 10d | SSH denied | laptop on WIRELESS-xx | `ssh -l cisco 172.20.7.11` | **refused** |
| 27 | L2 | Port security / DHCP snooping / DAI | SW1-Zg | `show port-security` · `show ip dhcp snooping binding` · `show ip arp inspection statistics` | no violations, bindings present, no drops for legitimate hosts |
| 28 | 11 | Backup | WSL | `ansible-playbook -i inventory.ini backup.yml` | `ok=10`, one `.cfg` per device |

---

## 11. Notes and risks

- **Router interface names.** The commands use `GigabitEthernet0/0`, `0/1`, `0/2` (Cisco 2911). On an **ISR 4221** they are `GigabitEthernet0/0/0`, `0/0/1`… (find and replace). On the physical **MLS** the ports may be `FastEthernet0/X`.
- **ISEP ACADEMY addressing.** The company uses 172.20.0.0/20 (fixed by SRWE). If the ISEP network hands out addresses inside 172.20.0.0/20 on Gig0/2, routing breaks: check `show ip interface brief` after Part 3.
- **Time zone.** Annex 2 gives `clock timezone WET 0 0` (Portugal). Croatia actually uses CET/CEST (`clock timezone CET 1 0` + `clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00`). The README follows the assignment; ask the instructor if in doubt.
- **NTP.** `pt.pool.ntp.org` needs DNS and Internet from RT1-Zg. If it's blocked, use the instructor's NTP server or `ntp master 3` on RT1-Zg.
- **DH group 5** may show a *deprecated* warning on recent IOS XE. It still works and is what ENSA asks for.
- **DHCP public IPs.** If an RT1 gets a different IP after a reload, update `tunnel destination`, `set peer`, `crypto isakmp key … address` and the crypto ACLs on the other two routers.
- **Part 6d vs 10d.** Forwarded SSH arrives from the ISEP network, so DHCP-SRV's SSH ACL also allows `<ISEP_NET>` (see `Zagreb/README.md`).
- **Phone firmware.** The `copy http://172.16.208.100/...` only works once the router reaches ISEP ACADEMY (Part 3 done).
- **DHCPv6 on DHCP-SRV** uses `ipv6 dhcp server automatic` to pick the pool by link-address. If the IOS version doesn't support it, keep IPv4 DHCP and use SLAAC for IPv6 (remove `ipv6 nd managed-config-flag` from the SVIs).
- **Not tested on real equipment.** Expect small syntax adjustments depending on the IOS version. Check every block with its `show` commands before moving on.
