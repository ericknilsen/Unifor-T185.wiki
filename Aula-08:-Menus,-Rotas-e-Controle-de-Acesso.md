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

```typescript
import { Component } from '@angular/core';
import { ROUTER_DIRECTIVES } from '@angular/router';

@Component({
  selector: 'meu-app',
  template: `
    <nav class="navbar navbar-inverse navbar-fixed-top">
	  <div class="container">
		<div class="navbar-header">
		  <a class="navbar-brand" href="#">Kazale IT</a>
		</div>
		<div>
		  <ul class="nav navbar-nav">
		  	<li><a [routerLink]="['/aluno-listar']">Alunos</a></li>
		  </ul>
		</div>
	  </div>
	</nav>
    <br /><br /><br />
	<router-outlet></router-outlet>
	`,
	directives: [ ROUTER_DIRECTIVES ]
})
export class AppComponent {
}
```


### Referências

- [DevDocs / Angular 2.0 TypeScript](http://devdocs.io/angular~2.0_typescript/)
- [Kazale IT - Curso Básico de Angular 2](http://kazale.com/curso-basico-angular-2/)
- [Angular DOCS](https://angular.io/docs/ts/latest/)