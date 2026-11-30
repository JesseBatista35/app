Os três deployments ainda aparecem FAILED, mas o CLI rodou logo depois do restart, sem o sleep, e o JBoss pode não ter terminado de subir. Espere um pouco e veja de novo:

bash
sleep 30
/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="deployment-info"

Se continuar FAILED, pegue o erro deste boot:

bash
LOG=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
L=$(grep -n "WFLYSRV0049" $LOG | tail -1 | cut -d: -f1)
sed -n "${L},\$p" $LOG | grep -A8 -E "ERROR|WFLYCTL0412" | grep -v -E "elastic|modcluster|ARTEMIS|https|ApplicationRealm|messaging" | head -60

O comando já esconde os erros conhecidos (Artemis, HTTPS, mod_cluster, APM). O que sobrar é o problema novo, provavelmente conexão com o banco, o MQ ou o LDAP.
