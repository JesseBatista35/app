CLI="/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990"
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
