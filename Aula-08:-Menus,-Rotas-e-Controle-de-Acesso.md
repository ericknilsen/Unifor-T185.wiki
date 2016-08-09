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

2) 