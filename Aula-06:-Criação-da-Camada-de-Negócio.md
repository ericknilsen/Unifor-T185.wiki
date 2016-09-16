A camada de negócio encapsula todas as regras de negócio da aplicação no modelo de componentes EJB. Essa camada é formada por Session Beans, que manipulam Entity Beans recebidos da camada de serviço e enviados à camada de dados. 

## Configurações Iniciais

1) Execute o [manual para criação de um EJB](https://github.com/ericknilsen/aulas/wiki/Manual-EJB)

2) Associe o projeto Rest ao EAR criado no passo 2:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app02.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app03.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app04.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app05.png)

3) Remova o cliente EJB, pois este não será mais necessário

4) Adicione o módulo EJB ao Build Path do projeto Rest

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app06.png)

## Integrando o Módulo EJB à API REST

1) No módulo EJB

Crie a classe _br.unifor.entity.Aluno.java_:

```java
package br.unifor.entity;

import java.io.Serializable;

public class Aluno implements Serializable {

	private static final long serialVersionUID = 1L;

	private Long id;

	private String nome;
	
	private Integer idade;

	private String email;

	private String curso;
       
        //gets e sets
		
}
```

Essa classe representa uma entidade Aluno que deverá ser persistida. Como ainda não construímos a camada de persistência (assunto da próxima aula), por enquanto iremos realizar o armazenamento em memória principal. Veremos a seguir que os dados de Aluno deverão vir de AlunoVO populado na camada de serviço pelos dados do JSON vindo da camada de visão.

A implementação da interface _Serializable_ é necessária pois o objeto do tipo Aluno será manipulado por um EJB remoto, o que significa que o objeto poderá ser transmitido via rede. Sendo assim, será necessária sua serialização.

Crie a interface _br.unifor.bean.AlunoBeanRemote_:

```java
package br.unifor.bean;

import java.util.Collection;

import javax.ejb.Remote;

import br.unifor.entity.Aluno;

@Remote
public interface AlunoBeanRemote {
	
	public Collection<Aluno> listaAlunos();
	
	public String adicionaAluno(Aluno aluno);
	
	public String removeAluno(Long id);
	
	public String alteraAluno(Aluno aluno);
}
```

Essa interface declara as assinaturas de todos os métodos de negócio de Aluno.

Implemente a lógica de negócio em _br.unifor.bean.AlunoBean_:
```java
package br.unifor.bean;

import java.util.ArrayList;
import java.util.Collection;
import javax.ejb.Stateless;
import br.unifor.entity.Aluno;

/**
 * Session Bean implementation class AlunoBean
 */
@Stateless
public class AlunoBean implements AlunoBeanRemote {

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

	
	public AlunoBean() {
		
	}

	@Override
	public Collection<Aluno> listaAlunos() {

		return this.listaAlunos;
	}

	@Override
	public String adicionaAluno(Aluno aluno) {

		aluno.setId((long) this.listaAlunos.size());

		if (this.listaAlunos.add(aluno))
			return "Aluno cadastrado";
		else
			return "Erro ao cadastrar aluno";
	}

	@Override
	public String removeAluno(Long id) {

		if (listaAlunos.remove(buscaAlunoPorId(id)))
			return "Aluno removido";
		else
			return "Erro ao remover aluno";
	}

	@Override
	public String alteraAluno(Aluno aluno) {

		Aluno alunoEncontrado = this.buscaAlunoPorId(aluno.getId());

		if (alunoEncontrado != null) {
			alunoEncontrado.setNome(aluno.getNome());
			alunoEncontrado.setEmail(aluno.getEmail());
			alunoEncontrado.setIdade(aluno.getIdade());
			alunoEncontrado.setCurso(aluno.getCurso());
			
			return "Aluno atualizado";
		} else {
			return "Erro ao atualizar aluno";
		}
	}

	private Aluno buscaAlunoPorId(Long id) {

		Aluno alunoEncontrado = null;
		for (Aluno aluno : this.listaAlunos) {
			if (aluno.getId().equals(id))
				alunoEncontrado = aluno;
		}

		return alunoEncontrado;
	}
}
```

