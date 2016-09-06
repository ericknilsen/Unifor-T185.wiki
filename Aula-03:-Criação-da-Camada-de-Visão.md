A camada de visão do projeto aplicado será desenvolvida com HTML5, Bootstrap e Angular 2, que irá compor o front-end da arquitetura SPA da aplicação. A comunicação com o back-end será realizada via chamadas HTTP utilizando objetos JSON.


## Estrutura básica

1) Execute o [manual para a criação de uma aplicação com Angular 2](https://github.com/ericknilsen/Aulas/wiki/Manual-Angular-2);

2) Crie uma view para o cadastro de um aluno em _app/view/form-aluno.html_:

Esta view contém um formulário para cadastro de um aluno e sua associação a determinado curso.

```html
<div class="container">
    <h2 class="text-center">Cadastro de Aluno</h2>
    <hr />
    <div class="alert alert-success" role="alert">
        Formulário enviado com sucesso!
        <br /> {{debug()}}
    </div>
    
    <div class="col-md-4"></div>
    <div class="col-md-4">
        <form>
            <div class="form-group">
                <label class="control-label">Nome</label>
                <input type="text" class="form-control" name="nome" id="nome">
            </div>
            <div class="form-group">
                <label class="control-label">Email</label>
                <input type="text" class="form-control" name="email" id="email">
            </div>
            <div class="form-group">
                <label class="control-label">Idade</label>
                <input type="text" class="form-control" name="idade" id="idade">
            </div>
            <div class="form-group">
                <label class="control-label">Curso</label>
                <select name="curso" id="curso" class="form-control">
                <option value="">Selecione</option>
                <option>

                </option>
            </select>
            </div>
            <hr />
            <div class="form-group text-center">
                <button type="submit" class="btn btn-primary">Enviar</button>
            </div>
        </form>
    </div>
</div>
```

Nesta view é possível observar a utilização de classes do Bootstrap, como em _class="form-group"_ e _class="control-label"_. O Bootstrap é um framework que permite a criação de interfaces responsivas. A documentação dos seus componentes pode ser encontrada [aqui](http://getbootstrap.com.br/components/). 

Inclua a dependência do Bootstrap no arquivo _index.html_:

```html
<link rel="stylesheet" href="node_modules/bootstrap/dist/css/bootstrap.min.css">
```


Em _{{debug()}}_ existe uma referência a um método contido no component associado a esta view. Nos próximos passos você entenderá como ocorre esta associação.



3) Crie os models de aluno e curso em _app/model/aluno.ts_ e _app/model/curso.ts_, respectivamente:

As classes de Aluno e Curso representam entidades que compõem a view de aluno.

```typescript
export class Aluno {
	constructor(
		public nome?: string,
		public email?: string,
		public idade?: number,
		public curso?:string){}
}
```

```typescript
export class Curso {
	constructor(
		public codigo: string,
		public nome: string){}
}
```

Os components associados às views são escritos em TypeScript, que é uma linguagem baseada em JavaScript com tipificação mais forte. Ao ser compilado, um código TypeScript gera um arquivo correspondente em JavaScript (.js) e um arquivo de mapeamento (.map).

O símbolo de interrogação nos atributos de aluno denota que os mesmos são opcionais no construtor ao se instanciar o objeto.

4) Crie um componente para implementar o comportamento da view em _app/form-aluno-component.ts_:


```typescript
import {Component} from 'angular2/core';

@Component({
	selector: 'form-aluno',
	templateUrl: 'app/view/form-aluno.html'
})
export class FormAlunoComponent{


	debug(): string {
		return JSON.stringify("Dados do aluno");
	}

}
```
Repare que um componente é apenas uma classe TypeScript que utiliza a anotação @Component contendo uma quantidade variável de atributos. Neste exemplo, temos dois:
- selector: contém o nome da tag que pode ser referenciada dentro de uma página html para carregar a view associada ao component.
- templateUrl: contém o caminho da view associada ao component.

