# Cálculo VLSM

## Passos:
1. Ordene as VLANs da maior para a menor necessidade de hosts antes de calcular.
2. Calcule **bits de host**
3. CIDR
4. Máscara
5. Salto e VLANs


<br>

## 1. Ordenar as VLANs
A partir da **Maior** quantidade de hosts para a **Menor** quantidade.

<br> 

## 2. Bits de Host

| QTDe SUBREDEs | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 |
|--|--|--|--|--|--|--|--|--|--|
| HOSTS | 256 | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| BITS DE HOST| 8 | 7| 6 | 5 | 4 | 3 | 2 | 1 | 0 | 
| MÁSCARA| /24 | /25 | /26  | /27 | /28 | /29 | /30 | /31 | /32 |

<br>

**Exemplo:**
| Hosts Necessários | Bits (h) | 2^h - 2 |
|--|--|--|
| 120 + 2 = 122 | 7 | 2^7 = 128 - 2 -> 126 |
| 32 + 2 = 34 | 6 | 2^6 = 64 - 2 -> 62 |
| 6 + 2 = 8 | 3 | 2^3 = 8 - 2 -> 6 |

<br>

## 3. CIDR

CIDR = `32 - h`

exemplo: 

`h = 6`

`32 - 6 = /26`
<br>

## 4. Máscara

Converter o CIDR
| Bits | CIDR | Máscara decimal | redes / binário |
|--|--|--|--|
| 8 + 8 + 8 + 0 = | /24 | 255.255.255.0 | 00000000 = 0  | 
| 8 + 8 + 8 + 1 = | /25 | 255.255.255.128 | 10000000 = 0 + 128 |
| 8 + 8 + 8 + 2 = | /26 | 255.255.255.192 | 11000000 = 128 + 64 | 
| 8 + 8 + 8 + 3 = | /27 | 255.255.255.224 | 11100000 = 192 + 32 | 
| 8 + 8 + 8 + 4 = | /28 | 255.255.255.240 | 11110000 = 224 + 16 |
| 8 + 8 + 8 + 5 = | /29 | 255.255.255.248 | 11111000 = 240 + 8 |
| 8 + 8 + 8 + 6 = | /30 | 255.255.255.252 | 11111100 = 248 + 4 |
| 8 + 8 + 8 + 7 = | /31 | 255.255.255.254 | 11111110 = 252 + 2 | 
| 8 + 8 + 8 + 8 = | /32 | 255.255.255.255 | 11111111 = 254 + 1 |

<br>

## 5. Salto e VLANs

**Primeira VLAN:** IP recebido (ex: 192.168.10.0)
**Próximas VLANs:** rede_anterior + salto anterior

**SALTO:**
Tamanho do bloco => `2^h`

**Exemplo:**
| IP | 189.200.50.0 /26 | 4 subredes |
|--|--|--|
| Rede A | 189.200.50.0 | ip recebido = primeira rede |
| Rede B | 189.200.50.**64** [0 + 64] | ip reebido + salto |
| Rede C | 189.200.50.**128** [64+64] | ip anterior + salto atual |
| Rede D | 189.200.50.**192** [128+64] | ip anterior + salto atual |

<br>

**Intervalo de Redes:**
| subrede | ip rede | primeiro ip disponível | último ip | Broadcast |
|--|--|--|--|--|
| Rede A | 189.200.50.0 |  189.200.50.1 |  189.200.50.62 |  189.200.50.63 |
| Rede B | 189.200.50.64 |  189.200.50.65 |  189.200.50.126 |  189.200.50.127 |
| Rede C | 189.200.50.128 |  189.200.50.129 |  189.200.50.190 |  189.200.50.191 |
| Rede D |  189.200.50.192 |  189.200.50.193 |  189.200.50.255 |  189.200.50.256 | 

<br>

__________________________

## Tabela Rápida de Referência

| Hosts | h | CIDR | Máscara | Salto |
|-------|---|------|---------|-------|
| 2 | 2 | /30 | 255.255.255.252 | 4 |
| 6 | 3 | /29 | 255.255.255.248 | 8 |
| 14 | 4 | /28 | 255.255.255.240 | 16 |
| 30 | 5 | /27 | 255.255.255.224 | 32 |
| 62 | 6 | /26 | 255.255.255.192 | 64 |
| 126 | 7 | /25 | 255.255.255.128 | 128 |
| 254 | 8 | /24 | 255.255.255.0 | 256 |

