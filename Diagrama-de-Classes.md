## Diagrama ##

![](https://i.imgur.com/dWJaW4l.png)

------------------------------------

## Dicionário ##

### Classe Pessoa ###
A Classe Pessoa é a classe-mãe de todos os atores do sistema (cliente, gerente, e cuidadores). Ela possui o método _modifica_perfil()_ para que os atores possam mudar informações de seus perfis no sistema.

![](https://i.imgur.com/LdkMVly.png)


### Classe Cliente ###
Classe-filha de Pessoa, portanto herda seus atributos e métodos. Além disso, possui os métodos:
*  _Adicionar_animal()_, para adicionar um animal ao seu perfil (objeto da classe Animal); 
* _Fazer_agend()_, para realizar um agendamento (objeto da classe Agendamento); 
* _Adiar_agend()_, para modificar um agendamento existente; 
* _Cancelar_agend()_, para cancelar um agendamento previamente feito; 
* _Consulta_infos_agend()_, para consultar as informações dos seus agendamentos feitos.

### Classe Gerente ###
Classe-filha de Pessoa, portanto herda seus atributos e métodos. Além disso, possui os métodos:
* _Consulta_todos_agend()_, para que o gerente possa consultar informações sobre todos os agendamentos do negócio;
* _Atribui_cuidad()_, para que o gerente possa atribuir um ou mais cuidadores a um determinado agendamento;
* _Modifica_cuidad()_, para que o gerente possa modificar o(s) cuidador(es) atribuído(s) a um agendamento;
* _Faz_reembolso()_, para que o gerente possa reembolsar (quando aprovado pelo sistema) clientes que solicitaram o cancelamento de seus agendamentos;
* _Confirmar_pag()_, para que o gerente confirme o pagamento realizado pelo cliente.

### Classe Cuidador ###
Classe-filha de Pessoa, portanto herda seus atributos e métodos. Além disso, possui os métodos:
* _Consulta_agend_atrib()_, para que o cuidador possa consultar informações sobre os agendamentos a que está atribuído.

### Classe Pagamento ###
Essa classe contém atributos referentes ao pagamento que o cliente deverá fazer de acordo com informações do período da estadia do seu agendamento e do animal atrelado a ele. Esse pagamento será confirmado pelo ator Gerente.

![](https://i.imgur.com/krEqIF4.png)

### Classe Reembolso ###
Classe a que se refere ao valor que, se aprovado pelo sistema, será reembolsado ao cliente em caso de cancelamento do agendamento.

![](https://i.imgur.com/3BqHGQf.png)

### Classe Agendamento ###
Classe com as informações de período da estadia do animal e o valor que tal estadia custará.

![](https://i.imgur.com/7jW1uSD.png)

### Classe Animal ###
Essa classe guarda informações necessárias para a cobrança da estadia e para o devido cuidado do animal de determinado cliente.

![](https://i.imgur.com/azP4Bfy.png)