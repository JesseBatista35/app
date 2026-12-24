1. Confirmar host e processo

No LX104 (10.116.94.211):

bash
hostname; ip -4 addr | grep inet
ps -ef | grep -i 'sigec-portabilidade' | grep -v grep

Se o .52 e o .53 não aparecerem, entre neles e rode os mesmos comandos. Pode haver outra instância consumindo os lançamentos.

2. Ver o estado pelo Domain Controller
bash
ssh p585600@10.116.89.0
sudo su
/opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.89.0:9999
/host=sbrdeapllx104_credito/server-config=sigec-portabilidade-batch_node1_lx104:read-resource(include-runtime=true)

Anote status, auto-start e group. Para ver se outro host tem server no mesmo grupo:

/host=*/server-config=*:read-attribute(name=group)
3. Desligar o auto-start e parar
/host=sbrdeapllx104_credito/server-config=sigec-portabilidade-batch_node1_lx104:write-attribute(name=auto-start,value=false)
/host=sbrdeapllx104_credito/server-config=sigec-portabilidade-batch_node1_lx104:stop

Não pare o server-group nem o Host Controller, porque o host também atende SIPON, SIRIM, CSC e Comercial.

4. Confirmar que o processo morreu

Em setembro, esse JVM travou e não saiu com o stop. No LX104:

bash
ps -ef | grep -i 'sigec-portabilidade-batch_node1' | grep -v grep

Se ainda aparecer, use sudo kill <pid> e, só se não resolver, sudo kill -9 <pid>. Confira se o PID é mesmo o do batch.

5. Validar
No CLI, status deve ser STOPPED ou DISABLED, e auto-start deve ser false.
O server.log do batch não pode ter linhas novas.
Peça ao dev para gerar um lançamento e confirmar que só a versão nova o consumiu. Pelo seu histórico, o batch novo fica no caddeapllx2884.

Se ainda houver concorrência, peça ao DBA as sessões abertas no banco do SIGEC por máquina de origem. Isso mostra quem mais está consumindo.

Rollback: auto-start=true e :start no mesmo server-config.

Antes do passo 3, confirme com o solicitante que ninguém mais usa o batch legado em DES e avise quem costuma reiniciar esse ambiente, para não subirem de novo.

Me mande a saída dos passos 1 e 2 e eu confirmo se é essa a instância a parar.
