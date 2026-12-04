# Guia de Configuração — SWL3, VLSM, VTP, DHCP no Router, Segurança L2 (Snooping/DAI/Port-Security), 802.1x e Hardening Final
## **Versão adaptada: ARP Inspection com Binding Estático (para 2960 LAN Base sem suporte a ARP ACL)**

---

## Índice

1. [Topologia e Planeamento VLSM](#1-topologia-e-planeamento-vlsm)

2. [Passo a Passo no Cisco IOS](#2-passo-a-passo-no-cisco-ios)

   * [Tópico 1 — Configurar Trunks e Desativar DTP](#-tópico-1--configurar-trunks-e-desativar-dtp)

   * [Tópico 2 — Configurar VTP (SWL3 Server / Switches L2 Clients)](#-tópico-2--configurar-vtp-swl3-server--switches-l2-clients)

   * [Tópico 3 — Portas de Acesso, Port-Security e Desativar DTP](#-tópico-3--portas-de-acesso-port-security-e-desativar-dtp)

   * [Tópico 4 — SWL3: SVIs (VLSM), Roteamento e DHCP Relay](#-tópico-4--swl3-svis-vlsm-roteamento-e-dhcp-relay)

   * [Tópico 5 — Router0: Ligação /30, DHCP Server e Rotas Estáticas](#-tópico-5--router0-ligação-30-dhcp-server-e-rotas-estáticas)

   * [Tópico 6 — Segurança L2: DHCP Snooping e Dynamic ARP Inspection (DAI) **c/ Binding Estático**](#-tópico-6--segurança-l2-dhcp-snooping-e-dynamic-arp-inspection-dai-c-binding-estático)

   * [Tópico 7 — Server0: AAA/RADIUS, 802.1x e DNS (cinel.local)](#-tópico-7--server0-aaaradius-8021x-e-dns-cinellocal)

   * [Tópico 8 — Controlo de Acesso à Rede 802.1x](#-tópico-8--controlo-de-acesso-à-rede-8021x)

   * [Tópico 9 — Hardening Final: Senhas de Acesso e SSH com AAA Local](#-tópico-9--hardening-final-senhas-de-acesso-e-ssh-com-aaa-local)

   * [Tópico 10 — Resumo de Verificações Finais](#-tópico-10--resumo-de-verificações-finais)

3. [Checklist Rápido](#3-checklist-rápido)

---

# 1. Topologia e Planeamento VLSM

### » Dispositivos

| Dispositivo | Modelo | Função | 
| ----- | ----- | ----- | 
| `Router0` | Cisco 2901 | Gateway WAN (`1.1.1.0/30`), **Servidor DHCP** para as VLANs e **SSH com AAA Local** | 
| `SWL3` | Cisco 3560-24PS | **Switch Multilayer (Core/L3)** — VTP Server, SVIs (gateways), DHCP Relay e roteamento | 
| `Switch0` | Cisco 2960-24TT | Switch de acesso (esquerda) — VTP Client, PC0, Server0 | 
| `Switch1` | Cisco 2960-24TT | Switch de acesso (centro) — VTP Client, PC1, interliga Switch0, Switch2 e SWL3 | 
| `Switch2` | Cisco 2960-24TT | Switch de acesso (direita) — VTP Client, PC2 | 
| `Server0` | Server-PT | Servidor **AAA / RADIUS (802.1x)** e **DNS** (`cinel.local`), na VLAN 30 | 
| `PC0` | PC-PT | VLAN 10 (DHCP) — Port-Security `shutdown`, 1 MAC `sticky` | 
| `PC1` | PC-PT | VLAN 20 (DHCP) — Port-Security `protect`, 1 MAC `manual` | 
| `PC2` | PC-PT | VLAN 20 (DHCP) — Port-Security `restrict`, 1 MAC `sticky` | 

### » Diagrama Físico

```
                              [ Router0 ]  (Gig0/1)  1.1.1.0/30
                                    │
                                    │ (ligação L3 /30)
                                    ▼
                                [ SWL3 ]   (Gig0/1)  ←── Core L3 + VTP Server
                                    │
                                 (Fa0/3)  [Trunk - Native VLAN 40]
                                    │
                                    ▼
                              [ Switch1 ]  (Fa0/3)  ←── VTP Client
                             /    │    \
         [Trunk V40] (Fa0/1)/     │     \ (Fa0/2) [Trunk V40]
                          ▼      │      ▼
                    [ Switch0 ]   │   [ Switch2 ]
                     (Fa0/1)      │    (Fa0/2)
                        │         │       │
                  (Fa0/2) │    (Fa0/4)  (Fa0/1)
                        ▼         ▼       ▼
                     [Server0]  [PC1]    [PC2]
                      VLAN 30   VLAN 20  VLAN 20
                        │
                  (Fa0/3)
                        ▼
                      [PC0]
                      VLAN 10
```

### » Cálculo VLSM a partir de `192.168.10.0/24`

Ordenando os requisitos do maior para o menor número de hosts:

1. **VLAN 10 (120 hosts):** precisa de $2^7 - 2 = 126$ hosts $\rightarrow$ máscara **`/25`** (`255.255.255.128`).

2. **VLAN 20 (32 hosts):** como $2^5 - 2 = 30 < 32$, precisa de $2^6 - 2 = 62$ hosts $\rightarrow$ máscara **`/26`** (`255.255.255.192`).

3. **VLAN 30 (6 hosts):** precisa de $2^3 - 2 = 6$ hosts $\rightarrow$ máscara **`/29`** (`255.255.255.248`).

4. **VLAN 40 (Nativa / Gestão):** não exige endereços de host nesta topologia (apenas VLAN nativa dos trunks, sem IP atribuído aos switches L2).

| VLAN | Nome | Hosts Req. | Sub-rede (VLSM) | Máscara | Primeiro IP (Gateway SWL3) | Último IP Válido | Broadcast | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| `10` | Usuarios_V10 | 120 | `192.168.10.0/25` | `255.255.255.128` | `192.168.10.1` | `192.168.10.126` | `192.168.10.127` | 
| `20` | Usuarios_V20 | 32 | `192.168.10.128/26` | `255.255.255.192` | `192.168.10.129` | `192.168.10.190` | `192.168.10.191` | 
| `30` | Servidores_AAA | 6 | `192.168.10.192/29` | `255.255.255.248` | `192.168.10.193` | `192.168.10.198` | `192.168.10.199` | 
| `40` | Native | — | *(VLAN Nativa)* | — | — | — | — | 

### » Ligação Ponto-a-Ponto (`1.1.1.0/30`) e Endereçamento dos Hosts

| Equipamento | Interface / VLAN | Método | Endereço IP | Máscara | Gateway | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| `Router0` | `Gig0/1` | Estático | `1.1.1.1` | `255.255.255.252` (`/30`) | — | 
| `SWL3` | `Gig0/1` (routed) | Estático | `1.1.1.2` | `255.255.255.252` (`/30`) | `1.1.1.1` (rota padrão) | 
| `Server0` | `Fa0` (VLAN 30) | Estático | `192.168.10.198` | `255.255.255.248` (`/29`) | `192.168.10.193` | 
| `PC0` | `Fa0` (VLAN 10) | **DHCP** (Router0) | `192.168.10.2–126` | `255.255.255.128` (`/25`) | `192.168.10.1` | 
| `PC1` | `Fa0` (VLAN 20) | **DHCP** (Router0) | `192.168.10.130–190` | `255.255.255.192` (`/26`) | `192.168.10.129` | 
| `PC2` | `Fa0` (VLAN 20) | **DHCP** (Router0) | `192.168.10.130–190` | `255.255.255.192` (`/26`) | `192.168.10.129` | 

> 💡 **Boa Prática de Laboratório (Cisco Packet Tracer):** Todas as configurações de **senhas locais (`enable secret`, `line console 0`) e acesso remoto (`SSH` / `AAA local`)** foram agrupadas no **Tópico 9 (Hardening Final)**. Isso evita bloqueios acidentais durante o *troubleshooting*, permite alternar rapidamente entre abas de dispositivos sem redigitar senhas e garante que a conectividade L2/L3 já esteja 100% validada antes de restringir o acesso administrativo.

---

# 2. Passo a Passo no Cisco IOS

## » Tópico 1 — Configurar Trunks e Desativar DTP

> O protocolo **DTP (Dynamic Trunking Protocol)** deve ser desativado em todas as interfaces (`switchport nonegotiate`) e os trunks devem utilizar a **VLAN 40 como VLAN nativa**.

### 1.1 — SWL3 (Cisco 3560) — Trunk `Fa0/3` para `Switch1`

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SWL3

SWL3(config)# interface fastEthernet 0/3
SWL3(config-if)# switchport trunk encapsulation dot1q
SWL3(config-if)# switchport mode trunk
SWL3(config-if)# switchport trunk native vlan 40
SWL3(config-if)# switchport trunk allowed vlan 10,20,30,40
SWL3(config-if)# switchport nonegotiate
SWL3(config-if)# no shutdown
SWL3(config-if)# exit
```

**✅ Como verificar (no `SWL3`):**
```
SWL3# show interfaces trunk
SWL3# show interfaces fastEthernet 0/3 switchport
```
* **O que confirmar:** `Mode` em `on`, `Encapsulation` em `802.1q`, `Status` em `trunking`, `Native vlan` igual a `40` e `Negotiation of Trunking: Off` (DTP desativado).

### 1.2 — Switch0 (`Fa0/1` para `Switch1`)

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch0

Switch0(config)# interface fastEthernet 0/1
Switch0(config-if)# switchport mode trunk
Switch0(config-if)# switchport trunk native vlan 40
Switch0(config-if)# switchport trunk allowed vlan 10,20,30,40
Switch0(config-if)# switchport nonegotiate
Switch0(config-if)# no shutdown
Switch0(config-if)# exit
```

**✅ Como verificar (no `Switch0`):**
```
Switch0# show interfaces trunk
Switch0# show interfaces fastEthernet 0/1 switchport
```
* **O que confirmar:** Porta `Fa0/1` em `trunking`, `Native vlan: 40`, VLANs permitidas `10,20,30,40` e `Negotiation of Trunking: Off`.

### 1.3 — Switch1 (`Fa0/1` para `Switch0`, `Fa0/2` para `Switch2`, `Fa0/3` para `SWL3`)

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch1

Switch1(config)# interface range fastEthernet 0/1-3
Switch1(config-if-range)# switchport mode trunk
Switch1(config-if-range)# switchport trunk native vlan 40
Switch1(config-if-range)# switchport trunk allowed vlan 10,20,30,40
Switch1(config-if-range)# switchport nonegotiate
Switch1(config-if-range)# no shutdown
Switch1(config-if-range)# exit
```

**✅ Como verificar (no `Switch1`):**
```
Switch1# show interfaces trunk
Switch1# show interfaces fastEthernet 0/1 switchport
```
* **O que confirmar:** As três portas (`Fa0/1`, `Fa0/2`, `Fa0/3`) devem surgir listadas em `trunking` com `Native vlan = 40` e sem mensagens de erro *Native VLAN mismatch* na consola.

### 1.4 — Switch2 (`Fa0/2` para `Switch1`)

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname Switch2

Switch2(config)# interface fastEthernet 0/2
Switch2(config-if)# switchport mode trunk
Switch2(config-if)# switchport trunk native vlan 40
Switch2(config-if)# switchport trunk allowed vlan 10,20,30,40
Switch2(config-if)# switchport nonegotiate
Switch2(config-if)# no shutdown
Switch2(config-if)# exit
```

**✅ Como verificar (no `Switch2`):**
```
Switch2# show interfaces trunk
Switch2# show interfaces fastEthernet 0/2 switchport
```
* **O que confirmar:** `Fa0/2` em `trunking`, `Native vlan: 40` e `Negotiation of Trunking: Off`.

---

## » Tópico 2 — Configurar VTP (SWL3 Server / Switches L2 Clients)

> O **SWL3** atua como **VTP Server** e propaga automaticamente as VLANs `10`, `20`, `30` e `40` (nativa) para `Switch0`, `Switch1` e `Switch2` em modo **VTP Client**.

### 2.1 — SWL3 (VTP Server + Criação das VLANs)

```
SWL3(config)# vtp mode server
SWL3(config)# vtp domain cinel.local
SWL3(config)# vtp password cinel

SWL3(config)# vlan 10
SWL3(config-vlan)# name Usuarios_V10
SWL3(config-vlan)# exit

SWL3(config)# vlan 20
SWL3(config-vlan)# name Usuarios_V20
SWL3(config-vlan)# exit

SWL3(config)# vlan 30
SWL3(config-vlan)# name Servidores_AAA
SWL3(config-vlan)# exit


---

## » Tópico 3 — Portas de Acesso, Port-Security e Desativar DTP

> Em **todas** as portas de acesso, aplica-se `switchport mode access` e `switchport nonegotiate` para impedir negociação DTP.

### 3.1 — Switch0 (`Fa0/2` para `Server0` | `Fa0/3` para `PC0` com Port-Security `shutdown` + `sticky`)

```
Switch0(config)# interface fastEthernet 0/2
Switch0(config-if)# description Server0_AAA_DNS
Switch0(config-if)# switchport mode access
Switch0(config-if)# switchport access vlan 30
Switch0(config-if)# switchport nonegotiate
Switch0(config-if)# no shutdown
Switch0(config-if)# exit

Switch0(config)# interface fastEthernet 0/3
Switch0(config-if)# description PC0_VLAN10
Switch0(config-if)# switchport mode access
Switch0(config-if)# switchport access vlan 10
Switch0(config-if)# switchport nonegotiate
Switch0(config-if)# switchport port-security
Switch0(config-if)# switchport port-security maximum 1
Switch0(config-if)# switchport port-security violation shutdown
Switch0(config-if)# switchport port-security mac-address sticky
Switch0(config-if)# no shutdown
Switch0(config-if)# exit
```

**✅ Como verificar (no `Switch0`):**
```
Switch0# show vlan brief
Switch0# show interfaces fastEthernet 0/2 switchport
Switch0# show port-security interface fastEthernet 0/3
Switch0# show port-security address
```
* **O que confirmar:** `Fa0/2` na VLAN `30` e `Fa0/3` na VLAN `10` (ambas com `Negotiation of Trunking: Off`); `Fa0/3` com `Port Security: Enabled`, `Violation Mode: Shutdown`, `Maximum MAC Addresses: 1` e o MAC do `PC0` aprendido como `SecureSticky` assim que houver tráfego.

### 3.2 — Switch1 (`Fa0/4` para `PC1` com Port-Security `protect` + `1 mac manual`)

> Antes de aplicar, consulte o endereço MAC do `PC1` (`ipconfig /all` no PC1) e substitua `AAAA.BBBB.CCCC` pelo MAC real.

```
Switch1(config)# interface fastEthernet 0/4
Switch1(config-if)# description PC1_VLAN20
Switch1(config-if)# switchport mode access
Switch1(config-if)# switchport access vlan 20
Switch1(config-if)# switchport nonegotiate
Switch1(config-if)# switchport port-security
Switch1(config-if)# switchport port-security maximum 1
Switch1(config-if)# switchport port-security violation protect
Switch1(config-if)# switchport port-security mac-address AAAA.BBBB.CCCC
Switch1(config-if)# no shutdown
Switch1(config-if)# exit
```

**✅ Como verificar (no `Switch1`):**
```
Switch1# show vlan brief
Switch1# show port-security interface fastEthernet 0/4
Switch1# show port-security address
```
* **O que confirmar:** `Fa0/4` associada à VLAN `20`, `Port Status: Secure-up`, `Violation Mode: Protect`, `Configured MAC Addresses: 1` e o MAC do `PC1` listado como `SecureConfigured` na tabela de endereços seguros.

### 3.3 — Switch2 (`Fa0/1` para `PC2` com Port-Security `restrict` + `sticky`)

```
Switch2(config)# interface fastEthernet 0/1
Switch2(config-if)# description PC2_VLAN20
Switch2(config-if)# switchport mode access
Switch2(config-if)# switchport access vlan 20
Switch2(config-if)# switchport nonegotiate
Switch2(config-if)# switchport port-security
Switch2(config-if)# switchport port-security maximum 1
Switch2(config-if)# switchport port-security violation restrict
Switch2(config-if)# switchport port-security mac-address sticky
Switch2(config-if)# no shutdown
Switch2(config-if)# exit
```

**✅ Como verificar (no `Switch2`):**
```
Switch2# show vlan brief
Switch2# show port-security interface fastEthernet 0/1
Switch2# show port-security address
```
* **O que confirmar:** `Fa0/1` na VLAN `20`, `Port Security: Enabled`, `Violation Mode: Restrict`, `Sticky MAC Addresses: 1` (após o `PC2` enviar tráfego) e `Negotiation of Trunking: Off`.
SWL3(config)# vlan 40

---

## » Tópico 4 — SWL3: SVIs (VLSM), Roteamento e DHCP Relay

> Como o **DHCP está configurado no `Router0`** (`1.1.1.1`), as SVIs das VLANs `10`, `20` e `30` no `SWL3` precisam do comando `ip helper-address 1.1.1.1` para encaminhar os pedidos DHCP (broadcast) em unicast até ao `Router0`. *(As senhas de consola e modo privilegiado do SWL3 serão aplicadas no Tópico 9).*

```
! Ativar roteamento IP no SWL3
SWL3(config)# ip routing

! SVI VLAN 10 (192.168.10.0/25)
SWL3(config)# interface vlan 10
SWL3(config-if)# ip address 192.168.10.1 255.255.255.128
SWL3(config-if)# ip helper-address 1.1.1.1
SWL3(config-if)# no shutdown
SWL3(config-if)# exit

! SVI VLAN 20 (192.168.10.128/26)
SWL3(config)# interface vlan 20
SWL3(config-if)# ip address 192.168.10.129 255.255.255.192
SWL3(config-if)# ip helper-address 1.1.1.1
SWL3(config-if)# no shutdown
SWL3(config-if)# exit

! SVI VLAN 30 (192.168.10.192/29)
SWL3(config)# interface vlan 30
SWL3(config-if)# ip address 192.168.10.193 255.255.255.248
SWL3(config-if)# ip helper-address 1.1.1.1
SWL3(config-if)# no shutdown
SWL3(config-if)# exit

! Ligação L3 ponto-a-ponto com Router0 (1.1.1.0/30)
SWL3(config)# interface gigabitEthernet 0/1
SWL3(config-if)# no switchport
SWL3(config-if)# ip address 1.1.1.2 255.255.255.252
SWL3(config-if)# no shutdown
SWL3(config-if)# exit

! Rota padrão para o Router0
SWL3(config)# ip route 0.0.0.0 0.0.0.0 1.1.1.1
```

**✅ Como verificar (no `SWL3`):**
```
SWL3# show ip interface brief
SWL3# show ip interface vlan 10
SWL3# show ip route
```
* **O que confirmar:** `Vlan10` (`192.168.10.1`), `Vlan20` (`192.168.10.129`) e `Vlan30` (`192.168.10.193`) em estado `up/up`; `Helper address is 1.1.1.1` visível em `show ip interface vlan 10` (e `20`/`30`); as três sub-redes VLSM diretamente ligadas (`C`) e a rota estática padrão (`S* 0.0.0.0/0 via 1.1.1.1`) presentes em `show ip route`. *(Nota: `Gig0/1` ficará `up/up` assim que configurar o `Router0` no próximo passo).*

---

## » Tópico 5 — Router0: Ligação /30, DHCP Server e Rotas Estáticas

> *(A configuração de senhas e SSH com AAA local do `Router0` será aplicada no Tópico 9).*

### 5.1 — Interface `Gig0/1` e Rotas Estáticas para as Sub-redes VLSM

```
Router> enable
Router# configure terminal
Router(config)# hostname Router0

Router0(config)# interface gigabitEthernet 0/1
Router0(config-if)# ip address 1.1.1.1 255.255.255.252
Router0(config-if)# no shutdown
Router0(config-if)# exit

! Rotas de retorno para as sub-redes VLSM via SWL3 (1.1.1.2)
Router0(config)# ip route 192.168.10.0 255.255.255.128 1.1.1.2
Router0(config)# ip route 192.168.10.128 255.255.255.192 1.1.1.2
Router0(config)# ip route 192.168.10.192 255.255.255.248 1.1.1.2
```

**✅ Como verificar (no `Router0`):**
```
Router0# show ip interface brief
Router0# show ip route
Router0# ping 1.1.1.2
Router0# ping 192.168.10.1
Router0# ping 192.168.10.129
Router0# ping 192.168.10.193
```
* **O que confirmar:** `GigabitEthernet0/1` com status `up/up` (cabo passa a verde no Packet Tracer), rotas `S` para as três sub-redes VLSM via `1.1.1.2` e resposta (`!!!!!`) nos pings ao `SWL3` (`1.1.1.2`) e aos três gateways das VLANs.

### 5.2 — Configuração dos Pools DHCP no `Router0`

```
! Excluir gateways e IPs estáticos (como o Server0 e futuras SVIs RADIUS dos switches)
Router0(config)# ip dhcp excluded-address 192.168.10.1
Router0(config)# ip dhcp excluded-address 192.168.10.129
Router0(config)# ip dhcp excluded-address 192.168.10.193 192.168.10.196
Router0(config)# ip dhcp excluded-address 192.168.10.198

! Pool VLAN 10 (/25)
Router0(config)# ip dhcp pool VLAN10
Router0(dhcp-config)# network 192.168.10.0 255.255.255.128
Router0(dhcp-config)# default-router 192.168.10.1
Router0(dhcp-config)# dns-server 192.168.10.198
Router0(dhcp-config)# domain-name cinel.local
Router0(dhcp-config)# exit

! Pool VLAN 20 (/26)
Router0(config)# ip dhcp pool VLAN20
Router0(dhcp-config)# network 192.168.10.128 255.255.255.192
Router0(dhcp-config)# default-router 192.168.10.129
Router0(dhcp-config)# dns-server 192.168.10.198
Router0(dhcp-config)# domain-name cinel.local
Router0(dhcp-config)# exit

! Pool VLAN 30 (/29)
Router0(config)# ip dhcp pool VLAN30
Router0(dhcp-config)# network 192.168.10.192 255.255.255.248
Router0(dhcp-config)# default-router 192.168.10.193
Router0(dhcp-config)# dns-server 192.168.10.198
Router0(dhcp-config)# domain-name cinel.local
Router0(dhcp-config)# exit
```

**✅ Como verificar (no `Router0` e nos PCs antes de ativar o 802.1x):**
```
Router0# show ip dhcp pool
Router0# show ip dhcp binding
```
* **O que confirmar:** Os 3 pools (`VLAN10`, `VLAN20`, `VLAN30`) mostram a gama correta de endereços e endereços excluídos. Se ativar **DHCP** em `PC0`, `PC1` e `PC2` (`Desktop > IP Configuration > DHCP`), `PC0` deve receber um IP em `192.168.10.2–126` (`/25`) e `PC1`/`PC2` em `192.168.10.130–190` (`/26`), aparecendo listados em `show ip dhcp binding`.
SWL3(config-vlan)# name Native
SWL3(config-vlan)# exit
```


---

## » Tópico 6 — Segurança L2: DHCP Snooping e Dynamic ARP Inspection (DAI) **c/ Binding Estático**

> **⚠️ IMPORTANTE — Adaptação para 2960 LAN Base:**  
> O IOS **LAN Base** dos switches Cisco 2960 **não suporta `arp access-list`** (comando rejeitado com `% Invalid input detected`).  
> **Solução:** Usar **binding estático na tabela de DHCP Snooping** para o `Server0` (IP fixo `192.168.10.198` na VLAN 30). O DAI consulta essa tabela para validar pacotes ARP.
>
> **Regra de ouro (mantida):**
> 1. O **DHCP Snooping** deve ser ativado primeiro (constrói a tabela *DHCP Snooping Binding Table*, usada pelo DAI para validar pacotes ARP).
> 2. Todas as portas de **uplink/trunk** por onde passam respostas DHCP (`DHCPOFFER`/`DHCPACK`) e tráfego ARP vindo do `SWL3`/`Router0` devem ser marcadas como **`trust`**. As portas de acesso ficam **`untrusted`** por omissão.
> 3. **Para o `Server0` (IP estático):** criar **binding estático** no `Switch0` com `ip dhcp snooping binding ... expiry infinite`.

### 6.1 — Descobrir o MAC do Server0 (pré-requisito)

> Execute **depois** de o `Server0` ter IP configurado e conectividade (pós-Tópico 7 ou após ping do Server0 ao gateway).
>
> **⚠️ No Packet Tracer 2960:** o comando `show mac address-table dynamic interface ...` **não existe**. Use a sintaxe abaixo.
>
> **Passo obrigatório:** o Server0 **precisa ter enviado tráfego** (ex: `ping 192.168.10.193`) para o MAC aparecer na tabela.

```cisco
! No Switch0 — comando correto para Packet Tracer 2960
Switch0# show mac address-table interface FastEthernet 0/2
```
* Se a tabela estiver vazia (sem linhas), **gere tráfego no Server0 primeiro**:
  1. Server0 → Desktop → Command Prompt → `ping 192.168.10.193`
  2. Volte ao Switch0 e repita o comando acima
* Anote o MAC do `Server0` (exemplo: `0001.64aa.bbbb`). Use esse valor no binding estático abaixo.

---

### 6.2 — Configurar no `Switch0` (uplink trunk: `Fa0/1` | `Server0` estático na `Fa0/2`, VLAN 30)

```
Switch0(config)# ip dhcp snooping
Switch0(config)# ip dhcp snooping vlan 10,20,30
Switch0(config)# no ip dhcp snooping information option

! Confiar no uplink para o Switch1/SWL3
Switch0(config)# interface fastEthernet 0/1
Switch0(config-if)# ip dhcp snooping trust
Switch0(config-if)# ip arp inspection trust
Switch0(config-if)# exit

! >>> BINDING ESTÁTICO PARA SERVER0 (substitui ARP ACL) <<<
! Substitua 0001.64aa.bbbb pelo MAC real do Server0
Switch0(config)# ip dhcp snooping binding 0001.64aa.bbbb vlan 30 192.168.10.198 interface FastEthernet 0/2 expiry infinite

! Ativar DAI nas VLANs de utilizadores
Switch0(config)# ip arp inspection vlan 10,20,30
```

---

### 6.3 — Configurar no `Switch1` (uplinks trunk: `Fa0/1`, `Fa0/2`, `Fa0/3`)

```
Switch1(config)# ip dhcp snooping
Switch1(config)# ip dhcp snooping vlan 10,20,30
Switch1(config)# no ip dhcp snooping information option

Switch1(config)# interface range fastEthernet 0/1-3
Switch1(config-if-range)# ip dhcp snooping trust
Switch1(config-if-range)# ip arp inspection trust
Switch1(config-if-range)# exit

Switch1(config)# ip arp inspection vlan 10,20,30
```

---

### 6.4 — Configurar no `Switch2` (uplink trunk: `Fa0/2`)

```
Switch2(config)# ip dhcp snooping
Switch2(config)# ip dhcp snooping vlan 10,20,30
Switch2(config)# no ip dhcp snooping information option

Switch2(config)# interface fastEthernet 0/2
Switch2(config-if)# ip dhcp snooping trust
Switch2(config-if)# ip arp inspection trust
Switch2(config-if)# exit

Switch2(config)# ip arp inspection vlan 10,20,30
```

---

> 📌 **Nota importante sobre DAI + DHCP:** Os PCs (`PC0`, `PC1`, `PC2`) devem renovar o IP via DHCP (`ipconfig /renew` no Command Prompt do PC) **após** ativar o DHCP Snooping para que cada switch registe o par `IP + MAC + VLAN + Porta` na tabela de binding antes de validar os pacotes ARP.

**✅ Como verificar (em `Switch0`, `Switch1` e `Switch2` + teste nos PCs):**
```
show ip dhcp snooping
show ip dhcp snooping binding
show ip arp inspection interfaces
show ip arp inspection statistics
```
* **O que confirmar:**
  * `DHCP snooping is enabled` nas VLANs `10,20,30` e `Insertion of option 82 is disabled`.
  * Apenas as portas trunk estão como `Trusted` (`yes`), enquanto as portas dos PCs (`Fa0/3` no Switch0, `Fa0/4` no Switch1, `Fa0/1` no Switch2) constam como `Untrusted` (`no`).
  * No `Switch0`: `show ip dhcp snooping binding` deve mostrar uma linha **`static`** para `192.168.10.198` / `0001.64aa.bbbb` / `VLAN 30` / `Fa0/2`.
  * Após executar `ipconfig /renew` nos PCs, `show ip dhcp snooping binding` lista o MAC e IP atribuídos a cada PC local e `ping` aos gateways (`192.168.10.1` e `192.168.10.129`) funciona sem bloqueios ARP (`Forwarded` incrementa em `show ip arp inspection statistics`).
**✅ Como verificar (no `SWL3`):**
```
SWL3# show vtp status
SWL3# show vtp password
SWL3# show vlan brief
```
* **O que confirmar:** `VTP Operating Mode: Server`, `VTP Domain Name: cinel.local`, `Configuration Revision` maior que `0` e as VLANs `10`, `20`, `30` e `40` ativas na tabela.

### 2.2 — Switch0, Switch1 e Switch2 (VTP Clients)

Executar nos três switches (`Switch0`, `Switch1` e `Switch2`):

```

---

## » Tópico 7 — Server0: AAA/RADIUS, 802.1x e DNS (cinel.local)

Configure no **Server0** (via interface gráfica do Packet Tracer):

### 7.1 — IP Estático (`Desktop > IP Configuration`)

| Campo | Valor | 
| ----- | ----- | 
| IP Address | `192.168.10.198` | 
| Subnet Mask | `255.255.255.248` | 
| Default Gateway | `192.168.10.193` | 
| DNS Server | `192.168.10.198` | 

### 7.2 — Serviço DNS (`Services > DNS > ON`)

| Nome | Tipo | Endereço IP | 
| ----- | ----- | ----- | 
| `cinel.local` | `A Record` | `192.168.10.198` | 

### 7.3 — Serviço AAA / RADIUS (`Services > AAA > ON`)

> ⚠️ **Atenção no Packet Tracer:** Switches Cisco 2960 são puramente Layer 2 e não têm interfaces com endereço IP (exceto se configurarem uma SVI). Para que o `Switch0`, `Switch1` e `Switch2` consigam comunicar por UDP/RADIUS com o `Server0` (`192.168.10.198`), atribua uma **SVI de gestão na VLAN 30** a cada switch 2960 (dentro da gama `/29`, ex.: `.194`, `.195`, `.196`, já excluídos no Tópico 5.2).

| Switch | SVI VLAN 30 (para origem RADIUS) | Chave Secreta RADIUS | 
| ----- | ----- | ----- | 
| `Switch0` | `192.168.10.194` (`255.255.255.248`) | `cinel` | 
| `Switch1` | `192.168.10.195` (`255.255.255.248`) | `cinel` | 
| `Switch2` | `192.168.10.196` (`255.255.255.248`) | `cinel` | 

**No Server0 (`Services > AAA`):**

* **Network Configuration (RADIUS Clients):**

  * `Switch0`: IP `192.168.10.194`, Secret `cinel`, Server Type `Radius`

  * `Switch1`: IP `192.168.10.195`, Secret `cinel`, Server Type `Radius`

  * `Switch2`: IP `192.168.10.196`, Secret `cinel`, Server Type `Radius`

* **User Setup:**

  * `pc0` / password `cinel`

  * `pc1` / password `cinel`

  * `pc2` / password `cinel`

**✅ Como verificar (no `Server0` e num PC):**
```
! No Command Prompt do Server0:
ipconfig
ping 192.168.10.193
ping 1.1.1.1

! No Command Prompt de um PC (com DNS 192.168.10.198):
nslookup cinel.local
```
* **O que confirmar:** `Server0` responde ao gateway (`192.168.10.193`) e ao `Router0` (`1.1.1.1`), e o comando `nslookup cinel.local` devolve `Address: 192.168.10.198`.

---

## » Tópico 8 — Controlo de Acesso à Rede 802.1x

### 8.1 — Switch0 (Autenticador para `PC0` na `Fa0/3`)

```
Switch0(config)# interface vlan 30
Switch0(config-if)# ip address 192.168.10.194 255.255.255.248
Switch0(config-if)# no shutdown
Switch0(config-if)# exit
Switch0(config)# ip default-gateway 192.168.10.193

Switch0(config)# aaa new-model
Switch0(config)# radius-server host 192.168.10.198 key cinel
Switch0(config)# aaa authentication dot1x default group radius
Switch0(config)# dot1x system-auth-control

Switch0(config)# interface fastEthernet 0/3
Switch0(config-if)# authentication port-control auto
Switch0(config-if)# dot1x pae authenticator
Switch0(config-if)# exit
```

### 8.2 — Switch1 (Autenticador para `PC1` na `Fa0/4`)

```
Switch1(config)# interface vlan 30
Switch1(config-if)# ip address 192.168.10.195 255.255.255.248
Switch1(config-if)# no shutdown
Switch1(config-if)# exit
Switch1(config)# ip default-gateway 192.168.10.193

Switch1(config)# aaa new-model
Switch1(config)# radius-server host 192.168.10.198 key cinel
Switch1(config)# aaa authentication dot1x default group radius
Switch1(config)# dot1x system-auth-control

Switch1(config)# interface fastEthernet 0/4
Switch1(config-if)# authentication port-control auto
Switch1(config-if)# dot1x pae authenticator
Switch1(config-if)# exit
```

### 8.3 — Switch2 (Autenticador para `PC2` na `Fa0/1`)

```
Switch2(config)# interface vlan 30
Switch2(config-if)# ip address 192.168.10.196 255.255.255.248
Switch2(config-if)# no shutdown
Switch2(config-if)# exit
Switch2(config)# ip default-gateway 192.168.10.193

Switch2(config)# aaa new-model
Switch2(config)# radius-server host 192.168.10.198 key cinel
Switch2(config)# aaa authentication dot1x default group radius
Switch2(config)# dot1x system-auth-control

Switch2(config)# interface fastEthernet 0/1
Switch2(config-if)# authentication port-control auto
Switch2(config-if)# dot1x pae authenticator
Switch2(config-if)# exit
```

### 8.4 — Configurar Supplicants nos PCs (`PC0`, `PC1`, `PC2`)

Em cada PC: `Desktop > IP Configuration` (ativar **DHCP**) e em `Config > FastEthernet0 > 802.1X Security`:

* Marcar **Use 802.1X Security** (Authentication: `MD5`)

* **PC0:** Username `pc0`, Password `cinel`

* **PC1:** Username `pc1`, Password `cinel`

* **PC2:** Username `pc2`, Password `cinel`

**✅ Como verificar (em `Switch0`, `Switch1`, `Switch2` e nos PCs):**
```

---

## » Tópico 9 — Hardening Final: Senhas de Acesso e SSH com AAA Local

> **Recomendações para Laboratórios Cisco Packet Tracer:**
>
> * Aplicar todas as senhas locais (`enable secret`, `line console 0`) e o acesso remoto (`SSH`) **apenas no final**, depois de validar que VLANs, DHCP, roteamento e 802.1x estão funcionais.
>
> * Ativar `service password-encryption` para que senhas em texto claro (como a da consola) fiquem ofuscadas na `running-config`.
>
> * Guardar sempre a configuração (`write memory` / `copy running-config startup-config`) em **todos** os equipamentos após o hardening.

### 9.1 — SWL3: Senha de Modo Privilegiado e Consola

```
SWL3(config)# enable secret cinel
SWL3(config)# service password-encryption

SWL3(config)# line console 0
SWL3(config-line)# password cisco
SWL3(config-line)# login
SWL3(config-line)# logging synchronous
SWL3(config-line)# exec-timeout 5 0
SWL3(config-line)# exit

SWL3(config)# exit
SWL3# write memory
```

**✅ Como verificar (no `SWL3`):**
```
SWL3# show running-config | include enable|password
SWL3# disable
SWL3> exit
```
* **O que confirmar:** `enable secret` aparece cifrado (`5 $1$...`), a senha da consola aparece encriptada (`7 ...`) e, ao sair completamente (`exit`) e voltar a clicar na CLI do `SWL3`, pede primeiro a senha da consola (`cisco`) e depois do modo privilegiado (`cinel`).

### 9.2 — Router0: Senhas Locais e SSH com AAA Local

```
Router0(config)# enable secret cinel
Router0(config)# service password-encryption

! Proteção da Consola (recomendado em laboratório)
Router0(config)# line console 0
Router0(config-line)# password cisco
Router0(config-line)# login
Router0(config-line)# logging synchronous
Router0(config-line)# exec-timeout 5 0
Router0(config-line)# exit

! Configurar SSH com AAA Local
Router0(config)# ip domain-name cinel.local
Router0(config)# username admin privilege 15 secret cinel

Router0(config)# aaa new-model
Router0(config)# aaa authentication login SSH_LOCAL local
Router0(config)# aaa authorization exec default local

Router0(config)# crypto key generate rsa
! Quando solicitado o tamanho do módulo, digite: 2048
Router0(config)# ip ssh version 2

Router0(config)# line vty 0 4
Router0(config-line)# login authentication SSH_LOCAL
Router0(config-line)# transport input ssh
Router0(config-line)# exec-timeout 5 0
Router0(config-line)# logging synchronous
Router0(config-line)# exit

Router0(config)# exit
Router0# write memory
```

**✅ Como verificar (no `Router0` e a partir de um PC):**
```
! No Router0:
Router0# show ip ssh
Router0# show ssh
Router0# show running-config | section line vty

! No Command Prompt de um PC (ex.: PC0):
ssh -l admin 1.1.1.1
```
* **O que confirmar:** `show ip ssh` mostra `SSH Enabled - version 2.0`, `line vty 0 4` apresenta `transport input ssh` e `login authentication SSH_LOCAL`, e o acesso remoto via `ssh -l admin 1.1.1.1` (senha `cinel`) entra diretamente no modo privilegiado (`Router0#`) graças à autorização AAA.

### 9.3 — Guardar Configurações nos Switches de Acesso (`Switch0`, `Switch1`, `Switch2`)

```
! Executar em Switch0, Switch1 e Switch2 (opcionalmente aplicar também enable secret cinel e line console 0)
Switch0# write memory
Switch1# write memory
Switch2# write memory
```

**✅ Como verificar (em `Switch0`, `Switch1` e `Switch2`):**
```
show startup-config
```
* **O que confirmar:** A configuração guardada na NVRAM contém todas as VLANs/SVIs, trunks, port-security, DHCP snooping, DAI (com binding estático) e 802.1x sem erros de gravação.
! Em cada switch:
ping 192.168.10.198
show dot1x all
show dot1x interface fastEthernet 0/3   ! (no Switch0; Fa0/4 no Switch1; Fa0/1 no Switch2)
show aaa servers
```
* **O que confirmar:**
  * Cada switch consegue fazer `ping` ao servidor RADIUS (`192.168.10.198`).
  * Antes de ativar o 802.1x no PC, o estado aparece como `Unauthorized` e o PC não recebe IP por DHCP; após ativar o 802.1x no PC com as credenciais corretas, `Port Status` muda para `Authorized` (`PAE = AUTHENTICATOR`) e o PC renova o IP via DHCP (`ipconfig /renew`).
configure terminal
vtp mode client
vtp domain cinel.local
vtp password cinel
exit
```

**✅ Como verificar (em `Switch0`, `Switch1` e `Switch2`):**
```
show vtp status

---

## » Tópico 10 — Resumo de Verificações Finais

1. **VTP e Trunks:**
   - `show vtp status` (SWL3 como `Server`; Switch0/1/2 como `Client`).
   - `show interfaces trunk` (Native VLAN = `40`, DTP desativado).
2. **VLSM e DHCP no Router0:**
   - `show ip dhcp binding` no `Router0` (confirma leases atribuídos a `PC0` na `/25` e `PC1`/`PC2` na `/26`).
3. **Segurança L2 (Snooping, DAI, Port-Security):**
   - `show ip dhcp snooping binding` nos switches 2960 — **verificar entrada `static` para Server0 no Switch0**.
   - `show ip arp inspection statistics` nos switches 2960.
   - `show port-security` (`Switch0 Fa0/3` em `Shutdown`, `Switch1 Fa0/4` em `Protect`, `Switch2 Fa0/1` em `Restrict`).
4. **802.1x e DNS:**
   - `show dot1x all` nos switches (`Auth State = AUTHORIZED`).
   - `nslookup cinel.local` num PC (deve resolver para `192.168.10.198`).
5. **Hardening, Senhas e SSH com AAA Local:**
   - Testar acesso à consola do `SWL3` (`cisco`) e modo privilegiado (`cinel`).
   - A partir de um PC, executar `ssh -l admin 1.1.1.1` (password `cinel`).

---

# 3. Checklist Rápido

* \[ \] **VLSM (`192.168.10.0/24`):** VLAN 10 (`/25`), VLAN 20 (`/26`), VLAN 30 (`/29`).

* \[ \] **VTP & Trunks:** SWL3 em `vtp mode server`, Switch0/1/2 em `vtp mode client`, `switchport trunk native vlan 40` e `switchport nonegotiate` (DTP desativado).

* \[ \] **DHCP no Router0:** 3 pools configurados no `Router0` + `ip helper-address 1.1.1.1` nas SVIs do `SWL3`.

* \[ \] **Segurança L2:** DHCP Snooping + DAI (`trust` nos uplinks + **binding estático para Server0 no Switch0**) + Port-Security (`shutdown`/`sticky`, `protect`/`manual`, `restrict`/`sticky`).

* \[ \] **802.1x & DNS:** RADIUS configurado no `Server0` (`192.168.10.198`), registo A `cinel.local`, 802.1x ativo nas portas de acesso dos PCs.

* \[ \] **Hardening Final (após testes de rede):** Senhas no `SWL3` (`enable secret cinel` e consola `cisco`), `service password-encryption`, SSHv2 com AAA local no `Router0` e `write memory` em todos os dispositivos.

---

## 📎 Apêndice — Comando de Binding Estático (Referência Rápida)

```cisco
! 1. Descobrir MAC do Server0 (Packet Tracer 2960)
Switch0# show mac address-table interface FastEthernet 0/2
! Se vazio: Server0 → Desktop → Command Prompt → ping 192.168.10.193 → repita o comando

! 2. Sintaxe completa do binding estático
ip dhcp snooping binding <MAC> vlan <VLAN_ID> <IP> interface <INTERFACE> expiry infinite

! 3. Exemplo para este laboratório (ajuste o MAC real):
Switch0(config)# ip dhcp snooping binding 0001.64aa.bbbb vlan 30 192.168.10.198 interface FastEthernet 0/2 expiry infinite

! 4. Verificação
Switch0# show ip dhcp snooping binding
```
* A entrada deve aparecer com **Type = `static`** e **Lease = `infinite`**.
show vlan brief
show interfaces trunk
```
* **O que confirmar:** `VTP Operating Mode: Client`, mesmo `Configuration Revision` que o `SWL3`, presença automática das VLANs `10, 20, 30, 40` em `show vlan brief` e `VLANs allowed and active in management domain` a mostrar `10,20,30,40` nos trunks.
