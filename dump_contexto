# CONTEXT DUMP — Laboratório UC00638 (Cisco Packet Tracer 9.0.1)

> **Como usar este documento:** coloca-o inteiro como contexto numa nova conversa de LLM.
> Contém: objetivo, regras do guia, topologia real, configurações atuais extraídas do ficheiro
> `.pkt`, estado de todos os serviços, limitações descobertas do simulador e pendências.
> A outra LLM NÃO tem acesso ao Packet Tracer — tudo o que precisa para analisar/aconselhar
> está aqui.

---

## 1. CONTEXTO

- **Avaliação:** CINEL — UFCD 00638 "Administrar redes" (X = 10, aluno Letícia)
- **Rede base:** `192.168.10.0/24` · domínio usado: `leticia.local` (VTP + DNS; o guia pede
  `leticiaoliveira.local` — decisão pendente com o formador, ver pendências)
- **Simulador:** Cisco Packet Tracer **9.0.1** (ficheiro original da v8.2.2, já regravado em 9.0.1)
- **Trabalho configurado ao vivo** (não por ficheiro): camada 2 pendente, correção do RADIUS,
  snooping/DAI, port-security final, 802.1X, pools DHCP — detalhe na secção 7.
- **Ferramentas usadas:** MCP `cisco-pt-mcp` (consola ao vivo) + decifrador `.pkt`
  (estilo `pka2xml`: Twofish-EAX, key `{137}*16`, iv `{16}*16`) para auditoria offline.

## 2. LIMITAÇÕES DO PACKET TRACER 9 DESCOBERTAS (críticas para o raciocínio)

1. **`arp access-list` não existe** na imagem 2960 do PT → a exceção DAI para o servidor RADIUS
   (IP estático) foi feita com `ip arp inspection trust` na porta Fa0/1 do Switch1.
2. **802.1X não completa autenticação na simulação**: config correta nos 3 lados
   (switches, Server0 AAA On, supplicants nos PCs) mas as portas `authentication port-control auto`
   ficam permanentemente não autorizadas (luz laranja, sem forwarding); `show dot1x` nem existe
   na imagem 2960. → `port-control` foi removido das 4 portas de acesso; todo o resto (AAA,
   dot1x, RADIUS) permanece configurado. Em equipamento real voltar a aplicar.
3. **Consola do Router0 protegida por AAA** (login TACACS+/local) — automação não consegue
   autenticar; comandos do Router0 são manuais (login `user1`/`cisco` ou `admin`/`cisco`).
4. **DHCP do PT não entrega o gateway na rede do servidor** (lease sem opção gateway),
   provável conflito com a `serverPool` default (mesma rede /23, gw `0.0.0.0`); solução pendente:
   alinhar a `serverPool` (ver pendências).
5. `test aaa` não existe na imagem; validação do RADIUS é por comportamento (PC1 autenticou e
   obteve DHCP após supplicant+AAA ativados — prova de que a cadeia RADIUS funciona).

## 4. PLANO DE ENDEREÇAMENTO (VLSM implementado)

| VLAN | Rede | Máscara | Prefixo | 1º útil | Último útil | Broadcast | Gateway |
|---|---|---|---|---|---|---|---|
| 10 ESTUDANTES (122h) | 192.168.10.0 | 255.255.255.128 | /25 | .1 | .126 | .127 | .1 (SWL3) |
| 20 PROFESSORES (32h) | 192.168.10.128 | 255.255.255.192 | /26 | .129 | .190 | .191 | .129 (SWL3) |
| 30 DIRECAO (20h) | 192.168.10.192 | 255.255.255.224 | /27 | .193 | .222 | .223 | .193 (SWL3) |
| 999 ITGEST (4h) | 192.168.10.224 | 255.255.255.248 | /29 | .225 | .230 | .231 | .225 (SWL3) |
| Rede servidor | 172.16.0.0 | 255.255.254.0 | /23 | 172.16.0.1 | 172.16.1.254 | 172.16.1.255 | 172.16.0.1 (Router0 Gi0/1) |

IPs estáticos: SWL3 mgmt `.225`, Switch0 `.226`, Switch1 `.227`, Server0 (RADIUS) `.222` (último
útil VLAN 30), Server1 (DNS/DHCP/TACACS+) `172.16.1.253` (penúltimo útil /23), link WAN
SWL3 `1.1.1.1/30` ↔ Router0 `1.1.1.2/30`.
Rotas: SWL3 `0.0.0.0/0 → 1.1.1.2`; Router0 `192.168.10.0/24 → 1.1.1.1` (única rota, como exigido).

## 7. ESTADO POR ALÍNEA + PENDÊNCIAS

| Alínea | Estado |
|---|---|
| 1 VLSM | ✅ completo (tabela acima) |
| 2 VLANs/VTP/trunks/native/DTP/SVIs + gw gestão + trunks SW4/2/3 | ✅ aplicado (VTP: SWL3 server, S0/S1 clients, domain `leticia.local`, pass `cisco`) |
| 3 Routing SWL3 + WAN + rotas estáticas | ✅ verificado por ping |
| 4 Rede servidor /23 + RADIUS `.222` | ✅ aplicado |
| 5 DNS + HTTP/HTTPS | ✅ registos A ativos; testes por nome OK a partir de PC4 e PC0 |
| 6 DHCP pools + relay | ✅ PCs 0–3 por DHCP com gw/DNS corretos; ⚠️ **PC4 sem gateway** (pendência `serverPool`, secção 6) |
| 7 AAA/SSH Router0 | ⚠️ config OK; **pendente:** correção do domínio + chaves RSA + teste SSH completo (consola manual) |
| 8 Port-security | ✅ conforme tabela do guia (VLAN10 protect/manual/2; VLAN20 shutdown/manual/1; VLAN30 dinâmico/restrict/1) |
| 9 Snooping + DAI | ✅ ativo em todos os switches (trusts + rate 10; option 82 off; DAI trust na porta do RADIUS) |
| 10 802.1X | ⚠️ configurado nos 3 lados mas `port-control` removido por limitação do PT (secção 2.2) |
| 11 Hardening | ✅ portas livres shut + saves; ⚠️ falta `copy run start` no Router0 após 7 e gravar como `leticiaoliveira-UC.pkt` |

