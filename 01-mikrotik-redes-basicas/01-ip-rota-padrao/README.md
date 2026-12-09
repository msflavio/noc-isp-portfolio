# 01 — MikroTik CHR: Endereçamento IP e Rota Padrão

Configuração manual de IP e rota padrão em um **MikroTik CHR** rodando no **EVE-NG**.

## Ambiente

| Item | Valor |
|---|---|
| Virtualização | VMware Workstation + EVE-NG |
| Roteador | MikroTik CHR — RouterOS 6.48.6 |
| Rede | `192.168.145.0/24` |
| IP do CHR (`ether1`) | `192.168.145.200/24` |
| Gateway | `192.168.145.2` |

## Topologia

```
Internet
   │
Gateway (192.168.145.2)
   │
[Net] Cloud do EVE-NG
   │
ether1 — MikroTik CHR (192.168.145.200/24)
```

## Passo a passo

### 1. Endereço IP na `ether1`

```
/ip address add interface=ether1 address=192.168.145.200/24
/ip address print
```

Ao adicionar o IP, o RouterOS cria sozinho a rota conectada **DAC `192.168.145.0/24`**.

![IP configurado](01-ip-cli.png)

### 2. Teste sem rota padrão

```
/ping 8.8.8.8 count=3
```

Resultado: `no route to host`. O roteador só conhece a rede `192.168.145.0/24` e não tem para onde enviar pacotes destinados a outras redes.

![Ping sem rota](02-ping-sem-rota.png)

### 3. Rota padrão

```
/ip route add gateway=192.168.145.2
/ip route print
```

Sem `dst-address`, o RouterOS assume `0.0.0.0/0`. A rota fica **AS** (ativa, estática) e o gateway **reachable** pela `ether1`.

![Rota padrão](03-rota-estatica-ativa.png)

### 4. Validação

```
/ping 8.8.8.8 count=7
```

Resultado: 7/7 respostas, 0% de perda, ~24 ms.

![Ping após rota](04-ping-apos-rota.png)

## Aprendizados

- O IP define em qual rede o roteador está; a rota define para quem ele entrega o tráfego destinado a outras redes.
- O gateway precisa estar em uma rede diretamente conectada (rota DAC), senão a rota fica inativa.
- `no route to host` indica que não existe rota ativa para o destino.
