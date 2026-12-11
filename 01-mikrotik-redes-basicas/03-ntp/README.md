# 03 — MikroTik CHR: Sincronização de Hora com NTP

Sincronização do relógio do **MikroTik CHR** com os servidores públicos do **NTP.br** e ajuste do fuso horário para `America/Sao_Paulo`.

## Ambiente

| Item | Valor |
|---|---|
| Virtualização | VMware Workstation + EVE-NG |
| Roteador | MikroTik CHR — RouterOS 6.48.6 |
| Acesso | Winbox — `192.168.145.200` |
| Servidores NTP | `200.160.7.186` (a.st1.ntp.br) e `186.192.158.147` (c.st1.ntp.br) |
| Protocolo | NTP — UDP 123 |

## Passo a passo

### 1. Hora errada

Sem sincronização, o relógio do roteador mostrava **17:15** quando a hora local era 14:15. Ele estava em UTC, três horas à frente do horário de Brasília.

![Hora errada](01-hora-errada.png)

### 2. Servidores do NTP.br

O NTP.br, mantido pelo NIC.br junto com o Observatório Nacional, publica servidores sincronizados com a Hora Legal Brasileira, em IPv4 e IPv6.

![Servidores NTP.br](02-servidores-ntp-br.png)

### 3. SNTP Client

Em **System > SNTP Client**, com `Enabled` marcado, o servidor primário e o secundário configurados. O status confirma a sincronização: `Active Server` e `Last Update From` em `200.160.7.186`, última atualização há 4 segundos e ajuste de 625 µs.

![SNTP Client](03-sntp-client.png)

### 4. Fuso horário

O NTP entrega a hora em UTC, e o fuso converte para o horário local. Em **System > Clock**, `Time Zone Name` em `America/Sao_Paulo` (GMT -03:00). Depois de aplicar, o relógio passou a mostrar **14:24**, o horário correto.

![Fuso horário](04-time-zone.png)

## Comandos equivalentes (CLI)

```
/system ntp client set enabled=yes primary-ntp=200.160.7.186 secondary-ntp=186.192.158.147
/system clock set time-zone-name=America/Sao_Paulo
/system ntp client print
/system clock print
```

## Aprendizados

- Hora certa é requisito para logs, certificados, backups agendados e correlação de eventos entre equipamentos.
- O NTP sincroniza em UTC; o fuso horário é configuração local de cada equipamento.
- Dois servidores evitam que o relógio fique sem referência se um deles cair.
- A sincronização depende de saída para a internet e de UDP 123 liberado no firewall.