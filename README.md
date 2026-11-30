Teste rápido no servidor, sem esperar a release

O RAR das 15:54 provavelmente ainda está no cache de conteúdo do JBoss:

bash
find /opt/jboss-eap/standalone/data/content -type f -size 7470020c

Se aparecer um arquivo .../content:

bash
cp <caminho-encontrado> /opt/jboss-eap/standalone/deployments/wmq.jmsra.rar
chown jboss:jboss /opt/jboss-eap/standalone/deployments/wmq.jmsra.rar
rm -f /opt/jboss-eap/standalone/deployments/sirta-ear.ear.failed
systemctl restart jboss-eap-standalone
sleep 40
/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="deployment-info"

Depois, independente do teste:

Remova a linha 840 (<https-listener ...>) do XML no repositório. Ela continua lá e gera erro no boot, embora não bloqueie o EAR.
O grep ARTEMIS não achou nada nem no XML nem no standalone.conf. Então o Morales tirou a referência ao ${env.SIRTA_ARTEMIS_CLUSTER_PASSWORD} do XML, e por isso o Artemis subiu. Está ok, não precisa mais do export.
