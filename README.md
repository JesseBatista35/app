1. Ver quais hosts estão conectados (tudo leitura)

bash
ss -nt state established '( sport = :9999 )'

2. Ver o status das instâncias

bash
cd /opt/jboss/jboss-eap/bin
CLI="./jboss-cli.sh --connect --controller=10.116.88.20:9999"

$CLI --command="ls /host"
$CLI --command="ls /server-group"

for h in $($CLI --command="ls /host" | tr -s ' \t' '\n'); do
  echo "=== $h"
  $CLI --command="/host=$h/server-config=*:read-resource(include-runtime=true)" \
    | grep -E '"(server-config|group|status|auto-start)"'
done > /tmp/status_domain.txt

grep -iE "===|fec" /tmp/status_domain.txt

Se pedir usuário e senha, use o de gerência do JBoss ou rode com o usuário jboss, se você tiver sudo (sudo su - jboss).

3. Ver hosts que caíram ou não registraram

bash
ls -la /logs/jboss-eap/dc/
grep -iE "regist|lost|disconnect|unreachable|ERROR" /logs/jboss-eap/dc/host-controller.log | tail -60

Como interpretar

Resultado	Significado
Host do SIFEC não aparece no ls /host	HC parado ou VM fora. Entramos nessa VM em seguida
Instância STOPPED ou FAILED	Ver o server.log dela antes de iniciar
Instância STARTED	JBoss ok. Falta conferir o deploy do EAR e o Apache

Não reinicie o DC. Ele parece atender vários sistemas, e reiniciá-lo não sobe instância parada em outro host.

Me mande a saída dos três passos. Com o nome do host e da instância, eu te passo o comando exato para corrigir.
