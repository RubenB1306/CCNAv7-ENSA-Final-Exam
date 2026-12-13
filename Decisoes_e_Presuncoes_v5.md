# ENSA Final Exam – Inconsistências, boas práticas e presunções

Este documento explica **porquê** a configuração (Zagreb/Zagreb_v5.md, Pula/Pula_v5.md e Split/Split_v5.md) está feita como está. Tem três partes:

1. **Inconsistências do enunciado:** o que está errado ou contraditório no enunciado e nos anexos, e o que foi feito em cada caso.
2. **Boas práticas da CCNA aplicadas:** o que não é pedido explicitamente, mas foi feito por ser a forma correta.
3. **Presunções:** o que não está no enunciado (ou não se lê no desenho) e foi presumido, com a razão e a forma de confirmar.

> **Regras seguidas (por esta ordem):**
> 1. **O pedido explícito de uma Parte ganha ao anexo.** Os anexos são *templates* de sintaxe (ex.: a Parte 4 pede AES 128, logo não se usa o `esp-3des` do Annex 1).
> 2. **Quando duas Partes se contradizem, fazem-se as duas, cada uma no seu passo, pela ordem do enunciado.** O **último requisito** é o que fica na configuração final (ex.: E5, a Parte 6e é testada antes e a Parte 10d fica aplicada à letra).
> 3. **Só se acrescenta ou adapta o que é tecnicamente necessário para o pedido funcionar** (ex.: linhas HSRP na ACL de VoIP, `tftp-server`, dial-peers para as 3 sedes), sempre documentado aqui.
>
> O enunciado pode ter erros **de propósito**; cada decisão fica documentada para a poderes justificar ao professor.

---

## 1. Inconsistências do enunciado e o que foi feito

### E1 – Annex 1 usa 3DES, a Parte 4 pede AES 128
- **No enunciado:** o template do Annex 1 tem `crypto ipsec transform-set … esp-3des esp-sha-hmac`. A Parte 4c pede *"Encryption AES 128"*.
- **Problema:** se copiares o template à letra, a fase 2 do IPsec fica com 3DES, que não é o pedido (e o 3DES está obsoleto).
- **O que foi feito:** `crypto ipsec transform-set TSET esp-aes 128 esp-sha-hmac`. O template só serve para mostrar a sintaxe; os parâmetros vêm da Parte 4.

### E2 – Diffie-Hellman group 5
- **No enunciado:** Parte 4, *"Diffie-Hellman group 5"*.
- **Problema:** o group 5 (1536 bits) é considerado fraco; a boa prática atual é group 14 ou superior. Algumas versões do IOS XE mostram um aviso.
- **O que foi feito:** **mantido o `group 5`**, porque é um requisito explícito. Se o IOS o recusar, usa-se `group 14` e avisa-se o professor.

### E3 – ACL de crypto com `deny ip any any`
- **No enunciado:** o Annex 1 acaba a ACL de crypto com `deny ip any any`.
- **Problema:** é redundante, porque todas as ACL já têm um `deny` implícito no fim.
- **O que foi feito:** mantido. Não faz mal e fica igual ao template.

### E4 – "Dynamic NAT" com um único IP público
- **No enunciado:** Parte 6b, *"Configure the dynamic NAT rule"*.
- **Problema:** NAT dinâmico "puro" precisa de uma **pool** com vários IPs públicos (`ip nat pool`). Cada RT1 tem **um só** IP público, e ainda por cima por DHCP.
- **O que foi feito:** **PAT**, ou seja, NAT dinâmico com `overload` sobre a interface: `ip nat inside source list NAT-INSIDE interface GigabitEthernet0/2 overload` (Gig0/0 no 4Fun-Pl e no Grila-ST). É a única forma que funciona nesta topologia.

### E5 – Parte 6 (SSH de fora para o DHCP-Server) vs Parte 10d (SSH só de ADMIN/STAFF)
- **No enunciado:**
  - A Parte 6d/e pede port forwarding de **ssh** para o DHCP-Server e um teste a partir de um PC na rede **ISEP ACADEMY**.
  - A Parte 10d diz que *"SSH request to the equipment may only originate from the ADMIN and STAFF networks"*.
