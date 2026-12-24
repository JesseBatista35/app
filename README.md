Configuração ativa de cada instância:

bash
sudo find /opt/open/apache/2.4.6 /opt/open/apache/2.4.46 -path '*/https-*' -name '*.conf' ! -path '*/original/*' ! -path '*/extra/*' \
 -exec grep -HniE '^[[:space:]]*(Listen|SSLProtocol|SSLCipherSuite)' {} + > /tmp/tls_conf_$USER.txt
cat /tmp/tls_conf_$USER.txt

O que cada porta aceita na prática:

bash
H=tqs.inter.corerj.caixa
for p in $(sudo ss -ltn | grep -oE ':86[0-9]{2}' | tr -d ':' | sort -u); do
  for v in tls1 tls1_1 tls1_2; do
    c=$(echo | timeout 5 openssl s_client -connect $H:$p -servername $H -$v 2>/dev/null | awk '/^ *Cipher *:/{print $3}')
    echo "$p $v ${c:-FALHOU}"
  done
  c=$(echo | timeout 5 openssl s_client -connect $H:$p -servername $H -tls1_2 -cipher 'ECDHE+AESGCM' 2>/dev/null | awk '/^ *Cipher *:/{print $3}')
  echo "$p tls1_2+ECDHE-GCM ${c:-FALHOU}"
done

FALHOU ou 0000 significa que a porta não aceitou aquela combinação. As portas que falharem em tls1_2+ECDHE-GCM são as candidatas a ajuste.

Me mande as duas saídas e a lista de locations do Hugo. Com isso eu cruzo quais sistemas precisam mudar e monto a alteração com backup, teste de sintaxe e rollback.