**Pendências exatas (por ordem):**
1. Server1 → Services → DHCP → editar `serverPool`: Gateway `172.16.0.1`, DNS `172.16.1.253`,
   Start `172.16.0.2`, Mask `255.255.254.0`, Max Users `507` → Save → PC4 `ipconfig /release` +
   `ipconfig /renew` → confirmar gateway `172.16.0.1`.
2. Router0 (consola, login user1/cisco): `ip domain-name leticia.local` + `crypto key zeroize rsa`
   + `crypto key generate rsa` (1024) + `ip ssh version 2` + `copy run start`.
3. Teste SSH: PC4 → `ssh -l user1 172.16.0.1` (pass `cisco`); provar TACACS+ com
   `debug aaa authentication` no Router0.
4. HTTP: PC4 → browser → `http://leticia.local`.
5. Decidir domínio (`leticia.local` vs `leticiaoliveira.local`) com o formador; se mudar,
   atualizar VTP (SWL3/S0/S1), DNS e Router0.
6. Guardar como `leticiaoliveira-UC.pkt`.

## 8. MODIFICAÇÕES APLICADAS (resumo; doc completo: `passo_a_passo_modificacoes_UC00638.md`)

- FASE 1: `ip default-gateway 192.168.10.225` (S0/S1); trunks Switch4 Fa0/1-2, Switch2 Fa0/1, Switch3 Fa0/1
- FASE 2: Server0 → `192.168.10.222/27`, gw `.193`, DNS `172.16.1.253` (GUI)
- FASE 3: PC0–PC4 → DHCP
- FASE 4: S0 Fa0/3-4 +MACs fictícios `1111.2222.3333/3334`; S1 Fa0/1 sticky removido (dinâmico/restrict/1), Fa0/2-3 shutdown/1
- FASE 5: snooping+DAI nos 6 switches (trusts nas ligações a switches/servidor, rate 10 nos acessos, option 82 off); shutdown das portas livres (SWL3 Gi0/1-2; SW4 Fa0/4-24+Gi; SW2/3 Fa0/3-24+Gi)
- FASE 6: AAA+dot1x+RADIUS nos S0/S1; Server0 AAA On + clients RADIUS + users; supplicants nos PCs; `no authentication port-control auto` nas 4 portas (limitação PT)
- FASE 7: Router0 domínio/chaves — manual (pendente confirmação)
- FASE 8: pools corrigidas (VLAN20→61, VLAN30→28, rede_servidor→/23+507); serverPool → pendente
- FASE 9: saves automáticos; ficheiro final pendente

---


---

## ANEXO A — TOPOLOGIA E CONFIGURAÇÕES (extraído do ficheiro gravado)

## A.1 TOPOLOGIA REAL (cablagem conforme o ficheiro)

- **Switch0** (Switch)
- **Power Distribution Device0** (Power Distribution Device)
- **Switch1** (Switch)
- **PC0** (Pc)
- **PC1** (Pc)
- **PC2** (Pc)
- **PC3** (Pc)
- **Server0** (Server)
- **Multilayer Switch0** (MultiLayerSwitch)
- **Router0** (Router)
- **Switch2** (Switch)
- **Switch3** (Switch)
- **Switch4** (Switch)
- **Server1** (Server)
- **PC4** (Pc)

| De (porta) | Para (porta) |
|---|---|
| 43498773864 (FastEthernet0/1) | 43510367840 (FastEthernet0/1) |
| 43510257664 (FastEthernet0) | 43498776936 (FastEthernet0/1) |
| 43498776936 (FastEthernet0/2) | 43508751872 (FastEthernet0) |
| 43498776936 (FastEthernet0/3) | 43508740608 (FastEthernet0) |
| 43498776936 (FastEthernet0/4) | 43498773864 (FastEthernet0/2) |
| 43498773864 (FastEthernet0/3) | 43508730368 (FastEthernet0) |
| 43505262080 (FastEthernet0) | 43498773864 (FastEthernet0/4) |
| 43498776936 (FastEthernet0/5) | 43510367840 (FastEthernet0/2) |
| 43510367840 (FastEthernet0/3) | 43270742584 (GigabitEthernet0/0) |
| 43510263808 (FastEthernet0) | 43517055336 (FastEthernet0/2) |
| 43517055336 (FastEthernet0/1) | 43517064552 (FastEthernet0/1) |
| 43517064552 (FastEthernet0/2) | 43517058408 (FastEthernet0/1) |
| 43517064552 (FastEthernet0/3) | 43270742584 (GigabitEthernet0/1) |
| 43518118400 (FastEthernet0) | 43517058408 (FastEthernet0/2) |

## A.2 CONFIGURAÇÕES ATUAIS POR DISPOSITIVO (running-config extraído do ficheiro gravado)

### Switch0 — running-config
```
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Switch0
!
!
!
!
!
aaa new-model
!
aaa authentication dot1x default group radius
!
!
!
!
!
ip arp inspection vlan 10,20,30,999
!
ip dhcp snooping vlan 10,20,30,999
no ip dhcp snooping information option
ip dhcp snooping
!
dot1x system-auth-control
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,999
ip arp inspection trust
ip dhcp snooping trust
switchport mode trunk
switchport nonegotiate
!
interface FastEthernet0/2
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,999
ip arp inspection trust
ip dhcp snooping trust
switchport mode trunk
switchport nonegotiate
!
interface FastEthernet0/3
switchport access vlan 10
ip dhcp snooping limit rate 10
switchport mode access
switchport nonegotiate
switchport port-security
switchport port-security maximum 2
switchport port-security violation protect
switchport port-security mac-address 0001.43AA.56A1
switchport port-security mac-address 1111.2222.3333
authentication port-control auto
dot1x pae authenticator
!
interface FastEthernet0/4
switchport access vlan 10
ip dhcp snooping limit rate 10
switchport mode access
switchport nonegotiate
switchport port-security
switchport port-security maximum 2
switchport port-security violation protect
switchport port-security mac-address 0001.63E4.4EA1
switchport port-security mac-address 1111.2222.3334
authentication port-control auto
dot1x pae authenticator
!
interface FastEthernet0/5
shutdown
!
interface FastEthernet0/6
shutdown
!
interface FastEthernet0/7
shutdown
!
interface FastEthernet0/8
shutdown
!
interface FastEthernet0/9
shutdown
!
interface FastEthernet0/10
shutdown
!
interface FastEthernet0/11
shutdown
!
interface FastEthernet0/12
shutdown
!
interface FastEthernet0/13
shutdown
!
interface FastEthernet0/14
shutdown
!
interface FastEthernet0/15
shutdown
!
interface FastEthernet0/16
shutdown
!
interface FastEthernet0/17
shutdown
!
interface FastEthernet0/18
shutdown
!
interface FastEthernet0/19
shutdown
!
interface FastEthernet0/20
shutdown
!
interface FastEthernet0/21
shutdown
!
interface FastEthernet0/22
shutdown
!
interface FastEthernet0/23
shutdown
!
interface FastEthernet0/24
shutdown
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/2
!
interface Vlan1
no ip address
shutdown
!
interface Vlan999
ip address 192.168.10.226 255.255.255.248
!
ip default-gateway 192.168.10.225
!
radius-server host 192.168.10.222 auth-port 1645 key cisco
!
!
!
line con 0
!
line vty 0 4
line vty 5 15
!
!
!
!
end
```

