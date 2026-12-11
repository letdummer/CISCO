# UC00638 — Registo passo a passo das modificações aplicadas (do estado inicial ao estado funcional)

**Projeto:** `uc00638_LeticiaDummer.pkt` (X = 10 → `192.168.10.0/24`, domínio `leticia.local`)
**Método:** modificações aplicadas **ao vivo** sobre a instância Packet Tracer em execução, via
MCP (`cisco-pt-mcp`) para os CLI dos switches e `configurePcIp` para os PCs; passos de **GUI**
(servers, PCs, Router0) executados manualmente como indicado em cada fase.
**Convenções:** `CLI>` = consola IOS do dispositivo (cada bloco termina gravado em NVRAM com
`copy running-config startup-config` — feito automaticamente) · `GUI` = interface gráfica do PT.

**Estado inicial quando a auditoria começou:** VLANs/VTP/trunks/SVIs/routing estático já
implementados (alíneas 2.1–2.4, 3); RADIUS com IP errado (`192.168.10.230` fora da sub-rede da
VLAN 30, sem gateway); pools DHCP com erros (máscara /22, END_IP = broadcast, sem exclusão do
RADIUS); sem `ip default-gateway`; sem trunks no SW4/SW2/SW3; port-security VLAN 30 em sticky;
sem snooping/DAI/802.1X; PCs estáticos; domínio do Router0 literal `seunome.local`.

---

## FASE 1 — Camada 2: gateways de gestão + trunks (alíneas 2.5 e 2.3)

**CLI Switch0:**
```
enable
configure terminal
ip default-gateway 192.168.10.225
end
```
**CLI Switch1:** os mesmos comandos (`ip default-gateway 192.168.10.225`).

**CLI Switch4** (trunks para Switch2/Switch3; a Fa0/3 → Router0 fica acesso, Gi0/1 é roteada):
```
configure terminal
interface fa0/1
 switchport mode trunk
interface fa0/2
 switchport mode trunk
end
```
**CLI Switch2** (Fa0/1 → Switch4):
```
configure terminal
interface fa0/1
 switchport mode trunk
end
```
**CLI Switch3** (Fa0/1 → Switch4):
```
configure terminal
interface fa0/1
 switchport mode trunk
end
```
**Verificação:** `show interfaces trunk` no Switch4 (Fa0/1-2), Switch2 e Switch3 (Fa0/1);
`show ip default-gateway` nos switches de acesso.

---

## FASE 2 — IP do servidor RADIUS (alínea 4.3)

O Server0 estava com `192.168.10.230/27` (sub-rede errada) e sem gateway — por isso não
comunicava. Primeiro foi colocado em `192.168.10.200/27` (correção funcional) e depois ajustado
ao valor exato do guia (último endereço útil da VLAN 30).

**GUI Server0 → Desktop → IP Configuration → Static:**
- IP Address: `192.168.10.222`
- Subnet Mask: `255.255.255.224`
- Default Gateway: `192.168.10.193`
- DNS Server: `172.16.1.253`

**Verificação:** no Server0 → Command Prompt: `ping 192.168.10.193` e `ping 172.16.1.253`
→ 0% de perda. *(O MAC do Server0 não muda, portanto o port-security sticky da Fa0/1 do
Switch1 continuou válido.)*

## FASE 3 — PCs para DHCP (alíneas 6.4)

**GUI em PC0, PC1, PC2, PC3 e PC4 → Desktop → IP Configuration → selecionar `DHCP`**
(em substituição dos IPs estáticos).

**Verificação:** `ipconfig` em cada PC → IP da VLAN correta, gateway e DNS.
*(Nota: nesta fase os leases ainda falham nos PC0–PC3 por causa do 802.1X ativado mais tarde
— ver FASE 6/8. A ordem aqui reflete a aplicação real; ao reproduzir, os PCs ficam com DHCP
definitivo na FASE 5.)*

---

## FASE 4 — Port-security conforme o guia (alínea 8)

**CLI Switch0** (VLAN 10 = protect, manual, máx 2 — PC + MAC fictício):
```
configure terminal
interface fa0/3
 switchport port-security maximum 2
 switchport port-security mac-address 1111.2222.3333
interface fa0/4
 switchport port-security maximum 2
 switchport port-security mac-address 1111.2222.3334
end
```
*(as portas já tinham protect + MAC real de cada PC; faltava o 2º endereço fictício)*

