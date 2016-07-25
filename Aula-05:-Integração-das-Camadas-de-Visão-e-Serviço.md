Em breve...

## Configurando o CORS

Baixe as versões mais atuais das bibliotecas [java-property-utils.jar](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.thetransactioncompany%22%20AND%20a%3A%22java-property-utils%22) e [cors-filter.jar](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.thetransactioncompany%22%20AND%20a%3A%22cors-filter%22)

Inclua as duas bibliotecas no diretório _WEB-INF/lib_ 

Acrescente o mapeamento abaixo no arquivo _web.xml_:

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

Altere o arquivo _app/service/aluno-service.ts_ para consumir um serviço REST via requisições HTTP:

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