**Switch0 — VLANs (base de dados):** 1=default, 10=ESTUDANTES, 20=PROFESSORES, 30=DIRECAO, 999=ITGEST, 1002=fddi-default, 1003=token-ring-default, 1004=fddinet-default, 1005=trnet-default
**Switch0 — VTP:** domain=`leticia.local` mode=`1` pass=`cisco` rev=`19`

### Switch1 — running-config
```
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Switch1
!
!
!
!
!
aaa new-model
!
aaa authentication dot1x default group radius
!
!
!
!
!
ip arp inspection vlan 10,20,30,999
!
ip dhcp snooping vlan 10,20,30,999
no ip dhcp snooping information option
ip dhcp snooping
!
dot1x system-auth-control
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
switchport access vlan 30
ip arp inspection trust
ip dhcp snooping limit rate 10
switchport mode access
switchport nonegotiate
switchport port-security
switchport port-security violation restrict
!
interface FastEthernet0/2
switchport access vlan 20
ip dhcp snooping limit rate 10
switchport mode access
switchport nonegotiate
switchport port-security
switchport port-security mac-address 0001.64B3.6444
authentication port-control auto
dot1x pae authenticator
!
interface FastEthernet0/3
switchport access vlan 20
ip dhcp snooping limit rate 10
switchport mode access
switchport nonegotiate
switchport port-security
switchport port-security mac-address 00D0.FF17.E9C3
authentication port-control auto
dot1x pae authenticator
!
interface FastEthernet0/4
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,999
ip arp inspection trust
ip dhcp snooping trust
switchport mode trunk
switchport nonegotiate
!
interface FastEthernet0/5
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,999
ip arp inspection trust
ip dhcp snooping trust
switchport mode trunk
switchport nonegotiate
!
interface FastEthernet0/6
shutdown
!
interface FastEthernet0/7
shutdown
!
interface FastEthernet0/8
shutdown
!
interface FastEthernet0/9
shutdown
!
interface FastEthernet0/10
shutdown
!
interface FastEthernet0/11
shutdown
!
interface FastEthernet0/12
shutdown
!
interface FastEthernet0/13
shutdown
!
interface FastEthernet0/14
shutdown
!
interface FastEthernet0/15
shutdown
!
interface FastEthernet0/16
shutdown
!
interface FastEthernet0/17
shutdown
!
interface FastEthernet0/18
shutdown
!
interface FastEthernet0/19
shutdown
!
interface FastEthernet0/20
shutdown
!
interface FastEthernet0/21
shutdown
!
interface FastEthernet0/22
shutdown
!
interface FastEthernet0/23
shutdown
!
interface FastEthernet0/24
shutdown
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/2
!
interface Vlan1
no ip address
shutdown
!
interface Vlan999
ip address 192.168.10.227 255.255.255.248
!
ip default-gateway 192.168.10.225
!
radius-server host 192.168.10.222 auth-port 1645 key cisco
!
!
!
line con 0
!
line vty 0 4
line vty 5 15
!
!
!
!
end
```

**Switch1 — VLANs (base de dados):** 1=default, 10=ESTUDANTES, 20=PROFESSORES, 30=DIRECAO, 999=ITGEST, 1002=fddi-default, 1003=token-ring-default, 1004=fddinet-default, 1005=trnet-default
**Switch1 — VTP:** domain=`leticia.local` mode=`1` pass=`cisco` rev=`19`

### Multilayer Switch0 — running-config
```
!
version 12.2(37)SE1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname SWL3
!
!
no profinet
!
!
!
!
!
ip routing
!
!
!
!
!
!
!
!
!
!
!
ip arp inspection vlan 10,20,30,999
!
ip dhcp snooping vlan 10,20,30,999
no ip dhcp snooping information option
ip dhcp snooping
!
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface FastEthernet0/1
ip dhcp snooping trust
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,999
switchport trunk encapsulation dot1q
switchport mode trunk
switchport nonegotiate
ip arp inspection trust
!
interface FastEthernet0/2
ip dhcp snooping trust
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,999
switchport trunk encapsulation dot1q
switchport mode trunk
switchport nonegotiate
ip arp inspection trust
!
interface FastEthernet0/3
no switchport
ip address 1.1.1.1 255.255.255.252
duplex auto
speed auto
!
interface FastEthernet0/4
shutdown
!
interface FastEthernet0/5
shutdown
!
interface FastEthernet0/6
shutdown
!
interface FastEthernet0/7
shutdown
!
interface FastEthernet0/8
shutdown
!
interface FastEthernet0/9
shutdown
!
interface FastEthernet0/10
shutdown
!
interface FastEthernet0/11
shutdown
!
interface FastEthernet0/12
shutdown
!
interface FastEthernet0/13
shutdown
!
interface FastEthernet0/14
shutdown
!
interface FastEthernet0/15
shutdown
!
interface FastEthernet0/16
shutdown
!
interface FastEthernet0/17
shutdown
!
interface FastEthernet0/18
shutdown
!
interface FastEthernet0/19
shutdown
!
interface FastEthernet0/20
shutdown
!
interface FastEthernet0/21
shutdown
!
interface FastEthernet0/22
shutdown
!
interface FastEthernet0/23
shutdown
!
interface FastEthernet0/24
shutdown
!
interface GigabitEthernet0/1
shutdown
!
interface GigabitEthernet0/2
shutdown
!
interface Vlan1
no ip address
shutdown
!
interface Vlan10
mac-address 0090.210e.0e01
ip address 192.168.10.1 255.255.255.128
ip helper-address 172.16.1.253
!
interface Vlan20
mac-address 0090.210e.0e02
ip address 192.168.10.129 255.255.255.192
ip helper-address 172.16.1.253
!
interface Vlan30
mac-address 0090.210e.0e03
ip address 192.168.10.193 255.255.255.224
ip helper-address 172.16.1.253
!
interface Vlan999
mac-address 0090.210e.0e04
ip address 192.168.10.225 255.255.255.248
!
ip classless
ip route 0.0.0.0 0.0.0.0 1.1.1.2
!
ip flow-export version 9
!
!
!
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
login
!
!
!
!
end
```

