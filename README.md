CLI="/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990"
LOG=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
L=$(grep -n "WFLYSRV0049" $LOG | tail -1 | cut -d: -f1)

echo "===== 1. ARQUIVOS EM DEPLOYMENTS ====="
ls -la /opt/jboss-eap/standalone/deployments/

echo "===== 2. STATUS DOS DEPLOYS ====="
$CLI --commands="deployment-info"

echo "===== 3. ERROS DE BOOT ====="
$CLI --commands="/core-service=management:read-boot-errors" | grep -E "address|failure-description" | cut -c1-300 | head -30

echo "===== 4. DEPENDENCIAS FALTANDO ====="
sed -n "${L},\$p" $LOG | grep -A5 "WFLYCTL0184" | cut -c1-300

echo "===== 5. APLICACAO RESPONDE? ====="
curl -s -o /dev/null -w "sirta-web: %{http_code}\n" http://localhost:8080/sirta-web/
