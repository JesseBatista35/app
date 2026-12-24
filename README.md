1. No Windows (CMD), já que o egrep não existe nele:

bat
curl -vkI https://tqs.inter.corerj.caixa/
curl -vkI --tlsv1.2 --tls-max 1.2 https://tqs.inter.corerj.caixa/

Se o segundo conectar, o servidor já aceita TLS 1.2. Nesse caso, o problema pode ser só a lista de cifras.

2. No servidor, que mostra a configuração real:

bash
ssh p585600@10.116.20.75
bash
hostname; hostname -i; ip -4 addr | grep inet
sudo ss -ltnp | grep ':443'
ps -ef | egrep -i 'httpd|apache|nginx|jboss' | grep -v grep
sudo grep -RniE 'tqs\.inter|SSLProtocol|SSLCipherSuite' /etc/httpd /opt /usr/local 2>/dev/null | head -50
openssl version; httpd -v; cat /etc/redhat-release

O que olhar:

IP 10.116.20.75 na interface e processo na 443: confirmado, o ajuste é nesse servidor.
IP diferente ou nada na 443: há um VIP ou NAT na frente, como no caso do srjtqaprlx0001.
OpenSSL anterior ao 1.0.1: não suporta TLS 1.2. Aí seria preciso atualizar o servidor, não só a configuração.

Por enquanto, não altere nada: esse host pode atender outras URLs, e a mudança de cifra afetaria todas. Me mande as duas saídas e eu indico a alteração exata.