## Exemplo: 172.16.10.0/24 → 4 VLANs

| VLAN | Hosts | CIDR | IP Rede | 1º Válido | Últ. Válido | Broadcast |
|------|-------|------|---------|-----------|-------------|-----------|
| Vendas (50) | 50 | /26 | 172.16.10.0 | .1 | .62 | .63 |
| Engenharia (20) | 20 | /27 | 172.16.10.64 | .65 | .94 | .95 |
| Gestão (10) | 10 | /28 | 172.16.10.96 | .97 | .110 | .111 |
| Link Roteamento (2) | 2 | /30 | 172.16.10.112 | .113 | .114 | .115 |

---

**Dica:** Some o *Salto* da VLAN anterior ao IP de Rede dela para obter o IP de Rede da próxima.



_________________________________________________________________


## Exemplo Prático: Bloco Base 172.16.10.0/24 para 4 VLANs

Suponha que recebe o bloco `172.16.10.0/24` e precisa de criar 4 VLANs com os seguintes requisitos:

* **VLAN 10 (Vendas):** 50 hosts

* **VLAN 20 (Engenharia):** 20 hosts

* **VLAN 30 (Gestão):** 10 hosts

* **VLAN 40 (Link de Roteamento):** 2 hosts

### Passo 1 & 2: Ordenar e Calcular Bits ($h$), CIDR e Salto

| HOSTS | 256 | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|--|--|--|--|--|--|--|--|--|--|
| BITS DE HOST| 8 | 7| 6 | 5 | 4 | 3 | 2 | 1 | 0 | 

#### 1ª VLAN — VLAN 10 (50 hosts)

* **Fórmula:**
  
`2^h - 2 = 50`

`2^6 - 2 = 62 hosts válidos | h = 6 bits `

* **CIDR:** 32 - 6 = /26

* **Máscara:** `255.255.255.192`

* **Salto:** 2^6 = /64

#### 2ª VLAN — VLAN 20 (20 hosts)

* **Fórmula:**
  
`2^h - 2 = 20`

`2^5 - 2 = 30\hosts válidos | h = 5 bits`

* **CIDR:** 32 - 5 = /27

* **Máscara:** `255.255.255.224`

* **Salto:** $2^5 = 32

#### 3ª VLAN — VLAN 30 (10 hosts)

* **Fórmula:**
  
`2^h - 2 = 10`
  
`2^4 - 2 = 14 hosts válidos | h = 4 bits`

* **CIDR:** 32 - 4 = /28

* **Máscara:** `255.255.255.240`

* **Salto:** 2^4 = 16

#### 4ª VLAN — VLAN 40 (2 hosts)

* **Fórmula:**

`2^h - 2 = 2`

`2^2 - 2 = 2  hosts válidos | h = 2 bits`

* **CIDR:** 32 - 2 = /30

* **Máscara:** `255.255.255.252`

* **Salto:** 2^2 = 4

### Passo 3 & 4: Mapeamento Completo de Endereços

Começando do IP base `172.16.10.0` e somando os saltos:

| **VLAN**  | **Demanda** | **Salto** |  **IP de Rede**  | **IPs válidos** | **IP de Broadcast** | **Máscara / CIDR** | 
|:--------|:--------:|:-:|:--------:|:--------:|:--------:| --------:|
| **VLAN 10** | 50 hosts | 64 | `172.16.10.0`   | `.1` a `.62`      | `.63`     | `255.255.255.192` (`/26`) | 
| **VLAN 20** | 20 hosts | 32 | `172.16.10.64`  | `.65` a `.94`      | `.95`   | `255.255.255.224` (`/27`) | 
| **VLAN 30** | 10 hosts | 16 | `172.16.10.96`  | `.96` a `.110`    |  `.111`   | `255.255.255.240` (`/28`) | 
| **VLAN 40** | 2 hosts | 4 | `172.16.10.112` | `.113` a `.114`     | `.115`   | `255.255.255.252` (`/30`) | 
