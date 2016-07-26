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

Refatore a classe _br.unifor.bean.AlunoBean.java_:

```java
package br.unifor.bean;

import java.util.ArrayList;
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