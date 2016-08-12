
1) Crie uma conta no [github](http://github.com), caso ainda não possua

2) Crie um novo repositório na sua página no github. Ex: T185

3) Siga os passos na aba _<> Code_ para criação de um repositório local

```script
git init
git remote add origin https://github.com/<seu usuario>/T185.git
git config --global user.email "<seu email>"
git config --global user.name "seu nome"
```

4) Adicione os arquivos do projeto no diretório e execute: 

```script
git add *
git commit -m "first commit"
git push -u origin master
```

5) Para controle de versão via Git no Eclipse, acesse [aqui](https://github.com/ericknilsen/Aulas/wiki/Manual-GIt---Eclipse)