1. TQS: no cadsvitrlx100, veja o que responde em cada VM

bash
for x in intranet:212 intranet2:213 intranet3:214 intranet4:215 intranet5:216 internet:207 api:24; do
  ip=10.116.20.${x#*:}; printf "%-10s %-14s" "${x%:*}" "$ip"
  for p in 22 80 443 8080 9990 9999; do
    timeout 3 bash -c "</dev/tcp/$ip/$p" 2>/dev/null && printf " %s=ok" $p || printf " %s=-" $p
  done; echo
done

2. Entre na do SIFEC 2 (ssh 10.116.20.213) e rode como root, só leitura:

bash
hostname; hostname -I; uptime; df -hP | grep -E "9[0-9]%|100%"
ps -ef | grep -E "Host Controller|Process Controller|Server:|standalone|httpd" | grep -v grep | cut -c1-160 | head -20
ps -ef | grep -oE "(master\.address=|--master-address[= ])[^ ]+" | sort -u
grep -rniE "sifec|fec-web|balancer|ProxyPass|ServerName" /etc/httpd/conf /etc/httpd/conf.d 2>/dev/null | grep -v ":[[:space:]]*#" | head -40

O ServerName deve dar a URL de TQS, e o ProxyPass ou o master.address deve levar ao servidor do JBoss.

Primeiro acesso: o SSH pede para aceitar a chave, e isso é normal.
Se aparecer HAS CHANGED ou o fingerprint 26QsMQax...: não conecte e me avise.

3. SIFEC 3: ainda falta o teste que mostra o culpado

O 000 confirma que o bastion não alcança essas URLs, então pode dar Ctrl+C lá. Rode na janela do DC o bloco da minha mensagem anterior, o que começa com IP=10.116.94.187. Faça isso primeiro, porque ele deve cair por volta das 15:10.

Me mande as três saídas.
