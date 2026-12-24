

Pressione <Control+D> IMEDIATAMENTE se voce nao concorda com as
condicoes deste aviso
***********************************************************************
p585600@10.116.98.52's password:
Last login: Tue Nov  3 12:05:49 2026 from 10.116.89.0
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ hostname; ip -4 addr | grep inet
sbrdeaprlx052.extra.caixa.gov.br
    inet 127.0.0.1/8 scope host lo
    inet 10.116.98.50/23 brd 10.116.99.255 scope global noprefixroute eth0
    inet 10.116.98.52/23 brd 10.116.99.255 scope global secondary noprefixroute eth0
    inet 10.116.98.67/23 brd 10.116.99.255 scope global secondary noprefixroute eth0
    inet 10.116.98.98/23 brd 10.116.99.255 scope global secondary noprefixroute eth0
    inet 10.116.98.188/23 brd 10.116.99.255 scope global secondary noprefixroute eth0
    inet 10.116.99.79/23 brd 10.116.99.255 scope global secondary noprefixroute eth0
    inet 10.116.20.72/23 brd 10.116.21.255 scope global eth1
    inet 10.116.20.122/23 brd 10.116.21.255 scope global secondary eth1
    inet 10.116.20.18/23 brd 10.116.21.255 scope global secondary eth1
    inet 10.116.20.135/23 brd 10.116.21.255 scope global secondary eth1
    inet 192.168.229.143/19 brd 192.168.255.255 scope global noprefixroute eth2
-sh-4.2$ ps -ef | grep -i 'sigec-portabilidade' | grep -v grep
-sh-4.2$
-sh-4.2$
-sh-4.2$ sudo su

Presumimos que você recebeu as instruções de sempre do administrador
de sistema local. Basicamente, resume-se a estas três coisas:

    #1) Respeite a privacidade dos outros.
    #2) Pense antes de digitar.
    #3) Com grandes poderes vêm grandes responsabilidades.

[sudo] senha para p585600:
[root@sbrdeaprlx052 p585600]#
[root@sbrdeaprlx052 p585600]#
[root@sbrdeaprlx052 p585600]#
[root@sbrdeaprlx052 p585600]# /opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.89.0:9999
bash: /opt/jboss/jboss-eap/bin/jboss-cli.sh: Arquivo ou diretório não encontrado
[root@sbrdeaprlx052 p585600]# /host=sbrdeapllx104_credito/server-config=sigec-portabilidade-batch_node1_lx104:read-resource(include-runtime=true)
bash: erro de sintaxe próximo do `token' não esperado `include-runtime=true'
[root@sbrdeaprlx052 p585600]#
[root@sbrdeaprlx052 p585600]#
[root@sbrdeaprlx052 p585600]#
[root@sbrdeaprlx052 p585600]# /host=*/server-config=*:read-attribute(name=group)
bash: erro de sintaxe próximo do `token' não esperado `name=group'
[root@sbrdeaprlx052 p585600]# /host=sbrdeapllx104_credito/server-config=sigec-portabilidade-batch_node1_lx104:write-attribute(name=auto-start,value=false)
bash: erro de sintaxe próximo do `token' não esperado `name=auto-start,value=false'
[root@sbrdeaprlx052 p585600]# /host=sbrdeapllx104_credito/server-config=sigec-portabilidade-batch_node1_lx104:stop
bash: /host=sbrdeapllx104_credito/server-config=sigec-portabilidade-batch_node1_lx104:stop: Arquivo ou diretório não encontrado
[root@sbrdeaprlx052 p585600]#
