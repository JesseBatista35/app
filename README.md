última falha foi ontem, 22/12, às 15:02). O primeiro comando abaixo confirma se o motivo da falha é esse mesmo:

bash
cd /opt/jboss-eap/standalone/deployments
cat sigsj_internet-ear.ear.failed; echo
grep -h -A3 WFLYEE0047 ../log/server.log* | tail -8

Se o conflito em java:global/SERVER aparecer, siga:

bash
systemctl stop jboss-eap-standalone

BKP=/opt/backup_sirotcon_$(date +%Y%m%d_%H%M)
mkdir -p "$BKP"
mv sirotcon-ejb.jar sirotcon-ejb.jar.deployed sigsj_internet-ear.ear.failed "$BKP"/
touch sigsj_internet-ear.ear.dodeploy
chown jboss:jboss sigsj_internet-ear.ear.dodeploy
ls -la . "$BKP"

date
systemctl start jboss-eap-standalone
sleep 90

ls -la
grep -E 'WFLYEE0047|WFLYSRV0153|WFLYSRV0010|WFLYSRV0025|WFLYSRV0026' ../log/server.log | tail -10

Também movi o .failed e criei o .dodeploy porque, com o marcador de falha presente, o JBoss pode não tentar subir o EAR de novo no start. Assim você valida antes de rodar a release.

Resultado esperado: sigsj_internet-ear.ear.deployed na pasta e WFLYSRV0025 com horário posterior ao do date. Depois, rode a release para confirmar que ela passa e que o sirotcon-ejb.jar não volta.

Outro problema, fora do pedido da WO: o httpd-eap.service está em failed. Isso não impede o deploy, mas a URL pode não responder se passar por esse Apache. Para ver o motivo:

bash
systemctl status httpd-eap --no-pager -l
journalctl -u httpd-eap -n 30 --no-pager

Me mande a saída do .failed e a do pós-start.