**Multilayer Switch0 — VLANs (base de dados):** 1=default, 10=ESTUDANTES, 20=PROFESSORES, 30=DIRECAO, 999=ITGEST, 1002=fddi-default, 1003=token-ring-default, 1004=fddinet-default, 1005=trnet-default
**Multilayer Switch0 — VTP:** domain=`leticia.local` mode=`0` pass=`cisco` rev=`19`

### Router0 — running-config
```
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Router0
!
!
!
enable secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0
!
!
!
!
!
aaa new-model
!
aaa authentication login default group tacacs+ local
!
!
aaa authorization exec default group tacacs+ local
!
!
!
!
!
no ip cef
no ipv6 cef
!
!
!
username admin privilege 15 secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0
username user1 privilege 15 secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0
username user2 privilege 15 secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0
!
!
license udi pid CISCO2911/K9 sn FTX152480MD-
!
!
!
!
!
!
!
!
!
!
!
ip ssh version 2
ip domain-name leticia.local
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface GigabitEthernet0/0
ip address 1.1.1.2 255.255.255.252
duplex auto
speed auto
!
interface GigabitEthernet0/1
ip address 172.16.0.1 255.255.254.0
duplex auto
speed auto
!
interface GigabitEthernet0/2
no ip address
duplex auto
speed auto
shutdown
!
interface Vlan1
no ip address
shutdown
!
ip classless
ip route 192.168.10.0 255.255.255.0 1.1.1.1
!
ip flow-export version 9
!
!
!
!
tacacs-server host 172.16.1.253 key cisco
!
!
!
line con 0
exec-timeout 0 0
logging synchronous
!
line aux 0
!
line vty 0 4
exec-timeout 5 0
logging synchronous
login authentication default
transport input ssh
!
!
!
end
```

**Router0 — VLANs (base de dados):** 1=default, 1002=fddi-default, 1003=token-ring-default, 1004=fddinet-default, 1005=trnet-default
**Router0 — VTP:** domain=`` mode=`0` pass=`` rev=`0`

### Switch2 — running-config
```
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Switch
!
!
!
!
ip arp inspection vlan 1
!
ip dhcp snooping vlan 1
no ip dhcp snooping information option
ip dhcp snooping
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
ip arp inspection trust
ip dhcp snooping trust
switchport mode trunk
!
interface FastEthernet0/2
ip arp inspection trust
ip dhcp snooping trust
!
interface FastEthernet0/3
shutdown
!
interface FastEthernet0/4
shutdown
!
interface FastEthernet0/5
shutdown
!
interface FastEthernet0/6
shutdown
!
interface FastEthernet0/7
shutdown
!
interface FastEthernet0/8
shutdown
!
interface FastEthernet0/9
shutdown
!
interface FastEthernet0/10
shutdown
!
interface FastEthernet0/11
shutdown
!
interface FastEthernet0/12
shutdown
!
interface FastEthernet0/13
shutdown
!
interface FastEthernet0/14
shutdown
!
interface FastEthernet0/15
shutdown
!
interface FastEthernet0/16
shutdown
!
interface FastEthernet0/17
shutdown
!
interface FastEthernet0/18
shutdown
!
interface FastEthernet0/19
shutdown
!
interface FastEthernet0/20
shutdown
!
interface FastEthernet0/21
shutdown
!
interface FastEthernet0/22
shutdown
!
interface FastEthernet0/23
shutdown
!
interface FastEthernet0/24
shutdown
!
interface GigabitEthernet0/1
shutdown
!
interface GigabitEthernet0/2
shutdown
!
interface Vlan1
no ip address
shutdown
!
!
!
!
line con 0
!
line vty 0 4
login
line vty 5 15
login
!
!
!
!
end
```

**Switch2 — VLANs (base de dados):** 1=default, 1002=fddi-default, 1003=token-ring-default, 1004=fddinet-default, 1005=trnet-default
**Switch2 — VTP:** domain=`` mode=`0` pass=`` rev=`0`

### Switch3 — running-config
```
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Switch
!
!
!
!
ip arp inspection vlan 1
!
ip dhcp snooping vlan 1
no ip dhcp snooping information option
ip dhcp snooping
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
ip arp inspection trust
ip dhcp snooping trust
switchport mode trunk
!
interface FastEthernet0/2
ip dhcp snooping limit rate 10
!
interface FastEthernet0/3
shutdown
!
interface FastEthernet0/4
shutdown
!
interface FastEthernet0/5
shutdown
!
interface FastEthernet0/6
shutdown
!
interface FastEthernet0/7
shutdown
!
interface FastEthernet0/8
shutdown
!
interface FastEthernet0/9
shutdown
!
interface FastEthernet0/10
shutdown
!
interface FastEthernet0/11
shutdown
!
interface FastEthernet0/12
shutdown
!
interface FastEthernet0/13
shutdown
!
interface FastEthernet0/14
shutdown
!
interface FastEthernet0/15
shutdown
!
interface FastEthernet0/16
shutdown
!
interface FastEthernet0/17
shutdown
!
interface FastEthernet0/18
shutdown
!
interface FastEthernet0/19
shutdown
!
interface FastEthernet0/20
shutdown
!
interface FastEthernet0/21
shutdown
!
interface FastEthernet0/22
shutdown
!
interface FastEthernet0/23
shutdown
!
interface FastEthernet0/24
shutdown
!
interface GigabitEthernet0/1
shutdown
!
interface GigabitEthernet0/2
shutdown
!
interface Vlan1
no ip address
shutdown
!
!
!
!
line con 0
!
line vty 0 4
login
line vty 5 15
login
!
!
!
!
end
```

