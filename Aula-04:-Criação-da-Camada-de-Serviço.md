A camada de serviço provê uma interface de acesso à API dos serviços REST providos pela aplicação. Ela é composta por Session Beans, que implementam os serviços utilizando o RESTEasy, e por Java Beans, onde são mapeados, através do JAXB, os dados dos objetos JSON recebidos a partir de solicitações da camada de visão. O acionamento de objetos de negócio é realizado através de um Entity Bean, passado para a interface que interliga as camadas de serviço e negócio.

1) Execute o [manual para criação de um serviço REST](https://github.com/ericknilsen/aulas/wiki/Manual-REST)

2) Crie uma classe para representar um aluno

```java
package br.unifor.restful.model;

import javax.xml.bind.annotation.XmlRootElement;

@XmlRootElement
public class AlunoVO {

        private Long id;
        private String nome;
        private Integer idade;
        private String email;
        private String curso;

        //gets e sets 	
}
```

A anotação _@XmlRootElement_ permite que os valores dos objetos JSON vindos do front-end sejam automaticamente mapeados para os atributos dos _value objects_ Java correspondentes e vice-versa. Por exemplo, no método de assinatura _public String adicionaAluno(AlunoVO alunoVO)_, os valores do objeto JSON Aluno que vem na requisição HTTP do front-end são mapeados para o objeto alunoVO. De forma semelhante, a coleção de objetos do tipo AlunoVO retornada pelo método _public Collection<AlunoVO> listaAlunos()_ é mapeada para um array de objetos JSON no front-end. 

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

import br.unifor.restful.model.AlunoVO;


@Stateless
@Path("/alunos")
public class AlunoResource {

	private static ArrayList<AlunoVO> listaAlunosVO = new ArrayList<AlunoVO>();
	
	static {
		AlunoVO a1 = new AlunoVO();
		a1.setId((long) listaAlunosVO.size());
		a1.setNome("Maria");
		a1.setEmail("maria@mail.com");
		a1.setCurso("Angular 2");
		listaAlunosVO.add(a1);
		
		AlunoVO a2 = new AlunoVO();
		a2.setId((long) listaAlunosVO.size());
		a2.setNome("Pedro");
		a2.setEmail("pedro@mail.com");
		a2.setCurso("Java EE");
		listaAlunosVO.add(a2);
		
	}
	
	@GET
	@Produces("application/json")
	public Collection<AlunoVO> listaAlunos() {		
		
		return this.listaAlunosVO;			
		
	}	
	
	
	@POST
	@Consumes("application/json")
	@Produces("text/plain")
	public String adicionaAluno(AlunoVO alunoVO) {
		
		alunoVO.setId((long) this.listaAlunosVO.size());
		
		this.listaAlunosVO.add(alunoVO);
				
		return "Aluno cadastrado";
	}	
		
	@PUT
	@Consumes("application/json")
	@Produces("text/plain")
	public String alteraAluno(AlunoVO alunoVO) {	
		AlunoVO alunoEncontradoVO = this.buscaAlunoPorId(alunoVO.getId());
		alunoEncontradoVO.setNome(alunoVO.getNome());
		alunoEncontradoVO.setEmail(alunoVO.getEmail());
		alunoEncontradoVO.setIdade(alunoVO.getIdade());
		alunoEncontradoVO.setCurso(alunoVO.getCurso());
				
		return "Aluno alterado";
	}
	
	@Path("{id}")
	@DELETE	
	@Produces("text/plain")
	public String removeAluno(@PathParam("id") Long id) {
		
		if(listaAlunosVO.remove(buscaAlunoPorId(id)))		
			return "Aluno removido";
		else 
			return "Erro ao remover aluno";
	}	
	
	
	private AlunoVO buscaAlunoPorId(Long id) {
		
		AlunoVO alunoEncontradoVO = null;
		for (AlunoVO alunoVO : this.listaAlunosVO) {
			if(alunoVO.getId().equals(id)) 
				alunoEncontradoVO = alunoVO;
		}
		
		return alunoEncontradoVO;
	}

}
```

4) Teste o acesso ao serviço

[http://localhost:8080/ExemploRest/rest/alunos](http://localhost:8080/ExemploRest/rest/alunos) 