
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# /opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="/subsystem=datasources:installed-drivers-list,deployment-info"
{
    "outcome" => "success",
    "result" => [{
        "driver-name" => "h2",
        "deployment-name" => undefined,
        "driver-module-name" => "com.h2database.h2",
        "module-slot" => "main",
        "driver-datasource-class-name" => "",
        "driver-xa-datasource-class-name" => "org.h2.jdbcx.JdbcDataSource",
        "datasource-class-info" => [{"org.h2.jdbcx.JdbcDataSource" => {
            "URL" => "java.lang.String",
            "description" => "java.lang.String",
            "loginTimeout" => "int",
            "password" => "java.lang.String",
            "url" => "java.lang.String",
            "user" => "java.lang.String"
        }}],
        "driver-class-name" => "org.h2.Driver",
        "driver-major-version" => 1,
        "driver-minor-version" => 4,
        "jdbc-compliant" => true
    }]
}
NAME          RUNTIME-NAME  PERSISTENT ENABLED STATUS
ojdbc.jar     ojdbc.jar     false      true    FAILED
sirta-ear.ear sirta-ear.ear false      true    FAILED
wmq.jmsra.rar wmq.jmsra.rar false      true    FAILED
[root@caddeapllx2898 p585600]# sed -n "${L},\$p" $LOG | grep -A8 -E "16:11:38,074|16:11:38,631|16:11:39,027" | head -50
2026-11-30 16:11:38,074 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 47) WFLYCTL0013: Falha na operação ("add") - endereço ([
    ("subsystem" => "datasources"),
    ("jdbc-driver" => "ojdbc6.jar")
]) - falha na descrição: "WFLYJCA0115: O módulo para o driver [com.oracle.ojdbc6] ou uma das suas dependências está faltando: [com.oracle.ojdbc6]"
2026-11-30 16:11:38,095 INFO  [org.jboss.remoting] (MSC service thread 1-4) JBoss Remoting version 5.0.31.Final-redhat-00001
2026-11-30 16:11:38,166 INFO  [org.jboss.as.naming] (ServerService Thread Pool -- 71) WFLYNAM0001: Ativação do Subsistema de Nomeação
2026-11-30 16:11:38,167 INFO  [org.jboss.as.clustering.jgroups] (ServerService Thread Pool -- 62) WFLYCLJG0001: Ativação do subsistema JGroups. Versão do JGroups 4.2.23
2026-11-30 16:11:38,173 INFO  [org.wildfly.extension.io] (ServerService Thread Pool -- 58) WFLYIO001: O operador 'default' configurou automaticamente para as threads de E/S 4 com o máximo de 32 threads de tarefas com base em seus 2 processadores disponíveis.
2026-11-30 16:11:38,174 INFO  [org.jboss.as.naming] (MSC service thread 1-4) WFLYNAM0003: Iniciando o Serviço de Nomeação
--
2026-11-30 16:11:38,631 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 68) WFLYCTL0013: Falha na operação ("add") - endereço ([
    ("subsystem" => "messaging-activemq"),
    ("server" => "default")
]) - falha na descrição: "WFLYCTL0211: Não foi possível resolver a expressão '${env.SIRTA_ARTEMIS_CLUSTER_PASSWORD}'"
2026-11-30 16:11:38,680 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0012: Servidor default-server foi iniciado.
2026-11-30 16:11:38,680 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) Queuing requests.
2026-11-30 16:11:38,680 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0018: Iniciando host default-host
2026-11-30 16:11:38,762 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0006: UndertowHTTP ouvinte default escutando em 0.0.0.0:8080
2026-11-30 16:11:38,770 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0006: UndertowAJP ouvinte ajp escutando em 127.0.0.1:8009
--
2026-11-30 16:11:39,027 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("add") - endereço ([
    ("core-service" => "management"),
    ("security-realm" => "ApplicationRealm")
]) - falha na descrição: "WFLYCTL0211: Não foi possível resolver a expressão '${env.SIRTA_HTTPS_STORE_PASSWORD}'"
2026-11-30 16:11:39,035 INFO  [org.jboss.as.server.deployment.scanner] (MSC service thread 1-2) WFLYDS0013: Foi iniciado FileSystemDeploymentService para o diretório /opt/jboss-eap/standalone/deployments
2026-11-30 16:11:39,040 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0027: Iniciando a implantação do "sirta-ear.ear" (runtime-name: "sirta-ear.ear")
2026-11-30 16:11:39,042 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0027: Iniciando a implantação do "wmq.jmsra.rar" (runtime-name: "wmq.jmsra.rar")
2026-11-30 16:11:39,042 INFO  [org.jboss.as.server.deployment] (MSC service thread 1-4) WFLYSRV0027: Iniciando a implantação do "ojdbc.jar" (runtime-name: "ojdbc.jar")
2026-11-30 16:11:39,904 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-1) WFLYSRV0059: A entrada do caminho da classe connector.jar em /content/wmq.jmsra.rar/com.ibm.mq.jar não direciona a um jar válido para a referência do caminho da classe.
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# grep -E "SIRTA_HTTPS|SIRTA_ARTEMIS" /opt/jboss-eap/bin/standalone.conf
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