**Switch3 — VLANs (base de dados):** 1=default, 1002=fddi-default, 1003=token-ring-default, 1004=fddinet-default, 1005=trnet-default
**Switch3 — VTP:** domain=`` mode=`0` pass=`` rev=`0`

### Switch4 — running-config
```
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Switch
!
!
!
!
ip arp inspection vlan 1
!
ip dhcp snooping vlan 1
no ip dhcp snooping information option
ip dhcp snooping
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
ip arp inspection trust
ip dhcp snooping trust
switchport mode trunk
!
interface FastEthernet0/2
ip arp inspection trust
ip dhcp snooping trust
switchport mode trunk
!
interface FastEthernet0/3
ip arp inspection trust
ip dhcp snooping trust
!
interface FastEthernet0/4
shutdown
!
interface FastEthernet0/5
shutdown
!
interface FastEthernet0/6
shutdown
!
interface FastEthernet0/7
shutdown
!
interface FastEthernet0/8
shutdown
!
interface FastEthernet0/9
shutdown
!
interface FastEthernet0/10
shutdown
!
interface FastEthernet0/11
shutdown
!
interface FastEthernet0/12
shutdown
!
interface FastEthernet0/13
shutdown
!
interface FastEthernet0/14
shutdown
!
interface FastEthernet0/15
shutdown
!
interface FastEthernet0/16
shutdown
!
interface FastEthernet0/17
shutdown
!
interface FastEthernet0/18
shutdown
!
interface FastEthernet0/19
shutdown
!
interface FastEthernet0/20
shutdown
!
interface FastEthernet0/21
shutdown
!
interface FastEthernet0/22
shutdown
!
interface FastEthernet0/23
shutdown
!
interface FastEthernet0/24
shutdown
!
interface GigabitEthernet0/1
shutdown
!
interface GigabitEthernet0/2
shutdown
!
interface Vlan1
no ip address
shutdown
!
!
!
!
line con 0
!
line vty 0 4
login
line vty 5 15
login
!
!
!
!
end
```

**Switch4 — VLANs (base de dados):** 1=default, 1002=fddi-default, 1003=token-ring-default, 1004=fddinet-default, 1005=trnet-default
**Switch4 — VTP:** domain=`` mode=`0` pass=`` rev=`0`

---

## ANEXO B — SERVIÇOS DOS SERVIDORES E PCs

## B.1 SERVIÇOS DOS SERVIDORES (estado gravado)

### Server0

**HTTP_SERVER:** <HTTP_SERVER> <ENABLED>1</ENABLED> <USERNAME /> <PASSWORD /> </HTTP_SERVER> 
**HTTPS_SERVER:** <HTTPS_SERVER> <HTTPSENABLED>1</HTTPSENABLED> </HTTPS_SERVER> 
**DNS_SERVER:** <DNS_SERVER> <ENABLED>0</ENABLED> <NAMESERVER-DATABASE /> </DNS_SERVER> 

| Pool | Gateway | DNS | Start | End | Mask | MaxUsers |
|---|---|---|---|---|---|---|
| serverPool | 0.0.0.0 | 0.0.0.0 | 192.168.10.192 | 192.168.10.223 | 255.255.255.224 | 32 |

**ACS/AAA:** <ACS_SERVER> <ENABLED>1</ENABLED> <USERS> <USER> <NAME>user1</NAME> <PASSWORD>cisco</PASSWORD> <DESCRIPTION /> </USER> <USER> <NAME>user2</NAME> <PASSWORD>cisco</PASSWORD> <DESCRIPTION /> </USER> </USERS> <ACS_CLIENTS> <CLIENT> <HOST_IP>192.168.10.226</HOST_IP> <KEY>cisco</KEY> <DESCRIPTION>Switch0</DESCRIPTION> <SERVER_TYPE>RADIUS</SERVER_TYPE> </CLIENT> <CLIENT> <HOST_IP>192.168.10.227</HOST_IP> <KEY>cisco</KEY> <DESCRIPTION>Switch1</DESCRIPTION> <SERVER_TYPE>RADIUS</SERVER_TYPE> </CLIENT> </ACS_CLIENTS> <RADIUS_SETTINGS> <AUTH_PORT>1645</AUTH_PORT> </RADIUS_SETTINGS> </ACS_SERVER> 
**IP do servidor:** ['192.168.10.222'] · **gateways configurados:** ['192.168.10.193']

### Server1

**HTTP_SERVER:** <HTTP_SERVER> <ENABLED>1</ENABLED> <USERNAME /> <PASSWORD /> </HTTP_SERVER> 
**HTTPS_SERVER:** <HTTPS_SERVER> <HTTPSENABLED>1</HTTPSENABLED> </HTTPS_SERVER> 
**DNS_SERVER:** <DNS_SERVER> <ENABLED>1</ENABLED> <NAMESERVER-DATABASE> <RESOURCE-RECORD> <TYPE>A-REC</TYPE> <NAME>leticia.local</NAME> <TTL>86400</TTL> <IPADDRESS>172.16.1.253</IPADDRESS> </RESOURCE-RECORD> <RESOURCE-RECORD> <TYPE>A-REC</TYPE> <NAME>rc.leticia.local</NAME> <TTL>86400</TTL> <IPADDRESS>172.16.0.1</IPADDRESS> </RESOURCE-RECORD> <RESOURCE-RECORD> <TYPE>A-REC</TYPE> <NAME>swl3.leticia.local</NAME> <TTL>86400</TTL> <IPADDRESS>192.168.10.225</IPADDRESS> </RESOURCE-RECORD> </NAMESERVER-DATABASE> </DNS_SERVER> 

