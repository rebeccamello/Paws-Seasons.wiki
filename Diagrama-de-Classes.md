## Diagrama ##

![](https://i.imgur.com/Nkgd5Gj.png)

------------------------------------

## Dicionário ##

### Classe Usuário ###
A Classe Usuário é a classe-mãe de todos os atores do sistema (cliente, gerente, e cuidadores).

![](https://i.imgur.com/L9ipw6l.png)


### Classe Cliente ###
Classe-filha de Usuário, portanto herda seus atributos.

### Classe Gerente ###
Classe-filha de Usuário, portanto herda seus atributos.

### Classe Cuidador ###
Classe-filha de Usuário, portanto herda seus atributos. Além disso, possui o atributo Turno:

![](https://i.imgur.com/vrvIBd2.png)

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