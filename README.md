Rode no caddeapllx2899 (só leitura):

D=/opt/jboss-eap/standalone
sudo ls -la --time-style=full-iso $D/deployments/
sudo unzip -tq $D/deployments/gec-ear.ear
sudo /opt/jboss-eap/bin/jboss-cli.sh --connect --command="deployment-info"
sudo grep -nE "gec-ear|WFLYSRV0010|WFLYSRV0009|WFLYSRV0021|WFLYCTL0013|WFLYCTL0412|WFLYDS|Caused by" $D/log/server.log | tail -80
