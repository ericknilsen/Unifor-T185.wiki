A camada de negócio encapsula todas as regras de negócio da aplicação no modelo de componentes EJB. Essa camada é formada por Session Beans, que manipulam Entity Beans recebidos da camada de serviço e enviados à camada de dados. 

## Configurações Iniciais

1) Execute o [manual para criação de um EJB](https://github.com/ericknilsen/aulas/wiki/Manual-EJB)

2) Execute o [manual para a realização de persistência com JPA](https://github.com/ericknilsen/aulas/wiki/Manual-JPA)

3) Execute o [manual para a criação de um serviço REST](https://github.com/ericknilsen/aulas/wiki/Manual-REST) 

4) Associe o projeto Rest ao EAR criado no passo 2:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app02.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app03.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app04.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app05.png)

5) Transfira a interface remota br.unifor.bean.MeuBeanRemote do cliente EJB para o módulo EJB

6) Transfira a entidade br.unifor.entity.Empregado do cliente EJB para o módulo EJB

7) Remova o cliente EJB, pois este não será mais necessário

8) Adicione o módulo EJB ao Build Path do projeto Rest

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app06.png)

## Integrando o Módulo EJB à API REST