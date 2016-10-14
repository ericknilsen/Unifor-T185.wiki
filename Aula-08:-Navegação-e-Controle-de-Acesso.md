## Configuração

1) Baixe a aplicação [app-menu](https://github.com/ericknilsen/Unifor-T185/tree/master/app-menu)

2) No teminal, navegue para a pasta da aplicação e digite:

```shel
npm install
```

## Navegação

1) Definição da url base

Edite o arquivo _index.html_ e acrescende a linha _<base href=".">_ dentro da tag \<head\>:
```html
<head>
    <base href=".">
    ...
</head>
```

O parâmetro _href="."_ indica que a aplicação será carregada a partir da mesma url do servidor (no nosso caso, _http://localhost:3000/_). Caso fosse utilizado _href="teste"_, a aplicação seria acessada pelo caminho _http://localhost:3000/teste_. 

2) Mapeamento de rotas de navegação

As configurações de navegação do Angular 2 são definidos em objetos do tipo _RouterConfig_

Crie o arquivo _app/components/alunos/alunos-routes.ts_:
```javascript
import { RouterConfig } from '@angular/router'; 
import { AlunoListarComponent } from './aluno-listar-component';
import { AlunoCadastrarComponent } from './aluno-cadastrar-component';
import { AlunoEditarComponent } from './aluno-editar-component';
import { AlunoVisualizarComponent } from './aluno-visualizar-component';

export const AlunosRoutes: RouterConfig = [
	{ path: 'aluno-listar', component: AlunoListarComponent }, 
	{ path: 'aluno-cadastrar', component: AlunoCadastrarComponent }, 
	{ path: 'aluno-editar/:id', component: AlunoEditarComponent },
	{ path: 'aluno-visualizar/:id', component: AlunoVisualizarComponent },
	{ path: '', redirectTo: '/aluno-listar', terminal: true }
];
```

Neste arquivo são mapeadas as rotas para os componentes do módulo de Aluno. Os atributos _path_ e _component_ de _RouterConfig_ identificam a url de navegação e o componente associado, respectivamente. Dessa maneira, quando uma url na forma _\<caminho da aplicacao\>/aluno-listar_ for acessada, o componente _AlunoListarComponent_ será acionado e exibirá a view correspondente. A última linha do mapeamento indica que será exibida a listagem de alunos por padrão.

Agora é preciso criar um arquivo de rotas global, que irá agrupar todos os arquivos de rotas da aplicação. 
Crie o arquivo de rotas global _app/app-routes.ts_:

```typescript
import { provideRouter, RouterConfig } from '@angular/router'; 
import { AlunosRoutes } from './components/alunos/alunos-routes';

export const routes: RouterConfig = [
	...AlunosRoutes
]; 

export const APP_ROUTER_PROVIDERS = [ provideRouter(routes) ];
```

Por enquanto, temos apenas o arquivo de rotas do módulo de Aluno (_AlunosRoutes_) que acabamos de criar. Quando for definido um arquivo de rotas para o módulo de Curso (_CursosRoutes_), este deve também ser incluído em _app-routes.ts_ utilizando o operador _..._ para concatenar os arrays de rotas, conforme o código abaixo:

```typescript
export const routes: RouterConfig = [
	...AlunosRoutes,...CursosRoutes
]; 
```

Por fim, precisamos inicializar o arquivo de rotas globais criado, importando-o em _app/main.ts_:

```typescript
import { bootstrap }    from '@angular/platform-browser-dynamic';
import { AppComponent } from './app.component';
import { APP_ROUTER_PROVIDERS } from './app-routes';

bootstrap(AppComponent, [
	APP_ROUTER_PROVIDERS
])
.catch(err => console.error(err));
```

3) Mapeamento das rotas de navegação

O processamento de uma rota depende da diretiva _router-outlet_ encontrada no módulo de rotas e navegação _@angular/router_.

Para a utilização de diretivas em componentes, devemos primeiro importar a definição _ROUTER_DIRECTIVES_, e registrá-la na metadata _directives_ da anotação _Component_. Isso permite utilizar as diretivas de navegação, tais como _routerLink_, na página referenciada por _AppComponent_.

Altere o arquivo _app/app-component.ts_:
```typescript
import { Component } from '@angular/core';
import { ROUTER_DIRECTIVES } from '@angular/router';

@Component({
  selector: 'meu-app',
  templateUrl: 'app/menu.html',
  directives: [ROUTER_DIRECTIVES]
})
export class AppComponent {
}
```

Altere a página _app/menu.html_ para o seguinte conteúdo:

```html
<div class="bs-example">
    <nav id="myNavbar" class="navbar navbar-default" role="navigation">     
        <div class="container">                  
            <div class="collapse navbar-collapse">
                <ul class="nav navbar-nav">
                    <li>
                        <a [routerLink]="['/aluno-listar']">Alunos</a>                       
                    </li>
                    <li class="dropdown">
                        <a href="" data-toggle="dropdown" class="dropdown-toggle">Menu com dropdown <b class="caret"></b></a>
                        <ul class="dropdown-menu">
                            <li><a href="">Item 1</a></li>
                            <li><a href="">Item 2</a></li>                                                      
                            <li><a href="">Item 3</a></li>
                        </ul>
                    </li>
                </ul>             
            </div>
        </div>
    </nav>  
</div>
<router-outlet></router-outlet>
```

Repare que adicionamos um link no menu principal para a página de listagem de alunos, através da utilização do atributo _routerLink_ seguido do nome do mapeamento (path) encontrado no arquivo de rotas _app/components/alunos/alunos-routes.ts_. Foi incluída também a diretiva _\<router-outlet\>_ para o processamento da rota.

_\<router-outlet\>_ provê um local onde páginas são substituídas dinamicamente com base na navegação atual. A primeira página a ser carregada ao iniciar a aplicação será a de listagem de alunos, por causa da configuração _{ path: '', redirectTo: '/aluno-listar', terminal: true }_ definida em _AlunosRoutes_.

4) Criação das views

* Listagem

Crie o arquivo _app/components/alunos/aluno-listar-component.ts_:
```typescript
import { Component } from '@angular/core';
import { Aluno } from '../.././models/aluno';
import { AlunoService } from '../.././services/aluno-service';
import { OnInit } from '@angular/core';
import { ROUTER_DIRECTIVES } from '@angular/router';

@Component({
	selector: 'aluno-listar',
	templateUrl: 'app/views/alunos/listar.html',
	providers: [ AlunoService ],
	directives: [ ROUTER_DIRECTIVES ]
})
export class AlunoListarComponent implements OnInit {

	private alunos: Aluno[];

	constructor(private alunoService: AlunoService) {
	}

	ngOnInit() {
		this.alunos = this.alunoService.listarTodos();
	}

	excluir(id: number) {
		this.alunoService.excluir(id);
		this.alunos = this.alunoService.listarTodos();
	}
}
```

Crie o arquivo _app/views/alunos/listar.html_:
```html
<h1>Listagem de Alunos</h1>

<div>
    <table class="table table-striped">
        <tr>
            <th>Nome</th>
            <th>Email</th>
            <th class="text-right">
                <a class="btn btn-success" 
                    [routerLink]="['/aluno-cadastrar']">
                    Cadastrar
                </a>
            </th>
        </tr>
        <tr *ngFor="let aluno of alunos; #id=index">
            <td>{{ aluno.nome }}</td>
            <td>{{ aluno.email }}</td>
            <td>
				<a class="btn btn-warning" 
                    [routerLink]="['/aluno-visualizar/'+id]">
                    Visualizar
                </a>
				<a class="btn btn-info" 
                    [routerLink]="['/aluno-editar/'+id]">
                    Editar
                </a>
                <button class="btn btn-danger" (click)="excluir(id)">
                    Excluir
                </button>
            </td>
        </tr>
    </table>
</div>
```

* Visualização

Crie o arquivo _app/components/alunos/aluno-visualizar-component.ts_:
```typescript
import { Component } from '@angular/core';
import { Aluno } from '../.././models/aluno';
import { AlunoService } from '../.././services/aluno-service';
import { OnInit } from '@angular/core';
import { ROUTER_DIRECTIVES, ActivatedRoute } from '@angular/router';

@Component({
	selector: 'aluno-visualizar',
	templateUrl: 'app/views/alunos/visualizar.html',
	providers: [ AlunoService ],
	directives: [ ROUTER_DIRECTIVES ]
})
export class AlunoVisualizarComponent implements OnInit {

	private id: number;
	private aluno: Aluno;

	constructor(
		private route: ActivatedRoute, 
		private alunoService: AlunoService) {
	}

	ngOnInit() {
		this.id = +this.route.snapshot.params['id'];
		this.aluno = this.alunoService.buscarPorId(this.id);
	}
}
```

A variável route do tipo _ActivatedRoute_ é utilizada para obtenção do parâmetro _id_ definido na url da visualização de um aluno. Sua instanciação ocorre via injeção de dependência no método construtor do componente.

O operador ‘+’ é utilizado para converter o valor do ‘id’ para número.