O método _debub()_ tem a funcão de exibir os dados de aluno, transformando um objeto JSON submetido no formulário em uma String através do método _stringify()_. Este é o mesmo método referenciado na view _app/view/form-aluno.html_ utilizando o operador {{}}.

5) Atualize o _app/app-component.ts_:

```typescript
import {Component} from 'angular2/core';
import {FormAlunoComponent} from './form-aluno-component';

@Component({
  selector: 'meu-app',
  template: '<form-aluno></form-aluno>',
  directives: [FormAlunoComponent]
})
export class AppComponent{}
```

O novo component nos informa que o template a ser carregado será _app/view/form-aluno.html_, referenciado pela tag _\<form-aluno\>_. O atributo _directives_ determina o componente que irá associar um comportamento à página; mais precisamente, quais diretivas irão manipular a árvore DOM dinamicamente.

## Adição de comportamento

1) Acrescente o atributo 'sucesso' em _app/form-aluno-component.ts_

```typescript
export class FormAlunoComponent {
(...) 
     sucesso: boolean = false;
(...)
}
```

Em seguida, implemente a exibição da div de forma condicional utilizando *ngIf:

```html
(...)
<div class="alert alert-success" role="alert" *ngIf="sucesso">
	Formulário enviado com sucesso!
	<br />
	{{debug()}}
</div>
(...)
```

2) Acrescente os atributos 

```typescript
export class FormAlunoComponent{
(...)
     cursos: Curso[];
     aluno: Aluno;       
(...)
}
```

Importe os arquivos dos models:

```typescript
import {Curso} from './model/curso';
import {Aluno} from './model/aluno';
```

Crie um construtor para inicializar os atributos:

```typescript
export class FormAlunoComponent{
(...)
     constructor() {
          this.aluno = new Aluno();
          this.cursos = [
               new Curso('angular2', 'Angular 2'),
               new Curso('javaee', 'Java EE')
          ];	
     }
(...)
}
```

3) Mapeie os atributos do component no formulário:

```html
(...)
<input type="text" class="form-control" name="nome" id="nome" [(ngModel)]="aluno.nome">
(...)
<input type="text" class="form-control" name="email" id="email" [(ngModel)]="aluno.email">
(...)
<input type="text" class="form-control" name="idade" id="idade" [(ngModel)]="aluno.idade">
(...)
<select name="curso" id="curso" class="form-control" [(ngModel)]="aluno.curso" ngControl="curso">
     <option value="">Selecione</option>
     <option *ngFor="#curso of cursos" [value]="curso.codigo">
          {{curso.nome}}
     </option>
</select>
(...)
```

No Angular 2, o two-way binding é realizado pelo operador _[( )]_, onde:
- _( )_ representa a direção de dados e eventos da view para o component e 
- _[ ]_ representa a direção de dados e eventos do component para a view

Por exemplo, _[value]="curso.codigo"_ indica que o valor de cada _option_ virá do component para a view. Já em _[(ngModel)]="aluno.nome"_, o valor do atributo _nome_ no objeto _aluno_ é atualizado na view e no component ao sofrer qualquer alteração. 

4) Implemente o envio do formulário

Crie o método _enviar()_:

```typescript
export class FormAlunoComponent{
(...)
	enviar(): void {
		this.sucesso = true;
	} 
(...)
}
```

Referencie o método _enviar()_ no formulário:

```html
(...)
<form *ngIf="!sucesso" (ngSubmit)="enviar()">
(...)
```

Altere o método _debug()_ para imprimir um aluno:

```typescript
export class FormAlunoComponent{
(...)
	debug(): string {
		return JSON.stringify(this.aluno);
	}
(...)
```

## Validação

A validação no cliente é importante para evitar requisições inválidas, permitindo assim uma melhor utilização dos recursos de rede e redução de carga desnecessária no servidor.

Nesta parte veremos como o Angular 2 permite realizar validações nativas (como as de campo obrigatório) e criar validadores personalizados.