| Pool | Gateway | DNS | Start | End | Mask | MaxUsers |
|---|---|---|---|---|---|---|
| serverPool | 0.0.0.0 | 0.0.0.0 | 172.16.0.0 | 172.16.1.255 | 255.255.254.0 | 512 |
| VLAN10 | 192.168.10.1 | 172.16.1.253 | 192.168.10.2 | 192.168.10.126 | 255.255.255.128 | 125 |
| VLAN20 | 192.168.10.129 | 172.16.1.253 | 192.168.10.130 | 192.168.10.190 | 255.255.255.192 | 61 |
| VLAN30 | 192.168.10.193 | 172.16.1.253 | 192.168.10.194 | 192.168.10.221 | 255.255.255.224 | 28 |
| rede_servidor | 172.16.0.1 | 172.16.1.253 | 172.16.0.2 | 172.16.1.252 | 255.255.254.0 | 507 |

**ACS/AAA:** <ACS_SERVER> <ENABLED>1</ENABLED> <USERS> <USER> <NAME>user1</NAME> <PASSWORD>cisco</PASSWORD> <DESCRIPTION /> </USER> <USER> <NAME>user2</NAME> <PASSWORD>cisco</PASSWORD> <DESCRIPTION /> </USER> </USERS> <ACS_CLIENTS> <CLIENT> <HOST_IP>1.1.1.2</HOST_IP> <KEY>cisco</KEY> <DESCRIPTION>Router0</DESCRIPTION> <SERVER_TYPE>RADIUS</SERVER_TYPE> </CLIENT> <CLIENT> <HOST_IP>172.16.0.1</HOST_IP> <KEY>cisco</KEY> <DESCRIPTION>Router0</DESCRIPTION> <SERVER_TYPE>RADIUS</SERVER_TYPE> </CLIENT> </ACS_CLIENTS> <RADIUS_SETTINGS> <AUTH_PORT>1645</AUTH_PORT> </RADIUS_SETTINGS> </ACS_SERVER> 
**IP do servidor:** ['172.16.1.253'] · **gateways configurados:** ['172.16.0.1']

## B.2 CONFIGURAÇÃO DOS PCs (IP + supplicant 802.1X)

- **PC0:** IPs=[] gateways=[] · DOT1X: <DOT1X_SETTINGS> <PORTS> <PORT> <PORTNAME>FastEthernet0</PORTNAME> <USERNAME>user1</USERNAME> <PASSWORD>cisco</PASSWORD> </PORT> </PORTS> </DOT1X_SETTINGS> 
- **PC1:** IPs=[] gateways=['192.168.10.1'] · DOT1X: <DOT1X_SETTINGS> <PORTS> <PORT> <PORTNAME>FastEthernet0</PORTNAME> <USERNAME>user1</USERNAME> <PASSWORD>cisco</PASSWORD> </PORT> </PORTS> </DOT1X_SETTINGS> 
- **PC2:** IPs=[] gateways=[] · DOT1X: <DOT1X_SETTINGS> <PORTS> <PORT> <PORTNAME>FastEthernet0</PORTNAME> <USERNAME>user1</USERNAME> <PASSWORD>cisco</PASSWORD> </PORT> </PORTS> </DOT1X_SETTINGS> 
- **PC3:** IPs=[] gateways=[] · DOT1X: <DOT1X_SETTINGS> <PORTS> <PORT> <PORTNAME>FastEthernet0</PORTNAME> <USERNAME>user1</USERNAME> <PASSWORD>cisco</PASSWORD> </PORT> </PORTS> </DOT1X_SETTINGS> 
- **PC4:** IPs=[] gateways=[] · DOT1X: <DOT1X_SETTINGS> <PORTS /> </DOT1X_SETTINGS> 

---

## ANEXO C — GUIA ORIGINAL DA AVALIAÇÃO (texto integral)

================================================================================
CINEL - Centro de Formação Profissional da Indústria Electrónica, Energia, 
Telecomunicações e Tecnologias da Informação
================================================================================

TRABALHO DE AVALIAÇÃO DA UC
Curso: Técnico/a Especialista em Gestão de Redes e Sistemas Computacionais
Turma/Código: CET.GRSC.N.P.33
Módulo: Administrar redes
UFCD: 00638
Formador: Hugo António Cardoso Pires Viana
Data: 2026-12-04

--------------------------------------------------------------------------------
TOPOLOGIA DE REDE
Segmentação por VLAN, trunk e serviços de infraestrutura
--------------------------------------------------------------------------------

[Rede de acesso]
- Multilayer Switch (Cisco 3560-24PS) - L3:
  * Fa0/3 <-> Router0 (Gig0/0) [Trunk 802.1Q]
  * Fa0/1 <-> Switch0 (Fa0/1) [Trunk 802.1Q]
  * Fa0/2 <-> Switch1 (Fa0/22) [Trunk 802.1Q]
- Switch0 (Cisco 2960-24TT):
  * Fa0/1 <-> Multilayer Switch (Fa0/1) [Trunk 802.1Q]
  * Fa0/2 <-> Switch1 (Fa0/2) [Trunk 802.1Q]
  * Fa0/3 <-> PC0 (Fa0) [Ligação de acesso - VLAN 10]
  * Fa0/24 <-> PC1 (Fa0) [Ligação de acesso - VLAN 10]
- Switch1 (Cisco 2960-24TT):
  * Fa0/22 <-> Multilayer Switch (Fa0/2) [Trunk 802.1Q]
  * Fa0/2 <-> Switch0 (Fa0/2) [Trunk 802.1Q]
  * Fa0/1 <-> Servidor RADIUS (Fa0) [Ligação de acesso - VLAN 30 | 802.1X]
  * Fa0/23 <-> PC2 (Fa0) [Ligação de acesso - VLAN 20]
  * Fa0/24 <-> PC3 (Fa0) [Ligação de acesso - VLAN 20]

