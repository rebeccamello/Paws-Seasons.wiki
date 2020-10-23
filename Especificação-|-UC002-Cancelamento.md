Especificação do processo de Cancelamento de agendamento

Aluna: Rebecca Mello


![](https://i.imgur.com/dXpVh9z.png)

----------

### Casos de Cancelamento de agendamento - Visão do cliente ###
|   | Cancelamento |
| ------- | ------------ |
| Identificador | UC002 |
| Nome | Cancelamento |
| Atores | Principal: Cliente <br> Secundário: Gerente e Cuidador |
| Sumário | Permitir que o cliente cancele um agendamento previamente feito |
| Complexidade | Média| 
| Pré-condições | Cliente deve já ter feito um agendamento para seu animal e consultado suas informações |
| Pós-condições | Agendamento é cancelado <br> Gerente e cuidador são notificados <br> Caso o pedido de cancelamento tenha sido feito até três dias antes da estadia, há o reembolso de 100% do valor cobrado. <br> Caso o contrário, não há reembolso|
| Pontos de inclusão | Não há |
| Pontos de extensão | Não há | 

-----------

### Fluxo Principal ###

|  Ações do Ator | Ações do Sistema |
| ------- | ------------ |
| 1 - Cliente consulta agendamento feito | 2 - Sistema exibe as informações do agendamento |
| 3 - Cliente solicita o cancelamento | 4 - Sistema notifica cuidador do cancelamento <br> 5 - Sistema verifica se é possível o reembolso <br> 6 - Sistema aprova o reembolso do cliente <br> 7 - Sistema notifica o cliente  |
| 8 - Gerente realiza o reembolso de 100% do valor | 9 - Notifica o cliente com as informações do reembolso |

-----------

### Fluxo Alternativo - Passo 6 - Pedido de cancelamento realizado com menos de três dias de antecedência à reserva inicial ###

|  Ações do Ator | Ações do Sistema |
| ------- | ------------ |
|  | 6 - Reprova o reembolso do cliente <br> 7 - Notifica o gerente <br> 8 - Notifica o cliente que seu reembolso foi reprovado |
