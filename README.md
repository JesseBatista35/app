journalctl -u jboss-eap-standalone --since "2026-12-23 12:12:00" --no-pager | grep -E 'WFLYEE0047|WFLYSRV0153|WFLYSRV0010|WFLYSRV0025|WFLYSRV0026'
ls -lat /opt/jboss-eap/standalone/log/ | head
ps -ef | grep -o 'jboss.server.log.dir=[^ ]*' | sort -u


2. Apache parado desde ontem, às 14:56

O ExecStop do serviço tem um erro de digitação: greceful-stop em vez de graceful-stop. Isso explica o status failed, mas não a parada: o Apache recebeu um stop. Pelo horário, minha hipótese é que a release o parou e falhou no deploy do EAR às 15:02, antes de religá-lo.

bash
cp -p /etc/systemd/system/httpd-eap.service /opt/httpd-eap.service.bkp
sed -i 's/greceful-stop/graceful-stop/' /etc/systemd/system/httpd-eap.service
grep Exec /etc/systemd/system/httpd-eap.service
systemctl daemon-reload

/opt/httpd/sbin/apachectl -t

Se der Syntax OK:

bash
systemctl reset-failed httpd-eap
systemctl start httpd-eap
systemctl status httpd-eap --no-pager -l | head -15
ss -lntp | grep -E 'httpd|java'

Se esse arquivo vier de um template da esteira, corrija lá também. Senão, o erro volta e pode afetar outras VMs.

3. Rodar a release

Ao terminar, confira:

bash
ls -la /opt/jboss-eap/standalone/deployments/
systemctl is-active jboss-eap-standalone httpd-eap

O esperado é o EAR com .deployed, nenhum sirotcon-ejb.jar na pasta e os dois serviços active. Se o jar voltar, é a esteira que o está copiando, e a remoção precisa ser feita na origem.

Me mande o resultado da release. Se ela passar, já preparo o texto da W.O.