[Núcleo / WAN]
- Router0 (Cisco 2911):
  * Gig0/0 <-> Multilayer Switch (Fa0/3) [Trunk 802.1Q]
  * Gig0/1 <-> Switch4 (Fa0/1) [Trunk 802.1Q]

[Rede de serviços]
- Switch4 (Cisco 2960-24TT):
  * Fa0/1 <-> Router0 (Gig0/1) [Trunk 802.1Q]
  * Liga ao Switch2 via trunk (3 links físicos)
  * Liga ao Switch3 via trunk (3 links físicos)
- Switch2 (Cisco 2960-24TT):
  * trunk <-> Switch4
  * Fa0/2 <-> Servidor (Fa0) [Ligação de acesso | DNS, DHCP, TACACS+]
- Switch3 (Cisco 2960-24TT):
  * trunk <-> Switch4
  * Fa0/3 <-> PC4 (Fa0) [Ligação de acesso]

Legenda do Diagrama:
- Linha tracejada: Trunk (802.1Q)
- Linha contínua: Ligação de acesso
- Linha tripla: trunk
- Laranja: VLAN 10
- Verde: VLAN 20
- Roxo: VLAN 30 (servidores)
- Ícones roxo/verde-azulado: Switch L3 / Switch L2

--------------------------------------------------------------------------------
INSTRUÇÕES GERAIS
--------------------------------------------------------------------------------
- O diagrama de topologia e a cablagem já estão montados no ficheiro base.
- X é o número que está na tabela no final deste documento e seunome é o seu primeiro e último nome, em minúsculas e sem espaços. Estes dados são fixos em todo o teste (ex.: rede 192.168.X.0/24 e domínio seunome.local).
- Siga a ordem das alíneas. Foi pensada para evitar reconfigurações. Configure primeiro a camada 2, depois o routing e os serviços e, por fim, a segurança.
- Termine cada alínea com os comandos show ou testes que provem o funcionamento. Faça os testes no Packet Tracer.
- Se não conseguir concluir a alínea 1, peça ao formador a tabela de endereçamento. A alínea 1 fica então com 0 valores e pode continuar o teste sem ser prejudicado nas restantes alíneas.
- Guarde o ficheiro .pkt com o nome seunome-UC.pkt.

--------------------------------------------------------------------------------
INFORMAÇÃO DO CENÁRIO
--------------------------------------------------------------------------------
Dispositivo                | VLAN / Rede       | Ligação
---------------------------|-------------------|--------------------------------------------------------
PC0                        | VLAN 10           | Switch0 Fa0/3
PC1                        | VLAN 10           | Switch0 Fa0/24
PC2                        | VLAN 20           | Switch1 Fa0/23
PC3                        | VLAN 20           | Switch1 Fa0/24
Servidor RADIUS/802.1X     | VLAN 30           | Switch1 Fa0/1
Servidor DNS/DHCP/TACACS+  | Rede do servidor  | Switch2 Fa0/2
PC4                        | Rede do servidor  | Switch3 Fa0/3
SWL3 (Multilayer Switch)   | -                 | Fa0/1 -> Switch0, Fa0/2 -> Switch1, Fa0/3 -> Router0 Gig0/0
Router0                    | -                 | Gig0/0 -> SWL3 Fa0/3, Gig0/1 -> Switch4 Fa0/1

Nota: O Switch4 liga ao Switch2 e ao Switch3 por três links físicos em cada ligação, como representado no diagrama.

--------------------------------------------------------------------------------
1. ENDEREÇAMENTO VLSM (1 valor)
--------------------------------------------------------------------------------
Proponha um plano de endereçamento VLSM com a rede 192.168.X.0/24 para as seguintes VLANs, sem desperdício de endereços e começando pela VLAN com mais hosts:
- VLAN 10 - 122 hosts válidos
- VLAN 20 - 32 hosts válidos
- VLAN 30 - 20 hosts válidos
- VLAN 999 (nome ITGEST) - 4 hosts válidos, a ser atribuída em continuação do VLSM

Entregue uma tabela com rede, máscara (decimal e prefixo), primeiro e último endereço útil e broadcast de cada VLAN. O gateway de cada VLAN é o primeiro endereço útil. Use este plano em todas as alíneas seguintes.

--------------------------------------------------------------------------------
2. CAMADA 2: VLANS, VTP, TRUNKS E VLAN NATIVA (2,5 valores)
--------------------------------------------------------------------------------
1. Crie as VLANs 10, 20, 30 e 999 (nome ITGEST) com o protocolo VTP, domínio seunome.local, password cisco. O SWL3 é o servidor VTP e o Switch0 e o Switch1 são clientes.
2. Os switches Switch2, Switch3 e Switch4 estão separados do SWL3 pelo Router0, por isso não pertencem ao domínio VTP.
3. Configure em modo trunk todas as ligações entre switches e entre o SWL3, e em modo acesso as portas que ligam aos PCs e aos servidores, de acordo com o diagrama. As portas de acesso devem ser atribuídas à VLAN indicada no diagrama.
4. Defina a VLAN 999 como VLAN nativa em todos os trunks e desative o DTP em todos os trunks.
5. Configure uma interface de gestão (SVI na VLAN 999) no SWL3 (primeiro endereço útil), no Switch0 (segundo) e no Switch1 (terceiro), e o default gateway nos switches.

--------------------------------------------------------------------------------
3. ROUTING NO SWL3 E LIGAÇÃO WAN (1 valor)
--------------------------------------------------------------------------------
1. Ative o routing no SWL3 e configure as interfaces SVI de cada VLAN, com o primeiro endereço útil, para que todas as VLANs comuniquem entre si.
2. Configure a porta Fa0/3 do SWL3 como porta roteável, com o endereço 1.1.1.1/30. Configure a Gig0/0 do Router0 com 1.1.1.2/30.
3. Configure as rotas estáticas necessárias no SWL3 e no Router0, para que todo o cenário comunique entre si. No Router0 utilize uma única rota estática que englobe as redes das VLANs. Não utilize protocolos de routing dinâmico.

