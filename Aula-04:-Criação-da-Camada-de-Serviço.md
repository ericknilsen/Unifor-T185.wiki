A camada de serviço provê uma interface de acesso à API dos serviços REST providos pela aplicação. Ela é composta por Session Beans, que implementam os serviços utilizando o RESTEasy, e por Java Beans, onde são mapeados, através do JAXB, os dados dos objetos JSON recebidos a partir de solicitações da camada de visão. O acionamento de objetos de negócio é realizado através de um Entity Bean, passado para a interface que interliga as camadas de serviço e negócio.

1) Execute o [manual para criação de um serviço REST](https://github.com/ericknilsen/aulas/wiki/Manual-REST)
