. Na que funciona: ssh 10.116.20.214, depois sudo su

bash
hostname; date
ss -lntp | grep -E ":(80|443|8080|8009|6666) "
ps -ef | grep -iE "httpd|apache|nginx|java" | grep -v grep | cut -c1-200 | head
B=$(readlink -f /proc/$(ss -lntp | grep ":80 " | grep -oE "pid=[0-9]+" | head -1 | cut -d= -f2)/exe); echo "BIN=$B"
$B -S 2>&1 | head -30
systemctl list-units --type=service --state=running | grep -iE "http|apache|jboss|nginx"

2. Na parada: 10.116.20.213, também com sudo su

bash
date
systemctl list-unit-files | grep -iE "http|apache|jboss|nginx"
systemctl status httpd --no-pager 2>&1 | head -20
ls -d /etc/httpd /opt/* /usr/local/apache* 2>/dev/null; ls /etc/init.d
grep -rlIiE "sifec|fec-web" /etc/httpd /opt --include="*.conf" 2>/dev/null | head
find /var/log/httpd /logs -name "*error*" -type f 2>/dev/null | xargs -r ls -lat | head -5
last -x | head -10; grep -iE "httpd|apache" /var/log/messages /var/log/secure 2>/dev/null | tail -15

Não inicie o serviço ainda. Como seis pararam, ele pode ter sido desligado de propósito na crise de segurança. O fim da segunda saída deve mostrar quando parou e quem parou. Se foi a segurança, só religue com o ok deles; se foi falha ou restart, eu te passo o start.

Repare também no date: a 213 marcava 15:19 quando aqui eram 15:05. Um relógio 14 minutos adiantado pode causar erro no login SSO depois que o serviço voltar.

3. SIFEC 3: ainda falta a saída do bloco que começa com IP=10.116.94.187, na janela do DC. Rode antes de tudo, porque ele deve cair em poucos minutos.