1) Crie um validador para o campo email em _app/validators/email-validator.ts_:

```typescript
import {Control} from 'angular2/common';
export class EmailValidator {
 
 	private static EMAIL_REGEX = /^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$/;
 
 	static validate(control: Control): {[key: string]: boolean} {
 		if (EmailValidator.EMAIL_REGEX.test(control.value)) {
 			return null;
 		}
 		return { 'email': true };
 	}
}
```

Este validador verifica se um email digitado pelo usuário pertence a um formato definido por uma expressão regular. Neste exemplo, emails válidos são os que contém o formato \<letras e/ou números\>@\<letras e/ou números\>.\<letras e/ou números\>. Exemplo de email válido: ana@mail.com.

2) Crie um FormBuilder para agrupar os validadores do formulário em _app/form-aluno-component.ts_

Importe as dependências:
```typescript
import {ControlGroup, FormBuilder, Validators, AbstractControl} from 'angular2/common';
import {EmailValidator} from './validators/email-validator';
```

Crie o atributo alunoForm:
```typescript
export class FormAlunoComponent{
(...)
     alunoForm: ControlGroup;
(...)
}
```

Crie o método buildForm para inicializar o atributo alunoForm:
```typescript
export class FormAlunoComponent{
(...)
	buildForm(fb: FormBuilder): void {
		this.alunoForm = fb.group({
			nome:['',Validators.required],
			email: ['',Validators.compose([Validators.required, EmailValidator.validate])],
			curso: ['', Validators.required]
		});
	}
(...)
}
```

Repare que o método _Validators.compose_ permite compor vários validadores para um mesmo campo, sejam eles nativos (como os do objeto _Validators_) ou customizados (como os do objeto _EmailValidator_).

Injete o FormBuilder no construtor:
```typescript
export class FormAlunoComponent{
(...)
          constructor(fb: FormBuilder) {
(...)
               this.buildForm(fb);
          }
(...)
}
```

O agrupador de validadores _fb_ é instanciado por injeção de dependência no construtor do componente.

Crie um método para verificar os erros do formulário:
```typescript
export class FormAlunoComponent{
(...)
	hasErrors():boolean {
		var hasErrors:boolean = false;

		for(var controlName in this.alunoForm.controls) {
			var control: AbstractControl = this.alunoForm.controls[controlName];
			if(!control.valid && !control.pristine) {
				hasErrors = true;
				break;
			}
		}

		return hasErrors;
	}
(...)
}
```

Neste método, todos os validadores agrupados em _alunoForm_ são verificados. O atributo _valid_ indica se as regras definidas em um validador foram obedecidas. O atributo _pristine_ com valor _false_ significa que o campo foi editado. Checamos esse estado porque não queremos que a mensagem de erro seja exibida sem ao menos o usuário ter alterado o seu valor.

3) Inclua os elementos de validação no formulário.

Mensagens de erro:
```html
<div *ngIf="hasErrors()" class="alert alert-danger">
 	<ul>
    	<li *ngIf="!alunoForm.find('nome').valid && !alunoForm.find('nome').pristine">
     		Digite um nome
     	</li>
      	<li *ngIf="alunoForm.find('email').hasError('required') && !alunoForm.find('email').pristine">
     		Digite um email
      	</li>
      	<li *ngIf="alunoForm.find('email').hasError('email') && !alunoForm.find('email').pristine">
     		Email inválido
        </li>
      	<li *ngIf="!alunoForm.find('curso').valid && !alunoForm.find('curso').pristine">
     		Selecione um curso
      	</li>
    </ul>
</div>
```

