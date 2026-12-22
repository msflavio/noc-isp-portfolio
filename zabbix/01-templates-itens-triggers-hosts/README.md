# Templates, itens, triggers e hosts

Monitoramento montado do zero no Zabbix: template, item, mapeamento de valor, trigger, host e validação do disparo.

| Item | O que foi feito | Evidência |
|---|---|---|
| Template | Criado o template de monitoramento de SSH | `prints/template-ssh-configuracao.png`, `prints/template-ssh-tags.png`, `prints/template-ssh-lista.png` |
| Item | Criado o item que verifica se o serviço SSH responde | `prints/item-ssh-configuracao.png`, `prints/item-ssh-tags.png`, `prints/item-ssh-lista.png` |
| Mapeamento de valor | Criado o mapeamento `0 = Down` e `1 = Up` e aplicado ao item | `prints/template-ssh-value-mapping.png`, `prints/item-ssh-mapeamento.png` |
| Trigger | Criada a trigger que dispara quando o SSH fica inativo por 3 coletas consecutivas | `prints/trigger-ssh-configuracao.png`, `prints/trigger-ssh-expressao.png`, `prints/trigger-ssh-tags.png`, `prints/trigger-ssh-lista.png` |
| Host | Criado o host `Linux Teste`, vinculado ao template e monitorado via Zabbix agent em `127.0.0.1:10050` | `prints/host-ssh-configuracao.png`, `prints/host-ssh-lista.png`, `prints/host-ssh-dados-recentes.png`, `prints/host-ssh-valores-recentes.png` |
| Teste da trigger | Serviço SSH parado com `systemctl stop sshd` para validar o disparo após 3 coletas `0` e restaurado depois | `prints/host-ssh-simulacao-parada.png`, `prints/host-ssh-valores-down.png`, `prints/host-ssh-trigger-disparada.png`, `prints/host-ssh-detalhes-evento.png` |

## Template: monitoramento de SSH

Um template é o modelo que reúne itens, triggers e gráficos e é aplicado aos hosts que serão monitorados. Em vez de configurar cada host, configuro o modelo uma vez e vinculo os hosts a ele.

Caminho: **Data collection > Templates > Create template**.

| Campo | Valor | Para que serve |
|---|---|---|
| Template name | `Status SSH` | Identificador único do template |
| Visible name | `Monitoramento do SSH` | Nome exibido nas listas (opcional) |
| Templates | (nenhum) | Templates vinculados a este; este não herda de nenhum |
| Template groups | `SSH` (grupo novo) | Organiza os templates e é obrigatório |
| Description | `Monitoramento do SSH` | Descrição livre |
| Tags | `Serviços de Rede` = `SSH` | Etiquetas usadas para filtrar e correlacionar eventos |

A aba **Macros** guarda variáveis que substituem um valor fixo nos itens e triggers. Neste template ainda não há macros.

![Configuração do template](prints/template-ssh-configuracao.png)

![Tags do template](prints/template-ssh-tags.png)

Como a lista de templates é grande, filtrei pelo nome (`ssh`) para localizar o que criei.

![Template na lista, filtrado por nome](prints/template-ssh-lista.png)

## Item: status do serviço SSH

O item define o que será coletado. Sem ao menos um item o template não monitora nada. Criei o item no template, e não em um host, para que valha para todo host vinculado a ele.

Caminho: **Data collection > Templates > Monitoramento do SSH > Items > Create item**.

| Campo | Valor | Para que serve |
|---|---|---|
| Name | `Processo ssh` | Nome do item |
| Type | `Zabbix agent` | Forma de coleta. O `Simple check` também funcionaria aqui |
| Key | `net.tcp.service[ssh]` | O que será coletado: testa se o serviço TCP responde |
| Type of information | `Numeric (unsigned)` | O retorno é um número inteiro sem sinal (0 ou 1) |
| Units | (vazio) | Não se aplica a um valor 0/1 |
| Update interval | `10s` | De quanto em quanto tempo o Zabbix coleta |
| Timeout | `Global` (3s) | Tempo máximo de espera pela resposta |
| History | `31d` | Por quanto tempo guarda cada valor coletado |
| Trends | `365d` | Por quanto tempo guarda as médias por hora |
| Value mapping | `Status Serviço` | Mostra o valor 0/1 como Down/Up (próxima seção) |
| Description | `Monitoramento do status do serviço SSH na porta 22` | Explica o que o item faz |

A chave `net.tcp.service[ssh]` usa a porta padrão do SSH (22). Se o serviço rodar em outra porta, a porta é informada na chave: `net.tcp.service[ssh,,2222]`. O retorno é `1` quando o serviço responde e `0` quando não responde.

A aba **Tags** do item mostra a tag `Serviços de Rede` = `SSH`, herdada do template.

![Configuração do item](prints/item-ssh-configuracao.png)

![Tags do item](prints/item-ssh-tags.png)

![Item criado na lista de itens do template](prints/item-ssh-lista.png)

## Mapeamento de valor

O item retorna `0` ou `1`, e um número solto não diz o estado do serviço. O mapeamento de valor traduz o número para um texto. Ele é criado no template, na aba **Value mapping**, e serve para qualquer serviço que esteja funcionando ou não.

| Tipo | Valor | Mapeado para |
|---|---|---|
| equals | `0` | `Down` |
| equals | `1` | `Up` |

Nome do mapeamento: `Status Serviço`.

![Criação do mapeamento de valor](prints/template-ssh-value-mapping.png)

Depois de criado, voltei ao item, selecionei o mapeamento no campo **Value mapping** e atualizei.

