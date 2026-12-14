# Lab values – fill in on the day

Some values only exist once the equipment is running (IPs from the ISEP ACADEMY DHCP, phone MACs, AP names). **Each site fills in its own section**, commits it, and the other sites copy what they need from here.

These are the values used by the `*_v5-nopass.md` files (10.x plan). Before pasting a block, replace each `<PLACEHOLDER>` with the value from this file (Ctrl+H in VS Code).

> **How to fill in:** edit this file on GitHub (pencil icon → edit → *Commit changes*), or locally and push. Write only the value, without the `< >`.
> **If a router reboots, its DHCP IP can change.** Update the value here and tell the other two sites. They must update `tunnel destination`, `set peer`, `crypto isakmp key … address` and the crypto ACLs.

---

## 1. Who needs what

| Value | Read on | Needed by | Used in |
|---|---|---|---|
| `<PUB_ZG>` | RT1-Zg | **Zagreb, Pula, Split** | Part 4 (keys, crypto ACLs, crypto map, tunnels) |
| `<PUB_PL>` | 4Fun-Pl | **Zagreb, Pula, Split** | Part 4 |
| `<PUB_ST>` | Grila-ST | **Zagreb, Pula, Split** | Part 4 |
| `<GW_ISP_ZG>` / `<GW_ISP_PL>` / `<GW_ISP_ST>` | each router | own site only | Part 5 (default route) |
| `<NTP_EXTERNO>` | instructor | Zagreb | Part 8 (RT1-Zg) |
| `<MAC_TEL_xxxx>` | each CUCME | own site only | Part 7 (ephone) |
| AP current names | WLC (Zagreb) | Zagreb | WLC (`config ap name …`) |
| `<ISEP_NET> <ISEP_WC>` | RT1-Zg | Zagreb | DHCP-Server SSH ACL (optional, E5) |

**Order:** every site does Part 3 (Internet interface by DHCP) → fills in its `PUB` and `GW_ISP` below → commits → only then does anyone start Part 4 (tunnels).

---

## 2. Zagreb (RT1-Zg, DHCP-Server, WLC1-Zg)

| Placeholder | How to get it | Value | Filled in by / time |
|---|---|---|---|
| `<PUB_ZG>` | RT1-Zg: `show ip interface brief` → IP of **Gig0/2** | **172.16.201.81** | 13/12 21:57 |
| `<GW_ISP_ZG>` | RT1-Zg: `show dhcp lease` → *Default Gateway addr* | **172.16.201.254** | 13/12 21:57 |
| Gig0/2 mask | RT1-Zg: `show dhcp lease` → *Subnet mask* | 255.255.255.0 (ISEP network 172.16.201.0/24, DHCP server 172.16.201.254, lease 4 h) | 13/12 21:57 |
| `<ISEP_NET> <ISEP_WC>` | network + wildcard of Gig0/2 (e.g. `172.16.201.0 0.0.0.255` for a /24) | `172.16.201.0 0.0.0.255` | 13/12 21:57 |
| `<NTP_EXTERNO>` | ask the instructor (fallback: `pt.pool.ntp.org` + `ip name-server 8.8.8.8`, or `ntp master 3`) | `pt.pool.ntp.org` (fallback: `ntp master 3`) | 13/12 21:57 |
| `<MAC_DHCP_SRV>` | DHCP-Server: `show interfaces g0/0` → *address is* (for the DAI ARP ACL on SW1-Zg) | | |
| `<MAC_SRV1>` | SW1-Zg: `show mac address-table interface fa0/2` (LibreNMS VM, 10.1.10.20) | | |
| `<MAC_TEL_1001>` | DHCP-Server: `show ephone` (phone on SW1-Zg Fa0/10), format `xxxx.xxxx.xxxx` | | |
| `<MAC_TEL_1002>` | DHCP-Server: `show ephone` (phone on SW2-Zg Fa0/20) | | |
| AP1-Zg current name | WLC: `show ap summary` | | |
| AP1-Pl current name | WLC: `show ap summary` (joins through the tunnel) | | |
| AP1-St current name | WLC: `show ap summary` (joins through the tunnel) | | |

---

## 3. Pula (4Fun-Pl)