- **Problema:** o NAT estático só traduz o **destino** (IP público → IP do DHCP-Server). A **origem continua a ser o IP do PC da ISEP**. Com a ACL de SSH no DHCP-Server, esse IP é recusado e o teste da Parte 6e falha.
- **O que foi feito (v5): cumprem-se as duas, pela ordem do enunciado.**
  1. **Parte 6e:** o teste de HTTP, HTTPS e SSH a partir da ISEP é feito **antes** das ACLs, e funciona.
  2. **Parte 10d:** depois aplica-se a ACL de SSH **à letra, sem exceção**, em todos os equipamentos, DHCP-Server incluído. O SSH de fora passa a ser recusado. O HTTP/HTTPS continua a funcionar, porque a ACL só se aplica às linhas VTY.
  - **Regra seguida:** quando duas Partes se contradizem, faz-se cada uma no seu passo, e **o último requisito (Parte 10) é o que fica na configuração final**.
  - **Opcional:** se o professor pedir para repetir o SSH de fora no fim, acrescenta-se temporariamente, só no DHCP-Server, `50 permit <ISEP_NET> <ISEP_WC>` (nunca `permit any`), e depois retira-se com `no 50`.

### E6 – Port forwarding da porta 22 "rouba" o SSH externo do RT1-Zg
- **No enunciado:** Parte 6d, port forwarding de ssh (22) para o DHCP-Server.
- **Problema:** um SSH para o IP público do RT1-Zg passa a ir parar ao DHCP-Server, e não ao próprio router.
- **O que foi feito:** aceite como está, porque é o que o enunciado pede e o RT1-Zg nem deve aceitar SSH de fora (Parte 10d). A alternativa seria usar uma porta externa diferente (por exemplo 2222).

### E7 – Annex 2 usa o mesmo IP para `default-router`, `option 150` e `ip source-address`
- **No enunciado:** o template usa `voice-gateway-address` nos três sítios.
- **Problema:** isso só é verdade quando o CME **é** o gateway da rede de voz (Pula e Split). Em **Zagreb**, o CME é o DHCP-Server, que está na **VLAN 10**, e o gateway da VLAN 40 é o HSRP das MLS. Copiar o template à letra deixava os telefones de Zagreb sem gateway ou sem conseguir registar.
- **O que foi feito (Zagreb):**
  - `default-router 10.1.40.1` (gateway HSRP da VLAN 40)
  - `option 150 ip 10.1.10.10` e `ip source-address 10.1.10.10` (o próprio CME)
  - Em Pula e Split, o template serve tal como está.

### E8 – Annex 2 tem um único dial-peer genérico
- **No enunciado:** um só `dial-peer voice XXXX voip` com `destination-pattern X...`.
- **Problema:** há **3 CME**. Cada um tem de saber chegar aos outros dois.
- **O que foi feito:** 2 dial-peers por CME, um por cada outra sede (`1...` → Zagreb, `2...` → Pula, `3...` → Split), com o IP do CME remoto em `session-target`.

### E9 – Annex 2 não tem `tftp-server`
- **Problema:** os telefones vão buscar o firmware e a configuração por TFTP ao endereço da `option 150`. Sem `tftp-server flash:<ficheiro>`, o firmware pode não ser servido.
- **O que foi feito:** acrescentado `tftp-server flash:CP7912080004SCCP080108A.sbin` nos 3 CME.

### E10 – Fuso horário WET para uma empresa croata
- **No enunciado:** o Annex 2 diz *"Configure the correct timezone"* e dá `clock timezone WET 0 0` (o fuso de Portugal).
- **Problema:** a Croácia usa **CET (UTC+1) / CEST**.
- **O que foi feito:** **usado o WET do template**, porque é o valor escrito no enunciado e o que vai ser avaliado. Fica indicada a alternativa correta para a Croácia: `clock timezone CET 1 0` + `clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00`. Pergunta ao professor.

