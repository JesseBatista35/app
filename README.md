Looking up the host's network address.

Não tenho o IP dessas VMs. Dá para entrar pelo hostname ou resolver o IP pelo DNS:

nslookup sbrdeapllx0001
nslookup sbrdeprlx0001

Se não resolver, tente com o domínio (sbrdeapllx0001.<domínio>) ou procure o nome no GestióIP ou no Consultar Servidores, que estão no seu navegador.

VM	O que é	Para quê
sbrdeapllx0001	JBoss que você usou na W.O. do mock (SIFEC DES1/DES2)	Entre nesta primeiro, para ver o domain e as instâncias
sbrdeprlx0001	Apache que aparece na tela de erro	Ver o vhost e a rota do /fec-web

Depois de entrar na sbrdeapllx0001, rode:

bash
hostname -I
ps -ef | grep -E "Host Controller|Process Controller|Server:" | grep -v grep
ps -ef | grep -oE "(-Djboss\.domain\.master\.address=|--master-address[= ]|-Djboss\.bind\.address\.management=)[^ ]+" | sort -u
ss -lntp | grep -E "9999|9990"

Isso mostra se ela é o DC, qual IP usar no --controller=<IP_DC>:9999 e quais instâncias do SIFEC estão rodando ali. As do 2 a 5 podem estar em outras VMs. Nesse caso, o ls /host no CLI mostra os hosts conectados ao domain.

Me mande a saída que eu te digo o próximo passo.
