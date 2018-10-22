Para quem desenvolve um webservice,  sempre temos que alterar algum parametro conforme o ambiente que vai rodar nossa aplicação, seja em Desenvolvimento, Homologação ou Produção. Uma forma de passar esses parametros  é como context-param no web.xml e pegar esse valores no webservice. Esse valores podem ser alterados via deploymentplan, pois assim, na hora de fazer deploy, é só informar o deploymentplan com os valores para o ambiente que esta sendo feito deploy, não precisando recompilar o codigo para alterar os valores.
Segue instruções para poder pegar um context-param passado web.xml em um web service.

```java
package br.com.teste;
 
import javax.annotation.Resource;
import javax.jws.WebMethod;
import javax.jws.WebParam;
import javax.jws.WebService;
import javax.servlet.ServletContext;
import javax.xml.ws.WebServiceContext;
 
@WebService
public class TesteParam {
     
    @Resource
    private WebServiceContext context;
     
    @WebMethod
    public String obterParametro(@WebParam(name="key") String key){
        ServletContext servletContext = (ServletContext) context
                .getMessageContext()
                .get(javax.xml.ws.handler.MessageContext.SERVLET_CONTEXT);
         
        String result = servletContext.getInitParameter(key);
         
        return result;
     
    }
```
Segue context-param no web.xml

```xml
<context-param>
   <param-name>PATH_FILE</param-name>
   <param-value>/home/usuario/Documents</param-value>
 </context-param>
```

Nosso codigo esta pronto, agora é só fazer deploy no container, no meu caso, estou usando weblogic 10.3.6.

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:tes="http://teste.com.br/">
   <soapenv:Header/>
   <soapenv:Body>
      <tes:obterParametro> 
         <key>PATH_FILE</key>
      </tes:obterParametro>
   </soapenv:Body>
</soapenv:Envelope>
```
E eis o retorno do serviço:

```xml
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
   <S:Body>
      <ns2:obterParametroResponse xmlns:ns2="http://teste.com.br/">
         <return>/home/usuario/Documents</return>
      </ns2:obterParametroResponse>
   </S:Body>
</S:Envelope>
```

