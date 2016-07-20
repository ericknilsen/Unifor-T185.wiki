A camada de visão do projeto aplicado será desenvolvida com HTML5, Bootstrap e Angular2, que irá compor o front-end da arquitetura SPA da aplicação. A comunicação com o back-end será realizada via chamadas HTTP utilizando objetos JSON.

Passos: 

1) Execute o [manual para a criação de uma aplicação com Angular 2](https://github.com/ericknilsen/Aulas/wiki/Manual-Angular2);

2) Crie uma view para o cadastro de um aluno:

```html
<div class="jumbotron">
	<h1 class="text-center">Cadastro de Aluno</h1>
	<hr />
	<div class="alert alert-success" role="alert" *ngIf="sucesso">
		Formulário enviado com sucesso!
		<br />
		{{debug()}}
	</div>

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

	<form *ngIf="!sucesso" (ngSubmit)="enviar()" [ngFormModel]="alunoForm">
		<div class="form-group" [class.has-error]="!alunoForm.find('nome').valid && !alunoForm.find('nome').pristine">
			<label class="control-label" for="nome">Nome</label>
			<input type="text" class="form-control" name="nome" 
				id="nome" [(ngModel)]="aluno.nome" ngControl="nome">
		</div>
		<div class="form-group" [class.has-error]="!alunoForm.find('email').valid && !alunoForm.find('email').pristine">
			<label class="control-label" for="email">Email</label>
			<input type="text" class="form-control" name="email" 
				id="email" [(ngModel)]="aluno.email" ngControl="email">
		</div>
		<div class="form-group">
			<label class="control-label" for="idade">Idade</label>
			<input type="text" class="form-control" name="idade" 
				id="idade" [(ngModel)]="aluno.idade">
		</div>
		<div class="form-group" [class.has-error]="!alunoForm.find('curso').valid && !alunoForm.find('curso').pristine">
			<label class="control-label" for="curso">Curso</label>
			<select name="curso" id="curso" class="form-control"
				[(ngModel)]="aluno.curso" ngControl="curso">
				<option value="">Selecione</option>
				<option *ngFor="#curso of cursos" [value]="curso.codigo">
					{{curso.nome}}
				</option>
			</select>
		</div>
		<hr />
		<div class="form-group text-center">
			<button type="submit" class="btn btn-primary"
				[disabled]="!alunoForm.valid">Enviar</button>
		</div>
	</form>
</div>
```

