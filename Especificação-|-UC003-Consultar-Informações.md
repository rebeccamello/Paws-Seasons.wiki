Especificação do processo de Consultar Informações
<br><br>
Aluna: Nathalia Papst
<br><br>

![](https://imgur.com/lDRvJUn.png)

------------

### Casos de Solicitação de Consulta de Informações - Visão do Cuidador
<br>

|            | Consulta de Informações |
|------------|-------------------------|
| Identificador| UC003 |
| Atores | Principal: Cuidador <br> Secundário: Gerente |
| Sumário | Permitir que o cuidador consulte suas informações e escolher se deseja cancelar alguma ou não |
| Complexidade | Média |
| Pré-Condições | Cuidador deve estar atribuído a ao menos um agendamento |
| Pós-Condições | Cuidador verificou suas atribuições ou Cancelou sua atribuição a um agendamento <br> Gerente é notificado |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |
<br>

--------------

### Fluxo Principal - Visão do Cuidador
<br>

| Ações do Ator | Ações do Sistema |
|---------------|------------------|
| 1 - Cuidador solicita a consulta de informações | 2 - Sistema exibe as informações solicitadas |
| 3 - Cuidador verifica as informações dos seus agendamentos |   
<br>

-----------------

### Fluxo Alternativo - Visão do Cuidador: Passo 3 - Cuidador verifica as informações dos seus agendamentos
<br>

| Ações do Ator | Ações do Sistema |
|---------------|------------------|
|               | 4 - Sistema pergunta ao cuidador se ele deseja cancelar sua presença em um agendamento |
| 5 - Solicita o cancelamento |    |
<br>

-----------------