Crie o arquivo _app/views/alunos/visualizar.html_:
```html
<h1>Visualizar Aluno</h1>

<div>
    <table class="table table-striped">
        <tr>
            <th>Nome</th>
			<td>{{ aluno.nome }}</td>
		</tr>
		<tr>
            <th>Email</th>
            <td>{{ aluno.email }}</td>
        </tr>
    </table>
	<div class="text-center">
		<a class="btn btn-default" [routerLink]="['/aluno-listar']">
			Voltar
		</a>
	</div>
</div>
```

* Cadastro

Crie o arquivo _app/components/alunos/aluno-cadastrar-component.ts_:
```typescript
import { Component } from '@angular/core';
import { Aluno } from '../.././models/aluno';
import { AlunoService } from '../.././services/aluno-service';
import { OnInit } from '@angular/core';
import { Router, ROUTER_DIRECTIVES } from '@angular/router'; 

@Component({
	selector: 'aluno-cadastrar',
	templateUrl: 'app/views/alunos/cadastrar.html',
	providers: [ AlunoService ],
	directives: [ ROUTER_DIRECTIVES ]
})
export class AlunoCadastrarComponent implements OnInit {

	private aluno: Aluno;

	constructor(private router: Router, private alunoService: AlunoService) {
	}

	ngOnInit() {
		this.aluno = new Aluno();
	}

	cadastrar() {
		this.alunoService.cadastrar(this.aluno);
		this.router.navigate(['/aluno-listar']);
	}
}
```

Neste componente é utilizado um objeto do tipo _Route_ para realizar a navegação para a página de listagem de alunos ao fim do cadastro.

Crie o arquivo _app/views/alunos/cadastrar.html_:
```html
<h1>Cadastrar Aluno</h1>

<div class="well">
    <form role="form">
        <div class="form-group">
            <label class="control-label" for="nome">Nome</label>
            <input type="text" class="form-control" name="nome" 
                id="nome" [(ngModel)]="aluno.nome">
        </div>
        <div class="form-group">
            <label class="control-label" for="email">Email</label>
            <input type="email" class="form-control" name="email" 
                id="email" [(ngModel)]="aluno.email">
        </div>
        <div class="form-group text-center">
            <button class="btn btn-success" (click)="cadastrar()">
                Cadastrar
            </button>
			<a class="btn btn-default" [routerLink]="['/aluno-listar']">
                Voltar
            </a>
        </div>
    </form>
</div>

```

* Edição

Crie o arquivo _app/components/alunos/aluno-editar-component.ts_:
```typescript
import { Component } from '@angular/core';
import { Aluno } from '../.././models/aluno';
import { AlunoService } from '../.././services/aluno-service';
import { OnInit } from '@angular/core';
import { Router, ActivatedRoute, ROUTER_DIRECTIVES } from '@angular/router'; 

@Component({
	selector: 'aluno-editar',
	templateUrl: 'app/views/alunos/editar.html',
	providers: [ AlunoService ],
	directives: [ ROUTER_DIRECTIVES ]
})
export class AlunoEditarComponent implements OnInit {

	private id: number;
	private aluno: Aluno;

	constructor(
		private route: ActivatedRoute, 
		private router: Router, 
		private alunoService: AlunoService) {
	}

	ngOnInit() {
		this.id = +this.route.snapshot.params['id'];
		this.aluno = this.alunoService.buscarPorId(this.id);
	}

	atualizar() {
		this.alunoService.atualizar(this.id, this.aluno);
		this.router.navigate(['/aluno-listar']);
	}
}
```

Crie o arquivo _app/views/alunos/editar.html_:
```html
<h1>Editar Aluno</h1>

<div class="well">
    <form role="form">
        <div class="form-group">
            <label class="control-label" for="nome">Nome</label>
            <input type="text" class="form-control" name="nome" 
                id="nome" [(ngModel)]="aluno.nome">
        </div>
        <div class="form-group">
            <label class="control-label" for="email">Email</label>
            <input type="email" class="form-control" name="email" 
                id="email" [(ngModel)]="aluno.email">
        </div>
        <div class="form-group text-center">
            <button class="btn btn-success" (click)="atualizar()">
                Atualizar
            </button>
			<a class="btn btn-default" [routerLink]="['/aluno-listar']">
                Voltar
            </a>
        </div>
    </form>
</div>
```

### Exercício

1) Acrescente um item para manter cursos no menu utilizando os elementos de navegação vistos na aula.

