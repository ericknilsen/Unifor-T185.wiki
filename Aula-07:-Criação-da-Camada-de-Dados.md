A camada de dados contém os Session Beans responsáveis por gerenciar a persistência dos Entity Beans recebidos da camada de negócio, utilizando a API do Hibernate para a realização do mapeamento objeto-relacional e JTA (Java Transaction API) para controle de transações.

## Configurações Iniciais

1) Execute as etapas das partes 'Criando um banco de dados' e 'Configurando um datasource' do [manual para a realização de persistência com JPA](https://github.com/ericknilsen/aulas/wiki/Manual-JPA)

2) Crie o arquivo _persistence.xml_ na pasta META-INF do módulo EJB com o seguinte conteúdo:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence xmlns="http://java.sun.com/xml/ns/persistence"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://java.sun.com/xml/ns/persistence
    http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd"
    version="2.0">
    <persistence-unit name="ExemploPU">
        <provider>org.hibernate.ejb.HibernatePersistence</provider>
        <jta-data-source>java:/TreinamentoDS</jta-data-source>
        <class>br.unifor.entity.Aluno</class>        
        <properties>
            <property name="hibernate.hbm2ddl.auto" value="update" />
            <property name="hibernate.dialect" value="org.hibernate.dialect.PostgreSQLDialect" />
            <property name="hibernate.show_sql" value="true" />
            <property name="hibernate.format_sql" value="true" />
            <property name="hibernate.use_sql_comments" value="false" />
        </properties>
    </persistence-unit>
</persistence>
```

Este arquivo contém as configurações da unidade de persistência utilizada na aplicação, tais como: 
- O provider _HibernatePersistence_: API que provê o mapeamento objeto-relacional; poderíamos utilizar outra API, como a do EclipseLink.
- O data source criado no passo anterior, que irá prover os serviços de gerenciamento transacional via o driver JDBC implantado no servidor de aplicação.
- As entidades gerenciadas. Neste exemplo, existe apenas a entidade _Aluno_, mas você deve inserir o mapeamento para as outras entidades persistentes que precise utilizar.
- As propriedades: a propriedade _hibernate.hbm2ddl.auto_ com valor "update" significa que a cada execução do servidor as tabelas serão apenas atualizadas, conservando seus valores. Se o valor for modificado para "create", as tabelas serão recriadas a cada execução do servidor de aplicação. Em seguida, _hibernate.dialect_ e _hibernate.show_sql_, ambas com valor _true_, indicam que será utilizado o dialeto do Postgres e as consultas serão exibidas no console de execução, respectivamente.

Perceba que a linha _\<class\>br.unifor.entity.Aluno\</class\>_ informa que a entidade Aluno será persistida no banco de dados, isto é, será criada uma tabela para representar o objeto Aluno, caracterizando o mapeamento objeto-relacional.

## Implementação da Camada de Persistência

Cria a classe _br.unifor.dao.AlunoDAO.java_:
```java
package br.unifor.dao;

import java.util.Collection;

import javax.ejb.Stateless;
import javax.persistence.EntityManager;
import javax.persistence.PersistenceContext;
import javax.persistence.PersistenceException;

import br.unifor.entity.Aluno;

@Stateless
public class AlunoDAO {

	@PersistenceContext
	private EntityManager manager;

	public String insere(Aluno aluno) {

		try {
			manager.persist(aluno);

			return "Aluno " + aluno.getNome() + " inserido";
		} catch (PersistenceException e) {
			return "Erro ao inserir dados" + e;
		}

	}

	public Collection<Aluno> lista() {

		return manager.createQuery("SELECT a FROM Aluno a").getResultList();
	}

	public String remove(Long id) {

		try {
			Aluno aluno = manager.find(Aluno.class, id);
			manager.remove(aluno);
			return "Aluno " + aluno.getNome() + " removido";
		} catch (PersistenceException e) {
			return "Erro ao remover dados" + e;
		}
	}

	public String altera(Aluno aluno) {

		try {
			Aluno alunoDetached = manager.find(Aluno.class, aluno.getId());

			Aluno alunoManaged = manager.merge(alunoDetached);

			alunoManaged.setNome(aluno.getNome());
			alunoManaged.setEmail(aluno.getEmail());
			alunoManaged.setIdade(aluno.getIdade());
			alunoManaged.setCurso(aluno.getCurso());
		
		
			return "Aluno " + aluno.getNome() + " atualizado";
		} catch (PersistenceException e) {
			return "Erro ao atualizar dados" + e;
		}
	}
}
```

A classe _AlunoDAO_ é anotada com _@Stateless_ pois ela será um Session Bean instanciado por injeção de dependência na camada de negócio. 

A anotação _@PersistenceContext_ informa que o _EntityManager_ da aplicação será instanciado via injeção de dependência. O _EntityManager_ provê os serviços de persistência configurados no Data Source, tais como controle de concorrência, controle transacional (commits e rollbacks automáticos), geração automática de queries no banco de dados etc.

Refatore a classe _br.unifor.bean.AlunoBean.java_:

```java
package br.unifor.bean;

import java.util.Collection;
import javax.ejb.EJB;
import javax.ejb.Stateless;
import br.unifor.dao.AlunoDAO;
import br.unifor.entity.Aluno;

/**
 * Session Bean implementation class AlunoBean
 */
@Stateless
public class AlunoBean implements AlunoBeanRemote {

	@EJB
	private AlunoDAO alunoDAO;

	public AlunoBean() {

	}

	@Override
	public Collection<Aluno> listaAlunos() {
		return this.alunoDAO.lista();
	}

	@Override
	public String adicionaAluno(Aluno aluno) {
		return this.alunoDAO.insere(aluno);
	}

	@Override
	public String removeAluno(Long id) {
		return this.alunoDAO.remove(id);
	}

	@Override
	public String alteraAluno(Aluno aluno) {
		return this.alunoDAO.altera(aluno);
	}
}
```

A classe é refatorada para utilizar os métodos do _AlunoDAO_ instanciado via injeção de dependência.

Inclua as anotações abaixo na classe _br.unifor.entity.Aluno_:

```java
@Entity
public class Aluno implements Serializable {

	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;

	@Id
	@GeneratedValue
	private Long id;

(...)
}
```

A anotação _@Entity_ torna Aluno um Entity Bean, cujos atributos serão mapeados em uma tabela no banco de dados.

As anotações _@Id_ e _@GeneratedValue_ indicam que o atributo _id_ na tabela de aluno será uma chave primária auto-incrementada.