Nesta classe são implementadas todas as regras de negócio referentes ao Aluno. Sendo um CRUD, essas regras se limitam à manutenção dos dados de aluno. No entanto, regras de negócio mais complexas podem surgir (como o cálculo de uma média de notas, descontos em mensalidades etc.) e devem ser incluídas aqui.


2) Na API REST

Refatore a classe _br.unifor.restful.resources.AlunoResource_ para injetar o bean de aluno:
```java
package br.unifor.restful.resources;

import java.util.ArrayList;
import java.util.Collection;

import javax.ejb.EJB;
import javax.ejb.Stateless;
import javax.ws.rs.Consumes;
import javax.ws.rs.DELETE;
import javax.ws.rs.GET;
import javax.ws.rs.POST;
import javax.ws.rs.PUT;
import javax.ws.rs.Path;
import javax.ws.rs.PathParam;
import javax.ws.rs.Produces;

import br.unifor.bean.AlunoBeanRemote;
import br.unifor.entity.Aluno;
import br.unifor.restful.model.AlunoVO;


@Stateless
@Path("/alunos")
public class AlunoResource {
	
        @EJB
        private AlunoBeanRemote alunoBean;
		
	private Aluno montaAluno(AlunoVO alunoVO) {
		
		Aluno aluno = new Aluno();
		aluno.setId(alunoVO.getId());
		aluno.setNome(alunoVO.getNome());
		aluno.setEmail(alunoVO.getEmail());
		aluno.setIdade(alunoVO.getIdade());
		aluno.setCurso(alunoVO.getCurso());
		
		return aluno;
	}
	
	private AlunoVO montaAlunoVO(Aluno aluno) {
		
		AlunoVO alunoVO = new AlunoVO();
		alunoVO.setId(aluno.getId());
		alunoVO.setNome(aluno.getNome());
		alunoVO.setEmail(aluno.getEmail());
		alunoVO.setIdade(aluno.getIdade());
		alunoVO.setCurso(aluno.getCurso());
		
		
		return alunoVO;
	}
	
	private Collection<AlunoVO> montaAlunosVO(Collection<Aluno> listaAlunos) {
		
		Collection<AlunoVO> listaAlunosVO = new ArrayList<AlunoVO>();
		for (Aluno aluno : listaAlunos) {
			listaAlunosVO.add(this.montaAlunoVO(aluno));			
		}
		
		return listaAlunosVO;
	}
	
	@GET
	@Produces("application/json")
	public Collection<AlunoVO> listaAlunos() {				
		
		return this.montaAlunosVO(alunoBean.listaAlunos());			
		
	}	
	
	
	@POST
	@Consumes("application/json")
	@Produces("text/plain")
	public String adicionaAluno(AlunoVO alunoVO) {
						
		return alunoBean.adicionaAluno(montaAluno(alunoVO));
	}	
		
	@PUT
	@Consumes("application/json")
	@Produces("text/plain")
	public String alteraAluno(AlunoVO alunoVO) {		
				
		return alunoBean.alteraAluno(montaAluno(alunoVO));
	}
	
	@Path("{id}")
	@DELETE	
	@Produces("text/plain")
	public String removeAluno(@PathParam("id") Long id) {		
		return alunoBean.removeAluno(id);
	}	

}
```

A anotação _@EJB_ informa ao conteiner EJB que o objeto _alunoBean_ deve ser instanciado por injeção de dependência. Dessa maneira, os métodos do recurso se tornam mais simples e passam a chamar os métodos de negócio implementados em _alunoBean_.

Os métodos _montaAluno_ e _montaAlunoVO_ são usados para a cópia dos dados do objeto persistente Aluno para AlunoVO e vice-versa, permitindo o fluxo dos dados do _front-end_ para o _back-end_ em ambas as direções.
