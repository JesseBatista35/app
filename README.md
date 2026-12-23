
Connection to 10.122.155.62 closed.
[p585600@cadsvitrlx100 ~]$ ssh 10.116.95.1
The authenticity of host '10.116.95.1 (10.116.95.1)' can't be established.
RSA key fingerprint is SHA256:7pN1GDx1pgzB5GBI5St9f5JUBERQd0Mq4FmYJr2XWGM.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.116.95.1' (RSA) to the list of known hosts.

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
p585600@10.116.95.1's password:
Creating home directory for p585600.
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ grep -c "Token is not active" server.log
grep: server.log: No such file or directory
[p585600@srjdeapllx156 ~]$ grep "Token is not active" server.log | tail -5
grep: server.log: No such file or directory
[p585600@srjdeapllx156 ~]$ grep -nE "PKIX|SSLHandshake|CertificateExpired|publicKey|Invalid token signature" server.log | tail -20
grep: server.log: No such file or directory
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
