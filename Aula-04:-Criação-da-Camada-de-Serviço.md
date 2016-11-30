A camada de serviço provê uma interface de acesso à API dos serviços REST providos pela aplicação. Ela é composta por Session Beans, que implementam os serviços utilizando o RESTEasy, e por Java Beans, onde são mapeados, através do JAXB, os dados dos objetos JSON recebidos a partir de solicitações da camada de visão. O acionamento de objetos de negócio é realizado através de um Entity Bean, passado para a interface que interliga as camadas de serviço e negócio.

1) Execute o [manual para criação de um serviço REST](https://github.com/ericknilsen/aulas/wiki/Manual-REST)

2) Crie a classe br.unifor.entity.Aluno para representar um aluno

```java
package br.unifor.entity;

public class Aluno {

        private Long id;
        private String nome;
        private Integer idade;
        private String email;
        private String curso;

        //gets e sets 	
}
```

A API do JAXB irá permitir que os valores dos objetos JSON vindos do front-end sejam automaticamente mapeados para os atributos dos objetos Java correspondentes e vice-versa. Por exemplo, no método de assinatura _public String adicionaAluno(Aluno aluno)_, os valores do objeto JSON aluno que vêm na requisição HTTP do front-end são mapeados para o objeto aluno do Java. De forma semelhante, a coleção de objetos do tipo Aluno retornada pelo método _public Collection<Aluno> listaAlunos()_ é mapeada para um array de objetos JSON no front-end. 

3) Crie um resource para manter alunos

```java
package br.unifor.restful.resources;

import java.util.ArrayList;
import java.util.Collection;

import javax.ejb.Stateless;
import javax.ws.rs.Consumes;
import javax.ws.rs.DELETE;
import javax.ws.rs.GET;
import javax.ws.rs.POST;
import javax.ws.rs.PUT;
import javax.ws.rs.Path;
import javax.ws.rs.PathParam;
import javax.ws.rs.Produces;

import br.unifor.entity.Aluno;


@Stateless
@Path("/alunos")
public class AlunoResource {

	private static ArrayList<Aluno> listaAlunos = new ArrayList<Aluno>();
	
	static {
		Aluno a1 = new Aluno();
		a1.setId((long) listaAlunos.size());
		a1.setNome("Maria");
		a1.setEmail("maria@mail.com");
		a1.setCurso("Angular 2");
		listaAlunos.add(a1);
		
		Aluno a2 = new Aluno();
		a2.setId((long) listaAlunos.size());
		a2.setNome("Pedro");
		a2.setEmail("pedro@mail.com");
		a2.setCurso("Java EE");
		listaAlunos.add(a2);
		
	}
	
	@GET
	@Produces("application/json")
	public Collection<Aluno> listaAlunos() {		
		
		return this.listaAlunos;
	}	
	
	
	@POST
	@Consumes("application/json")
	@Produces("text/plain")
	public String adicionaAluno(Aluno aluno) {
		
		aluno.setId((long) this.listaAlunos.size());
		
		this.listaAlunos.add(aluno);
				
		return "Aluno cadastrado";
	}	
		
	@PUT
	@Consumes("application/json")
	@Produces("text/plain")
	public String alteraAluno(Aluno aluno) {	
		Aluno alunoEncontrado = this.buscaAlunoPorId(aluno.getId());
		alunoEncontrado.setNome(aluno.getNome());
		alunoEncontrado.setEmail(aluno.getEmail());
		alunoEncontrado.setIdade(aluno.getIdade());
		alunoEncontrado.setCurso(aluno.getCurso());
				
		return "Aluno alterado";
	}
	
	@Path("{id}")
	@DELETE	
	@Produces("text/plain")
	public String removeAluno(@PathParam("id") Long id) {
		
		if(listaAlunos.remove(buscaAlunoPorId(id)))		
			return "Aluno removido";
		else 
			return "Erro ao remover aluno";
	}	
	
	
	private AlunoVO buscaAlunoPorId(Long id) {
		
		Aluno alunoEncontrado = null;
		for (Aluno aluno : this.listaAlunos) {
			if(aluno.getId().equals(id)) 
				alunoEncontrado = aluno;
		}
		
		return alunoEncontrado;
	}

}
```

4) Teste o acesso ao serviço

[http://localhost:8080/ExemploRest/rest/alunos](http://localhost:8080/ExemploRest/rest/alunos) 