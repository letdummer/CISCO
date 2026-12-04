# Guia Rápido — SWL3, VLSM, VTP, DHCP, Segurança L2 (DAI c/ ARP Inspection Trust), 802.1x, Hardening

**Versão para 2960 LAN Base (sem ARP ACL, sem binding estático DHCP)**

---

## Índice

1. [Topologia e Endereçamento](#topologia-e-endereçamento)
2. [1. Trunks + DTP Desativado (VLAN 40 nativa)](#1-trunks--dtp-desativado-vlan-40-nativa)
3. [2. VTP](#2-vtp)
4. [3. Portas de Acesso + Port-Security](#3-portas-de-acesso--port-security)
5. [4. SWL3 — SVIs + Roteamento + DHCP Relay](#4-swl3--svis--roteamento--dhcp-relay)
6. [5. Router0 — WAN + DHCP Server + Rotas](#5-router0--wan--dhcp-server--rotas)
7. [6. DHCP Snooping + DAI (ARP Inspection Trust no Server0)](#6-dhcp-snooping--dai-arp-inspection-trust-no-server0)
8. [7. Server0 — AAA/RADIUS + DNS](#7-server0--aaaradius--dns)
9. [8. 802.1x (Switch0/1/2)](#8-8021x-switch012)
10. [9. Hardening (após validar tudo)](#9-hardening-após-validar-tudo)
11. [10. Verificações Finais](#10-verificações-finais)
12. [Apêndice — ARP Inspection Trust (Referência)](#apêndice--arp-inspection-trust-referência)

---

## Topologia e Endereçamento

| Dispositivo | Modelo | Função |
|-------------|--------|--------|
| Router0 | 2901 | Gateway WAN 1.1.1.1/30, DHCP Server, SSH AAA Local |
| SWL3 | 3560-24PS | Core L3, VTP Server, SVIs, DHCP Relay |
| Switch0 | 2960-24TT | Acesso (PC0, Server0), VTP Client |
| Switch1 | 2960-24TT | Acesso (PC1), VTP Client |
| Switch2 | 2960-24TT | Acesso (PC2), VTP Client |
| Server0 | Server-PT | AAA/RADIUS, DNS (cinel.local), VLAN 30, IP 192.168.10.198/29 |
| PC0 | PC-PT | VLAN 10, DHCP, Port-Security shutdown/sticky |
| PC1 | PC-PT | VLAN 20, DHCP, Port-Security protect/manual |
| PC2 | PC-PT | VLAN 20, DHCP, Port-Security restrict/sticky |

### VLSM (192.168.10.0/24)

| VLAN | Nome | Sub-rede | Gateway (SWL3) | Hosts |
|------|------|----------|----------------|-------|
| 10 | Usuarios_V10 | 192.168.10.0/25 | 192.168.10.1 | 126 |
| 20 | Usuarios_V20 | 192.168.10.128/26 | 192.168.10.129 | 62 |
| 30 | Servidores_AAA | 192.168.10.192/29 | 192.168.10.193 | 6 |
| 40 | Native | — | — | — |

### Ligação WAN

| Equipamento | Interface | IP | Máscara |
|-------------|-----------|-----|---------|
| Router0 | Gig0/1 | 1.1.1.1 | /30 |
| SWL3 | Gig0/1 | 1.1.1.2 | /30 |

---

## 1. Trunks + DTP Desativado (VLAN 40 nativa)

**SWL3 (Fa0/3 → Switch1):**
```cisco
int fa0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40
 switchport nonegotiate
 no shut
```

**Switch0 (Fa0/1 → Switch1):**
```cisco
int fa0/1
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40
 switchport nonegotiate
 no shut
```

**Switch1 (Fa0/1, Fa0/2, Fa0/3):**
```cisco
int range fa0/1-3
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40
 switchport nonegotiate
 no shut
```

**Switch2 (Fa0/2 → Switch1):**
```cisco
int fa0/2
 switchport mode trunk
 switchport trunk native vlan 40
 switchport trunk allowed vlan 10,20,30,40
 switchport nonegotiate
 no shut
```

**Verificar (em todos os switches):**
```cisco
show interfaces trunk
show interfaces fa0/3 switchport   ! (SWL3) / fa0/1 (SW0) / fa0/1-3 (SW1) / fa0/2 (SW2)
```
* Esperado: Mode=on, Encapsulation=802.1q, Status=trunking, Native vlan=40, Negotiation of Trunking=Off, Vlans allowed=10,20,30,40

---

## 2. VTP

> **Recomendado no Packet Tracer:** `vtp version 2` em todos os switches

**SWL3 (Server):**
```cisco
vtp version 2
vtp mode server
vtp domain cinel.local
vtp password cinel
vlan 10; name Usuarios_V10
vlan 20; name Usuarios_V20
vlan 30; name Servidores_AAA
vlan 40; name Native
```

**Switch0/1/2 (Clients):**
```cisco
vtp version 2
vtp mode client
vtp domain cinel.local
vtp password cinel
```

**Verificar:** `show vtp status` → Server/Client, mesma revision, VLANs 10,20,30,40 ativas

---

## 3. Portas de Acesso + Port-Security

**Switch0 (Fa0/2=Server0 VLAN30, Fa0/3=PC0 VLAN10):**
```cisco
int fa0/2
 description Server0_AAA_DNS
 switchport mode access
 switchport access vlan 30
 switchport nonegotiate
 no shut

int fa0/3
 description PC0_VLAN10
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
 switchport port-security mac-address sticky
 no shut
```

**Switch1 (Fa0/4=PC1 VLAN20):**
```cisco
int fa0/4
 description PC1_VLAN20
 switchport mode access
 switchport access vlan 20
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation protect
 switchport port-security mac-address <MAC_PC1_MANUAL>
 no shut
```

**Switch2 (Fa0/1=PC2 VLAN20):**
```cisco
int fa0/1
 description PC2_VLAN20
 switchport mode access
 switchport access vlan 20
 switchport nonegotiate
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 no shut
```

**Verificar (em cada switch):**
```cisco

---

## 4. SWL3 — SVIs + Roteamento + DHCP Relay

```cisco
ip routing

int vlan 10
 ip address 192.168.10.1 255.255.255.128
 ip helper-address 1.1.1.1
 no shut

int vlan 20
 ip address 192.168.10.129 255.255.255.192
 ip helper-address 1.1.1.1
 no shut

int vlan 30
 ip address 192.168.10.193 255.255.255.248
 ip helper-address 1.1.1.1
 no shut

int gig0/1
 no switchport
 ip address 1.1.1.2 255.255.255.252
 no shut

ip route 0.0.0.0 0.0.0.0 1.1.1.1
```

**Verificar (no SWL3):**
```cisco
show ip interface brief
show ip interface vlan 10
show ip route
```
* Esperado: Vlan10/20/30 up/up com IPs corretos, Helper address=1.1.1.1, rotas conectadas (C) + default via 1.1.1.1

---

## 5. Router0 — WAN + DHCP Server + Rotas

```cisco
int gig0/1
 ip address 1.1.1.1 255.255.255.252
 no shut

ip route 192.168.10.0 255.255.255.128 1.1.1.2
ip route 192.168.10.128 255.255.255.192 1.1.1.2
ip route 192.168.10.192 255.255.255.248 1.1.1.2

ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.10.129
ip dhcp excluded-address 192.168.10.193 192.168.10.196
ip dhcp excluded-address 192.168.10.198

ip dhcp pool VLAN10
 network 192.168.10.0 255.255.255.128
 default-router 192.168.10.1
 dns-server 192.168.10.198
 domain-name cinel.local

ip dhcp pool VLAN20
 network 192.168.10.128 255.255.255.192
 default-router 192.168.10.129
 dns-server 192.168.10.198
 domain-name cinel.local

ip dhcp pool VLAN30
 network 192.168.10.192 255.255.255.248
 default-router 192.168.10.193
 dns-server 192.168.10.198
 domain-name cinel.local
```

**Verificar (no Router0):**
```cisco
show ip interface brief
show ip route
show ip dhcp pool
show ip dhcp binding
ping 1.1.1.2
ping 192.168.10.1
ping 192.168.10.129
ping 192.168.10.193
```
* Esperado: Gig0/1 up/up, 3 rotas estáticas via 1.1.1.2, 3 pools DHCP com ranges corretos, leases ativos, pings respondendo

---

## 6. DHCP Snooping + DAI (ARP Inspection Trust no Server0)

> **2960 LAN Base não suporta `arp access-list` nem `ip dhcp snooping binding`** → usar `ip arp inspection trust` na porta do Server0.

> ⚠️ **PRÉ-REQUISITO:** Configure IP estático no **Server0** *antes* de prosseguir (passo abaixo). O MAC só aparece na tabela após tráfego.

### Server0 — IP Estático (configure AGORA, antes do 6.1)
> Desktop > IP Configuration > **Static**
| Campo | Valor |
|-------|-------|
| IP Address | `192.168.10.198` |
| Subnet Mask | `255.255.255.248` |
| Default Gateway | `192.168.10.193` |
| DNS Server | `192.168.10.198` |

> Depois: Server0 → Command Prompt → `ping 192.168.10.193` (deve responder)

### 6.1 Switch0
```cisco
ip dhcp snooping
ip dhcp snooping vlan 10,20,30
no ip dhcp snooping information option

int fa0/1
 ip dhcp snooping trust
 ip arp inspection trust

int fa0/2
 ip arp inspection trust

ip arp inspection vlan 10,20,30
```

### 6.2 Switch1
```cisco
ip dhcp snooping
ip dhcp snooping vlan 10,20,30
no ip dhcp snooping information option

int range fa0/1-3
 ip dhcp snooping trust
 ip arp inspection trust

ip arp inspection vlan 10,20,30
```

### 6.3 Switch2
```cisco
ip dhcp snooping
ip dhcp snooping vlan 10,20,30
no ip dhcp snooping information option

int fa0/2
 ip dhcp snooping trust
 ip arp inspection trust

ip arp inspection vlan 10,20,30
```

**Verificar (em cada switch):**
```cisco
show ip dhcp snooping
show ip dhcp snooping binding
show ip arp inspection interfaces
show ip arp inspection statistics
! PCs: ipconfig /renew → ping gateway
```
* Esperado: DHCP Snooping ativo VLANs 10,20,30; apenas uplinks (Fa0/1 SW0, Fa0/1-3 SW1, Fa0/2 SW2) e porta Server0 (Fa0/2 SW0) como Trusted; PCs renovam DHCP e pingam gateway sem drops ARP

---

## 7. Server0 — AAA/RADIUS + DNS

> ✅ **IP Estático já configurado no passo 6** (pré-requisito para DAI trust)

**Configuração via GUI do Packet Tracer (Services tab):**

**DNS:** ON → A Record `cinel.local` → 192.168.10.198

**AAA/RADIUS:** ON
> No Packet Tracer, adicione **3 clientes RADIUS separados** em *Network Configuration*:
| Client (IP) | Secret | Type |
|-------------|--------|------|
| 192.168.10.194 | cinel | Radius |
| 192.168.10.195 | cinel | Radius |
| 192.168.10.196 | cinel | Radius |

**Users:** pc0/cinel, pc1/cinel, pc2/cinel
> ⚠️ **Usar minúsculas** nos usernames (pc0, pc1, pc2) — o RADIUS diferencia maiúsculas/minúsculas.

**Verificar (no Server0 e PCs):**
```cisco
! No Server0:
ipconfig
ping 192.168.10.193
ping 1.1.1.1

! No PC:
nslookup cinel.local
```
* Esperado: Server0 responde ao gateway e Router0, nslookup resolve cinel.local → 192.168.10.198

---

## 8. 802.1x (Switch0/1/2)

### Switch0 (PC0 em Fa0/3, SVI .194)
```cisco
int vlan 30
 ip address 192.168.10.194 255.255.255.248
 no shut
exit
ip default-gateway 192.168.10.193

aaa new-model
radius-server host 192.168.10.198 key cinel
aaa authentication dot1x default group radius
dot1x system-auth-control

int fa0/3
 dot1x port-control auto
 dot1x pae authenticator
exit
```

### Switch1 (PC1 em Fa0/4, SVI .195)
```cisco
int vlan 30
 ip address 192.168.10.195 255.255.255.248
 no shut
exit
ip default-gateway 192.168.10.193

aaa new-model
radius-server host 192.168.10.198 key cinel
aaa authentication dot1x default group radius
dot1x system-auth-control

int fa0/4
 dot1x port-control auto
 dot1x pae authenticator
exit
```

### Switch2 (PC2 em Fa0/1, SVI .196)
```cisco
int vlan 30
 ip address 192.168.10.196 255.255.255.248
 no shut
exit
ip default-gateway 192.168.10.193

aaa new-model
radius-server host 192.168.10.198 key cinel
aaa authentication dot1x default group radius
dot1x system-auth-control

int fa0/1
 dot1x port-control auto
 dot1x pae authenticator
exit
```

**PCs (supplicants):** Desktop > IP Config > DHCP + Config > FastEthernet0 > 802.1X Security > MD5
| PC | Username | Password |
|----|----------|----------|
| PC0 | pc0 | cinel |
| PC1 | pc1 | cinel |
| PC2 | pc2 | cinel |

> ⚠️ **Ordem crítica no Packet Tracer:**
> 1. Configure 802.1x nos switches (acima)
> 2. Configure supplicants nos PCs (aba Config > FastEthernet0 > 802.1X > MD5)
> 3. **Só então** faça `ipconfig /renew` nos PCs
> 
> Se inverter a ordem, a porta fica laranja (Unauthorized) e DHCP falha.

**Verificar (em cada switch):**
```cisco
! Switch0:
ping 192.168.10.198
show dot1x interface fa0/3
show dot1x all

! Switch1:
ping 192.168.10.198
show dot1x interface fa0/4
show dot1x all

! Switch2:
ping 192.168.10.198
show dot1x interface fa0/1
show dot1x all
```
* Esperado: Switch pinga RADIUS, Port Status=Authorized, PAE=Authenticator, PC renova DHCP após 802.1x

---

## 9. Hardening (após validar tudo)

**SWL3:**
```cisco
enable secret cinel
service password-encryption
line console 0
 password cisco
 login
 logging synchronous
 exec-timeout 5 0
write memory
```

**Router0:**
```cisco
enable secret cinel
service password-encryption
line console 0
 password cisco
 login
 logging synchronous
 exec-timeout 5 0

ip domain-name cinel.local
username admin privilege 15 secret cinel
aaa new-model
aaa authentication login SSH_LOCAL local
aaa authorization exec default local
crypto key generate rsa
! Quando solicitado: "How many bits in the modulus [512]: 2048"
ip ssh version 2
line vty 0 4
 login authentication SSH_LOCAL
 transport input ssh
 exec-timeout 5 0
 logging synchronous
write memory
```

**Switch0/1/2:** `write memory`

**Verificar (em cada dispositivo):**
```cisco
! SWL3:
show running-config | include enable|password
! Teste: exit → login console (cisco) → enable (cinel)

! Router0:
show ip ssh
show ssh
show running-config | section line vty
! Teste: ssh -l admin 1.1.1.1 (senha cinel) → modo privilegiado

! Switch0/1/2:
show startup-config
```
* Esperado: Senhas criptografadas, SSH v2 ativo, login AAA local funcionando, configs salvas

---

## 10. Verificações Finais

| Comando | Esperado |
|---------|----------|
| `show vtp status` | SWL3=Server, SW0/1/2=Client, rev igual |
| `show interfaces trunk` | Native=40, DTP=Off |
| `show ip dhcp binding` (R0) | Leases VLAN10 /25, VLAN20 /26, VLAN30 /29 |
| `show ip dhcp snooping binding` | Entradas dinâmicas para PCs; sem entrada static (uso trust) |
| `show ip arp inspection statistics` | Forwarded > 0, Dropped = 0 |
| `show port-security` | SW0 Fa0/3=shutdown, SW1 Fa0/4=protect, SW2 Fa0/1=restrict |
| `show dot1x all` | Auth State=AUTHORIZED |
| `nslookup cinel.local` | 192.168.10.198 |
| `ssh -l admin 1.1.1.1` | Acesso privilegiado (senha cinel) |

---

## Apêndice — ARP Inspection Trust (Referência)

```cisco
! 0. PRÉ-REQUISITO: IP estático no Server0 (Desktop > IP Config > Static)
!     IP 192.168.10.198/29, GW 192.168.10.193, DNS 192.168.10.198
!     Server0 → ping 192.168.10.193

! 1. DHCP Snooping + DAI trust nas portas de uplink e Server0
ip dhcp snooping
ip dhcp snooping vlan 10,20,30
no ip dhcp snooping information option

! Uplinks (trust ambos):
int <uplink-port>
 ip dhcp snooping trust
 ip arp inspection trust

! Porta Server0 (apenas ARP trust):
int fa0/2
 ip arp inspection trust

! Ativar DAI:
ip arp inspection vlan 10,20,30

! 2. Verificar
show ip arp inspection interfaces
show ip arp inspection statistics
```
* Esperado: Uplinks e Fa0/2 (Server0) = Trusted; portas PCs = Untrusted; Forwarded > 0, Dropped = 0
