# Valores do Lab – preencher no dia (Plano oficial `172.20.x.x`)

Alguns valores só existem quando os equipamentos estão ligados no rack (IPs DHCP da ISEP ACADEMY, MACs da VLAN 10 e dos telefones, nomes dos APs no vWLC). **Cada cidade preenche a sua secção**, faz commit/push, e as outras cidades copiam daqui antes de colar nos equipamentos.

Usar exclusivamente com:
- [`Zagreb/Zagreb_final.md`](Zagreb/Zagreb_final.md)
- [`Pula/Pula_final.md`](Pula/Pula_final.md)
- [`Split/Split_final.md`](Split/Split_final.md)

> **Se um router reiniciar, o IP DHCP da ISEP pode mudar.** Atualizar o valor aqui e avisar as outras duas cidades para atualizarem `tunnel destination`, `set peer`, `crypto isakmp key … address` e as crypto ACLs.

---

## 1. Ordem no dia (resumo)

1. **Part 1 (limpar, secção `1B`) + Part 2 (base SRWE IPv4)** em cada cidade: `2A` + `2B` (ainda **SEM** `2C` / ACL de SSH!) → switches/MLS/routers → `DHCP-SRV` → `vWLC` (OVA) + APs. *(Port-security, DHCP snooping e DAI só no passo 5. O IPv6 não é configurado.)*
2. **Part 3:** ligar interface Internet em DHCP nos 3 routers (`RT1-Zg` Gig0/2, `RT1-Pl` Gig0/0, `RT1-St` Gig0/0) → **preencher `<PUB_*>` e `<GW_ISP_*>` abaixo** → avançar para Part 4.
3. **Part 4 (Túneis) → Part 5 (OSPF) → Part 6 (NAT + Port forwarding)**. Testar **Part 6e** (HTTP, HTTPS e SSH externo ao `DHCP-SRV` a partir da ISEP) **ANTES** da Part 10!
4. **Part 7 (CUCME/VoIP) → Part 8 (NTP) → Part 9 (SNMP/Syslog/LibreNMS) → vWLC/APs das 3 cidades**.
5. **Segurança do SRWE (Part 10b/c/d)** nos switches SW1-Zg, SW2-Zg, SW1-Pl e SW1-St: port-security + DHCP snooping → renovar o IP dos PCs → DAI. Voltar a testar.
6. **Part 10 (ACLs)** por último: `GUEST-IN` + `VOIP-IN` nas MLS/RT1-Pl/RT1-St e **`2C` (`SSH-ADMIN-STAFF`)** em todos os equipamentos IOS, mais a `MGMT-ACL` no vWLC.
7. **Part 11 (Ansible, com o WLC)** num PC em ADMIN ou STAFF → `copy running-config startup-config` em tudo.

---

## 2. Zagreb (`RT1-Zg`, `DHCP-SRV`, `vWLC1-Zg`, `Server 1`)

| Placeholder | Como obter | Último valor visto (14/12) | Confirmado no dia |
|---|---|---|---|
| `<PUB_ZG>` | RT1-Zg: `show ip interface brief` → **Gig0/2** | `172.16.201.81` | |
| `<GW_ISP_ZG>` | RT1-Zg: `show dhcp lease` → *Default Gateway* | `172.16.201.254` | |
| `<MAC_TEL_1001>` | DHCP-SRV: `show ephone` (7912 na SW1-Zg Fa0/10) | `0015.638A.CBDD` | |
| `<MAC_TEL_1002>` | DHCP-SRV: `show ephone` (7942 na SW2-Zg Fa0/20) | `0023.5EB8.6AB6` | |
| `<MAC_DHCP_SRV>` | DHCP-SRV: `show interfaces GigabitEthernet0/0` → *address is* | | |
| `<MAC_SRV1_VM>` | VM LibreNMS: `ip link` (formato Cisco `xxxx.xxxx.xxxx`) | | |
| `<MAC_SRV1_PC>` | PC Server 1: `ipconfig /all` → *Physical Address* da placa Ethernet | | |
| `<NOME_ATUAL_AP_ZG>` | vWLC: `show ap summary` | | |
| `<NOME_ATUAL_AP_PL>` | vWLC: `show ap summary` (associa após túnel + OSPF) | | |
| `<NOME_ATUAL_AP_ST>` | vWLC: `show ap summary` (associa após túnel + OSPF) | | |

---

## 3. Pula (`RT1-Pl` – Cisco 2851)

