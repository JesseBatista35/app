
p585600@10.116.198.220's password:
[p585600@caddeapllx1958 ~]$ exit
sair
Connection to 10.116.198.220 closed.
[p585600@cadsvitrlx100 ~]$ ssh 10.116.89.177
The authenticity of host '10.116.89.177 (10.116.89.177)' can't be established.
RSA key fingerprint is SHA256:kW3+up6ZqR6TzRpM6HJqeaxubKmfk9tEF23IalktbPs.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:7: 10.116.94.203
    ~/.ssh/known_hosts:15: 10.116.88.25
    ~/.ssh/known_hosts:81: 10.116.88.30
    ~/.ssh/known_hosts:111: 10.116.88.24
    ~/.ssh/known_hosts:113: 10.116.88.20
    ~/.ssh/known_hosts:152: 10.116.89.252
    ~/.ssh/known_hosts:155: 10.116.84.136
    ~/.ssh/known_hosts:156: 10.116.84.137
    (3 additional names omitted)
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.116.89.177' (RSA) to the list of known hosts.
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
p585600@10.116.89.177's password:
Last login: Wed Dec  2 14:58:06 2026 from 10.122.150.31
-sh-4.1$ hostname -I
10.116.88.20 10.116.89.177 192.168.229.37 10.184.18.189
-sh-4.1$ ps -ef | grep -E "Host Controller|Process Controller|Server:" | grep -v grep
jboss    13396 13056  0 Dec23 ?        00:00:42 java -D[Process Controller] -server -Xms5120m -Xmx5120m -XX:MaxPermSize=512m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs=org.jboss.byteman -Djava.awt.headless=true -Djboss.modules.policy-permissions=true -Djackson.deserialization.whitelist.packages=br.gov.caixa -Duser.timezone=GMT-3 -Dorg.jboss.boot.log.file=/logs/jboss-eap/dc/process-controller.log -Dlogging.configuration=file:/opt/jboss/jboss-eap/dc/configuration/logging.properties -jar /opt/jboss/jboss-eap/jboss-modules.jar -mp /opt/jboss/jboss-eap/modules org.jboss.as.process-controller -jboss-home /opt/jboss/jboss-eap -jvm java -mp /opt/jboss/jboss-eap/modules -- -Dorg.jboss.boot.log.file=/logs/jboss-eap/dc/host-controller.log -Dlogging.configuration=file:/opt/jboss/jboss-eap/dc/configuration/logging.properties -server -Xms5120m -Xmx5120m -XX:MaxPermSize=512m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs=org.jboss.byteman -Djava.awt.headless=true -Djboss.modules.policy-permissions=true -Djackson.deserialization.whitelist.packages=br.gov.caixa -Duser.timezone=GMT-3 -- -default-jvm java -b 10.116.88.20 -bmanagement 10.116.88.20 -Djboss.bind.address.unsecure=10.116.88.20 --host-config=host-master.xml -Djboss.domain.log.dir=/logs/jboss-eap/dc/ -Djboss.domain.base.dir=/opt/jboss/jboss-eap/dc -Djdk.tls.disabledAlgorithms=SSLv3,TLSv1,TLSv1.1,RC4,DES,3DES,MD5withRSA,DHkeySize -Dhttps.protocols=TLSv1.2,TLSv1.3 -c domain.xml
jboss    13413 13396  0 Dec23 ?        00:04:30 java -D[Host Controller] -Dorg.jboss.boot.log.file=/logs/jboss-eap/dc/host-controller.log -Dlogging.configuration=file:/opt/jboss/jboss-eap/dc/configuration/logging.properties -server -Xms5120m -Xmx5120m -XX:MaxPermSize=512m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs=org.jboss.byteman -Djava.awt.headless=true -Djboss.modules.policy-permissions=true -Djackson.deserialization.whitelist.packages=br.gov.caixa -Duser.timezone=GMT-3 -jar /opt/jboss/jboss-eap/jboss-modules.jar -mp /opt/jboss/jboss-eap/modules -jaxpmodule javax.xml.jaxp-provider org.jboss.as.host-controller -mp /opt/jboss/jboss-eap/modules --pc-address 127.0.0.1 --pc-port 36372 -default-jvm java -b 10.116.88.20 -bmanagement 10.116.88.20 -Djboss.bind.address.unsecure=10.116.88.20 --host-config=host-master.xml -Djboss.domain.log.dir=/logs/jboss-eap/dc/ -Djboss.domain.base.dir=/opt/jboss/jboss-eap/dc -Djdk.tls.disabledAlgorithms=SSLv3,TLSv1,TLSv1.1,RC4,DES,3DES,MD5withRSA,DHkeySize -Dhttps.protocols=TLSv1.2,TLSv1.3 -c domain.xml -Djboss.home.dir=/opt/jboss/jboss-eap
-sh-4.1$ ps -ef | grep -oE "(-Djboss\.domain\.master\.address=|--master-address[= ]|-Djboss\.bind\.address\.management=)[^ ]+" | sort -u
-sh-4.1$ ss -lntp | grep -E "9999|9990"
LISTEN     0      50             10.116.88.20:9999                     *:*
-sh-4.1$