![Item com o mapeamento aplicado](prints/item-ssh-mapeamento.png)

## Trigger: serviço SSH inativo

A trigger é o disparo/alerta gerado quando uma condição é atingida. Ela é criada no template com base em um item já existente. Enquanto o SSH estiver respondendo (`1`), nada acontece; quando falhar (`0`) de forma consecutiva, o Zabbix gera um problema com nível de severidade.

Caminho: **Data collection > Templates > Monitoramento do SSH > Triggers > Create trigger**.

| Campo | Valor | Para que serve |
|---|---|---|
| Name | `O serviço do SSH está inativo em {HOST.NAME}` | Nome do alerta. `{HOST.NAME}` é uma macro nativa substituída pelo nome do host |
| Event name | (mesmo do Name) | Nome do evento gerado |
| Severity | `Average` (Média) | Nível de criticidade do problema |
| Expression | `max(/Status SSH/net.tcp.service[ssh],#3)=0` | Condição para disparar o alerta |
| Allow manual close | Marcado | Permite encerrar o problema manualmente |
| Enabled | Marcado | Mantém a trigger ativa |
| Tags | `SSH` = `Down` | Etiqueta usada para filtrar e correlacionar eventos |

A expressão usa a função `max` sobre as últimas 3 coletas (`#3`). Na configuração do template ela aparece com o nome técnico (`Status SSH`); quando avaliada no evento do host, o Zabbix exibe no contexto do host (`Linux Teste`). Como o item só retorna `0` ou `1`, `max(...,#3)=0` significa que as 3 últimas leituras foram `0` (serviço fora do ar). Exigir 3 falhas seguidas evita falsos positivos com uma oscilação isolada.

![Configuração da trigger](prints/trigger-ssh-configuracao.png)

![Expressão da trigger](prints/trigger-ssh-expressao.png)

![Tags da trigger](prints/trigger-ssh-tags.png)

![Trigger criada na lista do template](prints/trigger-ssh-lista.png)

## Host: Linux Teste

O host é o alvo monitorado. Para não depender de outra máquina, usei o próprio servidor Zabbix (`127.0.0.1`), que já tem o agente instalado e funcionando. Ao vincular o template `Monitoramento do SSH`, todos os itens e triggers criados nele passam a valer para este host automaticamente.

Caminho: **Data collection > Hosts > Create host**.

| Campo | Valor | Para que serve |
|---|---|---|
| Host name | `Linux Teste` | Nome técnico do host |
| Visible name | `Linux Teste` | Nome exibido nas telas |
| Templates | `Monitoramento do SSH` | Traz para o host os itens e triggers do template |
| Host groups | `Linux servers` | Grupo obrigatório para organizar o host |
| Interfaces | Agent — IP `127.0.0.1`, porta `10050` | Como o Zabbix coleta os dados (via agente, no próprio localhost) |
| Monitored by | `Server` | Quem faz a coleta |
| Enabled | Marcado | Host ativo para monitoramento |

![Configuração do host](prints/host-ssh-configuracao.png)

Depois de alguns minutos o host fica disponível (ícone `ZBX` verde) e os dados começam a chegar. A tag `Serviços de Rede: SSH` aparece herdada do template.

![Host na lista, habilitado e disponível](prints/host-ssh-lista.png)

Em **Monitoring > Latest data**, filtrado por `Linux Teste`, o item `Processo ssh` aparece com a última checagem recente e o valor `Up (1)`, mostrando o mapeamento de valor em ação.

![Dados recentes do item Processo ssh](prints/host-ssh-dados-recentes.png)

Ao abrir o gráfico/valores recentes do item, dá para ver as leituras a cada 10 segundos, todas como `Up (1)`, confirmando que a coleta e o mapeamento estão funcionando.

![Valores recentes do item Processo ssh](prints/host-ssh-valores-recentes.png)

## Teste da trigger

Para validar a trigger, parei o serviço SSH no host monitorado com `systemctl stop sshd` (cuidado: se a sessão for via SSH, a conexão cai). A cada 10s o item retorna `0`/`Down`; após 3 coletas consecutivas com `0`, a trigger dispara.

![Simulação de parada do serviço SSH](prints/host-ssh-simulacao-parada.png)

Com o serviço parado, o histórico do item passa a mostrar `Down (0)`.

![Valores recentes do item durante a queda do SSH](prints/host-ssh-valores-down.png)

Em **Monitoring > Problems** (e no dashboard **Global view**), o problema aparece com o nome `O serviço do SSH está inativo em Linux Teste`, severidade `Average`, duração e as tags `Serviços de Rede: SSH` e `SSH: Down`.

![Trigger disparada no dashboard](prints/host-ssh-trigger-disparada.png)

Ao abrir o evento, a tela **Event details** mostra:

- **Trigger details:** host `Linux Teste`, severidade `Average`, expressão `max(/Linux Teste/net.tcp.service[ssh],#3)=0`, `Allow manual close: Yes`, `Enabled: Yes`.
- **Event details:** `Operational data: Down (0)`, `Acknowledged: No`, tags `Serviços de Rede: SSH` e `SSH: Down`, `Rank: Cause`.
- **Actions:** nenhuma ação configurada ainda (sem envio de e-mail/Telegram nesta etapa).
- **Event list:** status `PROBLEM` com duração crescente.

![Detalhes do evento da trigger](prints/host-ssh-detalhes-evento.png)

Depois do teste, restaurei o serviço com `systemctl start sshd`; as coletas voltam a retornar `1`/`Up` e o problema é encerrado.