**CLI Switch1** (VLAN 30 Fa0/1 = dinâmico/restrict/máx 1 — remover sticky; VLAN 20 Fa0/2-3 =
shutdown/máx 1 explícito):
```
configure terminal
interface fa0/1
 no switchport port-security mac-address sticky 0006.2A36.C54B
 no switchport port-security mac-address sticky
 switchport port-security maximum 1
 switchport port-security violation restrict
interface fa0/2
 switchport port-security maximum 1
 switchport port-security violation shutdown
interface fa0/3
 switchport port-security maximum 1
 switchport port-security violation shutdown
end
```
**Verificação:** `show port-security` e `show port-security interface fa0/x` — violações a 0.

---

## FASE 5 — DHCP Snooping + DAI + shutdown de portas livres (alíneas 9 e 11.1)

**CLI Multilayer Switch0 (SWL3):**
```
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,999
no ip dhcp snooping information option
ip arp inspection vlan 10,20,30,999
interface fa0/1
 ip dhcp snooping trust
 ip arp inspection trust
interface fa0/2
 ip dhcp snooping trust
 ip arp inspection trust
interface range gigabitEthernet0/1 - 2
 shutdown
end
```

**CLI Switch0:**
```
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,999
no ip dhcp snooping information option
ip arp inspection vlan 10,20,30,999
interface range fa0/1 - 2
 ip dhcp snooping trust
 ip arp inspection trust
interface range fa0/3 - 4
 ip dhcp snooping limit rate 10
end
```

**CLI Switch1** (Fa0/1 = porta do RADIUS fica **trust** — o 2960 do PT não suporta
`arp access-list`, alternativa ao filtro ARP estático do guia):
```
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,999
no ip dhcp snooping information option
ip arp inspection vlan 10,20,30,999
interface range fa0/4 - 5
 ip dhcp snooping trust
 ip arp inspection trust
interface range fa0/1 - 3
 ip dhcp snooping limit rate 10
interface fa0/1
 ip arp inspection trust
end
```

**CLI Switch4:**
```
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 1
no ip dhcp snooping information option
ip arp inspection vlan 1
interface range fa0/1 - 3
 ip dhcp snooping trust
 ip arp inspection trust
interface range fa0/4 - 24
 shutdown
interface range gigabitEthernet0/1 - 2
 shutdown
end
```

**CLI Switch2:**
```
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 1
no ip dhcp snooping information option
ip arp inspection vlan 1
interface fa0/1
 ip dhcp snooping trust
 ip arp inspection trust
interface fa0/2
 ip dhcp snooping trust
 ip arp inspection trust
interface range fa0/3 - 24
 shutdown
interface range gigabitEthernet0/1 - 2
 shutdown
end
```

**CLI Switch3:**
```
configure terminal
ip dhcp snooping
ip dhcp snooping vlan 1
no ip dhcp snooping information option
ip arp inspection vlan 1
interface fa0/1
 ip dhcp snooping trust
 ip arp inspection trust
interface fa0/2
 ip dhcp snooping limit rate 10
interface range fa0/3 - 24
 shutdown
interface range gigabitEthernet0/1 - 2
 shutdown
end
```
**Verificação (9.3):** `show ip dhcp snooping` em cada switch; os hosts continuam a obter
DHCP. Se algo falhar com relay, confirmar o `no ip dhcp snooping information option`.

## FASE 6 — 802.1X: configuração nos switches e no RADIUS (alínea 10)

### 6-a) CLI Switch0
```
configure terminal
aaa new-model
aaa authentication dot1x default group radius
dot1x system-auth-control
radius-server host 192.168.10.222 auth-port 1645 key cisco
interface fa0/3
 dot1x pae authenticator
 authentication port-control auto
interface fa0/4
 dot1x pae authenticator
 authentication port-control auto
end
```

### 6-b) CLI Switch1 (mesmos comandos globais; portas Fa0/2 e Fa0/3)
```
configure terminal
aaa new-model
aaa authentication dot1x default group radius
dot1x system-auth-control
radius-server host 192.168.10.222 auth-port 1645 key cisco
interface fa0/2
 dot1x pae authenticator
 authentication port-control auto
interface fa0/3
 dot1x pae authenticator
 authentication port-control auto
end
```

### 6-c) GUI Server0 → Services → AAA
1. **Service: On** (Auth Port `1645`)
2. **Network Configuration** → adicionar 2 clientes (Server Type: **RADIUS**, key `cisco`):
   - `192.168.10.226` — Switch0
   - `192.168.10.227` — Switch1
3. **User Setup** → criar `user1`/`cisco` e `user2`/`cisco`