--------------------------------------------------------------------------------
4. ENDEREÇAMENTO DA REDE DO SERVIDOR (2 valores)
--------------------------------------------------------------------------------
1. Escolha uma rede à sua escolha, diferente das outras já usadas no cenário, com pelo menos 510 endereços de ip válidos, para o segmento do Router (Gig0/1), Switch4, Switch2, Switch3, Servidor DNS/DHCP/TACACS+ e PC4.
2. Atribua o primeiro endereço útil à interface Gig0/1 do Router0 e o penúltimo endereço útil ao servidor DNS/DHCP/TACACS+. O gateway do servidor é a interface do router.
3. Configure o servidor RADIUS com o último endereço útil da VLAN 30 e o gateway dessa VLAN.

--------------------------------------------------------------------------------
5. SERVIÇO DNS (1 valor)
--------------------------------------------------------------------------------
No servidor DNS/DHCP/TACACS+, ative os serviços HTTP e HTTPS e configure o serviço de DNS com os seguintes registos do tipo A:
- seunome.local -> endereço do próprio servidor (HTTP/HTTPS)
- rc.seunome.local -> um endereço do Router0
- swl3.seunome.local -> um endereço do SWL3

Configure o DNS nos PCs (por DHCP) e teste com ping por nome a partir do PC4.

--------------------------------------------------------------------------------
6. SERVIÇO DHCP E RELAY AGENT (3 valores)
--------------------------------------------------------------------------------
1. No servidor, crie uma pool DHCP para a rede do servidor e teste-a com o PC4.
2. Crie uma pool para cada uma das VLANs 10, 20 e 30, de acordo com o VLSM da alínea 1. Cada pool deve incluir o gateway, o servidor DNS e não pode atribuir o endereço estático do servidor RADIUS.
3. Configure o DHCP Relay Agent no SWL3, para que os hosts de todas as VLANs obtenham endereço IP e restantes parâmetros do servidor.
4. Teste em cada um dos PCs das VLANs 10 e 20.

Nota: os endereços da VLAN 999 e do servidor RADIUS são estáticos.

--------------------------------------------------------------------------------
7. AAA: TACACS+ E SSH NO ROUTER0 (2 valores)
--------------------------------------------------------------------------------
1. No servidor DNS/DHCP/TACACS+ configure o serviço AAA TACACS+: cliente Router0 (chave cisco) e dois utilizadores, user1 e user2, com a password cisco.
2. No Router configure o acesso por SSH versão 2 (domínio seunome.local, chaves RSA de pelo menos 1024 bits, linhas VTY só com SSH) e configure o AAA para que a autenticação do acesso SSH seja feita pelo servidor TACACS+.
3. Teste o acesso por SSH a partir do PC4 com o user1.

--------------------------------------------------------------------------------
8. PORT-SECURITY (1,5 valores)
--------------------------------------------------------------------------------
Configure o port-security em todas as portas de acesso das VLANs 10, 20 e 30, de acordo com os seguintes critérios:

VLAN | Modo de violação | Endereços MAC     | Máximo de MACs
-----|------------------|-------------------|---------------
10   | protect          | manual (estático) | 2
20   | shutdown         | manual (estático) | 1
30   | restrict         | dinâmico          | 1

- Em cada porta da VLAN 10, um dos endereços é o do PC ligado e o segundo é um endereço fictício à sua escolha.
- As portas do PC4 e do servidor DNS/DHCP/TACACS+ não necessitam de port-security.

--------------------------------------------------------------------------------
9. DHCP SNOOPING E DYNAMIC ARP INSPECTION (2 valores)
--------------------------------------------------------------------------------
1. Ative o DHCP snooping em todos os switches, para todas as VLANs em uso, e configure as portas fidedignas (trust) necessárias. Nas portas não fidedignas defina um limit rate de 10 pacotes por segundo.
2. Ative o Dynamic ARP Inspection (DAI) em todos os switches, para as mesmas VLANs, com as portas fidedignas necessárias.
3. Confirme que os hosts continuam a obter endereço por DHCP e, se necessário, ajuste o tratamento da opção 82.

--------------------------------------------------------------------------------
10. CONTROLO DE ACESSO 802.1X (3 valores)
--------------------------------------------------------------------------------
1. No servidor RADIUS (VLAN 30), configure o serviço AAA/RADIUS com os clientes Switch0 e Switch1 (chave cisco) e crie os utilizadores user1 e user2 com a password cisco.
2. Configure o 802.1X nos switches Switch0 e Switch1 para autenticar todos os hosts de todas as VLANs 10 e 20 (PC0, PC1, PC2 e PC3), utilizando o RADIUS.
3. A porta do servidor RADIUS e as ligações trunk não devem ter 802.1X.
4. Configure o PC com as credenciais e mostre a autenticação com sucesso.

--------------------------------------------------------------------------------
11. FINALIZAÇÃO, HARDENING E TESTES (1 valor)
--------------------------------------------------------------------------------
1. Desligue (shutdown) todas as portas dos switches que não estejam a ser utilizadas.
2. Guarde a configuração de todos os dispositivos (copy running-config startup-config).
3. Teste a conectividade de todo o cenário e todos os serviços (DNS, DHCP, SSH/TACACS+, 802.1X, port-security, snooping e DAI).

--------------------------------------------------------------------------------
ENTREGÁVEIS
--------------------------------------------------------------------------------
- Ficheiro seunomeUC.pkt com toda a configuração guardada.
- Documento com a tabela VLSM.

--------------------------------------------------------------------------------
TABELA DE ATRIBUIÇÃO DE ENDEREÇAMENTO (VALOR DE X)
--------------------------------------------------------------------------------
Nome               | Endereçamento (X)
-------------------|------------------
Albano Pereira     | 1
André Pereira      | 2
Daniel Santos      | 3
Fernando Rosas     | 4
Filipe Teixeira    | 5
Gabriela Sanchez   | 6
Guilherme Azevedo  | 7
Gustava Martins    | 8
Joel Latino        | 9
Letícia Oliveira   | 10
Maria Cavalcanti   | 11
Paulo Renaldo      | 12

================================================================================
Rodapé institucional: IEFP - Instituto do Emprego e Formação Profissional | 
ANIMEE | APCER | PESSOAS 2030 | PORTUGAL 2030 | Cofinanciado pela União Europeia
================================================================================
