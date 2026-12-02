ara descobrir o IP e a porta em que o DC está escutando, rode:

bash
hostname -i
netstat -ltnp 2>/dev/null | grep java | grep -E '999[0-9]'
ps -ef | grep '[H]ost Controller' | grep -o 'host-config=[^ ]*\|jboss.bind.address.management=[^ ]*\|management.native.port=[^ ]*'

Se o netstat mostrar algo como 10.x.x.x:9999, conecte assim:

bash
/opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=<IP>:9999

Se pedir usuário e senha, me avisa antes de seguir. Se nenhum dos três comandos mostrar processo ou porta, o DC pode estar parado, e aí a alteração é feita de outro jeito.

Me manda a saída dos três comandos.
