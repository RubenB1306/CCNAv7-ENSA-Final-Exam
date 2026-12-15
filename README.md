# CCNAv7 ENSA – Final Exam (Zagreb · Pula · Split)

Configuração oficial pronta para equipamento físico (base **SRWE** + **ENSA**), usando o endereçamento oficial `172.20.0.0/20`, IPv6 `2001:A/B/C::/61`, VLANs `5, 6, 7, 10, 20, 30, 40, 50, 60, 99` e túneis GRE/IPsec `10.0.0.0/30`, `.4/30`, `.8/30`.

## Ficheiros a usar no dia da apresentação

| Ficheiro | Conteúdo |
|---|---|
| [`LAB_VALUES.md`](LAB_VALUES.md) | **Abrir primeiro!** Valores dinâmicos do dia (IPs DHCP ISEP, MACs VLAN 10 e telefones, nomes APs) e ordem exata de execução |
| [`Zagreb/Zagreb_final.md`](Zagreb/Zagreb_final.md) | `RT1-Zg`, `MLS1-Zg`, `MLS2-Zg`, `SW1-Zg`, `SW2-Zg`, `DHCP-SRV` (router), `WLC1-Zg` (VM OVA / vWLC), `AP1-Zg`, `Server 1` (LibreNMS) e Ansible (Part 11) |
| [`Pula/Pula_final.md`](Pula/Pula_final.md) | `RT1-Pl` (2851), `SW1-Pl`, `AP1-Pl` |
| [`Split/Split_final.md`](Split/Split_final.md) | `RT1-St` (2921), `SW1-St` (3560V2), `AP1-St` |
| [`SRWE_final_preenchido.docx`](SRWE_final_preenchido.docx) | Relatório / tabelas preenchidas do SRWE |
| [`ENSA_final_preenchido.docx`](ENSA_final_preenchido.docx) | Relatório / tabelas preenchidas do ENSA |
| [`ccnav7_srwe_final_lab_2026.pdf`](ccnav7_srwe_final_lab_2026.pdf) | Enunciado oficial SRWE |
| [`ccnav7_ensa_final_lab-2026.pdf`](ccnav7_ensa_final_lab-2026.pdf) | Enunciado oficial ENSA |

> Versões antigas (`v2`–`v5`, plano `10.x`, ficheiros substituídos) foram arquivadas em `old/` para evitar confusão no rack. **Não usar ficheiros de `old/`.**

## Cuidados críticos no rack

1. **Ordem da ACL de SSH (`2C`):** aplicar `SSH-ADMIN-STAFF` **só no fim**, depois de testar a Part 6e (HTTP/HTTPS/SSH externo ao `DHCP-SRV`).
2. **Segurança do SRWE (Part 10b/c/d):** port-security, DHCP snooping e DAI aplicam-se **depois de tudo testado e antes da ENSA Part 10**, pela ordem dos 3 passos de cada guia. O IPv6 não é configurado e o `exec-timeout` fica a 15 minutos.
3. **vWLC (OVA):** colocar a **NIC 2 (Port 1 / Management)** em **Bridged Adapter** (placa física ligada à `SW2-Zg Fa0/23`, **Promiscuous Mode = Allow All**).
4. **Firmware dos telefones:** correr `copy http://172.16.208.100/...` só depois da Part 3 (Internet) + Part 6 (NAT) estarem a funcionar.
5. **Confirmar porta do `DHCP-SRV`:** verificar se o cabo para `SW1-Zg Fa0/1` está em `Gig0/0` ou `Gig0/1`.