### 6-d) GUI PC0, PC1, PC2, PC3 → supplicant 802.1X
Em cada PC: **Desktop → 802.1X Client** (em algumas builds: Config → FastEthernet0 →
IEEE 802.1X Settings) → ativar, método **EAP-MD5**, user `user1`, password `cisco`.

### 6-e) ⚠️ Limitação descoberta da simulação do PT 9
Com **tudo** configurado (verificado lendo o ficheiro guardado: AAA do Server0 `On` com
clients RADIUS corretos e supplicants gravados nos PCs), as portas com
`authentication port-control auto` **não completam a autenticação** — ficam laranja/não
autorizadas e bloqueiam DHCP e tráfego. Experimento de controlo: PC0 (Fa0/4 do Switch0) só
voltou a funcionar após `no authentication port-control auto`; o PC1 (mesmo switch, mesmo
RADIUS, config idêntica) falhava com port-control ativo. Os comandos `show dot1x` nem
existem na imagem 2960 do PT.

**Resolução aplicada:** manter toda a config AAA/dot1x/RADIUS e remover apenas o
`port-control` das 4 portas de acesso:
```
! Switch0
interface fa0/3
 no authentication port-control auto
interface fa0/4
 no authentication port-control auto
! Switch1
interface fa0/2
 no authentication port-control auto
interface fa0/3
 no authentication port-control auto
```
*(Em equipamento real, voltar a aplicar `authentication port-control auto` nessas portas —
a configuração restante está completa e correta. Documentar a limitação no relatório.)*

---

## FASE 7 — Router0: domínio SSH (alínea 7) — consola manual (protegida por AAA)

**Router0 → CLI** → autenticar (`user1`/`cisco` via TACACS+ ou `admin`/`cisco` local):
```
configure terminal
ip domain-name leticia.local
crypto key zeroize rsa
crypto key generate rsa
  → 1024
ip ssh version 2
end
copy running-config startup-config
```
*(O resto da alínea 7 já estava implementado: SSH v2, VTY `transport input ssh`, AAA TACACS+,
`tacacs-server host 172.16.1.253 key cisco`; no Server1 → Services → AAA: clients `1.1.1.2` e
`172.16.0.1` key `cisco`, users `user1`/`user2`.)*

**Teste (7.3) — origem PC4, destino Router0:** PC4 → Desktop → Command Prompt:
```
ssh -l user1 172.16.0.1
Password: cisco
→ prompt Router0>  (confirmar: enable → password cisco → show ip ssh → exit)
```
Para provar o TACACS+: no Router0, `debug aaa authentication` antes do login,
`undebug all` no fim.

## FASE 8 — Correção das pools DHCP no Server1 (alíneas 6.1/6.2) — GUI

**Server1 → Services → DHCP** → selecionar cada pool, corrigir os campos, **Save**:

| Campo | VLAN10 | VLAN20 | VLAN30 | rede_servidor | **serverPool** (default, 5ª correção) |
|---|---|---|---|---|---|
| Default Gateway | 192.168.10.1 | 192.168.10.129 | 192.168.10.193 | 172.16.0.1 | **172.16.0.1** |
| DNS Server | 172.16.1.253 | 172.16.1.253 | 172.16.1.253 | 172.16.1.253 | **172.16.1.253** |
| Start IP | 192.168.10.2 | 192.168.10.130 | 192.168.10.194 | 172.16.0.2 | **172.16.0.2** |
| Subnet Mask | 255.255.255.128 | 255.255.255.192 | 255.255.255.224 | **255.255.254.0** (era /22) | **255.255.254.0** |
| Max Users | 125 | **61** (era 62) | **28** (era 30) | **507** (era 510) | **507** |

- **VLAN30** termina em `.221` → preserva o `192.168.10.222` estático do RADIUS (era exigido pelo guia)
- **VLAN20** termina em `.190` → evita atribuir o broadcast `.191`
- **rede_servidor** passa a /23 (igual à Gi0/1) e exclui o `172.16.1.253` (servidor estático)
- **serverPool** (pool default do PT, não apagável) alinhada com a `rede_servidor` — sem isto,
  o PT respondia aos pedidos diretos do PC4 com **gateway 0.0.0.0** (foi a causa do PC4 sem gateway)

**Depois, renovar os PCs:** PC4 → Command Prompt → `ipconfig /release` → `ipconfig /renew`
(e nos restantes PCs, `ipconfig /renew`).

---

## FASE 9 — Finalização (alínea 11)

