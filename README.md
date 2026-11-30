echo 'export SIRTA_ARTEMIS_CLUSTER_PASSWORD="teste123"' >> /opt/jboss-eap/bin/standalone.conf
systemctl restart jboss-eap-standalone
sleep 40
/opt/jboss-eap/bin/jboss-cli.sh -c --controller=localhost:9990 --commands="deployment-info"
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/sirta-web/

