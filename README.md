^C
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# CLI="/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990"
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
===== 1. ARQUIVOS EM DEPLOYMENTS =====
total 98264
drwxrwxr-x 2 jboss jboss      108 nov 30 18:52 .
drwxrwxr-x 8 jboss jboss       91 nov 25 14:27 ..
-rwxrw-rw- 1 jboss jboss 93140146 nov 30 17:13 sirta-ear.ear
-rw-r--r-- 1 jboss jboss       13 nov 30 17:13 sirta-ear.ear.deployed
-rw-r--r-- 1 jboss jboss  7470020 nov 30 18:51 wmq.jmsra.rar
-rw-r--r-- 1 jboss jboss       13 nov 30 18:51 wmq.jmsra.rar.deployed
===== 2. STATUS DOS DEPLOYS =====
NAME          RUNTIME-NAME  PERSISTENT ENABLED STATUS
sirta-ear.ear sirta-ear.ear false      true    OK
wmq.jmsra.rar wmq.jmsra.rar false      true    OK
===== 3. ERROS DE BOOT =====
            "address" => [("subsystem" => "modcluster")]
        "failure-description" => "WFLYMODCLS0014: São necessários um host e uma porta válidos no formulário host:port,  não é válido"
===== 4. DEPENDENCIAS FALTANDO =====
===== 5. APLICACAO RESPONDE? =====
sirta-web: 200
[root@caddeapllx2898 p585600]#