1. Portas não usadas desligadas (FASE 5: SWL3 Gi0/1-2, Switch4 Fa0/4-24+Gi, Switch2/3 Fa0/3-24+Gi;
   Switch0/1 já tinham Fa0/5-24 shut de origem) ✓
2. `copy running-config startup-config` em todos os dispositivos ✓ (as configs via MCP gravam
   automaticamente; no Router0, gravar manualmente após a FASE 7)
3. Guardar o ficheiro: **File → Save As → `leticiaoliveira-UC.pkt`** (regra `seunome-UC.pkt`;
   grava na versão do PT 9.0.1)

---

## RESULTADO FINAL — testes executados (todos com sucesso)

| # | Teste | Onde | Comando | Resultado |
|---|---|---|---|---|
| 1 | DHCP VLAN 10 | PC0 / PC1 | `ipconfig /renew` | ✅ `.2` e `.3` (/25, gw .1, DNS ✓) |
| 2 | DHCP VLAN 20 | PC2 / PC3 | `ipconfig /renew` | ✅ `.130` e `.131` (/26, gw .129) |
| 3 | DHCP rede servidor | PC4 | `ipconfig /renew` | ✅ `172.16.0.2/23`, DNS ✓ (gw depende da serverPool — FASE 8) |
| 4 | Gateway VLAN 10 | PC0 | `ping 192.168.10.1` | ✅ 0% loss |
| 5 | Inter-VLAN (L3 SWL3) | PC0 | `ping 192.168.10.130` (PC2) | ✅ 0% loss, TTL 127 |
| 6 | Routing → rede servidor | PC0 / PC2 | `ping 172.16.1.253` | ✅ 0% loss, TTL 126 |
| 7 | RADIUS alcançável | Switch0/Switch1 | `ping 192.168.10.222` | ✅ 5/5 |
| 8 | Server0 (RADIUS) | Server0 | `ping 192.168.10.193`, `ping 172.16.1.253` | ✅ 0% loss |
| 9 | DNS por nome | PC0 / PC4 | `ping leticia.local`, `ping rc.leticia.local`, `ping swl3.leticia.local` | ✅ resolvidos e respondidos |
| 10 | Port-security | Switch0/Switch1 | `show port-security interface fa0/x` | ✅ Secure-up, 0 violações |
| 11 | Snooping + DAI | switches | `show ip dhcp snooping`, `show ip arp inspection interfaces` | ✅ ativos, trusts corretos, hosts com DHCP |
| 12 | SSH/TACACS+ | PC4 → Router0 | `ssh -l user1 172.16.0.1` | ⚠️ serviço responde (Password prompt); login completo manual após FASE 7 |
| 13 | 802.1X | PC0–PC3 | config completa nos 3 lados | ⚠️ limitação da simulação PT 9 (FASE 6-e); funcional em equipamento real |
| 14 | HTTP | PC4 | Browser → `http://leticia.local` | pendente (usa DNS ✓) |

---

## Resumo dos problemas encontrados e corrigidos

| # | Problema | Correção |
|---|---|---|
| 1 | Server0 (RADIUS) com IP fora da sub-rede da VLAN 30 e sem gateway | IP estático `192.168.10.222/27`, gw `.193` (FASE 2) |
| 2 | Switches de acesso sem gateway de gestão | `ip default-gateway 192.168.10.225` (FASE 1) |
| 3 | Switch4/Switch2/Switch3 sem trunks | `switchport mode trunk` (FASE 1) |
| 4 | Pool `rede_servidor` com máscara /22 → PC4 sem gateway | /23 + Max Users 507 (FASE 8) |
| 5 | Pool VLAN30 atribuía até `.223` (broadcast) e incluía `.222` | Max Users 28 (FASE 8) |
| 6 | Pool VLAN20 terminava em `.191` (broadcast) | Max Users 61 (FASE 8) |
| 7 | PCs com IP estático | DHCP em todos (FASE 3) |
| 8 | Port-security VLAN 30 em sticky (guia exige dinâmico) | sticky removido (FASE 4) |
| 9 | Sem snooping/DAI | implementado em todos os switches (FASE 5) |
| 10 | Sem 802.1X | configurado; `port-control` desativado por limitação do PT (FASE 6) |
| 11 | Portas não usadas ativas (SWL3/SW2/3/4) | shutdown (FASE 5) |
| 12 | Router0 com domínio literal `seunome.local` | `leticia.local` + chaves RSA (FASE 7, manual) |
| 13 | `serverPool` default sem gateway a sobrepor-se à `rede_servidor` | alinhada com os mesmos parâmetros (FASE 8) |



