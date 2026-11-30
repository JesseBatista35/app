eus.yaml -javaagent:/opt/apm_agent/elastic-apm-agent-1.15.0.jar -Delastic.apm.config_file=/opt/apm_agent/elasticapm-1.15.0.properties -Delastic.apm.service_name=sirta-legado-esteira -Delastic.apm.environment=DES -Delastic.apm.application_packages=br.gov.caixa -Delastic.apm.server_urls=https://apm-server-devops.apps.produtos4.caixa/ -Delastic.apm.global_labels=deployment=sirta-legado-esteira-des-esteiras -Dorg.jboss.boot.log.file=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log -Dlogging.configuration=file:/opt/jboss-eap/standalone/configuration/logging.properties -jar /opt/jboss-eap/jboss-modules.jar -mp /opt/jboss-eap/modules org.jboss.as.standalone -Djboss.home.dir=/opt/jboss-eap -Djboss.server.base.dir=/opt/jboss-eap/standalone -b 0.0.0.0 -bmanagement 0.0.0.0 -Djboss.server.base.dir=/opt/jboss-eap/standalone -Djboss.server.log.dir=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira -c standalone-full-ha.xml
p585600   238502  238472  0 18:41 pts/5    00:00:00 grep --color=auto jboss
[p585600@caddeapllx2898 ~]$ ^C
[p585600@caddeapllx2898 ~]$ CLI="/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990"
LOG=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
CFG=/opt/jboss-eap/standalone/configuration/standalone-full-ha.xml
L=$(grep -n "WFLYSRV0049" $LOG | tail -1 | cut -d: -f1)

echo "===== 1. DEPLOYMENTS ====="
$CLI --commands="deployment-info"

echo "===== 2. ERROS DE BOOT ====="
$CLI --commands="/core-service=management:read-boot-errors" | grep -E "address|failure-description|=>.*\(" | head -40

echo "===== 3. DEPENDENCIAS FALTANDO ====="
sed -n "${L},\$p" $LOG | grep -A3 "WFLYCTL0184" | cut -c1-400

echo "===== 4. CONFIG ATUAL ====="
grep -n -E "ojdbc|https-listener|ARTEMIS" $CFG
grep -n -E "ARTEMIS|SIRTA_HTTPS" /opt/jboss-eap/bin/standalone.conf
ls /opt/jboss-eap/modules/com/oracle/ 2>/dev/null
ls /opt/jboss-eap/standalone/deployments/
===== 1. DEPLOYMENTS =====
NAME          RUNTIME-NAME  PERSISTENT ENABLED STATUS
sirta-ear.ear sirta-ear.ear false      true    FAILED
===== 2. ERROS DE BOOT =====
            "address" => [("deployment" => "sirta-ear.ear")]
        "failure-description" => "{\"WFLYCTL0412: Serviços necessários que não estão instalados:\" => [\"jboss.naming.context.java.jms.SidConnectionFactory\",\"jboss.naming.context.java.jms.\\\"SIBAR.REQ.DEBITO_CONTA\\\"\",\"jboss.naming.context.java.jms.\\\"SIBAR.RSP.DEBITO_CONTA\\\"\",\"jboss.naming.context.java.jms.SicliConnectionFactory\",\"jboss.naming.context.java.jms.SispiPixQueueConnectionFactory\",\"jboss.naming.context.java.jms.\\\"SISPI.REQ.SIRTA_PIX\\\"\",\"jboss.naming.context.java.jms.\\\"SIBAR.REQ.CONSULTA_CLIENTE\\\"\",\"jboss.naming.context.java.jms.\\\"SIBAR.RSP.CONSULTA_CLIENTE\\\"\"],\"WFLYCTL0180: Os serviços com falta/indisponibilidade de dependências \" => [\"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SidJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SidJmsServiceBean\\\".queueRSP faltam [jboss.naming.context.java.jms.\\\"SIBAR.RSP.DEBITO_CONTA\\\"]\",\"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SidJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SidJmsServiceBean\\\".queueREQ faltam [jboss.naming.context.java.jms.\\\"SIBAR.REQ.DEBITO_CONTA\\\"]\",\"jboss.naming.context.java.comp.sirta-ear.\\\"sirta-ejb-06.68.01.04\\\".CampanhaDevolucaoPixServiceBean.env.\\\"br.gov.caixa.sirta.service.CampanhaDevolucaoPixServiceBean\\\".connectionFactory faltam [jboss.naming.context.java.jms.SispiPixQueueConnectionFactory]\",\"jboss.naming.context.java.comp.sirta-ear.\\\"sirta-ejb-06.68.01.04\\\".CampanhaDevolucaoPixServiceBean.env.\\\"br.gov.caixa.sirta.service.CampanhaDevolucaoPixServiceBean\\\".queueREQ faltam [jboss.naming.context.java.jms.\\\"SISPI.REQ.SIRTA_PIX\\\"]\",\"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SidJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SidJmsServiceBean\\\".connectionFactory faltam [jboss.naming.context.java.jms.SidConnectionFactory]\",\"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SicliJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SicliJmsServiceBean\\\".queueRSP faltam [jboss.naming.context.java.jms.\\\"SIBAR.RSP.CONSULTA_CLIENTE\\\"]\",\"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SicliJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SicliJmsServiceBean\\\".queueREQ faltam [jboss.naming.context.java.jms.\\\"SIBAR.REQ.CONSULTA_CLIENTE\\\"]\",\"jboss.naming.context.java.comp.sirta-ear.\\\"sibar-ejb-06.68.01.04\\\".SicliJmsServiceBean.env.\\\"br.gov.caixa.sibar.service.SicliJmsServiceBean\\\".connectionFactory faltam [jboss.naming.context.java.jms.SicliConnectionFactory]\"]}",
===== 3. DEPENDENCIAS FALTANDO =====
 de status de serviçoWFLYCTL0184: Não falta/insatisfaz nenhuma das dependências:
service jboss.naming.context.java.jms."SIBAR.REQ.CONSULTA_CLIENTE" (faltam) dependentes: [service jboss.naming.context.java.comp.sirta-ear."sibar-ejb-06.68.01.04".SicliJmsServiceBean.env."br.gov.caixa.sibar.service.SicliJmsServiceBean".queueREQ]
service jboss.naming.context.java.jms."SIBAR.REQ.DEBITO_CONTA" (faltam) dependentes: [service jboss.naming.context.java.comp.sirta-ear."sibar-ejb-06.68.01.04".SidJmsServiceBean.env."br.gov.caixa.sibar.service.SidJmsServiceBean".queueREQ]
service jboss.naming.context.java.jms."SIBAR.RSP.CONSULTA_CLIENTE" (faltam) dependentes: [service jboss.naming.context.java.comp.sirta-ear."sibar-ejb-06.68.01.04".SicliJmsServiceBean.env."br.gov.caixa.sibar.service.SicliJmsServiceBean".queueRSP]
===== 4. CONFIG ATUAL =====
238:          <driver>ojdbc6</driver>
254:          <driver name="ojdbc6" module="com.oracle.ojdbc6">
840:        <https-listener name="https" socket-binding="https" security-realm="ApplicationRealm" enable-http2="true" />
ojdbc6
sirta-ear.ear  sirta-ear.ear.failed
[p585600@caddeapllx2898 ~]$
