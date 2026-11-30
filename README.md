Mas o 404 em /sirta-web/ mostra que a parte web não registrou o contexto. Algum serviço do EAR está esperando uma dependência, e é isso que o JBoss marca como FAILED. O motivo aparece no "relatório de status de serviços" que o JBoss grava no fim do boot:

bash
LOG=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
L=$(grep -n "WFLYSRV0049" $LOG | tail -1 | cut -d: -f1)
sed -n "${L},\$p" $LOG | grep -A25 -E "WFLYCTL0183|WFLYCTL0184|WFLYCTL0186" | head -60
sed -n "${L},\$p" $LOG | grep -E "WFLYUT0021|contexto da Web|context" | head -20
O primeiro mostra qual serviço do EAR está faltando, por exemplo algo de messaging, activemq ou jms.
O segundo mostra se algum contexto web foi registrado (WFLYUT0021) e com qual nome. O context-root pode não ser /sirta-web.

Se o primeiro mostrar dependência de activemq/messaging, a causa é o Artemis. Nesse caso, o teste rápido no servidor é:

bash
echo 'export SIRTA_ARTEMIS_CLUSTER_PASSWORD="teste123"' >> /opt/jboss-eap/bin/standalone.conf
systemctl restart jboss-eap-standalone

Depois, rode o deployment-info de novo.
