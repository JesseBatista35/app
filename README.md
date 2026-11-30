Pegue os erros só do último boot:

bash
LOG=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
L=$(grep -n "WFLYSRV0049" $LOG | tail -1 | cut -d: -f1)
sed -n "${L},\$p" $LOG | grep -E "ERROR|WARN.*WFLYJCA|WFLYCTL0412|WFLYCTL0180|Caused by|não encontrado|not found" | head -60

E o estado dos deploys:

bash
ls -la /opt/jboss-eap/standalone/deployments/

Me cola as duas saídas. Pelo número de serviços, o mais provável é um destes: módulo com.oracle.ojdbc6 ausente, wmq.jmsra.rar com nome errado, ${env.SIRTA_*} não definida ou o vault (vault-des) não encontrado.
