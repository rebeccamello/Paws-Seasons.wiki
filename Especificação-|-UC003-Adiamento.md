Especificação do processo de Adiamento de um agendamento.

Aluna: Nathalia do Valle Papst


![](https://https://imgur.com/U6BB4I7.png)

----------

### Casos de Adiamento do agendamento - Visão do cliente ###
<br>

|               |                        Adiamento                       |
|---------------|--------------------------------------------------------|
| Identificador |                          UC003                         |
|     Nome      |                        Adiamento                       |
|    Atores     | Principal: Cliente <br> Secundário: Gerente e Cuidador | 
|    Sumário    | Permitir que o cliente adie um agendamento previamente realizado. |
|  Complexidade |                          Média                         |
| Pré-Condições | Cliente deve já ter feito um agendamento para seu animal e consultado suas informações. |
| Pós-Condições | Informações da nova data do agendamento são armazenadas. <br> Gerente e cuidadores são notificados. |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

<br>

----------

### Fluxo Principal ###
<br>

| Ações do Ator | Ações do Sistema |
|---------------|------------------|
| 1 - Cliente consulta agendamento feito; | 2 - Sistema exibe as informações do agendamento; |
| 3 - Cliente solicita o adiamento; | 4 - Sistema verifica se o pedido de adiamento é possível; <br><br> 5 - Sistema exibe as datas disponíveis para o adiamento; |
| 6 - Cliente escolhe uma nova data; | 7 - Sistema atualiza o banco com as novas informações; <br><br> 8 - Sistema notifica o gerente e cuidador da mudança; <br><br> 9 - Sistema notifica o cliente que o adiamento foi possível;

<br>  

----------

### Fluxo Alternativo - Passo 5 - Pedido de adiamento não é possível ###
<br>

| Ações do Ator | Ações do Sistema |
|---------------|------------------|
|               | 5 - Sistema notifica o cliente que o adiamento não é possível |

<br>

----------