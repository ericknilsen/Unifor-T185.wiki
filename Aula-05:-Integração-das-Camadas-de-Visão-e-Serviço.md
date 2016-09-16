Nas aulas passadas nos dedicamos a construir as camadas de visão e serviço. Nesta aula iremos integrar essas  camadas, permitindo que objetos sejam transmitidos entre elas.


## Consumindo um serviço

1) Importe as dependências para permitir requisições via HTTP

Importe o HTTP_PROVIDERS em _app/boot.ts_ e carregue-o no método _bootstrap_:
```typescript
import {bootstrap}    from 'angular2/platform/browser';
import {AppComponent} from './app-component';
import {HTTP_PROVIDERS} from 'angular2/http';

bootstrap(AppComponent, [HTTP_PROVIDERS]);
```

O carregamento do módulo _HTTP_PROVIDERS_ vai permitir que a aplicação Angular 2 no front-end consiga instanciar por injeção de dependência o objeto do tipo _Http_ de _angular2/http_. Através desse objeto será possível realizar requisições utilizando os métodos do protocolo HTTP para acesso aos serviços REST disponibilizados na camada de serviço.

Inclua a linha abaixo em _index.html_:
```html
 <script src="node_modules/angular2/bundles/http.dev.js"></script>
```

2) Altere o arquivo _app/service/aluno-service.ts_ para consumir um serviço REST via requisições HTTP:

```typescript
import {Injectable} from 'angular2/core';
import {Aluno} from '../model/aluno';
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

Repare que a variável _urlServico_ contém o endereço do serviço REST construído na aula passada. 
O método _listar_ faz uma requisição a um serviço utilizando o método GET do HTTP, passando a url do serviço e retornando um mapeamento de objetos JSON na resposta. Os outros métodos contém uma estrutura semelhante, cujas diferenças são referentes ao tipo de método do HTTP utilizado na requisição e o tipo de resposta retornada. 

3) Modifique o arquivo _app/form-aluno-component.ts_

Acrescente os atributos:

```typescript
export class FormAlunoComponent implements OnInit {
(...)
    error: string;
    mensagem: string = "";
(...)
}
```

Caso ocorra um erro na requisição HTTP, a variável _error_ irá armazenar a mensagem de erro. A variável _mensagem_ conterá o valor de retorno da requisição HTTP quando este for uma string.

Acrescente o id na classe _Aluno.ts_:

```typescript
export class Aluno {
	constructor(
		public id?: number,
		public nome?: string,
		public email?: string,
		public idade?: number,
		public curso?:string){}
}
```

A função do id consiste em permitir identificar um aluno unicamente em uma coleção nas ações de edição e exclusão de aluno.

Altere os métodos:

```typescript
export class FormAlunoComponent implements OnInit {
(...)

   ngOnInit() {
        this.aluno = new Aluno();
        this.cursos = [
            new Curso('angular2', 'Angular 2'),
            new Curso('javaee', 'Java EE')
        ];
        this.buildForm(this.fb);

        this.idEditar = -1;
        this.listar();
   }

   listar() {
        this.alunoService.listar().subscribe(
            data => this.alunos = data,
            error => this.error = "Erro ao listar alunos"
        );
    }

    excluir(aluno: Aluno) {
        this.alunoService.excluir(aluno.id).subscribe(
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

    editar(aluno: Aluno) {
        this.idEditar = aluno.id;
        this.aluno = aluno;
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

As requisições dos serviços REST em _alunoService_ retornam os dados por meio do método _subscribe_, onde _data_ contém os dados retornados e _error_ contém a mensagem de erro na requisição. Perceba que em alguns métodos (como _atualizar_) foi utilizado o elemento _()_, indicando que a chamada ao método _this.listar()_ deve ser realizada imediatamente após o carregamento dos dados e da mensagem de erro.

4) Modifique o arquivo _app/view/form-aluno.html_

Inclua a _div_ logo acima da _div_ do formulário para mostrar uma mensagem de resposta a uma requisição, caso exista:

```html
<div [hidden]="mensagem == ''" class="alert alert-warning">{{mensagem}}</div>
```

Modifique o trecho:

```html
<tr *ngFor="#aluno of alunos">
	<td>{{aluno.nome}}</td>
	<td>{{aluno.email}}</td>
	<td>
                <button class="btn btn-info" (click)="editar(aluno)">
                    Editar
                </button>
                <button class="btn btn-danger" (click)="excluir(aluno)">
                    Excluir
                </button>
	</td>			
</tr>
```
Ao clicar nos botões de editar e excluir, serão passados os alunos ao componente ao invés dos índices que representam as respectivas posições na lista.

## Configurando o CORS

Ao executar a aplicação, você verá um erro no console do navegador: '_Cross-Origin Request Blocked: The Same Origin Policy disallows reading the remote resource_'. Isso ocorre porque o front-end está fora do servidor de aplicação (no nosso caso, o JBOSS), e por padrão tais requisições são bloqueadas. Para contornar esse problema, temos duas opções. A primeira consiste em mover o front-end para o WebContent da nossa aplicação Web dinâmica no JBOSS. A segunda é criar um filtro no back-end para desbloquear requisições HTTP vindas de fora do servidor de aplicação. Iremos adotar a segunda opção seguindo os passos: 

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


### Referências

- [DevDocs / Angular 2.0 TypeScript](http://devdocs.io/angular~2.0_typescript/)
- [Kazale IT - Curso Básico de Angular 2](http://kazale.com/curso-basico-angular-2/)
- [Angular DOCS](https://angular.io/docs/ts/latest/)