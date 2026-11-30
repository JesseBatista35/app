Erros do último boot:

bash
LOG=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
L=$(grep -n "WFLYSRV0049" $LOG | tail -1 | cut -d: -f1)
sed -n "${L},\$p" $LOG | grep -A6 -E "ERROR|WFLYCTL0412" | grep -v elastic | head -80

Estado dos deploys:

bash
/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="deployment-info"
cat /opt/jboss-eap/standalone/deployments/*.failed 2>/dev/null

Sem o export do Artemis, já sei que vai aparecer o erro SIRTA_ARTEMIS_CLUSTER_PASSWORD. Isso já era esperado, e o que procuro são os outros erros. Se o JBoss nem estiver subindo (o CLI não conecta), me manda o tail -100 do server.log.
