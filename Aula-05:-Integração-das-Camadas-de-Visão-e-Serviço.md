Em breve...

## Configurando o CORS

1) Baixe as versões mais atuais das bibliotecas [java-property-utils.jar](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.thetransactioncompany%22%20AND%20a%3A%22java-property-utils%22) e [cors-filter.jar](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.thetransactioncompany%22%20AND%20a%3A%22cors-filter%22)

2) Inclua as duas bibliotecas no diretório _WEB-INF/lib_ 

3) Acrescente o mapeamento abaixo no arquivo _web.xml_:

```xml
    <filter>
       <filter-name>CORS</filter-name>
       <filter-class>
          com.thetransactioncompany.cors.CORSFilter
       </filter-class>
       
        <init-param>
          <param-name>cors.supportedMethods</param-name>
          <param-value>GET, POST, HEAD, PUT, DELETE, OPTIONS</param-value>
        </init-param>
    </filter>

    <filter-mapping>
       <filter-name>CORS</filter-name>
       <url-pattern>/rest/*</url-pattern>
    </filter-mapping>
```

## Consumindo um serviço

1) Altere o arquivo _app/service/aluno-service.ts_ para consumir um serviço REST via requisições HTTP:

```typescript
import {Injectable} from 'angular2/core';
import {Aluno} from '../models/aluno';
import {Http, Headers, RequestOptions } from 'angular2/http';
import 'rxjs/Rx';

@Injectable()
export class AlunoService {

    urlServico: string = "http://localhost:8080/ExemploRest/rest/alunos";

    constructor(private http: Http) {

    }

    listar() {
        return this.http.get(this.urlServico).map(res => res.json());
    }

    excluir(id: number) {
        let url = this.urlServico + '/' + id;
        return this.http.delete(url).map(res => res.text());
    }

    cadastrar(aluno: Aluno) {
        let headers = new Headers({ 'Content-Type': 'application/json' });
        let options = new RequestOptions({ headers: headers });
        let body = JSON.stringify(aluno);
        return this.http.post(this.urlServico, body, options).map(res => res.text());
    }

    atualizar(aluno: Aluno) {
        let headers = new Headers({ 'Content-Type': 'application/json' });
        let options = new RequestOptions({ headers: headers });
        let body = JSON.stringify(aluno);
        return this.http.put(this.urlServico, body, options).map(res => res.text());
    }
}
```

2) Modifique o arquivo

Acrescente os atributos:

```typescript
export class FormAlunoComponent implements OnInit {
(...)
    error: string;
    mensagem: string = "";
(...)
}
```

Altere os métodos:


```typescript
export class FormAlunoComponent implements OnInit {
(...)
   listar() {
        this.alunoService.listar().subscribe(
            data => this.alunos = data,
            error => this.error = "Erro ao listar alunos"
        );
    }

    excluir(id: number) {
        this.alunoService.excluir(id).subscribe(
            data => this.mensagem = data,
            error => this.error = "Erro ao excluir aluno",
            () => this.listar()
        );

    }

    cadastrar() {
        this.alunoService.cadastrar(this.aluno).subscribe(
            data => this.mensagem = data,
            error => this.error = "Erro ao cadastrar aluno",
            () => this.listar()
        );

        this.aluno = new Aluno();
    }

    editar(id: number) {
        this.idEditar = id;
        this.aluno = new Aluno(this.alunos[id].id, this.alunos[id].nome, this.alunos[id].email, this.alunos[id].idade, this.alunos[id].curso);
    }

    atualizar() {
        this.alunoService.atualizar(this.aluno).subscribe(
            data => this.mensagem = data,
            error => this.error = "Erro ao atualizar aluno",
            () => this.listar()
        );
        this.aluno = new Aluno();
        this.idEditar = -1;
    }
(...)
}
```
