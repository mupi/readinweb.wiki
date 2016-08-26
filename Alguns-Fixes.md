# Tamanho do Scrol
Para arrumar o tamanho do scroll que fica pequeno nas páginas ReadInWeb e ReadInWeb Admin, deve-se fazer uma substituição de arquivo pelo que está no servidor da Unicamp. 
Para isso, deve ser feito o donwload do arquivo e depois fazer a substituição.

    wget http://readinweb.cel.unicamp.br/library/js/headscripts.js
    rm headscripts.js /path/to/tomcat/webapps/library/js/headscript.js
    mv headscripts.js /path/to/tomcat/webapps/library/js/

# Exercícios que não aparecem
Para arrumar o problema dos exercícios não aparecerem nenhuma mídia (imagem e som) e também das questões, deve fazer download de uma série de arquivos.
Deve-se copiar os seguintes diretórios que está no servidor da unicamp 

    /path/to/tomcat/webapps/readinweb-uploads
    /path/to/tomcat/webapps/readinweb-course-tool/content/modulos

E também deve-se atualizar com o do banco de dados, as seguintes tabelas:

    readinweb_exercises
    readinweb_activities
    readinweb_modules

# Definir nome do título do servidor
Para definir o nome do título do servidor, deve-se editar o arquivo `/path/to/tomcat/sakai/default.sakai.properties`.
Também deve ser adicionado ao `/path/to/tomcat/bin/setenv.sh` uma nova flag `-Dsakai.home=/path/to/tomcat/sakai` e deve renomear o seguinte arquivo `/path/to/tomcat/sakai/default.sakai.properties` para `/path/to/tomcat/sakai/sakai.properties`

# Autoredirecionamento da url padrao
Para ir para /portal automaticamente.
Deve ser alterado o `conf/server.xml` para tornar isso possível. Para isso, deve desligar antes o servidor e adicionar a seguinte linha de código no arquivo de configuração.

        <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
               prefix="localhost_access_log." suffix=".txt"
               pattern="%h %l %u %t &quot;%r&quot; %s %b" />
        <Context path="" docBase="/opt/tomcat/webapps/portal" reloadable="true" />
    </Host>