### E11 – Valores em aberto no Annex 2
- **No enunciado:** `lease x`, `dns-server xxx.xxx.xxx.xxx`.
- **O que foi feito:** `lease 7` e `8.8.8.8` (placeholder para o DNS usado no projeto).

### E12 – "Make the necessary changes" (nova rede de voz) não diz quais
- **No enunciado:** Parte 3 Step 3b.
- **O que foi feito:** a lista completa de alterações para a VLAN 40 de Pula e Split:
  - VLAN 40 no switch e permitida no trunk
  - porta do telefone com `switchport voice vlan 40`
  - subinterface `.40` com o IP da antiga Lo1
  - pool DHCP VOICE com `option 150`
  - `network` no OSPF
  - `ip nat inside`
  - ACL de VoIP (Parte 10b)

### E13 – Ordem da Parte 5 e o DHCP-Server
- **No enunciado:** Parte 5c, *"Remove the static routing configuration"*, antes de d) e e).
- **Problemas:**
  - Se as estáticas forem removidas antes de o OSPF estar a funcionar, perde-se a conectividade (e o acesso SSH) a meio.
  - O DHCP-Server **não corre OSPF**: se perdesse a rota por defeito, deixava de responder ao port forwarding e às outras cidades.
- **O que foi feito:** as estáticas só se removem **depois** de os vizinhos OSPF estarem FULL, e a rota por defeito do DHCP-Server **mantém-se**.

### E14 – Rota estática para o gateway DHCP
- **No enunciado:** Parte 5d, *"Configure a static route … pointing to the default gateway received by DHCP"*.
- **Problema:** o `ip address dhcp` já instala sozinho uma rota por defeito (distância administrativa 254). A estática pedida, com o IP do gateway, deixa de servir se o gateway mudar.
- **O que foi feito:** `ip route 0.0.0.0 0.0.0.0 <GW_ISP_xx>`, como pedido. Fica indicada a alternativa `ip route 0.0.0.0 0.0.0.0 dhcp`, que segue sempre o gateway atual.

### E15 – "IP do Server 1" vs LibreNMS numa VM
- **No enunciado:** Parte 9b, *"Logging server – IP address configured in Server 1"*; Parte 9c, o LibreNMS corre numa VirtualBox nesse PC.
- **Problema:** em modo *bridge* a VM tem um **IP próprio**, diferente do PC Windows. O SNMP e o Syslog têm de ir para o LibreNMS (a VM).
- **O que foi feito:** a **VM fica com o IP do Server 1** (`10.1.10.20`) e o Windows com outro IP (ou sem IP nessa placa). Assim todos os comandos (`logging host`, `snmp-server host`, ACL de SNMP) ficam corretos.

### E16 – ACL de VoIP nas SVIs e o HSRP
- **No enunciado:** Parte 10b, *"VoIP network must not have access to the Internet"*.
- **Problema:** em Zagreb, a forma natural é uma ACL de entrada na SVI 40 das duas MLS, terminada em `deny ip any any`. Essa ACL **bloqueia as mensagens HSRP** da outra MLS (UDP 1985 para 224.0.0.2 / 224.0.0.102), e as **duas MLS ficam *Active*** ao mesmo tempo.
- **O que foi feito:** acrescentadas, antes do `deny`:
  ```
  permit udp any host 224.0.0.2 eq 1985
  permit udp any host 224.0.0.102 eq 1985
  ```
  Verifica-se com `show standby brief` (uma Active e uma Standby).

### E17 – "Todas as redes traduzidas" vs GUEST/VoIP restritas (não é conflito)
- **No enunciado:** a Parte 6a diz que todas as redes podem ser traduzidas; a Parte 10a/b restringe a GUEST e a VoIP.
- **Explicação:** a ACL do NAT só diz o que **pode** ser traduzido. As restrições são feitas por **ACLs extended nas interfaces**, que filtram o tráfego **antes** de chegar ao NAT. As duas partes funcionam juntas.

---

## 2. Boas práticas da CCNA aplicadas

