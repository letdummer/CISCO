# Guia de Configuração — VLANs, Trunk, VLAN Native 40, ROAS e SSH/TELNET (Cisco Packet Tracer)

## Índice

1. [Topologia e Endereçamento](#1-topologia-e-endereçamento)
2. [Passo a Passo no Cisco IOS](#2-passo-a-passo-no-cisco-ios)
   - [Tópico 1 — Configurar Trunks (Passo a Passo)](#-tópico-1--configurar-trunks-passo-a-passo)
   - [Tópico 2 — Configurar VTP (Distribuição Automática de VLANs)](#-tópico-2--configurar-vtp-distribuição-automática-de-vlans)
   - [Tópico 3 — Portas de Acesso (PCs, Server-DHCP, PC-Gestao)](#-tópico-3--portas-de-acesso-pcs-server-dhcp-pc-gestao)
   - [Tópico 4 — Router-on-a-Stick e DHCP-Relay](#-tópico-4--router-on-a-stick-e-dhcp-relay)
   - [Tópico 5 — Configuração do Server DHCP e Pools](#-tópico-5--configuração-do-server-dhcp-e-pools)
   - [Tópico 6 — VLAN 40 (Gestão) e SSH](#-tópico-6--vlan-40-gestão-e-ssh)
   - [Tópico 7 — Fechar Portas Não Utilizadas](#-tópico-7--fechar-portas-não-utilizadas)
   - [Testar SSH](#-testar-o-acesso-ssh)
3. [Checklist rápido](#3-checklist-rápido)

---

# 1. Topologia e Endereçamento

### » Dispositivos

| Dispositivo | Função |
|---|---|
| `Switch0` | Switch central (distribuição) — liga Switch1, Switch2, Router0, Server-DHCP e PC-Gestao |
| `Switch1` | Switch de acesso — liga PC0, PC1, PC2 |
| `Switch2` | Switch de acesso — liga PC3, PC4, PC5 |
| `Router0` | Router-on-a-Stick — faz o routing inter-VLAN |
| `Server-DHCP` | Servidor DHCP na **VLAN 10** (`192.168.10.254`) para todas as sub-redes |
| `PC-Gestao` | PC de gestão na **VLAN 40** (rede de gestão = VLAN nativa) |
| `PC0`–`PC5` | Terminais dos utilizadores (todos por DHCP) |

### » Diagrama

```
                      [ Router0 ]
                        (Gi0/0)        
                          |       -(trunk / ROAS)        
                          |    
                       (Fa0/1) 
                     [ Switch0 ]         -(central)
            (Fa0/2)          (Fa0/3)            (Fa0/24)              (Fa0/10) 
               /               |                  \                    \
              /[trunk]         |[trunk]            \[acesso]            \[acesso]
             /                 |                    \                    \
        (Fa0/24)             (Fa0/24)               (Fa0)                (Fa0)
      [ Switch1 ]           [ Switch2 ]           [ Server-DHCP ]     [ PC-Gestao ] 
   Fa0/1: PC0 (V10)       Fa0/1: PC3 (V10)
   Fa0/2: PC1 (V20)       Fa0/2: PC4 (V20)
   Fa0/3: PC2 (V30)       Fa0/3: PC5 (V30)
```

> 📌 Todos os links trunk (Router0↔Switch0, Switch0↔Switch1, Switch0↔Switch2) usam a **VLAN 40 como VLAN nativa** (tráfego sem tag 802.1Q).

### » VLANs, sub-redes e gateway

| VLAN | Nome | Sub-rede | Máscara | Gateway (`Router0`) |
|:---:|:---|:---|:---|:---|
| `10` | Estudantes | `192.168.10.0` | `/24` | `192.168.10.1` |
| `20` | Professores | `192.168.20.0` | `/24` | `192.168.20.1` |
| `30` | Direcao | `192.168.30.0` | `/24` | `192.168.30.1` |
| `40` | Native / Gestão | `192.168.40.0` | `/24` | `192.168.40.1` *(sub-interface nativa)* |

> 📌 **Nota (VLAN 40):** a VLAN 40 é a **VLAN nativa** dos trunks **e** a **VLAN de gestão** (SVIs dos switches + PC-Gestao). Não tem PCs de utilizador nem pool DHCP. No `Router0` a sub-interface `Gi0/0.40` é criada com `encapsulation dot1Q 40 native`. A VLAN 1 deixa de ser usada como nativa (boa prática de segurança).

### » Endereços IP dos equipamentos

| Equipamento | VLAN | Método | Endereço IP | Máscara | Gateway |
|---|:---:|---|---|:---|---|
| `PC0` | 10 | `DHCP` | `192.168.10.x` | `/24` | `192.168.10.1` |
| `PC5` | 10 | `DHCP` | `192.168.10.x` | `/24` | `192.168.10.1` |
| `PC1` | 20 | `DHCP` | `192.168.20.x` | `/24` | `192.168.20.1` |
| `PC4` | 20 | `DHCP` | `192.168.20.x` | `/24` | `192.168.20.1` |
| `PC2` | 30 | `DHCP` | `192.168.30.x` | `/24` | `192.168.30.1` |
| `PC3` | 30 | `DHCP` | `192.168.30.x` | `/24` | `192.168.30.1` |
| `Server-DHCP` | `10` | `Estático` | `192.168.10.254` | `/24` | `192.168.10.1` |
| `PC-Gestao` | `40` | `Estático` | `192.168.40.10` | `/24` | `192.168.40.1` |
| SVI `Switch0` | `40` | `Estático` | `192.168.40.2` | `/24` | `192.168.40.1` |
| SVI `Switch1` | `40` | `Estático` | `192.168.40.3` | `/24` | `192.168.40.1` |
| SVI `Switch2` | `40` | `Estático` | `192.168.40.4` | `/24` | `192.168.40.1` |

---

# 2. Passo a Passo no Cisco IOS

## » Tópico 1 — Configurar Trunks (Passo a Passo)

> **Por que primeiro o Trunk?**  
> O VTP **só propaga VLANs através de links trunk ativos**. Se configurares o VTP antes dos trunks, as VLANs não serão distribuídas aos clientes. A ordem correta é:
> 1. Configurar interfaces trunk em **todos** os switches
> 2. Configurar VTP Server no Switch0
> 3. Criar VLANs no Switch0 (só aqui)
> 4. Configurar VTP Clients no Switch1 e Switch2

---

### 1.1 — Switch0 (Central) — Trunks para Router0, Switch1 e Switch2

Portas: **Fa0/1** (Router0), **Fa0/2** (Switch1), **Fa0/3** (Switch2)

```bash
Switch0> enable
Switch0# configure terminal
Switch0(config)# interface range fastEthernet 0/1-3
Switch0(config-if-range)# switchport mode trunk
Switch0(config-if-range)# switchport trunk allowed vlan 10,20,30,40
Switch0(config-if-range)# switchport trunk native vlan 40
Switch0(config-if-range)# switchport nonegotiate
Switch0(config-if-range)# no shutdown
Switch0(config-if-range)# exit
Switch0# write memory
```

**Explicação de cada comando:**
| Comando | Função |
|---------|--------|
| `switchport mode trunk` | Define a porta como trunk (802.1Q) — transporta múltiplas VLANs |
| `switchport trunk allowed vlan 10,20,30,40` | Limita quais VLANs passam por este trunk (segurança) |
| `switchport trunk native vlan 40` | Define a VLAN 40 como nativa (tráfego sem tag 802.1Q) |
| `switchport nonegotiate` | Desativa DTP — evita negociação automática de trunk (segurança) |
| `no shutdown` | Ativa a interface |

> ⚠️ **Importante:** A VLAN 40 **já deve existir** no switch antes de ser definida como nativa. Como as VLANs ainda não foram criadas (virão no Tópico 2 via VTP), o comando `switchport trunk native vlan 40` dará um aviso, mas será aceito. Após criar a VLAN 40 no Switch0 (via VTP Server), o aviso desaparece.

---

### 1.2 — Switch1 (Acesso) — Trunk para Switch0

Porta: **Fa0/24** (liga ao Switch0)

```bash
Switch1> enable
Switch1# configure terminal
Switch1(config)# interface fastEthernet 0/24
Switch1(config-if)# switchport mode trunk
Switch1(config-if)# switchport trunk allowed vlan 10,20,30,40
Switch1(config-if)# switchport trunk native vlan 40
Switch1(config-if)# switchport nonegotiate
Switch1(config-if)# no shutdown
Switch1(config-if)# exit
Switch1# write memory
```

---

### 1.3 — Switch2 (Acesso) — Trunk para Switch0

Porta: **Fa0/24** (liga ao Switch0)

```bash
Switch2> enable
Switch2# configure terminal
Switch2(config)# interface fastEthernet 0/24
Switch2(config-if)# switchport mode trunk
Switch2(config-if)# switchport trunk allowed vlan 10,20,30,40
Switch2(config-if)# switchport trunk native vlan 40
Switch2(config-if)# switchport nonegotiate
Switch2(config-if)# no shutdown
Switch2(config-if)# exit
Switch2# write memory
```

---

### 1.4 — Verificar Trunks

Em **cada switch**, execute:

```bash
show interfaces trunk
```

**Resultado esperado:**

| Switch | Porta | Mode | Encapsulation | Status | Native vlan | VLANs allowed and active |
|--------|-------|------|---------------|--------|-------------|--------------------------|
| Switch0 | Fa0/1 | on | 802.1q | trunking | 40 | 10,20,30,40 |
| Switch0 | Fa0/2 | on | 802.1q | trunking | 40 | 10,20,30,40 |
| Switch0 | Fa0/3 | on | 802.1q | trunking | 40 | 10,20,30,40 |
| Switch1 | Fa0/24 | on | 802.1q | trunking | 40 | 10,20,30,40 |
| Switch2 | Fa0/24 | on | 802.1q | trunking | 40 | 10,20,30,40 |

> ✅ **Native vlan = 40** em todas as portas trunk — sem *native VLAN mismatch*.

---

## » Tópico 2 — Configurar VTP (Distribuição Automática de VLANs)

> Com os trunks ativos, o VTP pode propagar as VLANs do Server para os Clients.

---

### 2.1 — VTP Server (Switch0 — Central)

```bash
Switch0> enable
Switch0# configure terminal
Switch0(config)# vtp mode server
Switch0(config)# vtp domain cinel-domain
Switch0(config)# vtp password cinel
Switch0(config)# exit
Switch0# write memory
```

**O que cada comando faz:**
| Comando | Função |
|---------|--------|
| `vtp mode server` | Define o switch como servidor VTP — pode criar/editar/apagar VLANs |
| `vtp domain cinel-domain` | Nome do domínio VTP — **deve ser idêntico** em todos os switches |
| `vtp password cinel` | Senha do domínio — **deve ser idêntica** em todos os switches (criptografada no MD5) |

---

### 2.2 — Criar VLANs Apenas no Switch0 (VTP Server)

> As VLANs criadas aqui serão **automaticamente propagadas** ao Switch1 e Switch2 via VTP.

```bash
Switch0> enable
Switch0# configure terminal
Switch0(config)# vlan 10
Switch0(config-vlan)# name Estudantes
Switch0(config-vlan)# exit
Switch0(config)# vlan 20
Switch0(config-vlan)# name Professores
Switch0(config-vlan)# exit
Switch0(config)# vlan 30
Switch0(config-vlan)# name Direcao
Switch0(config-vlan)# exit
Switch0(config)# vlan 40
Switch0(config-vlan)# name Native
Switch0(config-vlan)# exit
Switch0(config)# vlan 99
Switch0(config-vlan)# name Portas_Inativas
Switch0(config-vlan)# exit
Switch0(config)# exit
Switch0# write memory
```

> ✅ **Vantagem do VTP:** Crias as VLANs **uma única vez** no Server; os Clients recebem-nas automaticamente.

---

### 2.3 — VTP Clients (Switch1 e Switch2)

> Executa **idêntico** em ambos os switches de acesso.

```bash
Switch1> enable
Switch1# configure terminal
Switch1(config)# vtp domain cinel-domain
Switch1(config)# vtp mode client
Switch1(config)# vtp password cinel
Switch1(config)# exit
Switch1# write memory
```

| Comando | Função |
|---------|--------|
| `vtp mode client` | Define o switch como cliente — **não pode** criar/editar/apagar VLANs localmente; recebe do Server |

---

### 2.4 — Verificar VTP e VLANs Propagadas

Em **cada switch** (Server e Clients):

```bash
show vtp status
show vlan brief
```

**Pontos-chave no `show vtp status`:**
- `VTP Version` : 2 (ou 3)
- `Configuration Revision` : deve **aumentar** a cada mudança no Server
- `Mode` : Server (Switch0) / Client (Switch1, Switch2)
- `Domain Name` : `cinel-domain` (igual em todos)
- `VTP Password` : `cinel` (igual em todos)

**No `show vlan brief` (Switch1 e Switch2):**
As VLANs 10, 20, 30, 40 e 99 devem aparecer **sem as teres criado manualmente** — vieram via VTP.

---

## » Tópico 3 — Portas de Acesso (PCs, Server-DHCP, PC-Gestao)

> As VLANs já existem (criadas via VTP no Tópico 2). Agora associamos cada porta à sua VLAN.

---

### 3.1 — Switch0 (Central) — PC-Gestao e Server-DHCP

| Porta | Dispositivo | VLAN |
|-------|-------------|------|
| Fa0/10 | PC-Gestao | 40 (Gestão / Nativa) |
| Fa0/24 | Server-DHCP | 10 (Estudantes) |

```bash
Switch0> enable
Switch0# configure terminal

! PC-Gestao (VLAN 40)
Switch0(config)# interface fastEthernet 0/10
Switch0(config-if)# description PC-Gestao
Switch0(config-if)# switchport mode access
Switch0(config-if)# switchport access vlan 40
Switch0(config-if)# no shutdown
Switch0(config-if)# exit

! Server-DHCP (VLAN 10)
Switch0(config)# interface fastEthernet 0/24
Switch0(config-if)# description Server-DHCP
Switch0(config-if)# switchport mode access
Switch0(config-if)# switchport access vlan 10
Switch0(config-if)# no shutdown
Switch0(config-if)# exit

Switch0(config)# exit
Switch0# write memory
```

---

### 3.2 — Switch1 (Acesso) — PCs dos Utilizadores

| Porta | PC | VLAN |
|-------|----|------|
| Fa0/1 | PC0 | 10 (Estudantes) |
| Fa0/2 | PC1 | 20 (Professores) |
| Fa0/3 | PC2 | 30 (Direcao) |

> O trunk Fa0/24 já foi configurado no Tópico 1.

```bash
Switch1> enable
Switch1# configure terminal

Switch1(config)# interface fastEthernet 0/1
Switch1(config-if)# description PC0
Switch1(config-if)# switchport mode access
Switch1(config-if)# switchport access vlan 10
Switch1(config-if)# no shutdown
Switch1(config-if)# exit

Switch1(config)# interface fastEthernet 0/2
Switch1(config-if)# description PC1
Switch1(config-if)# switchport mode access
Switch1(config-if)# switchport access vlan 20
Switch1(config-if)# no shutdown
Switch1(config-if)# exit

Switch1(config)# interface fastEthernet 0/3
Switch1(config-if)# description PC2
Switch1(config-if)# switchport mode access
Switch1(config-if)# switchport access vlan 30
Switch1(config-if)# no shutdown
Switch1(config-if)# exit

Switch1(config)# exit
Switch1# write memory
```

---

### 3.3 — Switch2 (Acesso) — PCs dos Utilizadores

| Porta | PC | VLAN |
|-------|----|------|
| Fa0/1 | PC3 | 10 (Estudantes) |
| Fa0/2 | PC4 | 20 (Professores) |
| Fa0/3 | PC5 | 30 (Direcao) |

> O trunk Fa0/24 já foi configurado no Tópico 1.

```bash
Switch2> enable
Switch2# configure terminal

Switch2(config)# interface fastEthernet 0/1
Switch2(config-if)# description PC3
Switch2(config-if)# switchport mode access
Switch2(config-if)# switchport access vlan 10
Switch2(config-if)# no shutdown
Switch2(config-if)# exit

Switch2(config)# interface fastEthernet 0/2
Switch2(config-if)# description PC4
Switch2(config-if)# switchport mode access
Switch2(config-if)# switchport access vlan 20
Switch2(config-if)# no shutdown
Switch2(config-if)# exit

Switch2(config)# interface fastEthernet 0/3
Switch2(config-if)# description PC5
Switch2(config-if)# switchport mode access
Switch2(config-if)# switchport access vlan 30
Switch2(config-if)# no shutdown
Switch2(config-if)# exit

Switch2(config)# exit
Switch2# write memory
```

---

### 3.4 — Verificar Portas de Acesso

Em **cada switch**:

```bash
show vlan brief
```

**Resultado esperado (exemplo Switch1):**

| VLAN | Name | Status | Ports |
|------|------|--------|-------|
| 10 | Estudantes | active | Fa0/1 |
| 20 | Professores | active | Fa0/2 |
| 30 | Direcao | active | Fa0/3 |
| 40 | Native | active | Fa0/24 |
| 99 | Portas_Inativas | active | (portas fechadas) |

---

## » Tópico 3 — Router-on-a-Stick e DHCP-Relay

> Mecanismo do DHCP Relay: Como o Server-DHCP se encontra fisicamente na VLAN 10, os pedidos de DHCP (broadcasts) emitidos pelas VLANs 20 e 30 são descartados pelo router por omissão. O comando ip helper-address 192.168.10.254 converte esses broadcasts em mensagens unicast direcionadas diretamente ao IP do servidor.

```bash
Router0> enable
Router0# configure terminal

Router0(config)# interface gigabitEthernet 0/0
Router0(config-if)# no shutdown
Router0(config-if)# exit
```

**VLAN 10 (Estudantes)**
```bash
Router0(config)# interface gigabitEthernet 0/0.10
Router0(config-subif)# encapsulation dot1Q 10

Router0(config-subif)# ip address 192.168.10.1 255.255.255.0

Router0(config-subif)# exit
```

**VLAN 20 (Professores) — com DHCP Relay**
```bash
Router0(config)# interface gigabitEthernet 0/0.20
Router0(config-subif)# encapsulation dot1Q 20

Router0(config-subif)# ip address 192.168.20.1 255.255.255.0

Router0(config-subif)# ip helper-address 192.168.10.254
Router0(config-subif)# exit
```

**VLAN 30 — com DHCP Relay**
```bash
Router0(config)# interface gigabitEthernet 0/0.30
Router0(config-subif)# encapsulation dot1Q 30

Router0(config-subif)# ip address 192.168.30.1 255.255.255.0

Router0(config-subif)# ip helper-address 192.168.10.254
Router0(config-subif)# exit
```

**VLAN 40 (Native / Gestão) — sem DHCP Relay**
```bash
Router0(config)# interface gigabitEthernet 0/0.40
Router0(config-subif)# encapsulation dot1Q 40 native

Router0(config-subif)# ip address 192.168.40.1 255.255.255.0

Router0(config-subif)# exit
Router0(config)# exit
Router0# write memory
```


> 📌 A palavra-chave `native` na sub-interface indica ao router que o tráfego da VLAN 40 circula **sem tag**, em coerência com `switchport trunk native vlan 40` nos switches. Não é necessário `ip helper-address`, pois não há PCs de utilizador nesta VLAN.

---

## » Tópico 4 — Configuração do Server-DHCP e Pools

**Configuração Manual do Server-DHCP | IP Estático**

`Clicar no Server -> Desktop -> Ip Configuration`

| Ip Address | Subnet Mask | Default Gateway |
|:---:|:---:|:---:|
| 192.168.10.254 | 255.255.255.0 | 192.168.10.1 |


`Services -> DHCP` : **ON**

| Pool | Default Gateway | Start IP Address | Subnet Mask |
|:-------:|:------------:|:-------------:|:---:|
| VLAN 10 | 192.168.10.1 | 192.168.10.50 | 255.255.255.0 |
| VLAN 20 | 192.168.20.1 | 192.168.20.50 | 255.255.255.0 |
| VLAN 30 | 192.168.30.1 | 192.168.30.50 | 255.255.255.0 |

> A VLAN 40 **não tem pool** — não existe nela nenhum PC de utilizador.

**ATRIBUIR IP AOS PCS**

Em cada PC, [ 0 - 5 ]
`Desktop -> IP Configuration`
ativar `DHCP`



---

## » Tópico 5 — VLAN 40 (Gestão) e SSH

> Se não utilizou VTP, configure a VLAN 40 em cada switch:
```bash
Switch0(config)# vlan 40
Switch0(config-vlan)# name Native
Switch0(config-vlan)# exit
```

**1. Endereçamento das interfaces virtuais (SVI) nos Switches:**

```
Switch0(config)# interface vlan 40
Switch0(config-if)# ip address 192.168.40.2 255.255.255.0
Switch0(config-if)# no shutdown
Switch0(config-if)# exit
Switch0(config)# ip default-gateway 192.168.40.1
Switch0# write memory
```

> Repetir em `Switch0`, `Switch1` e `Switch2`, mudando apenas o IP (`.2`, `.3`, `.4`).
> Criar a VLAN 40 em cada switch, se necessário.

<details>
   
```
Switch1(config)# interface vlan 40
Switch1(config-if)# ip address 192.168.40.3 255.255.255.0
Switch1(config-if)# no shutdown
Switch1(config-if)# exit
Switch1(config)# ip default-gateway 192.168.40.1
Switch1# write memory
```

```
Switch2(config)# interface vlan 40
Switch2(config-if)# ip address 192.168.40.4 255.255.255.0
Switch2(config-if)# no shutdown
Switch2(config-if)# exit
Switch2(config)# ip default-gateway 192.168.40.1
Switch2# write memory
```
</details>

### SSH / TELNET (configurar no SW0, SW1, SW2 e Router0):

```bash
enable
configure terminal

! 1. Domínio e Chave RSA para SSH:

ip domain-name cinel.local
crypto key generate rsa
2048
ip ssh version 2

! 2. Autenticação Local e Modo Privilegiado:

enable secret cinel
username admin privilege 15 secret cinel

! 3. Hardening Geral:

service password-encryption
banner motd # Acesso restrito! #

! 4. Proteção da Porta de Consola:

line console 0
 password cisco
 login
 exec-timeout 5 0
 logging synchronous
 exit

! 5. ACL: permitir apenas a rede de gestão (VLAN 40)
access-list 10 permit 192.168.40.0 0.0.0.255

! 6. Proteção das Linhas de Rede (SSH / Telnet):

line vty 0 4
 login local
 transport input ssh telnet
 access-class 10 in
 exec-timeout 5 0
 logging synchronous
 exit

write memory
```

<details>


**Para testar:**

`telnet 10.99.99.1`

`ssh -l admin 10.99.99.1`



**! Visualizar configurações ativas e resumo de interfaces**
```
Router# show running-config
Router# show ip interface brief

! Guardar alterações da RAM para a NVRAM
Router# copy running-config startup-config

! Atalho equivalente
Router# write memory
```
</details>


---

## » Tópico 6 — PC-Gestao na Fa0/10 (VLAN 40) e Server-DHCP na Fa0/24 (VLAN 10)

# SW-0

**Porta do PC-Gestao (VLAN 40 — Gestão)**
```bash
Switch0(config)# interface fastEthernet 0/10
Switch0(config-if)# switchport mode access
Switch0(config-if)# switchport access vlan 40
Switch0(config-if)# no shutdown
Switch0(config-if)# exit
```


**Porta do Server-DHCP (VLAN 10)**
```
Switch0(config)# interface fastEthernet 0/24
Switch0(config-if)# switchport mode access
Switch0(config-if)# switchport access vlan 10
Switch0(config-if)# no shutdown
Switch0(config-if)# exit
Switch0# exit
Switch0# write memory
```

---

## » Tópico 7 — FECHAR PORTAS

**SWITCH 0 (Switch Central):**
- Portas em uso: `Fa0/1`, `Fa0/2`, `Fa0/3` (trunks). `Fa0/10` (Pc-Gestao) e `Fa0/24` (server-DHCP)
- Portas para fechar: `Fa0/4-9`, `Fa0/11-23`, `Gi0/1-2`.

**(se não foi criada com vtp, criar VLAN 99 para Portas Inativas)**
```
Switch0(config)# vlan 99
Switch0(config-vlan)# name Portas_Inativas
Switch0(config-vlan)# exit
```

**1. No Switch Central (Switch0)**

``` 
Switch0(config)# interface range fastEthernet 0/4-9, fastEthernet 0/11-23, gigabitEthernet 0/1-2
Switch0(config-if-range)# switchport mode access
Switch0(config-if-range)# switchport access vlan 99
Switch0(config-if-range)# shutdown
Switch0(config-if-range)# exit
Switch0# write memory
```



**2. Nos Switches de Acesso (Switch1 e Switch2):**
- Portas em uso: `Fa0/1`, `Fa0/2`, `Fa0/3` (PCs) e `Fa0/24` (trunk).
- Portas para fechar: `Fa0/4-23`, `Gi0/1-2`.

**(se não foi criada com vtp, criar VLAN 99 para Portas Inativas)**
```
Switch1(config)# vlan 99
Switch1(config-vlan)# name Portas_Inativas
Switch1(config-vlan)# exit
```

```
Switch1(config)# interface range fastEthernet 0/4-23, gigabitEthernet 0/1-2
Switch1(config-if-range)# switchport mode access
Switch1(config-if-range)# switchport access vlan 99
Switch1(config-if-range)# shutdown
Switch1(config-if-range)# exit
Switch1# write memory
```

`Repetir exatamente estes mesmos comandos no Switch2`


**Como verificar a VLAN nativa e as sub-interfaces?**

```
Switch0# show interfaces trunk
Router0# show ip interface brief
Router0# show running-config | section Gi0/0.40
```

**Como verificar se as portas ficaram fechadas?**
Usa o comando em modo privilegiado para ver o estado das interfaces:

``` 
show ip interface brief
```





### — Testar o acesso SSH

**Teste 1 — a partir do `PC-Gestao` (VLAN 40):**
```bash
ssh -l admin 192.168.40.2
```
`password: cinel`

> ✅ **Sucesso** — mesma VLAN 40 (propagada pelos trunks) que as SVIs de gestão.

**Teste 2 — a partir de um PC de outra VLAN (ex.: `PC0`, VLAN10):**
```bash
ssh -l admin 192.168.40.2
```
> ❌ **Bloqueado** — ACL `access-class 10 in` permite apenas 192.168.40.0/24.



---

# 3. Checklist rápido

[ ] VLANs: VLANs 10, 20, 30, 40 e 99 criadas em todos os switches.

[ ] Trunks: Links Fa0/1-3 no Switch0 e Fa0/24 nos switches de acesso configurados em modo trunk.

[ ] VLAN Nativa: `switchport trunk native vlan 40` aplicado em todos os trunks (Fa0/1-3 no Switch0, Fa0/24 no Switch1 e Switch2) e confirmado com `show interfaces trunk`.

[ ] Acesso: Portas dos utilizadores associadas às respetivas VLANs (PC0/PC3→V10, PC1/PC4→V20, PC2/PC5→V30).

[ ] Router-on-a-Stick: Sub-interfaces Gi0/0.10, Gi0/0.20, Gi0/0.30 e Gi0/0.40 (`encapsulation dot1Q 40 native`) ativas no Router0.

[ ] DHCP Relay: Comando `ip helper-address 192.168.10.254` aplicado em Gi0/0.20 e Gi0/0.30.

[ ] Server-DHCP: IP fixo `192.168.10.254/24` definido e os 3 pools ativos (VLAN 10, 20, 30).

[ ] Endereçamento: Todos os PCs a obter IP e Gateway dinamicamente via DHCP.

[ ] Gestão & SSH: SVIs VLAN 40 ativas nos switches (192.168.40.2/.3/.4) e SSH funcional a partir do PC-Gestao (192.168.40.10).

[ ] Hardening: Passwords encriptadas, login local, banner, ACL de gestão (192.168.40.0/24) e portas inativas na VLAN 99 com estado shutdown.
