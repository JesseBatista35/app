[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# LOG=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
[root@caddeapllx2898 p585600]# L=$(grep -n "WFLYSRV0049" $LOG | tail -1 | cut -d: -f1)
[root@caddeapllx2898 p585600]# sed -n "${L},\$p" $LOG | grep -A6 -E "ERROR|WFLYCTL0412" | grep -v elastic | head -80
--
2026-11-30 16:30:22,442 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 70) WFLYCTL0013: Falha na operação ("add") - endereço ([("subsystem" => "modcluster")]) - falha na descrição: "WFLYMODCLS0014: São necessários um host e uma porta válidos no formulário host:port,  não é válido"
2026-11-30 16:30:22,414 INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-1) WFLYJCA0018: Serviço de driver iniciado com nome-do-driver = h2
2026-11-30 16:30:22,484 INFO  [org.jboss.as.security] (MSC service thread 1-2) WFLYSEC0001: Versão =5.0.3.Final-redhat-00009 PicketBox atual
2026-11-30 16:30:22,490 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-4) WFLYUT0003: Iniciando Undertow 2.2.37.SP2-redhat-00001
2026-11-30 16:30:22,510 INFO  [org.jboss.as.naming] (MSC service thread 1-3) WFLYNAM0003: Iniciando o Serviço de Nomeação
2026-11-30 16:30:22,526 INFO  [org.jboss.as.mail.extension] (MSC service thread 1-1) WFLYMAIL0001: Sessão de e-mail associada [java:jboss/mail/Default]
2026-11-30 16:30:22,663 INFO  [org.wildfly.extension.undertow] (ServerService Thread Pool -- 81) WFLYUT0014: Criando identificador de arquivo para caminho de acesso '/opt/jboss-eap/welcome-content' com as opções [directory-listing: 'false', follow-symlink: 'false', case-sensitive: 'true', safe-symlink-paths: '[]']
--
2026-11-30 16:30:22,685 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 68) WFLYCTL0013: Falha na operação ("add") - endereço ([
    ("subsystem" => "messaging-activemq"),
    ("server" => "default")
]) - falha na descrição: "WFLYCTL0211: Não foi possível resolver a expressão '${env.SIRTA_ARTEMIS_CLUSTER_PASSWORD}'"
2026-11-30 16:30:22,738 WARN  [org.wildfly.extension.elytron] (MSC service thread 1-3) WFLYELY01084: KeyStore /opt/jboss-eap/standalone/configuration/application.keystore não encontrado; ele será gerado automaticamente na primeira utilização com um certificado autoassinado para o host localhost
2026-11-30 16:30:23,054 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-1) WFLYUT0012: Servidor default-server foi iniciado.
2026-11-30 16:30:23,063 INFO  [org.wildfly.extension.undertow] (MSC service thread 1-1) Queuing requests.
--
2026-11-30 16:30:23,452 ERROR [org.jboss.msc.service.fail] (MSC service thread 1-3) MSC000001: Failed to start service org.wildfly.undertow.listener.https: org.jboss.msc.service.StartException in service org.wildfly.undertow.listener.https: Failed to start service
        at org.jboss.msc.service.ServiceControllerImpl$StartTask.execute(ServiceControllerImpl.java:1731)
        at org.jboss.msc.service.ServiceControllerImpl$ControllerTask.run(ServiceControllerImpl.java:1559)
        at org.jboss.threads.ContextClassLoaderSavingRunnable.run(ContextClassLoaderSavingRunnable.java:35)
        at org.jboss.threads.EnhancedQueueExecutor.safeRun(EnhancedQueueExecutor.java:1990)
        at org.jboss.threads.EnhancedQueueExecutor$ThreadBody.doRunTask(EnhancedQueueExecutor.java:1486)
        at org.jboss.threads.EnhancedQueueExecutor$ThreadBody.run(EnhancedQueueExecutor.java:1363)
--
2026-11-30 16:30:28,739 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("add") - endereço ([
    ("subsystem" => "datasources"),
    ("data-source" => "SirtaDS-Des")
]) - falha na descrição: {
    "WFLYCTL0412: Serviços necessários que não estão instalados:" => ["jboss.jdbc-driver.ojdbc_jar"],
    "WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências " => [
        "jboss.driver-demander.java:/jdbc/OracleSirtaDS faltam [jboss.jdbc-driver.ojdbc_jar]",
        "org.wildfly.data-source.SirtaDS-Des faltam [jboss.jdbc-driver.ojdbc_jar]"
    ]
}
2026-11-30 16:30:28,798 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("add") - endereço ([
    ("subsystem" => "datasources"),
    ("data-source" => "SirtaDS-Des")
]) - falha na descrição: {
    "WFLYCTL0412: Serviços necessários que não estão instalados:" => [
        "jboss.jdbc-driver.ojdbc_jar",
        "jboss.jdbc-driver.ojdbc_jar"
    ],
    "WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências " => [
        "jboss.driver-demander.java:/jdbc/OracleSirtaDS faltam [jboss.jdbc-driver.ojdbc_jar]",
        "org.wildfly.data-source.SirtaDS-Des faltam [jboss.jdbc-driver.ojdbc_jar]",
--
2026-11-30 16:30:28,800 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("add") - endereço ([
    ("subsystem" => "undertow"),
    ("server" => "default-server"),
    ("https-listener" => "https")
]) - falha na descrição: {"WFLYCTL0080: Falha de serviços" => {"org.wildfly.undertow.listener.https" => "Failed to start service
    Caused by: java.lang.IllegalStateException: WFLYUT0079: Nenhum Contexto SSL disponível a partir do domínio de segurança 'ApplicationRealm'. Ou o domínio não está configurado para SSL, ou o servidor foi recarregado depois que a configuração SSL foi adicionada."}}
2026-11-30 16:30:28,824 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 48) WFLYSRV0010: "ojdbc.jar" foi implantado (runtime-name: "ojdbc.jar")
--
2026-11-30 16:30:28,881 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 9924ms - Iniciado(s) 406 de serviços 779 (16 serviços falharam ou tinham dependências ausentes, os serviços 471 estão lentos, passivos ou sob demanda)
2026-11-30 16:30:28,882 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: A interface de gerenciamento http escutando em http://0.0.0.0:9990/management
2026-11-30 16:30:28,882 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0051: O console de administração escutando em http://0.0.0.0:9990
2026-11-30 16:30:29,324 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 1) WFLYCTL0013: Falha na operação ("read-attribute") - endereço ([
    ("subsystem" => "messaging-activemq"),
    ("server" => "default")
]) - falha na descrição: "WFLYMSGAMQ0054: Nenhum servidor ActiveMQ disponível com o nome default"
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# /opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="deployment-info"
NAME          RUNTIME-NAME  PERSISTENT ENABLED STATUS
ojdbc.jar     ojdbc.jar     false      true    FAILED
sirta-ear.ear sirta-ear.ear false      true    FAILED
wmq.jmsra.rar wmq.jmsra.rar false      true    FAILED
[root@caddeapllx2898 p585600]# cat /opt/jboss-eap/standalone/deployments/*.failed 2>/dev/null
[root@caddeapllx2898 p585600]#
