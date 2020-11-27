Aluna: Rebecca Mello dos Santos

TIA: 31911161

Especificação do processo de atribuição ou mudança de cuidador de determinado agendamento.

![](https://i.imgur.com/9S1syBk.png)

------------
## Casos de Controlar Agendamentos - Visão do gerente
| | Controlar Agendamentos |
|--|-----------------------|
| Identificador | UC002|
| Nome | Controlar Agendamentos|
| Atores | Principal: Gerente <br> Secundário: Cuidador|
| Sumário| Permitir que o gerente consulte informações do agendamento e atribua ou modifique cuidador(es) a ele|
| Complexidade| Baixa|
| Pré-Condições| Deve haver pelo menos um agendamento feito por um cliente|
| Pós-Condições| Informações são armazenadas <br> Cuidador é notificado|
| Ponto de Inclusão | Não há|
| Ponto de Extensão | Não há|

-----------
## Fluxo principal

| Ações do Ator| Ações do Sistema|
|--|-----------------------|
| 1 - Gerente solicita acesso a lista de agendamentos <br> 3 - Gerente solicita mais detalhes do agendamento <br> 5 - Gerente solicita a atribuição/modificação do(s) cuidador(es) do agendamento <br> 7 - Gerente atribui/modifica o(s) cuidador(es) para o agendamento| 2 - Sistema exibe lista de agendamentos <br> 4 - Sistema exibe informações do agendamento (informações do animal, do cliente, data/hora e cuidador) <br> 6 - Sistema exibe lista de cuidadores disponíveis <br> 8 - Sistema mostra o agendamento com as mudanças de informações <br> 9 - Sistema notifica cuidador|
