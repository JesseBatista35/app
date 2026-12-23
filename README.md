1. Ver o que roda nesse host e onde está o log

bash
sudo -l
ps -ef | grep '[j]boss' | grep -oE 'Process Controller|Host Controller|Server:[^] ]+|-Djboss\.(server|domain)\.(log|base)\.dir=[^ ]+|-Dorg\.jboss\.boot\.log\.file=[^ ]+' | sort -u
sudo find / -xdev -name "server.log*" -path "*sicnl*" 2>/dev/null
Aparece Server:...sicnl...: a aplicação roda aqui. Siga para o passo 2.
Só aparecem Process Controller e Host Controller: este é provavelmente só o domain controller, e o log está em outro host. Para descobrir qual:
bash
sudo find / -xdev -name jboss-cli.sh 2>/dev/null
sudo <caminho>/jboss-cli.sh --connect --controller=10.116.95.1:9990 \
  --commands="ls /host,/host=*/server-config=*:read-attribute(name=group)"

Procure o server-group do SICNL e veja em qual host ele está. A porta pode não ser a 9990.

Se o find não retornar nada, repita sem o filtro -path, porque o diretório pode ter outro nome ou estar em outro filesystem (nesse caso, tire também o -xdev).

2. Com o caminho em mãos

bash
LOG=/caminho/encontrado/server.log
sudo ls -lh $(dirname $LOG)
sudo sh -c "grep -c 'Token is not active' $LOG*"
sudo sh -c "grep -h 'Token is not active' $LOG*" | sort | tail -5
sudo sh -c "grep -nE 'PKIX|SSLHandshake|CertificateExpired|publicKey|Invalid token signature' $LOG*" | tail -20

O * inclui os logs rotacionados, necessário porque o erro é do dia 21/12.

3. O relógio, que já dá para checar agora

bash
date -u
chronyc tracking || ntpq -p

Se a aplicação estiver em outro host, repita lá, porque é o relógio dele que conta.

Me mande a saída do passo 1 e do passo 3. Se o sudo for negado, mande a saída do sudo -l.
