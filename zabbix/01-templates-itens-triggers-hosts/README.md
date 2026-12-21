# Templates, itens, triggers e hosts

Monitoramento montado do zero no Zabbix: template, item, mapeamento de valor e trigger.

| Item | O que foi feito | Evidência |
|---|---|---|
| Template | Criado o template de monitoramento de SSH | `prints/template-ssh-configuracao.png`, `prints/template-ssh-tags.png`, `prints/template-ssh-lista.png` |
| Item | Criado o item que verifica se o serviço SSH responde | `prints/item-ssh-configuracao.png`, `prints/item-ssh-tags.png`, `prints/item-ssh-lista.png` |
| Mapeamento de valor | Criado o mapeamento `0 = Down` e `1 = Up` e aplicado ao item | `prints/template-ssh-value-mapping.png`, `prints/item-ssh-mapeamento.png` |
| Trigger | Criada a trigger que dispara quando o SSH fica inativo por 3 coletas consecutivas | `prints/trigger-ssh-configuracao.png`, `prints/trigger-ssh-expressao.png`, `prints/trigger-ssh-tags.png`, `prints/trigger-ssh-lista.png` |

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

A expressão usa a função `max` sobre as últimas 3 coletas (`#3`). Em vez do nome do host, ela usa o nome do template (`Status SSH`), e não o nome visível. Como o item só retorna `0` ou `1`, `max(...,#3)=0` significa que as 3 últimas leituras foram `0` (serviço fora do ar). Exigir 3 falhas seguidas evita falsos positivos com uma oscilação isolada.

![Configuração da trigger](prints/trigger-ssh-configuracao.png)

![Expressão da trigger](prints/trigger-ssh-expressao.png)

![Tags da trigger](prints/trigger-ssh-tags.png)

![Trigger criada na lista do template](prints/trigger-ssh-lista.png)