Atributos do formulário:
```html
<form *ngIf="!sucesso" (ngSubmit)="enviar()" [ngFormModel]="alunoForm">
(...)
     <input type="text" class="form-control" name="nome" id="nome" [(ngModel)]="aluno.nome" ngControl="nome">
(...)
     <input type="text" class="form-control" name="email" id="email" [(ngModel)]="aluno.email" ngControl="email">
(...)
     <select name="curso" id="curso" class="form-control" [(ngModel)]="aluno.curso" ngControl="curso">
(...)
     <button type="submit" class="btn btn-primary" [disabled]="!alunoForm.valid">Enviar</button>
</form>
```
Para fazer o bind de um objeto _ControlGroup_ na view, é necessário referenciá-lo utilizando a diretiva _ngFormModel_. Da mesma forma, precisamos fazer o bind das mensagens de validação por meio da diretiva _ngControl_.

## Service

Um serviço em Angular 2 corresponde a uma classe que pode ser utilizada por um componente. No contexto deste projeto, um serviço será utilizado para modularizar o front-ende da aplicação, permitindo reduzir a complexidade dos componentes.

1) Crie o arquivo _app/service/aluno-service.ts_

```typescript
import {Injectable} from 'angular2/core';
import {Aluno} from '../model/aluno';

@Injectable()
export class AlunoService {

    private alunos: Aluno[]  = [
		new Aluno('Fulano', 'fulano@email.com'),
		new Aluno('Beltrano', 'beltrano@email.com')
	];

    listarTodos() {
        return this.alunos;
    }

    cadastrar(aluno: Aluno) {
        this.alunos.push(aluno);
    }

    atualizar(id: number, aluno: Aluno) {
        this.alunos[id] = aluno;
    }

    excluir(id: number) {
        this.alunos.splice(id, 1);
    }
}
```

Este serviço agrupa todas as operações de negócio realizadas pelo componente de aluno. Perceba que as operações de CRUD são realizadas em memória dentro do próprio front-end. Dessa maneira, quando fizermos o front-end acessar a camada de serviço em aulas seguintes, as alterações principais ocorrerão na classe de serviço, ocasionando um impacto mínimo na implementação do componente que o utiliza.

2) Altere o arquivo _app/form-aluno-component.ts_ para utilizar os métodos de negócio do service

Importe o serviço:

```typescript
import {AlunoService} from './service/aluno-service';
```

Altere a anotação do componente para referenciar o serviço:

```typescript
@Component({
    selector: 'form-aluno',
    templateUrl: 'app/view/form-aluno.html',
    providers: [AlunoService]
})
```

Perceba que o atributo _providers_ informa que o componente pode utilizar os métodos do serviço _AlunoService_ implementado. 

Implemente a interface OnInit:

```typescript
export class FormAlunoComponent implements OnInit {
(...)
}
```

É preciso acrescentar a importação da interface a partir de _angular2/core_:

```typescript
import {Component, OnInit} from 'angular2/core';
```

A interface _OnInit_ permite executar a inicialização dos atributos do componente com a garantia de que todas as propriedades de diretivas do Angular 2 foram carregadas. Para isso, basta inicializar os atributos do componente na implementação do método _ngOnInit()_ da interface.

Esta boa prática evita a ocorrência de problemas de inicialização em algumas situações, tais como nas chamadas assíncronas.

Crie os atributos:

```typescript
export class FormAlunoComponent implements OnInit {
(...)   
     idEditar: number;
     alunos: Aluno[];
(...)
}
```

Implemente o método ngOnInit() e modifique o construtor:

```typescript
export class FormAlunoComponent implements OnInit {
(...)   
    constructor(private fb: FormBuilder, private alunoService: AlunoService) {

    }

    ngOnInit() {
        this.aluno = new Aluno();
        this.cursos = [
            new Curso('angular2', 'Angular 2'),
            new Curso('javaee', 'Java EE')
        ];
        this.buildForm(this.fb);

        this.idEditar = -1;
        this.alunos = this.alunoService.listarTodos();
    }
(...)
}
```
Repare que o papel do construtor passa a se limitar à injeção de dependência dos seus atributos, ao passo que a inicialização dos atributos do componente é realizada em _ngOnInit()_.

