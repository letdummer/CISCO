# Guia de Configuração — Switch Multilayer (3560), VLANs, Port-Security, AAA/802.1x, DNS e Roteamento (Cisco Packet Tracer)

## Índice

1. [Topologia e Endereçamento](#1-topologia-e-endereçamento)
2. [Passo a Passo no Cisco IOS](#2-passo-a-passo-no-cisco-ios)
   - [Tópico 1 — Configurar VLANs em Todos os Switches](#-tópico-1--configurar-vlans-em-todos-os-switches)
   - [Tópico 2 — Configurar Trunks e Portas de Acesso](#-tópico-2--configurar-trunks-e-portas-de-acesso)
   - [Tópico 3 — Configurar Switch Multilayer 3560 (Roteamento Inter-VLAN + SVIs)](#-tópico-3--configurar-switch-multilayer-3560-roteamento-inter-vlan--svis)
   - [Tópico 4 — Configurar Router0 (Gateway WAN /30)](#-tópico-4--configurar-router0-gateway-wan-30)
   - [Tópico 5 — Port-Security (Por PC / Modo Específico)](#-tópico-5--port-security-por-pc--modo-específico)
   - [Tópico 6 — Server0: AAA, 802.1x e DNS (cinel.local)](#-tópico-6--server0-aaa-8021x-e-dns-cinellocal)
   - [Tópico 7 — Configurar 802.1x nos Switches de Acesso (Supplicants)](#-tópico-7--configurar-8021x-nos-switches-de-acesso-supplicants)
   - [Tópico 8 — DHCP (Opcional — Server0 ou 3560)](#-tópico-8--dhcp-opcional--server0-ou-3560)
   - [Tópico 9 — Verificações e Testes Finais](#-tópico-9--verificações-e-testes-finais)
3. [Checklist rápido](#3-checklist-rápido)

---

# 1. Topologia e Endereçamento

### » Dispositivos

| Dispositivo | Modelo | Função |
|---|---|---|
| `Router0` | Cisco 2901 | Gateway WAN — ligação externa `1.1.1.0/30` |
| `MLSW-3560` | Cisco 3560-24PS | **Switch Multilayer (Core/L3)** — SVIs, roteamento inter-VLAN, gateway das VLANs 10, 20, 30 |
| `Switch0` | Cisco 2960-24TT | Switch de acesso (esquerda) — PC0, Server0, uplink para Switch1 |
| `Switch1` | Cisco 2960-24TT | Switch de acesso (centro) — PC1, uplinks para Switch0, Switch2, MLSW-3560 |
| `Switch2` | Cisco 2960-24TT | Switch de acesso (direita) — PC2, uplink para Switch1 |
| `Server0` | Server-PT | **AAA / RADIUS**, **802.1x**, **DNS** (`cinel.local`), VLAN 30 |
| `PC0` | PC-PT | VLAN 10 — Port-Security `shutdown`, 1 MAC `sticky` |
| `PC1` | PC-PT | VLAN 20 — Port-Security `protect`, 1 MAC `manual` |
| `PC2` | PC-PT | VLAN 20 — Port-Security `restrict`, 1 MAC `sticky` |

### » Diagrama Físico

```
                              [ Router0 ]  (Gig0/1)  1.1.1.0/30
                                    │
                                    │ (link vermelho = down/inicial)
                                    ▼
                           [ MLSW-3560 ]  (Gig0/1)  ←── Core / Layer 3
                              │  │  │
                       (Fa0/3)   │   (outras portas trunk/acesso)
                                    │
                                    ▼
                              [ Switch1 ]  (Fa0/3)  ←── Distribuição / Acesso Centro
                             /    │    \
                   (Fa0/1) /     │     \ (Fa0/2)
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

> 📌 **Link Router0 ↔ MLSW-3560** aparece **vermelho** (down) no Packet Tracer até configurar IPs em ambas as pontas e `no shutdown`.

### » VLANs, Sub-redes e Gateways (SVIs no MLSW-3560)

| VLAN | Nome | Sub-rede | Gateway (SVI no 3560) | Dispositivos |
|:---:|:---|:---|:---|:---|
| `10` | Usuarios | `192.168.10.0/24` | `192.168.10.1` | PC0 |
| `20` | Servidores | `192.168.20.0/24` | `192.168.20.1` | PC1, PC2 |
| `30` | Gestao_AAA | `192.168.30.0/24` | `192.168.30.1` | Server0 (AAA, DNS, 802.1x) |

> 📌 O **MLSW-3560** é o **gateway padrão** de todas as VLANs (SVIs ativas). O `Router0` só vê a rede `1.1.1.0/30` (ligação WAN).

### » Ligação WAN (Router0 ↔ MLSW-3560)

| Dispositivo | Interface | IP | Máscara | Descrição |
|---|---|---|---|---|
| `Router0` | Gig0/1 | `1.1.1.1` | `255.255.255.252` (/30) | Lado WAN |
| `MLSW-3560` | Gig0/1 | `1.1.1.2` | `255.255.255.252` (/30) | Lado LAN / Core |

> Rota padrão no MLSW-3560: `ip route 0.0.0.0 0.0.0.0 1.1.1.1`

### » Endereçamento dos Equipamentos (Estáticos)

| Equipamento | VLAN | IP | Máscara | Gateway |
|---|:---:|---|---|---|
| `Server0` | 30 | `192.168.30.10` | `/24` | `192.168.30.1` |
| `PC0` | 10 | `192.168.10.10` | `/24` | `192.168.10.1` |
| `PC1` | 20 | `192.168.20.10` | `/24` | `192.168.20.1` |
| `PC2` | 20 | `192.168.20.20` | `/24` | `192.168.20.1` |

> 📌 IPs **estáticos** nos PCs/Servidor para facilitar testes de port-security e 802.1x. Se usar DHCP, configure pools no Server0 ou no 3560.

### » Port-Security por Porta

| Switch | Porta | VLAN | PC | Modo Violação | MAC | Notas |
|---|---|---|---|---|---|---|
| `Switch0` | Fa0/3 | 10 | PC0 | `shutdown` | 1 `sticky` | Desativa a porta em violação |
| `Switch1` | Fa0/4 | 20 | PC1 | `protect` | 1 `manual` | Descarta tráfego inválido, sem log |
| `Switch2` | Fa0/1 | 20 | PC2 | `restrict` | 1 `sticky` | Descarta + log (syslog/SNMP) |

---

# 2. Passo a Passo no Cisco IOS

## » Tópico 1 — Configurar VLANs em Todos os Switches

> Como **não há VTP** indicado, crie as VLANs **manualmente em cada switch** (Switch0, Switch1, Switch2, MLSW-3560).

### 1.1 — Switch0, Switch1, Switch2 (2960) — VLANs 10, 20, 30

```bash
! Repetir em Switch0, Switch1 e Switch2
enable
configure terminal
vlan 10
 name Usuarios
vlan 20
 name Servidores
vlan 30
 name Gestao_AAA
exit
write memory
```

**Verificar:** `show vlan brief` — VLANs 10, 20, 30 ativas.

### 1.2 — MLSW-3560 (3560) — VLANs + SVIs (Gateways)

```bash
enable
configure terminal
vlan 10
 name Usuarios
vlan 20
 name Servidores
vlan 30
 name Gestao_AAA
exit

! SVIs (gateways das VLANs)
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit

interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit

interface vlan 30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
 exit

! Habilitar roteamento IP no multilayer switch
ip routing
exit
write memory
```

> ⚠️ **`ip routing`** é obrigatório no 3560 para que as SVIs roteiem entre VLANs.

**Verificar:**
```
show ip interface brief
show vlan brief
```
> SVIs Vlan10, Vlan20, Vlan30 devem estar `up/up`.

---

## » Tópico 2 — Configurar Trunks e Portas de Acesso

### 2.1 — MLSW-3560 ↔ Switch1 (Fa0/3) — Trunk

```bash
! No MLSW-3560
configure terminal
interface fastEthernet 0/3
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport nonegotiate
 no shutdown
 exit

! No Switch1
configure terminal
interface fastEthernet 0/3
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport nonegotiate
 no shutdown
 exit
write memory
```

### 2.2 — Switch0 ↔ Switch1 (Fa0/1) — Trunk

```bash
! Switch0
configure terminal
interface fastEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport nonegotiate
 no shutdown
 exit

! Switch1
configure terminal
interface fastEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport nonegotiate
 no shutdown
 exit
write memory
```

### 2.3 — Switch1 ↔ Switch2 (Fa0/2) — Trunk

```bash
! Switch1
configure terminal
interface fastEthernet 0/2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport nonegotiate
 no shutdown
 exit

! Switch2
configure terminal
interface fastEthernet 0/2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport nonegotiate
 no shutdown
 exit
write memory
```

### 2.4 — Portas de Acesso (PCs e Server0)

| Switch | Porta | Dispositivo | VLAN | Comando |
|---|---|---|---|---|
| Switch0 | Fa0/2 | Server0 | 30 | `switchport access vlan 30` |
| Switch0 | Fa0/3 | PC0 | 10 | `switchport access vlan 10` |
| Switch1 | Fa0/4 | PC1 | 20 | `switchport access vlan 20` |
| Switch2 | Fa0/1 | PC2 | 20 | `switchport access vlan 20` |

**Exemplo (Switch0):**
```bash
Switch0> enable
Switch0# configure terminal
interface fastEthernet 0/2
 description Server0_AAA_DNS
 switchport mode access
 switchport access vlan 30
 no shutdown
 exit
interface fastEthernet 0/3
 description PC0_VLAN10
 switchport mode access
 switchport access vlan 10
 no shutdown
 exit
write memory
```

**Repita para Switch1 (Fa0/4 → VLAN 20) e Switch2 (Fa0/1 → VLAN 20).**

**Verificar:** `show vlan brief` em cada switch — portas listadas nas VLANs corretas.

---

## » Tópico 3 — Configurar Switch Multilayer 3560 (Roteamento Inter-VLAN + SVIs)

> Já criado SVIs no Tópico 1.2. Agora: link WAN, rota padrão, verificação.

### 3.1 — Interface Gig0/1 (Link para Router0 /30)

```bash
MLSW-3560> enable
MLSW-3560# configure terminal
interface gigabitEthernet 0/1
 no switchport          ! Camada 3 (routed port)
 ip address 1.1.1.2 255.255.255.252
 no shutdown
 exit
```

> ⚠️ **`no switchport`** transforma a porta em **routed port** (L3). Não pertence a nenhuma VLAN.

### 3.2 — Rota Padrão para Internet/WAN (via Router0)

```bash
ip route 0.0.0.0 0.0.0.0 1.1.1.1
exit
write memory
```

### 3.3 — (Opcional) DHCP Relay se Server0 servir DHCP para VLANs 10/20

```bash
interface vlan 10
 ip helper-address 192.168.30.10
 exit
interface vlan 20
 ip helper-address 192.168.30.10
 exit
```

> Só necessário se PCs usarem DHCP e Server0 tiver pools para VLANs 10 e 20.

**Verificar:**
```
show ip route
show ip interface brief
ping 1.1.1.1          ! Deve responder (link /30 ativo)
ping 192.168.10.10    ! Teste inter-VLAN (PC0)
```

---

## » Tópico 4 — Configurar Router0 (Gateway WAN /30)

```bash
Router0> enable
Router0# configure terminal
hostname Router0
interface gigabitEthernet 0/1
 ip address 1.1.1.1 255.255.255.252
 no shutdown
 exit
! Rota para redes internas (192.168.10/20/30.0) via MLSW-3560
ip route 192.168.10.0 255.255.255.0 1.1.1.2
ip route 192.168.20.0 255.255.255.0 1.1.1.2
ip route 192.168.30.0 255.255.255.0 1.1.1.2
exit
write memory
```

**Verificar:**
```
show ip route
ping 1.1.1.2          ! MLSW-3560
ping 192.168.30.10    ! Server0 (via MLSW)
```

---

## » Tópico 5 — Port-Security (Por PC / Modo Específico)

> Configure **após** as portas de acesso estarem ativas e nas VLANs corretas.

### 5.1 — Switch0 Fa0/3 → PC0 (VLAN 10) — Modo `shutdown`, 1 MAC `sticky`

```bash
Switch0> enable
Switch0# configure terminal
interface fastEthernet 0/3
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
 switchport port-security mac-address sticky
 no shutdown
 exit
write memory
```

> **Comportamento:** Aprende o MAC do PC0 automaticamente (`sticky`). Se outro MAC aparecer → porta vai para **err-disable** (apaga LED). Recuperação: `shutdown` + `no shutdown`.

### 5.2 — Switch1 Fa0/4 → PC1 (VLAN 20) — Modo `protect`, 1 MAC `manual`

```bash
Switch1> enable
Switch1# configure terminal
interface fastEthernet 0/4
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation protect
 switchport port-security mac-address 00AA.BBCC.DDEE  ! MAC real do PC1
 no shutdown
 exit
write memory
```

> **Comportamento:** MAC **configurado manualmente** (não aprende). Tráfego de MAC diferente é **descartado silenciosamente** (sem log, sem shutdown). Use `show port-security address` para ver MAC configurado.

> 📌 Obtenha o MAC do PC1: no PC1, `Desktop > Command Prompt > ipconfig /all` → Physical Address.

### 5.3 — Switch2 Fa0/1 → PC2 (VLAN 20) — Modo `restrict`, 1 MAC `sticky`

```bash
Switch2> enable
Switch2# configure terminal
interface fastEthernet 0/1
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 no shutdown
 exit
write memory
```

> **Comportamento:** Aprende MAC do PC2 (`sticky`). Violação → **descarta pacotes + gera log/syslog** (contador de violações incrementa). Porta **não desliga**.

### 5.4 — Verificar Port-Security

```bash
show port-security
show port-security interface fa0/3   ! Switch0
show port-security interface fa0/4   ! Switch1
show port-security interface fa0/1   ! Switch2
show port-security address
```

**Esperado:**
- Switch0 Fa0/3: `Secure-Up`, `Sticky`, 1 MAC, `Shutdown`
- Switch1 Fa0/4: `Secure-Up`, `Static` (manual), 1 MAC, `Protect`
- Switch2 Fa0/1: `Secure-Up`, `Sticky`, 1 MAC, `Restrict`

---

## » Tópico 6 — Server0: AAA, 802.1x e DNS (cinel.local)

> Configure via **GUI do Packet Tracer** (clique no Server0).

### 6.1 — IP Estático no Server0 (VLAN 30)

`Desktop > IP Configuration`
| Campo | Valor |
|---|---|
| IP Address | `192.168.30.10` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.30.1` |
| DNS Server | `192.168.30.10` (próprio) |

### 6.2 — Serviço AAA / RADIUS

`Services > AAA > ON`

**Clients (Autenticadores — switches que encaminham 802.1x):**
| Name | IP Address | Key |
|---|---|---|
| Switch0 | `192.168.10.1` (SVI VLAN 10 do 3560) | `cinel` |
| Switch1 | `192.168.20.1` (SVI VLAN 20 do 3560) | `cinel` |
| Switch2 | `192.168.20.1` (SVI VLAN 20 do 3560) | `cinel` |

> ⚠️ O IP do **client RADIUS** deve ser o **IP de origem** que o switch usa para falar com o Server0 — tipicamente a **SVI da VLAN de gestão/roteamento** (no 3560, as SVIs). Como os switches 2960 não têm SVI roteável, o 3560 faz o relay. **Alternativa:** Configure AAA no **3560** (que tem SVIs) e os 2960 apenas passam EAPOL transparente. Ver Tópico 7.

**Users (Supplicants — credenciais dos PCs):**
| Username | Password |
|---|---|
| `user10` | `cinel` |
| `user20` | `cinel` |

### 6.3 — Serviço DNS

`Services > DNS > ON`

| Name | IP Address |
|---|---|
| `cinel.local` | `192.168.30.10` (A record para o próprio Server0) |
| `server.cinel.local` | `192.168.30.10` |
| `radius.cinel.local` | `192.168.30.10` |

### 6.4 — Testar DNS

Em qualquer PC com DNS configurado para `192.168.30.10`:
```
nslookup cinel.local
nslookup server.cinel.local
```
> Deve resolver para `192.168.30.10`.

---

## » Tópico 7 — Configurar 802.1x nos Switches de Acesso (Supplicants)

> **Arquitetura:** Os 2960 (Switch0, Switch1, Switch2) são **Authenticators**. O **3560** pode atuar como **RADIUS proxy** ou configurar AAA diretamente nos 2960 apontando para Server0 (192.168.30.10).  
> **No Packet Tracer**, o mais simples: configure AAA/802.1x **em cada 2960** apontando RADIUS para `192.168.30.10` (Server0). O 3560 apenas roteia.

### 7.1 — Switch0 (Authenticator para PC0 na Fa0/3)

```bash
Switch0> enable
Switch0# configure terminal
aaa new-model
radius-server host 192.168.30.10 key cinel
aaa authentication dot1x default group radius
dot1x system-auth-control

interface fastEthernet 0/3
 authentication port-control auto
 dot1x pae authenticator
 exit
exit
write memory
```

### 7.2 — Switch1 (Authenticator para PC1 na Fa0/4)

```bash
Switch1> enable
Switch1# configure terminal
aaa new-model
radius-server host 192.168.30.10 key cinel
aaa authentication dot1x default group radius
dot1x system-auth-control

interface fastEthernet 0/4
 authentication port-control auto
 dot1x pae authenticator
 exit
exit
write memory
```

### 7.3 — Switch2 (Authenticator para PC2 na Fa0/1)

```bash
Switch2> enable
Switch2# configure terminal
aaa new-model
radius-server host 192.168.30.10 key cinel
aaa authentication dot1x default group radius
dot1x system-auth-control

interface fastEthernet 0/1
 authentication port-control auto
 dot1x pae authenticator
 exit
exit
write memory
```

> 📌 **Importante:** O tráfego RADIUS (UDP 1812) passa pelas **VLANs 10/20/30** roteadas pelo 3560. Certifique-se de que as SVIs do 3560 permitem alcançar `192.168.30.10`.

### 7.4 — Configurar Supplicants nos PCs (GUI)

Em **cada PC** (PC0, PC1, PC2):
`Config > FastEthernet0 > 802.1X Security`
- Authentication: **MD5** (ou PEAP se configurado no Server)
- Username: `user10` (PC0) / `user20` (PC1, PC2)
- Password: `cinel`

### 7.5 — Verificar 802.1x

```bash
show dot1x
show dot1x interface fa0/3   ! Switch0
show dot1x interface fa0/4   ! Switch1
show dot1x interface fa0/1   ! Switch2
show aaa servers
```

> Status deve passar de `Unauthorized` → `Authorized` após autenticação bem-sucedida.

---

## » Tópico 8 — DHCP (Opcional — Server0 ou 3560)

### Opção A: DHCP no Server0 (GUI)

`Services > DHCP > ON`

| Pool | Default Gateway | Start IP | Mask |
|---|---|---|---|
| VLAN10 | 192.168.10.1 | 192.168.10.50 | 255.255.255.0 |
| VLAN20 | 192.168.20.1 | 192.168.20.50 | 255.255.255.0 |
| VLAN30 | 192.168.30.1 | 192.168.30.50 | 255.255.255.0 |

> Requer `ip helper-address 192.168.30.10` nas SVIs VLAN 10 e 20 do 3560 (Tópico 3.3).

### Opção B: DHCP no MLSW-3560 (CLI)

```bash
MLSW-3560> enable
MLSW-3560# configure terminal
ip dhcp pool VLAN10_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.30.10
 exit
ip dhcp pool VLAN20_POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.30.10
 exit
ip dhcp pool VLAN30_POOL
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 192.168.30.10
 exit
! Excluir IPs estáticos (gateways, server)
ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.20.1
ip dhcp excluded-address 192.168.30.1
ip dhcp excluded-address 192.168.30.10
exit
write memory
```

> Sem `ip helper-address` necessário — o 3560 serve DHCP localmente nas SVIs.

---

## » Tópico 9 — Verificações e Testes Finais

### 9.1 — Conectividade Básica

| Teste | Comando | Esperado |
|---|---|---|
| Link WAN | `ping 1.1.1.1` (do 3560) | ✅ |
| Gateway VLAN 10 | `ping 192.168.10.1` (do PC0) | ✅ |
| Gateway VLAN 20 | `ping 192.168.20.1` (do PC1/PC2) | ✅ |
| Gateway VLAN 30 | `ping 192.168.30.1` (do Server0) | ✅ |
| Inter-VLAN 10→30 | `ping 192.168.30.10` (do PC0) | ✅ |
| Inter-VLAN 20→30 | `ping 192.168.30.10` (do PC1) | ✅ |
| DNS | `nslookup cinel.local` (qualquer PC) | ✅ 192.168.30.10 |

### 9.2 — Port-Security

```bash
! Switch0
show port-security interface fa0/3
! Deve mostrar 1 MAC sticky, modo shutdown, status Secure-Up

! Switch1
show port-security interface fa0/4
! Deve mostrar 1 MAC static (manual), modo protect, status Secure-Up

! Switch2
show port-security interface fa0/1
! Deve mostrar 1 MAC sticky, modo restrict, status Secure-Up
```

**Teste de violação (opcional):**
- Ligue um 2º PC na Fa0/3 (Switch0) → porta deve ir para `err-disabled`.
- Ligue 2º PC na Fa0/4 (Switch1) → pacotes descartados, porta permanece `up`.
- Ligue 2º PC na Fa0/1 (Switch2) → pacotes descartados, logs gerados, porta `up`.

### 9.3 — 802.1x

```bash
show dot1x
show dot1x all
show aaa servers
```
> Todas as portas com PC autenticado devem mostrar `Status: Authorized`.

### 9.4 — Roteamento e Tabela de Rotas

```bash
! No MLSW-3560
show ip route
```
> Deve mostrar:
> - Connected: 192.168.10.0/24 (Vlan10), 192.168.20.0/24 (Vlan20), 192.168.30.0/24 (Vlan30), 1.1.1.0/30 (Gig0/1)
> - Static: `S* 0.0.0.0/0 [1/0] via 1.1.1.1`

```bash
! No Router0
show ip route
```
> Deve mostrar rotas estáticas para 192.168.10/20/30.0 via 1.1.1.2.

---

# 3. Checklist rápido

- [ ] **VLANs 10, 20, 30** criadas em **Switch0, Switch1, Switch2, MLSW-3560** (`show vlan brief`)
- [ ] **SVIs ativas** no MLSW-3560: Vlan10 (192.168.10.1), Vlan20 (192.168.20.1), Vlan30 (192.168.30.1) — `ip routing` ligado
- [ ] **Trunks** configurados e `allowed vlan 10,20,30`: MLSW↔Switch1 (Fa0/3), Switch0↔Switch1 (Fa0/1), Switch1↔Switch2 (Fa0/2)
- [ ] **Portas de acesso** nas VLANs corretas: Switch0 Fa0/2→V30, Fa0/3→V10; Switch1 Fa0/4→V20; Switch2 Fa0/1→V20
- [ ] **Link WAN /30**: Router0 Gig0/1 (1.1.1.1) ↔ MLSW Gig0/1 (1.1.1.2) — `no switchport`, `no shutdown`, link verde
- [ ] **Rota padrão** no MLSW: `ip route 0.0.0.0 0.0.0.0 1.1.1.1`
- [ ] **Rotas estáticas** no Router0 para 192.168.10/20/30.0 via 1.1.1.2
- [ ] **Port-Security**:
  - Switch0 Fa0/3: `shutdown` + `sticky` (PC0)
  - Switch1 Fa0/4: `protect` + `manual` (PC1)
  - Switch2 Fa0/1: `restrict` + `sticky` (PC2)
- [ ] **Server0**: IP 192.168.30.10/24, GW 192.168.30.1, DNS próprio
- [ ] **AAA/RADIUS** no Server0: clients (Switch0/1/2 via IPs SVIs do 3560), key `cinel`, users `user10`/`user20`
- [ ] **DNS** no Server0: `cinel.local` A record → 192.168.30.10
- [ ] **802.1x** nos 2960: `aaa new-model`, RADIUS → 192.168.30.10, `dot1x system-auth-control`, portas `authentication port-control auto`
- [ ] **Supplicants** nos PCs: 802.1x MD5, user10/user20, senha `cinel`
- [ ] **DHCP** (opcional): pools no Server0 com helper no 3560 **OU** pools direto no 3560
- [ ] **Testes**: ping inter-VLAN ✅, DNS ✅, 802.1x Authorized ✅, Port-Security comportamentos corretos ✅

---

> **Nota final:** Esta topologia usa o **3560 como core L3** (SVIs + routed port WAN). Os 2960 são puros L2 (trunk/access). O Server0 centraliza AAA, DNS e opcionalmente DHCP. O port-security é configurado **por porta** com modos diferentes para demonstrar `shutdown`, `protect` e `restrict`.