2) Altere a implementação dos Services para consumir os [serviços REST já construídos](https://github.com/ericknilsen/Unifor-T185/wiki/Aula-04:-Cria%C3%A7%C3%A3o-da-Camada-de-Servi%C3%A7o) utilizando requisições HTTP.


## Controle de acesso

Crie o arquivo _app/login-guard.ts_:
```typescript
import { CanActivate }    from '@angular/router';
import { Injectable } from '@angular/core';
import { LoginService } from './services/login-service';
import { Router } from '@angular/router';

@Injectable()
export class LoginGuard implements CanActivate {
  
	constructor(private loginService: LoginService, private router: Router){
	}

  	canActivate() {
  		if (this.loginService.logado()) {
  			return true;
  		}
  		this.router.navigate(['/login']);
  	}
}
```

O método _canActivate()_ implementa a assinatura da interface _CanActivate_ de _@angular/router_,  decidindo se uma rota pode ser realizada (ativada) ou não. No exemplo, a rota é ativada apenas se o usuário estiver logado no sistema.

Altere o arquivo _app/components/alunos/alunos-routes.ts_ para:
```typescript
import { RouterConfig } from '@angular/router'; 
import { AlunoListarComponent } from './aluno-listar-component';
import { AlunoCadastrarComponent } from './aluno-cadastrar-component';
import { AlunoEditarComponent } from './aluno-editar-component';
import { AlunoVisualizarComponent } from './aluno-visualizar-component';
import { LoginGuard } from '../../login-guard';

export const AlunosRoutes: RouterConfig = [
	{ 
		path: 'aluno-listar', 
		component: AlunoListarComponent, 
		canActivate: [ LoginGuard ] 
	}, 
	{ 
		path: 'aluno-cadastrar', 
		component: AlunoCadastrarComponent, 
		canActivate: [ LoginGuard ] 
	}, 
	{ 
		path: 'aluno-editar/:id', 
		component: AlunoEditarComponent, 
		canActivate: [ LoginGuard ] 
	},
	{ 
		path: 'aluno-visualizar/:id', 
		component: AlunoVisualizarComponent, 
		canActivate: [ LoginGuard ] 
	},
	{ 
		path: '', 
		redirectTo: '/aluno-listar', 
		terminal: true 
	}
];
```

O elemento _canActivate_ informa qual componente deve ser utilizado para verificar a ativação de uma rota. No exemplo, informamos que as rotas em _AlunosRoutes_ devem ser ativadas de acordo com a implementação de _canActivate()_ em _LoginGuard_ implementado no passo anterior.


Descomente as linhas em _app/components/autenticacao/login-routes.ts_:

```typescript
import { RouterConfig } from '@angular/router'; 
import { LoginComponent } from './login-component';
import { LogoutComponent } from './logout-component';
//import { LoginGuard } from '../../login-guard';
import { LoginService } from '../../services/login-service';

export const LoginRoutes: RouterConfig = [
	{ path: 'login', component: LoginComponent }, 
	{ path: 'logout', component: LogoutComponent }
];

//export const AUTH_PROVIDERS = [ LoginGuard, LoginService ];
```

Neste arquivo é definido o componente de rotas para o login, assim como foi definido para aluno. Os componentes _LoginComponent_ e _LogoutComponent_ contém as implementações das regras de acesso ao sistema, realizadas por meio de _LoginService_.

Altere o arquivo _app/app-routes.ts_ para:
```typescript
import { provideRouter, RouterConfig } from '@angular/router'; 
import { AlunosRoutes } from './components/alunos/alunos-routes';
import { LoginRoutes } from './components/autenticacao/login-routes';
import { AUTH_PROVIDERS } from './components/autenticacao/login-routes';

export const routes: RouterConfig = [
	...AlunosRoutes,
	...LoginRoutes
]; 

export const APP_ROUTER_PROVIDERS = [ 
	provideRouter(routes),
	AUTH_PROVIDERS
];
```

O arquivo de rotas da aplicação deve contemplar as rotas de login definidas em _LoginRoutes_. A constante _APP_ROUTER_PROVIDERS_ (carregada no método _bootstrap()_ em _app/main.ts_) deve incluir a constante _AUTH_PROVIDERS_ definida no passo anterior.

### Exercício
1) Crie um item no menu para realizar o logout do sistema.

2) Realize o controle de acesso para as páginas de curso criadas no exercício anterior.

3) Altere a função _logar()_ em _login-service.ts_ para verificar se as credenciais inseridas na tela de login correspondem a um usuário cadastrado no banco de dados da aplicação. Para isso, crie um novo recurso REST na camada de serviços e acesse-o a partir de em _login-service.ts_.

### Referências

- [DevDocs / Angular 2.0 TypeScript](http://devdocs.io/angular~2.0_typescript/)
- [Kazale IT - Curso Básico de Angular 2](http://kazale.com/curso-basico-angular-2/)
- [Angular DOCS](https://angular.io/docs/ts/latest/)