| # | Boa prática | Onde | Porquê |
|---|---|---|---|
| B1 | **A interface da ISEP não entra no OSPF** (Gig0/2 no Zg, Gig0/0 em Pula e Split) | 3 RT1 | Se a rede pública fosse anunciada, o destino dos túneis podia passar a ser aprendido **pelo próprio túnel** (*recursive routing*, `%TUN-5-RECURDOWN`), e o túnel ficava a cair e a subir |
| B2 | **`passive-interface default`** + `no passive-interface` só nos túneis e uplinks | 4Fun-Pl, Grila-ST, MLS | As redes de utilizadores são anunciadas, mas não se enviam hellos OSPF para elas. É mais seguro (ninguém forma vizinhança a partir de um PC) e gera menos tráfego |
| B3 | **`network <IP> 0.0.0.0 area 0`** | Todos os OSPF | É o que o enunciado pede ("use the interface address") e ativa o OSPF só na interface exata |
| B4 | **Router-IDs fixos** (1.1.1.1 … 5.5.5.5) | Todos os OSPF | Facilita a verificação e evita que o router-id mude quando o IP DHCP muda |
| B5 | **`ip ospf network point-to-point` nas loopbacks** | 4Fun-Pl, Grila-ST | Sem isto, o OSPF anuncia cada loopback como /32. Com isto, as outras sedes aprendem a rede com a máscara real (/24, /25, /26) |
| B6 | **`default-information originate`** nos 3 RT1 | 3 RT1 | Cumpre a Parte 5e. Cada cidade sai pelo **seu** router (a estática local, AD 1, ganha à O*E2, AD 110), e a rota recebida das outras serve de reserva |
| B7 | **`ip mtu 1400` + `ip tcp adjust-mss 1360`** nos túneis | 3 RT1 | O GRE e o IPsec acrescentam cabeçalhos. Sem baixar o MTU, os pacotes grandes fragmentam ou perdem-se (por exemplo, páginas web que não abrem pelo túnel) |
| B8 | **`tunnel source` = interface da ISEP** (GigabitEthernet0/2 no Zg, 0/0 em Pula e Split; interface e não IP) | 3 RT1 | Como o IP vem por DHCP, o lado local adapta-se sozinho se o IP mudar |
| B9 | **Um crypto map por interface, com seq 10 e 20** | 3 RT1 | Uma interface só aceita um crypto map. As duas VPN de cada router ficam no mesmo `CROATIA`, com entradas diferentes |
| B10 | **`interface <ISEP>` no NAT** (Gig0/2 no Zg, Gig0/0 em Pula e Split) (em vez do IP) | 3 RT1 | As regras de PAT e de port forwarding continuam válidas se o IP DHCP mudar |
| B11 | **`ip nat inside` também nas loopbacks** | 4Fun-Pl, Grila-ST | A Parte 6a diz "all networks". Sem isto, o tráfego das redes simuladas não é traduzido |
| B12 | **SNMP limitado por ACL na community** (`snmp-server community cisco RO SNMP-SRV1`) | Todos | É a forma correta de cumprir "SNMP só a partir do Server 1" (Parte 10c) |
| B13 | **ACL standard no `access-class` das VTY** | Todos | A forma correta de limitar o SSH (Parte 10d). As standard filtram só a origem, que é o que se quer aqui |
| B14 | **`transport input ssh` + `login local`** | Todos | Desliga o Telnet (texto em claro) e usa utilizadores locais |
| B15 | **RSA 2048 bits** | DHCP-Server / comuns | 1024 bits já é considerado fraco. Com 2048, o SSH v2 fica mais seguro |
| B16 | **ACLs extended perto da origem, standard perto do destino** | GUEST/VoIP na entrada das SVIs/subinterfaces; SSH/SNMP no próprio equipamento | Regra clássica da CCNA: o tráfego proibido é descartado o mais cedo possível |
| B17 | **`permit udp any any eq bootps`** no início das ACL GUEST e VoIP | MLS, 4Fun-Pl, Grila-ST | Sem isto, os clientes destas VLANs não recebem IP por DHCP |
| B18 | **`deny … log`** no fim das ACLs | ACL SSH, SNMP, VoIP | As tentativas recusadas aparecem no Syslog (LibreNMS), o que ajuda a mostrar que a ACL funciona |
| B19 | **Números de sequência na ACL de SSH** (deny = 100) | Todos | Permite inserir uma linha temporária (seq 50, opcional no DHCP-Server) **antes** do `deny` e retirá-la com `no 50`, sem reescrever a ACL |
| B20 | **Excluir do DHCP o IP virtual HSRP e os IPs reais das MLS** | DHCP-Server | Evita que o DHCP tente entregar a um telefone um IP que já está em uso por uma MLS |
| B21 | **`ip helper-address`** nas SVIs de Zagreb | MLS | O DHCP-Server está noutra VLAN (10). O relay é o que leva os pedidos DHCP até ele |
| B22 | **`switchport voice vlan 40` + `mls qos trust cos` + `portfast`** | Portas dos telefones | Separa a voz dos dados, respeita a prioridade (CoS) marcada pelo telefone e evita o atraso do STP quando o telefone arranca |
| B23 | **`service timestamps … msec localtime`** | Todos | Os logs ficam com a hora certa e precisa, que é o objetivo de ter NTP |
| B24 | **Hierarquia NTP:** externo → RT1-Zg → resto | Todos | Uma única fonte de hora para toda a empresa (Parte 8). O WLC dá a hora aos APs e o CME aos telefones |
| B25 | **SDM verificado nas MLS** | MLS | Sem um template que suporte routing, as SVIs e o OSPF não funcionam |
| B26 | **Ordem segura de configuração** | Todos | Túneis → OSPF → remover estáticas → NAT → testes → **ACLs por último**. Assim não se perde o acesso aos equipamentos a meio |

