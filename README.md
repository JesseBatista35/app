1. Descobrir quem responde (atenção: na pergunta ele escreveu tqs.iner, o correto é tqs.inter)

bash
nslookup tqs.inter.corerj.caixa
curl -vkI https://tqs.inter.corerj.caixa/ 2>&1 | egrep -i 'connected|SSL connection|subject|issuer|server:|via:|set-cookie'

2. Ver o que ele aceita hoje

bash
H=tqs.inter.corerj.caixa
for v in tls1 tls1_1 tls1_2 tls1_3; do
  echo "== $v"
  openssl s_client -connect $H:443 -servername $H -$v </dev/null 2>&1 | egrep 'Protocol|Cipher|alert|error'
done
nmap --script ssl-enum-ciphers -p 443 $H   # se tiver nmap

Se tls1 e tls1_1 falharem, pode ser bloqueio do OpenSSL da sua máquina. O nmap é mais confiável para isso.

3. Confirmar no servidor, se conseguir SSH no IP retornado

bash
hostname; ip -4 addr | grep inet
sudo ss -ltnp | grep ':443'
sudo grep -RniE 'tqs\.inter|SSLProtocol|SSLCipherSuite|ProxyPass' /etc/httpd /opt 2>/dev/null | head -50

Como interpretar:

O IP está na interface e há Apache/JBoss na 443: o TLS termina ali, e o ajuste é nesse servidor.
O IP não está na interface ou não há nada na 443: provavelmente é VIP. Peça à equipe de Redes/balanceador o pool e onde o TLS termina.

Isso atualiza o que sugeri responder ao Thiago: o APIM continua fora do nosso escopo, mas esse servidor de TQS pode ser nossa parte.

Me mande a saída dos passos 1 e 2, junto com a lista completa de locations do Hugo, que veio cortada em "INTERNET: locatio…".
