
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# tail -f /logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log | grep --line-buffered -E "ERROR|WFLYSRV0010|WFLYSRV0025|WFLYSRV0026|WFLYCTL0412|Exception"
2026-11-30 16:11:44,888 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 9654ms - Iniciado(s) 399 de serviços 777 (18 serviços falharam ou tinham dependências ausentes, os serviços 471 estão lentos, passivos ou sob demanda)
2026-11-30 16:11:45,215 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 1) WFLYCTL0013: Falha na operação ("read-attribute") - endereço ([
2026-11-30 16:12:04,199 INFO  [stdout] (elastic-apm-remote-config-poller) 2026-11-30 16:12:04.197 [elastic-apm-remote-config-poller] ERROR co.elastic.apm.agent.configuration.ApmServerConfigurationSource - connect timed out

