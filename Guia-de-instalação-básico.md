# Instalação dos pré-requisitos:

Para instalar o readinweb, é necessário que se instale antes o Sakai, plataforma onde a ferramenta readinweb funciona. Trabalharemos com a versão 2.9.3 (a mais estável da versão 2.9).
Para instalar o Sakai, será necessário:
* Java 1.7
* Maven 3
* Subversion
* Tomcat 7

Para a instalação será utilizado a documentação do Sakai presente neste site: [Maven Build and Deploy (2.x - 3.x)](https://confluence.sakaiproject.org/pages/viewpage.action?pageId=82249316)

## Java 1.7
Apesar de ser recomendado a instalação do Java 1.6, na compilação do readinweb dava problemas com a versão 1.6 dizendo que a versão não é suportada. Para se instalar o Java 1.7, há duas maneiras, via pacotes ou arquivos binários.
Ambos funcionam pois o importante depois é configurar as variáveis do sistema corretamente.
#### Arquivos binários
Faça o download do arquivos via terminal utilizando o seguinte comando e descompacte o arquivo:

    wget --no-cookies --no-check-certificate --header "Cookie: oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/7u55-b13/jdk-7u55-linux-x64.tar.gz" -O jdk-7-linux-x64.tar.gz
    tar -xzvf jdk-7-linux-x64.tar.gz

Salve em algum lugar de preferência e depois defina a variável de ambiente realizando o seguinte código.

    export JAVA_HOME=/path/to/java
    export PATH=$PATH:$JAVA_HOME/bin/

Faça um teste utilizando o comando. Deverá aparecer a versão do Java 1.7.
`java -version`
#### Observações
Caso já tenha instalado um java de outra versão (seja ela, 1.8 ou 1.6), deve-se mudar para a versão 1.7. Para isso, utiliza-se o update-alternatives.
Primeiro, deve-se instalar propriamente o java como sendo um alternativo a versão instalada atualmente no diretório que foi salvo a pasta descompactada na sessão anterior.

    update-alternatives --install /usr/bin/java java /path/to/java/bin/java 100
    update-alternatives --install /usr/bin/java javac /path/to/java/bin/javac 100

Depois de instalado, deve-se escolher a versão 1.7 dentre as opções instaladas na máquina utilizando os seguintes comandos, digitando o código do ID que aparece listado:

    sudo update-alternatives --config java
    sudo update-alternatives --config javac

Faça um teste utilizando o comando. Deverá aparecer a versão do Java 1.7.
`java -version`

## Maven 3 e Subersion
Assim como o Java 1.7, Maven 3 e Subversion podem ser instalados ambos utilizando pacotes e arquivos binários. Para uma instalação rápida, recomenda-se instalar utilizando os pacotes.

    sudo apt-get install maven
    sudo apt-get install subversion

Caso deseja instalar o maven, pode-se obter os arquivos neste site: [Download Maven](http://maven.apache.org/download.cgi) e o Subervion neste site: [Download Subversion](http://subversion.apache.org/download.cgi) e seguir de maneira análoga à instalação do Java. Lembrando de alterar as variáveis do sistema e adicionando ao PATH.

## Tomcat 7
Para a instalação do Tomcat:
* Deve-se baixar os arquivos presentes neste site: [Download Tomcat](http://tomcat.apache.org/download-70.cgi) e extraí-los no local desejado. Opcional: criar um alias para o diretorio com um nome mais fácil, utilizando os seguintes códigos:

    cd /path/to/tomcat
    ln -nsf apache-tomcat-7.0.x tomcat

* Editar o arquivo conf/server.xml. Adicioanr URIEncoding="UTF-8" ao Connector.

`<Connector port="8080" URIEncoding="UTF-8" ...`
* Adicionar a variável de ambiente  e adicionar ao PATH:

`export CATALINA_HOME=/path/to/tomcat`

`export PATH=$PATH:$CATALINA_HOME/bin/`

* Criar um arquivo chamado setenv.sh contendo os seguinte código para que o Java tenha capacidade de rodar a aplicação sakai (o código alocará recursos da máquina em um tamanho maior do que o padrão e também definará a língua e região).

`export JAVA_OPTS="-server -Xmx1028m -XX:MaxPermSize=320m -Dorg.apache.jasper.compiler.Parser.STRICT_QUOTE_ESCAPING=false -Djava.awt.headless=true -Dcom.sun.management.jmxremote" -Duser.language=pt -Duser.region=BR`

* Editar o aquvios conf/catalina.properties
Adicionar o seguinte na linha que começa com "common.loader=..."

`,${catalina.base}/common/classes/,${catalina.base}/common/lib/*.jar`

E na linha que começa com "server.loader=..." 

`${catalina.base}/server/classes/,${catalina.base}/server/lib/*.jar`

E na linha que começa com "shared.loader=..."

`${catalina.base}/shared/classes/,${catalina.base}/shared/lib/*.jar`

* Criar os diretórios em /path/to/tomcat

`mkdir -p shared/classes shared/lib common/classes common/lib server/classes server/lib`

* Aumentar a velocidade de startup do Tomcat adicionando ao final do arquivo conf/catalina.properties o seguinte trecho de código

`org.apache.catalina.startup.ContextConfig.jarsToSkip=*.jar`

* Opcional: deletar todas as aplicações padrões que estão presentes em /path/to/tomcat/webapps/*

## Sakai 2.9.3
Para se obter os códigos da plataforma sakai, pode-se facilmente rodar o seguinte trecho de código:
`svn co https://source.sakaiproject.org/svn/sakai/tags/sakai-2.9.3/ sakai-2.9.3`

Depois, é necessário fazer criar uma pasta em `/path/to/tomcat` chamada sakai e copiar o seguinte arquivo encontrado em `/path/to/sakai/config/configuration/bundles/src/bundle/org/sakaiproject/config/bundle/default.sakai.properties`. Depois, deve-se fazer algumas alterações no arquivo movido.

    # The user name and password. The defaults are for the out-of-the-box HSQLDB. Change to match your setup.
    username@javax.sql.BaseDataSource=sakai
    pasword@javax.sql.BaseDataSource=senha
    
    ## MySQL settings - make sure to alter as appropriate
    vendor@org.sakaiproject.db.api.SqlService=mysql
    driverClassName@javax.sql.BaseDataSource=com.mysql.jdbc.Driver
    hibernate.dialect=org.hibernate.dialect.MySQL5InnoDBDialect
    url@javax.sql.BaseDataSource=jdbc:mysql://127.0.0.1:3306/sakai?useUnicode=true&characterEncoding=UTF-8
    validationQuery@javax.sql.BaseDataSource=select 1 from DUAL
    defaultTransactionIsolationString@javax.sql.BaseDataSource=TRANSACTION_READ_COMMITTED

## Compilando o Sakai para o tomcat.
Primeiramente, deve-se compilar o projeto master antes de compilar o sakai.
    cd /path/to/sakai/master
    mvn clean install
    cd ..
Logo depois vamos compilar o Sakai, utilizando o seguinte comando. A compilação pode durar alguns minutos.

`mvn clean install sakai:deploy -Dmaven.tomcat.home=/path/to/tomcat -Dsakai.home=/path/to/tomcat/sakai -Djava.net.preferIPv4Stack=true`

Observação: Durante esta fase, erros podem eventualmente ocorrer (mas não deveriam). Se existir erro de permissão, talvez seja necessário rodar o código em `sudo -E ` (o -E serve para preservar as variáveis de sistema).

## Iniciando o Servidor
Logo após a compilação do projeto, basta executar o servidor como teste para ver se o sakai foi instalado corretamente

    cd path/to/tomcat
    sudo -E sh bin/startup.sh
    sudo -E sh bin/shutdown.sh

O terceiro comando serve para desligar o servidor de forma segura. Se quiser matar o processo, basta rodar

`sudo pkill -9 - f tomcat`

Isto acabara com todos os processos referentes ao tomcat.

# Instalação do Readinweb
Para se instalar o readinweb, deverá primeiro fazer o download do projeto e salvar dentro da pasta do sakai (não a que está dentro do tomcat, mas sim, aquela que contém os códigos fonte da plataforma). Depois, deve-se alterar o arquivo localizado em /path/to/sakai/pom.xml e adicionar a seguinte linha, isto adicionará ao projeto o readinweb:

    <id>full</id>
    <activation>
        <activeByDefault>true</activeByDefault>
    </activation>
    <modules>
        <module>kernel-deploy</module>
        <module>master</module>
        <module>core-deploy</module>
        <module>jstl-shared-deploy</module>
        <module>access</module>
        <module>alias</module>
        <!-- <module>announcement</module> -->
        <module>archive</module>
        <!-- <module>assignment</module> -->
        <module>authz</module>
        <!-- <module>calendar</module> -->
        <module>chat</module>
        <module>citations</module>
        <module>config</module>
        <module>content</module>
        <!-- <module>courier</module> -->
        <module>dav</module>
        <module>gradebook</module>
        <module>help</module>
        <!-- <module>lessonbuilder</module> -->
        <module>linktool</module>
        <module>login</module>
        <!-- <module>mailarchive</module> -->
        <!-- <module>mailsender</module> -->
        <module>memory</module>
        <!-- <module>message</module> -->
        <module>metaobj</module>
        <module>osp</module>
        <module>podcasts</module>
        <!-- <module>portal</module> -->
        <module>postem</module>
        <!-- <module>presence</module> -->
        <module>providers</module>
        <module>reference</module>
        <module>rights</module>
        <module>roster</module>
        <module>rwiki</module>
        <module>sections</module>
        <!-- <module>site</module> -->
        <module>site-manage</module>
        <module>syllabus</module>
        <!-- <module>taggable</module> -->
        <module>textarea</module>
        <module>tool</module>
        <module>user</module>
        <!-- <module>velocity</module> -->
        <module>readinweb</module>    <!--  ESTA LINHA SERÁ A QUE VAI SER ADICIONADA-->
        <module>warehouse</module>
        <module>web</module>
        <module>usermembership</module>
    </modules>

Agora, deve-se parar o servidor (se ele estiver rodando), compilar a ferramenta readinweb, compilar novamente a ferramenta sakai, seguindo os seguintes códigos:

    cd /path/to/sakai/readinweb
    maven clean install
    cd ..
    mvn clean install sakai:deploy -Dmaven.tomcat.home=/path/to/tomcat -Dsakai.home=/path/to/tomcat/sakai -Djava.net.preferIPv4Stack=true

Feito isso, a ferramenta sakai estará pronta juntamente com o readinweb.

## Instalação do RiwSkin
Para a instalação do RiwSkin, deve ser feito primeiramente o download tanto do riwskin quanto to riwskinassets. Antes de fazer qualquer alteração, é recomendado para o servidor e fazer o backup dos seguintes arquivos:

    /path/to/tomcat/webapps/library/skin/neo-default
    /path/to/tomcat/webapps/portal-render/vm/defaultskin
    /path/to/tomcat/webapps/portal-render/vm/neoskin

Feito o backup, renomeie a pasta `riwskin` para `neo-default` e transfira-a para 

`/path/to/tomcat/webapps/library/skin/neo-default`

Faça o mesmo para o riwskinassets. Renomeie para `defaultskin` e `neoskin` e transfira-a para 

    /path/to/tomcat/webapps/portal-render/vm/defaultskin
    /path/to/tomcat/webapps/portal-render/vm/neoskin

## Tamanho do Scrol
Para arrumar o tamanho do scroll que fica pequeno nas páginas ReadInWeb e ReadInWeb Admin, deve-se fazer uma substituição de arquivo pelo que está no servidor da Unicamp. 
Para isso, deve ser feito o donwload do arquivo e depois fazer a substituição.

    wget http://readinweb.cel.unicamp.br/library/js/headscripts.js
    rm headscripts.js /path/to/tomcat/webapps/library/js/headscript.js
    mv headscripts.js /path/to/tomcat/webapps/library/js/

## Autoredirecionamento da url padrao (para ir para /portal automaticamente).
Deve ser alterado o `conf/server.xml` para tornar isso possível. Para isso, deve desligar antes o servidor e adicionar a seguinte linha de código no arquivo de configuração.

        <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
               prefix="localhost_access_log." suffix=".txt"
               pattern="%h %l %u %t &quot;%r&quot; %s %b" />
        <Context path="" docBase="/opt/tomcat/webapps/portal" reloadable="true" />
    </Host>