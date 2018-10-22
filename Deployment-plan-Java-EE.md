Sempre precisamos alterar valores conforme o ambiente (Desenvolvimento, Homologação e Produção) e normalmente colocamos esses valores em arquivos de propriedades fora da aplicação. Sendo assim, cada ambiente tem seu arquivo propriedades com valores específicos e quando se precisa alterar, não há necessidade de recompilar aplicação.   
Uma outra forma de deixar os valores dinamicos é colocar esses valores como context-param no web.xml e alterar via deployment plan, o unico problema é que vamos ter que fazer redeploy da aplicação para aplicar o deployment plan.

Segue o context-param no web.xml

```xml
<context-param>
  <param-name>PATH_FILE</param-name>
  <param-value>/home/usuario/Documents</param-value>
</context-param>
```

Segue o deployment plan para alterar o context-param acima, depois comentamos parte por parte:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<deployment-plan xmlns="http://xmlns.oracle.com/weblogic/deployment-plan"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" global-variables="true"
    xsi:schemaLocation="http://xmlns.oracle.com/weblogic/deployment-plan http://xmlns.oracle.com/weblogic/deployment-plan/1.0/deployment-plan.xsd">
    <!--weblogic-version:10.3.6 -->
    <application-name>Teste.war</application-name>
    <variable-definition>
        <variable>
            <name>pathFile</name>
            <value>/home/usuario/Downloads</value>
        </variable>
    </variable-definition>
    <module-override>
        <module-name>Teste.war</module-name>
        <module-type>war</module-type>
        <module-descriptor external="false">
            <root-element>web-app</root-element>
            <uri>WEB-INF/web.xml</uri>
            <variable-assignment>
                <name>pathFile</name>
                <xpath>/web-app/context-param/[param-name="PATH_FILE"]/param-value</xpath>
            </variable-assignment>
        </module-descriptor>
    </module-override>
</deployment-plan>
```
Esse deployment plan foi configurado para alterar um arquivo .war

Caso queira alterar um arquivo .ear, você vai precisa alterar o ```<application-name>``` para o seu .ear
Agora vamos por parte:

```xml
<variable-definition>
        <variable>
            <name>pathFile</name>
            <value>/home/usuario/Downloads</value>
        </variable>
</variable-definition>
```
Em ```<variable-definition>``` é onde vamos definir nossa variáveis com os valores que serão alterados, podemos ter mais de um ```<variable>``` dentro do ```<variable-definition>```.   
Dentro do ```<variable>```, temos o <name> que é o nome que damos a variável para ser usada dentro do próprio deployment plan,  e o ```<value>``` é o valor que será sobreescrito.

```xml
<module-override>
    <module-name>Teste.war</module-name>
        <module-type>war</module-type>
        <module-descriptor external="false">
            <root-element>web-app</root-element>
            <uri>WEB-INF/web.xml</uri>
            <variable-assignment>
                <name>pathFile</name>
                <xpath>/web-app/context-param/[param-name="PATH_FILE"]/param-value</xpath>
            </variable-assignment>
       </module-descriptor>
</module-override>
```

A tag ```<module-override>``` é o modulo que queremos alterar, podemos alterar mais de um modulo em um mesmo deployment plan, no caso estou alterado somente o Teste.war, mas, poderia adicionar para alterar um modulo ejb também.   
As tags ```<module-name>``` e ```<module-type>``` são bem intuitivas pois é o nome do seu modulo e o tipo.    
A tag ```<module-descriptor external=”false”>``` informa que vamos alterar dentro do nosso modulo, no caso, o web.xml
A tag ```<root-element>``` é o elemeto root do nosso web.xml que por padrão é web-app.   
A ```<uri>``` é o caminho do arquivo xml que queremos alterar, no caso vamos alterar WEB-INF/web.xml.   
A tag ```<variable-assignment>``` é a parte importante, visto que é nela que vamos informar o que queremos alterar. Podemos ter mais de um ```<variable-assignment>``` dentro do ```<module-descriptor>```.   
A tag <name> é o nome da variavel de definimos em variable-definition/name. No caso estou usando pathFile.   
A tag <xpath> é uma expresão para localizar o que queremos que seja sobreescrito. No caso queremos sobreescrever um context-param com param-name=”PATH_FILE”,  então usamos da seguinte forma:   

```xml
<xpath>/web-app/context-param/[param-name="PATH_FILE"]/param-value</xpath>
```
Repare que colocamos o caminho completo /web-app/context-param/ e depois colocamos nossa condição [param-name="PATH_FILE"] e no final, o que queremos sobreescrever /param-value.   
Agora que temos o web.xml e o deployment plan, salve o deployment plan como .xml.   
Essa opção de deployment plan , sei que é usada para deploy em Middleware Oracle, não sei dizer se é usado em algum outro container.   
Para usar o deployment plan, faça deploy do arquivo .war normalmente pelo console do weblogic. Depois do deploy feito, clique em redeploy, ele vai te dar uma opção para selecionar o deployment plan, selecione o que acabou de criar click em Finsh.   
Pronto, os parametros serão aterados conforme definido no deployment plan, caso não passe o deployment plan, ele vai pegar o valor que esta no seu web.xml sem alteração.


