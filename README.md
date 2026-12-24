awk '/<server-group /{g=tolower($0)~/fec/} g && /<server-group |<deployment /' /opt/jboss/jboss-eap/dc/configuration/domain.xml

for h in sbrdeapllx0009 cbrdeapllx242 sbrdeapllx0011; do echo "$h: $(getent hosts $h)"; done


2. Entre na sbrdeapllx0009 e depois na cbrdeapllx242, e rode em cada uma:

bash
hostname; uptime; df -h | grep -E "Filesystem|logs|opt|/$"

echo "== Rodando"
ps -ef | grep -oE "D\[Server:[^]]+" | sort -u

echo "== Configuradas"
find /opt/jboss -name "host*.xml" -not -path "*history*" 2>/dev/null \
  | xargs grep -HE "<server name=" | grep -i fec

As instâncias do SIFEC que aparecerem em Configuradas, mas não em Rodando, são as paradas. Se elas não estiverem em nenhuma das duas VMs, o próximo alvo é a sbrdeapllx0011, que está fora do domain. Antes de religar essa, confirme se ela não foi isolada pela segurança.

3. Se quiser usar o CLI, cole só esta linha e espere o login:

bash
/opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.88.20:9999

Só depois de entrar, digite ls /host e os demais comandos, um por vez.

Me mande as saídas dos passos 1 e 2. Não inicie nada ainda: primeiro vamos ver no server.log por que a instância parou.


-sh-4.1$
-sh-4.1$ sudo su
[sudo] password for p585600:
[root@sbrdeapllx0001 bin]# /opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.88.20:9999
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]




Last login: Thu Dec 24 11:58:43 2026 from 10.111.12.2
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$ ssh 10.116.88.28
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the RSA key sent by the remote host is
SHA256:26QsMQaxqUNirGgYE8xvLyDNJY4Vsku3VjW/Fq1MtBw.
Please contact your system administrator.
Add correct host key in /caixa/usr/p585600/.ssh/known_hosts to get rid of this m                                                                                                                   essage.
Offending RSA key in /caixa/usr/p585600/.ssh/known_hosts:194
Host key for 10.116.88.28 has changed and you have requested strict checking.
Host key verification failed.
[p585600@cadsvitrlx100 ~]$ ssh 10.116.88.28
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the RSA key sent by the remote host is
SHA256:26QsMQaxqUNirGgYE8xvLyDNJY4Vsku3VjW/Fq1MtBw.
Please contact your system administrator.
Add correct host key in /caixa/usr/p585600/.ssh/known_hosts to get rid of this message.
Offending RSA key in /caixa/usr/p585600/.ssh/known_hosts:194
Host key for 10.116.88.28 has changed and you have requested strict checking.
Host key verification failed.
[p585600@cadsvitrlx100 ~]$ ssh  10.116.96.151
The authenticity of host '10.116.96.151 (10.116.96.151)' can't be established.
ED25519 key fingerprint is SHA256:fQSj6Cw7j/gBRWawdFYkvS+vdZj46Nv3wBmqEAVsofY.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.116.96.151' (ED25519) to the list of known hosts.
***********************************************************************
(1) - Este e um computador privado de propriedade da Caixa Economica
Federal. Usuarios autorizados e nao autorizados nao possuem direitos de
divulgar as informacoes contidas aqui.
(2) - Ao fazer uso do sistema, o usuario esta ciente que pode estar
sendo monitorado, interceptado e auditado pelo departamento competente
da Caixa Economica Federal.
(3) - O uso nao autorizado ou improprio deste sistema pode resultar em
um processo disciplinar administrativo e/ou punicao atraves de acoes
civis ou criminais. Ao continuar o uso deste sistema, indica que voce
esta ciente e concordando com os termos e condicoes acima descritos.

Pressione <Control+D> IMEDIATAMENTE se voce nao concorda com as
condicoes deste aviso
***********************************************************************
p585600@10.116.96.151's password:
Creating home directory for p585600.
-sh-4.2$
-sh-4.2$
-sh-4.2$ ostname; uptime; df -h | grep -E "Filesystem|logs|opt|/$"
-sh: ostname: comando não encontrado
 14:01:25 up 28 days, 44 min,  1 user,  load average: 0,00, 0,03, 0,05
/dev/mapper/VG_PRINCIPAL-LV_BARRA            10G  4,0G  6,1G  40% /
/dev/mapper/VG_PRINCIPAL-LV_OPT              15G  1,6G   14G  11% /opt
/dev/mapper/VG_PRINCIPAL-LV_LOGS            4,0G  113M  3,9G   3% /logs
/dev/mapper/VG_PRINCIPAL-LV_JBOSS            20G  3,2G   17G  16% /opt/jboss
10.116.92.160:/export/sisgd                  97M  5,3M   92M   6% /opt/sisgd
-sh-4.2$
-sh-4.2$ echo "== Rodando"
== Rodando
-sh-4.2$ ps -ef | grep -oE "D\[Server:[^]]+" | sort -u
D[Server:sicli-app_node1_lx242
D[Server:sicli_node1_lx242
-sh-4.2$
-sh-4.2$ echo "== Configuradas"
== Configuradas
-sh-4.2$ find /opt/jboss -name "host*.xml" -not -path "*history*" 2>/dev/null \
>   | xargs grep -HE "<server name=" | grep -i fec
/opt/jboss/jboss-eap/hc/configuration/host-slave.xml:        <server name="sifec-api_node1_lx242" group="sifec-api" auto-start="false">
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
