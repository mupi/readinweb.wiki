## Autoredirecionamento da url padrao (para ir para /portal automaticamente).
Deve ser alterado o `conf/server.xml` para tornar isso possível. Para isso, deve desligar antes o servidor e adicionar a seguinte linha de código no arquivo de configuração.

        <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
               prefix="localhost_access_log." suffix=".txt"
               pattern="%h %l %u %t &quot;%r&quot; %s %b" />
        <Context path="" docBase="/opt/tomcat/webapps/portal" reloadable="true" />
    </Host>