Acrescente os métodos:

```typescript
export class FormAlunoComponent implements OnInit {
(...)   
    cadastrar() {
        this.alunoService.cadastrar(this.aluno);
        this.aluno = new Aluno();        
    }

    editar(id: number) {
        this.idEditar = id;
        this.aluno = new Aluno(this.alunos[id].nome, this.alunos[id].email, this.alunos[id].idade, this.alunos[id].curso);
    }

    atualizar() {
        this.alunoService.atualizar(this.idEditar, this.aluno);
        this.aluno = new Aluno();
        this.idEditar = -1;
    }

    excluir(id: number) {
        this.alunoService.excluir(id);
        this.idEditar = -1;
    }
(...)
}
```

Remova os métodos _hasErrors()_, _enviar()_ e _debug()_, pois não serão mais necessários.

3) Modifique o arquivo app/view/form-aluno.html para:

```html
<div class="container">
    <h2 class="text-center">Cadastro de Aluno</h2>
    <hr />
   
    <div class="col-md-4">
        <form [ngFormModel]="alunoForm">
            <div class="form-group">
                <label class="control-label" for="nome">Nome</label>
                <input type="text" class="form-control" name="nome" id="nome" [(ngModel)]="aluno.nome" ngControl="nome">
                <div [hidden]="alunoForm.find('nome').valid" class="alert alert-danger">Digite um nome</div>
            </div>
            <div class="form-group">
                <label class="control-label" for="email">Email</label>
                <input type="text" class="form-control" name="email" id="email" [(ngModel)]="aluno.email" ngControl="email">
                <div [hidden]="alunoForm.find('email').valid" class="alert alert-danger">Digite um email válido</div>
            </div>
            <div class="form-group">
                <label class="control-label" for="idade">Idade</label>
                <input type="text" class="form-control" name="idade" id="idade" [(ngModel)]="aluno.idade">
            </div>
            <div class="form-group">
                <label class="control-label" for="curso">Curso</label>
                <select name="curso" id="curso" class="form-control" [(ngModel)]="aluno.curso" ngControl="curso">
                <option value="">Selecione</option>
                <option *ngFor="#curso of cursos" [value]="curso.codigo">
                     {{curso.nome}}
                </option>
            </select>
                <div [hidden]="alunoForm.find('curso').valid" class="alert alert-danger">Selecione um curso</div>
            </div>

            <hr />

            <div class="form-group text-center">
                <button class="btn btn-success" *ngIf="idEditar<0" [disabled]="!alunoForm.valid" (click)="cadastrar()">
                Cadastrar
            </button>
                <button class="btn btn-success" *ngIf="idEditar>=0" [disabled]="!alunoForm.valid" (click)="atualizar()">
                Atualizar
            </button>
            </div>
        </form>
    </div>
    <div class="col-md-8">
        <div>
            <table class="table table-striped">
                <tr>
                    <th>Nome</th>
                    <th>Email</th>
                    <th>&nbsp;</th>
                </tr>
                <tr *ngFor="#aluno of alunos; #id=index">
                    <td>{{aluno.nome}}</td>
                    <td>{{aluno.email}}</td>
                    <td>
                        <button class="btn btn-info" (click)="editar(id)">
                    Editar
                </button>
                        <button class="btn btn-danger" (click)="excluir(id)">
                    Excluir
                </button>
                    </td>
                </tr>
            </table>
        </div>
    </div>
</div>
```

### Exercícios

1) Inclua os validadores de campo requerido e verificação numérica para o campo idade.

2) Crie uma nova tela para cadastro de curso. Retire a inclusão de curso atualmente em _hard code_ do costrutor do componente. 


### Referências

- [DevDocs / Angular 2.0 TypeScript](http://devdocs.io/angular~2.0_typescript/)
- [Kazale IT - Curso Básico de Angular 2](http://kazale.com/curso-basico-angular-2/)
- [Angular DOCS](https://angular.io/docs/ts/latest/)