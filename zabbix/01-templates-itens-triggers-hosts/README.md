# Templates, itens, triggers e hosts

Monitoramento montado do zero no Zabbix: templates, itens, triggers, host, gráficos e macros.

| Item | O que foi feito | Evidência |
|---|---|---|
| Template | Criado o template de monitoramento de SSH | `prints/template-ssh-configuracao.png`, `prints/template-ssh-tags.png`, `prints/template-ssh-lista.png` |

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
