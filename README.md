
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]# /opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="deployment-info"
NAME          RUNTIME-NAME  PERSISTENT ENABLED STATUS
ojdbc.jar     ojdbc.jar     false      true    FAILED
sirta-ear.ear sirta-ear.ear false      true    FAILED
wmq.jmsra.rar wmq.jmsra.rar false      true    FAILED
[root@caddeapllx2898 configuration]# LOG=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
[root@caddeapllx2898 configuration]# L=$(grep -n "WFLYSRV0049" $LOG | tail -1 | cut -d: -f1)
sed -n "${L},\$p" $LOG | grep -A8 -E "ERROR|WFLYCTL0412" | grep -v -E "elastic|modcluster|ARTEMIS|https|ApplicationRealm|messaging" | head -60
--
2026-11-30 16:36:03,820 INFO  [org.jboss.as.security] (ServerService Thread Pool -- 77) WFLYSEC0002: Ativação do Subsistema de Segurança
2026-11-30 16:36:03,876 INFO  [org.jboss.as.webservices] (ServerService Thread Pool -- 82) WFLYWS0002: Ativação da Extensão WebServices
2026-11-30 16:36:03,879 INFO  [org.jboss.as.security] (MSC service thread 1-4) WFLYSEC0001: Versão =5.0.3.Final-redhat-00009 PicketBox atual
2026-11-30 16:36:03,911 INFO  [org.wildfly.extension.io] (ServerService Thread Pool -- 58) WFLYIO001: O operador 'default' configurou automaticamente para as threads de E/S 4 com o máximo de 32 threads de tarefas com base em seus 2 processadores disponíveis.
2026-11-30 16:36:03,917 INFO  [org.wildfly.extension.health] (ServerService Thread Pool -- 55) WFLYHEALTH0001: Ativando o Subsistema Básico de integridade
2026-11-30 16:36:03,944 INFO  [org.wildfly.extension.metrics] (ServerService Thread Pool -- 69) WFLYMETRICS0001: Ativando o subsistema de métricas de base
2026-11-30 16:36:03,962 INFO  [org.jboss.as.connector.subsystems.datasources] (ServerService Thread Pool -- 47) WFLYJCA0004: Implantação do driver compatível-JDBC class org.h2.Driver (versão 1.4)
2026-11-30 16:36:03,990 INFO  [org.jboss.as.connector] (MSC service thread 1-1) WFLYJCA0009: Inicialização do Subsistema Jakarta Connectors (WildFly/IronJacamar 1.5.21.Final-redhat-00001)
--
2026-11-30 16:36:04,254 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 68) WFLYCTL0013: Falha na operação ("add") - endereço ([
    ("server" => "default")
2026-11-30 16:36:04,269 INFO  [org.jboss.as.ejb3] (MSC service thread 1-2) WFLYEJB0481: O pool estrito slsb-strict-max-pool está utilizando um tamanho de instância máximo de 32 (por classe) que é derivado do tamanho de pool do thead de trabalho.
2026-11-30 16:36:04,269 INFO  [org.jboss.as.ejb3] (MSC service thread 1-1) WFLYEJB0482: O pool estrito mdb-strict-max-pool está utilizando um tamanho de instância máximo de 8 (por classe) que é derivado do número de CPUs neste host.
2026-11-30 16:36:04,289 INFO  [org.jboss.as.mail.extension] (MSC service thread 1-2) WFLYMAIL0001: Sessão de e-mail associada [java:jboss/mail/Default]
2026-11-30 16:36:04,335 INFO  [org.jboss.as.connector.subsystems.datasources] (ServerService Thread Pool -- 47) WFLYJCA0004: Implantação do driver compatível-JDBC class oracle.jdbc.OracleDriver (versão 11.2)
2026-11-30 16:36:04,369 WARN  [org.wildfly.extension.elytron] (MSC service thread 1-4) WFLYELY00023: O arquivo '/opt/jboss-eap/standalone/configuration/application.keystore' da KeyStore não existe. Usado em branco.
--
        at org.jboss.msc.service.ServiceControllerImpl$StartTask.execute(ServiceControllerImpl.java:1731)
        at org.jboss.msc.service.ServiceControllerImpl$ControllerTask.run(ServiceControllerImpl.java:1559)
        at org.jboss.threads.ContextClassLoaderSavingRunnable.run(ContextClassLoaderSavingRunnable.java:35)
        at org.jboss.threads.EnhancedQueueExecutor.safeRun(EnhancedQueueExecutor.java:1990)
        at org.jboss.threads.EnhancedQueueExecutor$ThreadBody.doRunTask(EnhancedQueueExecutor.java:1486)
        at org.jboss.threads.EnhancedQueueExecutor$ThreadBody.run(EnhancedQueueExecutor.java:1363)
        at java.lang.Thread.run(Thread.java:750)
--
2026-11-30 16:36:10,317 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("add") - endereço ([
    ("subsystem" => "undertow"),
    ("server" => "default-server"),
2026-11-30 16:36:10,338 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 48) WFLYSRV0010: "ojdbc.jar" foi implantado (runtime-name: "ojdbc.jar")
2026-11-30 16:36:10,339 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 48) WFLYSRV0010: "wmq.jmsra.rar" foi implantado (runtime-name: "wmq.jmsra.rar")
2026-11-30 16:36:10,339 INFO  [org.jboss.as.server] (ServerService Thread Pool -- 48) WFLYSRV0010: "sirta-ear.ear" foi implantado (runtime-name: "sirta-ear.ear")
--
2026-11-30 16:36:10,397 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 9569ms - Iniciado(s) 413 de serviços 781 (12 serviços falharam ou tinham dependências ausentes, os serviços 471 estão lentos, passivos ou sob demanda)
2026-11-30 16:36:10,398 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: A interface de gerenciamento http escutando em http://0.0.0.0:9990/management
2026-11-30 16:36:10,398 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0051: O console de administração escutando em http://0.0.0.0:9990
2026-11-30 16:36:10,673 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 1) WFLYCTL0013: Falha na operação ("read-attribute") - endereço ([
    ("server" => "default")
]) - falha na descrição: "WFLYMSGAMQ0054: Nenhum servidor ActiveMQ disponível com o nome default"
2026-11-30 16:36:15,144 INFO  [org.jboss.as.protocol] (management I/O-1) WFLYPRT0057: Tarefa  cancelada pela interrupção do thread Thread[management-handler-thread - 1,5,management-handler-thread]
[root@caddeapllx2898 configuration]#