| Placeholder | Como obter | Último valor visto (14/12) | Confirmado no dia |
|---|---|---|---|
| `<PUB_PL>` | RT1-Pl: `show ip interface brief` → **Gig0/0** | `172.16.201.91` | |
| `<GW_ISP_PL>` | RT1-Pl: `show dhcp lease` → *Default Gateway* | `172.16.201.254` | |
| `<MAC_TEL_2001>` | RT1-Pl: `show ephone` (7912 na SW1-Pl Fa0/16) | | |

---

## 4. Split (`RT1-St` – Cisco 2921)

| Placeholder | Como obter | Último valor visto (14/12) | Confirmado no dia |
|---|---|---|---|
| `<PUB_ST>` | RT1-St: `show ip interface brief` → **Gig0/0** | `172.16.201.90` | |
| `<GW_ISP_ST>` | RT1-St: `show dhcp lease` → *Default Gateway* | `172.16.201.254` | |
| `<MAC_TEL_3001>` | RT1-St: `show ephone` (7912 na SW1-St Fa0/16) | `0016.9D7A.206B` | |

---

## 5. Tabela rápida dos túneis (Part 4)

| Túnel | Chave | Lado A | Lado B |
|---|---|---|---|
| Zagreb ↔ Pula | `z4gr3bPvl4` | RT1-Zg Tunnel0 `10.0.0.1/30` → `<PUB_PL>` | RT1-Pl Tunnel0 `10.0.0.2/30` → `<PUB_ZG>` |
| Zagreb ↔ Split | `z4gr3b$pl1t` | RT1-Zg Tunnel1 `10.0.0.5/30` → `<PUB_ST>` | RT1-St Tunnel0 `10.0.0.6/30` → `<PUB_ZG>` |
| Pula ↔ Split | `Pvl4$pl1t` | RT1-Pl Tunnel1 `10.0.0.9/30` → `<PUB_ST>` | RT1-St Tunnel1 `10.0.0.10/30` → `<PUB_PL>` |

`tunnel source`: RT1-Zg **Gig0/2** · RT1-Pl **Gig0/0** · RT1-St **Gig0/0**.

---

## 6. Valores fixos do plano oficial (`172.20.0.0/20`)

| Item | Zagreb | Pula | Split |
|---|---|---|---|
| Bloco IPv4 / IPv6 | `172.20.0.0/21` · `2001:A::/61` | `172.20.8.0/22` · `2001:B::/61` | `172.20.12.0/23` · `2001:C::/61` |
| Router (hostname) | `RT1-Zg` (2911) | `RT1-Pl` (2851) | `RT1-St` (2921) |
| OSPF router-id | `1.1.1.1` (MLS1 `4.4.4.4`, MLS2 `5.5.5.5`) | `2.2.2.2` | `3.3.3.3` |
| VLANs | `5` APs · `6` MANAGEMENT · `7` NATIVE · `10` SERVERS · `20` ADMINISTRATION · `30` STAFF · `40` VOIP · `50` WIRELESS · `60` GUESTS · `99` BLACKHOLE | iguais | iguais |
| Gestão (VLAN 6) | MLS1 `.7.2` · MLS2 `.7.3` · WLC `.7.10` · SW1 `.7.11` · SW2 `.7.12` (gw `.7.1`) | SW1-Pl `172.20.11.138/29` (gw `.137`) | SW1-St `172.20.13.234/29` (gw `.233`) |
| CUCME (dial-peer target / option 150) | `172.20.7.40` (`DHCP-SRV`) | `172.20.11.65` (`RT1-Pl`) | `172.20.13.65` (`RT1-St`) |
| Extensões | `1001` (7912), `1002` (7942) | `2001` (7912) | `3001` (7912) |
| NTP | RT1-Zg ← `216.239.35.0` / `162.159.200.1` (`ntp master 5`); Zagreb ← `172.20.7.97` / `.101` | `10.0.0.1` / `10.0.0.5` | `10.0.0.5` / `10.0.0.1` |
| Server 1 (LibreNMS / SNMP / Syslog) | VM `172.20.7.50/27` · PC `172.20.7.51/27` (gw `.7.33`) | `172.20.7.50` | `172.20.7.50` |
| SSH permitido (Part 10d) | `172.20.4.0/24` (ADMIN), `172.20.5.0/24` (STAFF Zg) | `172.20.10.128/25` (STAFF Pl) | `172.20.12.0/25` (STAFF St) |
| Credenciais IOS | user `cisco` / `classclass` · enable `classclass` · console `classclass` | iguais | iguais |
| Credenciais vWLC / Wi-Fi | vWLC `cisco` / `Cisco12345` · SSIDs PSK `ciscocisco` · APs `Cisco` / `Cisco` | iguais | iguais |
