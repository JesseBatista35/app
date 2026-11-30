oot@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# LOG=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
[root@caddeapllx2898 p585600]# L=$(grep -n "WFLYSRV0049" $LOG | tail -1 | cut -d: -f1)
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# sed -n "${L},\$p" $LOG | grep -E "ERROR|WARN.*WFLYJCA|WFLYCTL0412|WFLYCTL0180|Caused by|não encontrado|not found" | head -60
        co.elastic.apm.agent.shaded.slf4j.simpleLogger.log.co.elastic.apm = ERROR
2026-11-30 16:11:38,074 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 47) WFLYCTL0013: Falha na operação ("add") - endereço ([
2026-11-30 16:11:38,264 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 70) WFLYCTL0013: Falha na operação ("add") - endereço ([("subsystem" => "modcluster")]) - falha na descrição: "WFLYMODCLS0014: São necessários um host e uma porta válidos no formulário host:port,  não é válido"
2026-11-30 16:11:38,616 WARN  [org.wildfly.extension.elytron] (MSC service thread 1-1) WFLYELY01084: KeyStore /opt/jboss-eap/standalone/configuration/application.keystore não encontrado; ele será gerado automaticamente na primeira utilização com um certificado autoassinado para o host localhost
2026-11-30 16:11:38,631 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 68) WFLYCTL0013: Falha na operação ("add") - endereço ([
2026-11-30 16:11:39,027 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("add") - endereço ([
2026-11-30 16:11:44,777 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("add") - endereço ([
    "WFLYCTL0412: Serviços necessários que não estão instalados:" => ["jboss.jdbc-driver.ojdbc6_jar"],
    "WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências " => [
2026-11-30 16:11:44,778 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("add") - endereço ([
    "WFLYCTL0412: Serviços necessários que não estão instalados:" => [
    "WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências " => [
2026-11-30 16:11:44,825 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("add") - endereço ([
    "WFLYCTL0412: Serviços necessários que não estão instalados:" => ["org.wildfly.core.management.security.realm.ApplicationRealm"],
    "WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências " => ["jboss.remoting.remoting-http-upgrade-service.http-remoting-connector faltam [org.wildfly.core.management.security.realm.ApplicationRealm]"]
2026-11-30 16:11:44,826 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("add") - endereço ([
    "WFLYCTL0412: Serviços necessários que não estão instalados:" => ["org.wildfly.core.management.security.realm.ApplicationRealm"],
    "WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências " => ["org.wildfly.undertow.listener.https faltam [org.wildfly.core.management.security.realm.ApplicationRealm]"]
2026-11-30 16:11:44,826 ERROR [org.jboss.as.controller.management-operation] (Controller Boot Thread) WFLYCTL0013: Falha na operação ("add") - endereço ([
    "WFLYCTL0412: Serviços necessários que não estão instalados:" => ["org.wildfly.core.management.security.realm.ApplicationRealm"],
    "WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências " => ["org.wildfly.undertow.http-invoker.host.default-host.http-invoker faltam [org.wildfly.core.management.security.realm.ApplicationRealm]"]
2026-11-30 16:11:44,888 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 9654ms - Iniciado(s) 399 de serviços 777 (18 serviços falharam ou tinham dependências ausentes, os serviços 471 estão lentos, passivos ou sob demanda)
2026-11-30 16:11:45,215 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 1) WFLYCTL0013: Falha na operação ("read-attribute") - endereço ([
2026-11-30 16:12:04,199 INFO  [stdout] (elastic-apm-remote-config-poller) 2026-11-30 16:12:04.197 [elastic-apm-remote-config-poller] ERROR co.elastic.apm.agent.configuration.ApmServerConfigurationSource - connect timed out
2026-11-30 16:12:19,128 INFO  [stdout] (elastic-apm-server-reporter) 2026-11-30 16:12:19.128 [elastic-apm-server-reporter] ERROR co.elastic.apm.agent.report.IntakeV2ReportingEventHandler - Failed to handle event of type METRICS with this error: connect timed out
2026-11-30 16:12:49,102 INFO  [stdout] (elastic-apm-server-reporter) 2026-11-30 16:12:49.102 [elastic-apm-server-reporter] ERROR co.elastic.apm.agent.report.IntakeV2ReportingEventHandler - Failed to handle event of type METRICS with this error: connect timed out
2026-11-30 16:13:19,104 INFO  [stdout] (elastic-apm-server-reporter) 2026-11-30 16:13:19.104 [elastic-apm-server-reporter] ERROR co.elastic.apm.agent.report.IntakeV2ReportingEventHandler - Failed to handle event of type METRICS with this error: connect timed out
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# ls -la /opt/jboss-eap/standalone/deployments/
total 100920
drwxrwxr-x 2 jboss jboss      151 nov 30 16:11 .
drwxrwxr-x 8 jboss jboss       91 nov 25 14:27 ..
-rw-r--r-- 1 jboss jboss  2714189 nov 30 15:54 ojdbc.jar
-rw-r--r-- 1 jboss jboss        9 nov 30 15:54 ojdbc.jar.deployed
-rwxrw-rw- 1 jboss jboss 93140146 nov 30 15:32 sirta-ear.ear
-rw-r--r-- 1 jboss jboss       13 nov 30 15:32 sirta-ear.ear.deployed
-rw-r--r-- 1 jboss jboss  7470020 nov 30 15:54 wmq.jmsra.rar
-rw-r--r-- 1 jboss jboss       13 nov 30 15:54 wmq.jmsra.rar.deployed
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
