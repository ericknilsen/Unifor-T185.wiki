Em breve...

## Configurando o CORS

Baixe as versões mais atuais das bibliotecas abaixo:

[java-property-utils.jar](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.thetransactioncompany%22%20AND%20a%3A%22java-property-utils%22)

[cors-filter](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.thetransactioncompany%22%20AND%20a%3A%22cors-filter%22)

Em seguida, inclua as duas bibliotecas no diretório _WEB-INF/lib_ 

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