---

## 3. Presunções e porquê

| # | Presunção | Porquê | Como confirmar |
|---|---|---|---|
| P1 | **Plano de endereçamento de exemplo (v5):** 10.1.0.0/16 Zagreb, 10.2.0.0/16 Pula, 10.3.0.0/16 Split; 3.º octeto = VLAN; gateway .1 (HSRP .1/.2/.3); loopbacks com VLSM (/24, /25, /26); links /30 | Os valores do SRWE não estavam disponíveis. Plano feito com as regras da CCNA: redes privadas RFC 1918, um bloco resumível por cidade, VLSM, e sem sobrepor a rede da ISEP (172.16.x) nem os túneis (10.0.0.0/28) | Se usares a config do SRWE na Part 2, usa os endereços do SRWE (ficheiros v2) |
| P2 | Portas de **Zagreb**: DHCP-Server Fa0/1, Server 1 Fa0/2, PCA+1001 Fa0/10, PCB+1002 Fa0/20, AP Fa0/21, WLC Fa0/23; ligações MLS↔SW cruzadas (Gi1/0/4 e Gi1/0/5 nas MLS) | Lidas do desenho do enunciado, que tem resolução baixa | `show cdp neighbors`, `show mac address-table` |
| P3 | Portas de **Pula/Split**: PC Fa0/1, router Fa0/2, telefone Fa0/16, AP Fa0/21 | Confirmadas por ti | `show cdp neighbors`, `show interfaces status` |
| P4 | As ligações **RT1-Zg ↔ MLS são portas L3** (`no switchport`) com IP próprio | O desenho mostra ligações diretas router–MLS, cada uma numa interface do router | `show run interface gi1/0/1` nas MLS |
| P5 | **HSRP** entre a MLS1 e a MLS2 (vem do SRWE) | Dois MLS como gateway das mesmas VLANs = redundância de gateway | `show standby brief` |
| P6 | Existe uma **VLAN de gestão/native** no SRWE | Os switches precisam de IP para SSH, SNMP, Syslog, NTP e Ansible, e não aparece no desenho | `show vlan brief`, `show interfaces trunk` |
| P7 | A **VLAN 40 de Zagreb** já existia no SRWE, com `ip helper-address` | O enunciado só cria uma VLAN 40 nova em Pula e Split | `show run interface vlan 40` |
| P8 | Os APs de Pula/Split estão em **FlexConnect** e encontram o WLC (option 43 ou *primed*) | Só há um WLC (em Zagreb), e as VLAN 50/60 estão desenhadas nas filiais | WLC → *Wireless > All APs* |
| P9 | Em cada túnel, o **1.º IP útil** fica com Zagreb (e, no par Pula–Split, com Pula) | O enunciado só dá as sub-redes /30 | Coerência com o SRWE |
| P10 | **Router-IDs** 1.1.1.1 (Zg), 2.2.2.2 (Pl), 3.3.3.3 (St), 4.4.4.4 (MLS1), 5.5.5.5 (MLS2) | Não estão definidos no enunciado | `show ip ospf` |
| P11 | **NTP** dos clientes = o IP do RT1-Zg mais próximo (`10.1.255.1`, `10.1.255.5`, 10.0.0.1, 10.0.0.5) | "Zagreb NTP Server in RT1-Zg" não diz que IP usar | `show ntp associations` |
| P12 | `lease 7` e `8.8.8.8` nos pools | O Annex 2 deixa estes valores em aberto | – |
| P13 | ACL de SSH: **ADMIN** = só Zagreb (VLAN 20); **STAFF** = as VLAN 30 dos 3 locais | "ADMIN and STAFF networks" não diz de que locais | Professor |
| P14 | `<ISEP_NET>` = rede da Gig0/2 do RT1-Zg (só para a linha opcional de SSH no DHCP-Server) | Só é precisa se o professor pedir para repetir o SSH de fora depois da Parte 10 | IP e máscara da Gig0/2 |
| P15 | O **LibreNMS (VM)** fica com o IP do Server 1 | Ver E15 | `ping`, UI web |
| P16 | Nomes de interfaces de um **2911** (`Gig0/x`) e de MLS com `Gig0/x` | É o que o desenho mostra; o 4221 usa `Gig0/0/x` e algumas MLS usam `Fa0/x` | `show ip interface brief` |
| P17 | O **WLC fica fora do backup Ansible** | Não é IOS e precisa de outro módulo | Professor |
| P18 | O telefone de Pula/Split (sem PC atrás) fica com `access vlan 30` + `voice vlan 40` | Permite ligar um PC STAFF ao telefone; `access vlan 40` sozinho também funciona | `show interfaces fa0/16 switchport` |
| P19 | **PCA na VLAN 20 (ADMIN)** e **PCB na VLAN 30 (STAFF)** | Zonas do desenho | `show vlan brief` |
| P20 | **Os IPs públicos não mudam** durante o lab | Os túneis dependem deles e vêm por DHCP | Perguntar se estão reservados; se mudarem, atualizar túneis, peers, keys e ACLs VPN |
| P21 | **4Fun-Pl e Grila-ST só têm Gig0/0 e Gig0/1**: Internet ISEP na **Gig0/0**, switch na Gig0/1 | Os routers físicos do lab não têm Gig0/2 (o desenho do enunciado mostra Gig0/2). O RT1-Zg mantém a Gig0/2 | `show ip interface brief` |
| P22 | **MLS = C3750E-24PD (IOS 15.2(4)E10)**: portas **Gi1/0/X** (a Gi0/X do desenho = Gi1/0/X); `switchport trunk encapsulation dot1q` obrigatório; SDM `routing` se for preciso | Modelo confirmado por ti. Num *stack*, o 1.º número é o n.º do membro (Gi2/0/X…). O OSPF pode exigir a licença **ipservices** | `show version`, `show switch`, `show ip interface brief`, `show sdm prefer` |

---

## 4. Perguntas a fazer ao professor (resumo)

1. Fuso horário: WET (template) ou CET (Croácia)? → **E10**
2. Na Parte 10d, o SSH vindo da ISEP para o DHCP-Server deve ser bloqueado (como está na v5) ou mantido? → **E5**
3. Qual é o servidor NTP externo da ISEP ACADEMY? → **P11**
4. Os IPs públicos DHCP estão reservados? → **P20**
5. "STAFF" na ACL de SSH são os 3 locais ou só Zagreb? → **P13**
6. O WLC tem de entrar no backup Ansible? → **P17**
