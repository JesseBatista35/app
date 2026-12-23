1. Teste rápido da aplicação

O log do boot também ficou sem conferir. Dá para ver os dois de uma vez:

bash
journalctl -u jboss-eap-standalone --since "2026-12-23 12:12:00" --no-pager | grep -E 'WFLYEE0047|WFLYSRV0153|WFLYSRV0010|WFLYSRV0025|WFLYSRV0026|WFLYUT0021'
ls -lat /opt/jboss-eap/standalone/log/ | head -5

O WFLYUT0021 mostra o contexto da aplicação. Com ele, teste direto no JBoss e depois pelo Apache:

bash
curl -s  -o /dev/null -w 'JBoss:  %{http_code}\n' http://127.0.0.1:8080/<contexto>/
curl -sk -o /dev/null -w 'Apache: %{http_code}\n' https://127.0.0.1/<contexto>/

200, 302 ou 401 indicam que a aplicação está respondendo. Um 404 só no Apache pode ser apenas o vhost, que depende do nome da URL. Um 503 só no Apache indica falha na comunicação dele com o JBoss.

2. Rodar a release do SIGSJ-internet em TQS

Quando terminar:

bash
ls -la /opt/jboss-eap/standalone/deployments/
systemctl is-active jboss-eap-standalone httpd-eap
grep ExecStop /etc/systemd/system/httpd-eap.service
sirotcon-ejb.jar não voltou: a remoção é definitiva.
sirotcon-ejb.jar voltou: a esteira o está copiando, e é preciso tirar da origem.
greceful-stop voltou: o erro está no template da esteira e precisa ser corrigido lá.

Detalhe sem urgência: o processo do Apache está com -f httpd.conf -E httpd.log repetido seis vezes. Parece que algo acrescenta esses parâmetros ao apachectl a cada execução, possivelmente a própria esteira. Não atrapalha o funcionamento, mas vale avisar quem a mantém.

Me mande o resultado da release. Se passar, já respondo com o texto da W.O.