| Placeholder | How to get it | Value | Filled in by / time |
|---|---|---|---|
| `<PUB_PL>` | 4Fun-Pl: `show ip interface brief` → IP of **Gig0/0** | **172.16.201.91** | 14/12 01:13 (new router 2851; was .87 – update the tunnels!) |
| `<GW_ISP_PL>` | 4Fun-Pl: `show dhcp lease` → *Default Gateway addr* | **172.16.201.254** | 13/12 21:42 |
| Gig0/0 mask | 4Fun-Pl: `show dhcp lease` → *Subnet mask* | 255.255.255.0 (ISEP network 172.16.201.0/24, DHCP server 172.16.201.254, lease 4 h) | 13/12 21:42 |
| `<MAC_TEL_2001>` | 4Fun-Pl: `show ephone` (phone on SW1-Pl Fa0/16), format `xxxx.xxxx.xxxx` | | |

---

## 4. Split (Grila-ST)

| Placeholder | How to get it | Value | Filled in by / time |
|---|---|---|---|
| `<PUB_ST>` | Grila-ST: `show ip interface brief` → IP of **Gig0/0** | **172.16.201.90** | 14/12, on the replacement Cisco 2921 |
| `<GW_ISP_ST>` | Grila-ST: `show dhcp lease` → *Default Gateway addr* | **172.16.201.254** | 13/12 21:59 |
| Gig0/0 mask | Grila-ST: `show dhcp lease` → *Subnet mask* | 255.255.255.0 (ISEP network 172.16.201.0/24) | 13/12 21:59 |
| `<MAC_TEL_3001>` | Grila-ST: `show ephone` (phone on SW1-St Fa0/16), format `xxxx.xxxx.xxxx` | | |

---

## 5. Ready-made lines for Part 4 (copy after filling in)

Once the three `PUB` values above are filled in, each site can check its lines against this table. The two sides of each tunnel must match exactly (same key, each one pointing at the other's public IP).

| Tunnel | Key | Zagreb side | Other side |
|---|---|---|---|
| Zagreb ↔ Pula | `z4gr3bPvl4` | Tunnel0 10.0.0.1 → destination `172.16.201.91` | 4Fun-Pl Tunnel0 10.0.0.2 → destination `172.16.201.81` |
| Zagreb ↔ Split | `z4gr3b$pl1t` | Tunnel1 10.0.0.5 → destination `172.16.201.90` | Grila-ST Tunnel0 10.0.0.6 → destination `172.16.201.81` |
| Pula ↔ Split | `Pvl4$pl1t` | – | 4Fun-Pl Tunnel1 10.0.0.9 → `172.16.201.90` · Grila-ST Tunnel1 10.0.0.10 → `172.16.201.91` |

Tunnel source: RT1-Zg **Gig0/2** · 4Fun-Pl **Gig0/0** · Grila-ST **Gig0/0**.

---

## 6. Fixed values (already in the files – for checking only)

| What | Zagreb | Pula | Split |
|---|---|---|---|
| Router | RT1-Zg | **4Fun-Pl** | Grila-ST |
| OSPF router-id | 1.1.1.1 (MLS1 4.4.4.4, MLS2 5.5.5.5) | 2.2.2.2 | 3.3.3.3 |
| Site summary | 10.1.0.0/16 | 10.2.0.0/16 | 10.3.0.0/16 |
| CUCME (dial-peer target) | 10.1.10.10 (DHCP-Server) | 10.2.40.1 | 10.3.40.1 |
| Extensions | 1001, 1002 | 2001 | 3001 |
| NTP server used | 10.1.255.1 (MLS1, SW1-Zg, DHCP-Server) / 10.1.255.5 (MLS2, SW2-Zg, WLC) – RT1-Zg | 10.0.0.1 | 10.0.0.5 |
| Server 1 (SNMP / Syslog / LibreNMS) | 10.1.10.20 | 10.1.10.20 | 10.1.10.20 |
| WLC | 10.1.10.30 (option 43 `f1040a010a1e`) | same | same |
| Management VLAN 99 (switch) | MLS1 10.1.99.2 · MLS2 10.1.99.3 · SW1 10.1.99.11 · SW2 10.1.99.12 (gw 10.1.99.1 = HSRP) | SW1-Pl 10.2.99.11 | SW1-St 10.3.99.11 |
| Credentials | user `cisco` / `classclass` · enable `classclass` | same | same |
