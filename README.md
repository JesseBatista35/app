
-sh-4.2$ date
Qui Dez 24 15:20:39 -03 2026
-sh-4.2$ systemctl list-unit-files | grep -iE "http|apache|jboss|nginx"
httpd-eap.service                             disabled
jboss-eap-standalone.service                  disabled
-sh-4.2$ systemctl status httpd --no-pager 2>&1 | head -20
Unit httpd.service could not be found.
-sh-4.2$ ls -d /etc/httpd /opt/* /usr/local/apache* 2>/dev/null; ls /etc/init.d
/opt/azcmagent  /opt/CrowdStrike  /opt/GC_Ext  /opt/GC_Service  /opt/httpd  /opt/microsoft  /opt/node_exporter  /opt/prometheus  /opt/rh
filebeat  functions  jexec  metricbeat  netconsole  network  README  rhnsd  wazuh-agent
-sh-4.2$ grep -rlIiE "sifec|fec-web" /etc/httpd /opt --include="*.conf" 2>/dev/null | head
-sh-4.2$ find /var/log/httpd /logs -name "*error*" -type f 2>/dev/null | xargs -r ls -lat | head -5
-rw-r--r-- 1 apache apache  0 Dez 24 03:41 /logs/httpd/xxxxxx.caixa-error.log
-rw-r--r-- 1 apache apache  0 Dez 24 03:41 /logs/httpd/xxxxxx.caixa-error.log-20261224
-rw-r--r-- 1 apache apache  0 Dez 24 03:41 /logs/httpd/error_log
-rw-r--r-- 1 apache apache  0 Dez 24 03:41 /logs/httpd/error_log-20261224
-rw-r--r-- 1 apache apache 20 Dez 23 03:23 /logs/httpd/error_log-20261223.gz
-sh-4.2$ last -x | head -10; grep -iE "httpd|apache" /var/log/messages /var/log/secure 2>/dev/null | tail -15
p585600  pts/0        10.122.150.31    Thu Dec 24 15:19   still logged in
spcsnpb1 pts/0        cadnpaplnt005.in Sun Dec 20 23:50 - 23:50  (00:00)
spcsnpb1 pts/0        dadnpaplnt029.in Fri Nov 20 23:49 - 23:49  (00:00)
spcsnpb1 pts/0        dadnpaplnt021.in Thu Oct 22 08:00 - 08:00  (00:00)
spcsnpb1 pts/0        dadnpaplnt031.in Mon Sep 21 23:47 - 23:47  (00:00)
spcsnpb1 pts/0        cadnpaplnt005.in Sat Aug 22 23:47 - 23:47  (00:00)
spqpcpb  pts/0        10.122.156.42    Fri Aug 14 22:39 - 22:39  (00:00)
spqpcpb  pts/0        10.122.156.42    Fri Aug 14 13:03 - 13:03  (00:00)
spqpcpb  pts/0        10.122.156.42    Sun Aug  2 21:31 - 21:31  (00:00)
spqpcpb  pts/0        10.122.156.42    Fri Jul 31 20:51 - 20:51  (00:00)
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ exit
logout
Connection to 10.116.20.213 closed.
[p585600@cadsvitrlx100 ~]$ ssh 10.116.20.214
The authenticity of host '10.116.20.214 (10.116.20.214)' can't be established.
ED25519 key fingerprint is SHA256:8FTVUOvGQX6rxuXUlqoFBjSn5apEvam43QNmOTjSxeE.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:255: 10.116.20.213
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.116.20.214' (ED25519) to the list of known hosts.
p585600@10.116.20.214's password:
Creating home directory for p585600.
-sh-4.2$ sudo su

Presumimos que você recebeu as instruções de sempre do administrador
de sistema local. Basicamente, resume-se a estas três coisas:

    #1) Respeite a privacidade dos outros.
    #2) Pense antes de digitar.
    #3) Com grandes poderes vêm grandes responsabilidades.

[sudo] senha para p585600:
[root@cadtqaprlx016 p585600]#
[root@cadtqaprlx016 p585600]#
[root@cadtqaprlx016 p585600]# hostname; date
cadtqaprlx016.extra.caixa.gov.br
Qui Dez 24 15:20:02 -03 2026
[root@cadtqaprlx016 p585600]# ss -lntp | grep -E ":(80|443|8080|8009|6666) "
LISTEN     0      128       [::]:80                    [::]:*                   users:(("httpd",pid=21648,fd=4),("httpd",pid=21634,fd=4),("httpd",pid=21633,fd=4),("httpd",pid=21632,fd=4),("httpd",pid=21631,fd=4),("httpd",pid=21627,fd=4),("httpd",pid=21626,fd=4),("httpd",pid=21624,fd=4),("httpd",pid=2007,fd=4),("httpd",pid=2006,fd=4),("httpd",pid=2005,fd=4),("httpd",pid=2004,fd=4),("httpd",pid=2003,fd=4),("httpd",pid=2002,fd=4),("httpd",pid=2001,fd=4),("httpd",pid=2000,fd=4),("httpd",pid=1916,fd=4))
[root@cadtqaprlx016 p585600]# ps -ef | grep -iE "httpd|apache|nginx|java" | grep -v grep | cut -c1-200 | head
root      1916     1  0  2022 ?        01:58:58 /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -E /logs/httpd/httpd.log -k start
apache    2000  1916  0  2022 ?        10:32:26 /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -E /logs/httpd/httpd.log -k start
apache    2001  1916  0  2022 ?        10:37:25 /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -E /logs/httpd/httpd.log -k start
apache    2002  1916  0  2022 ?        10:36:59 /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -E /logs/httpd/httpd.log -k start
apache    2003  1916  0  2022 ?        10:37:02 /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -E /logs/httpd/httpd.log -k start
apache    2004  1916  0  2022 ?        10:35:23 /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -E /logs/httpd/httpd.log -k start
apache    2005  1916  0  2022 ?        10:38:20 /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -E /logs/httpd/httpd.log -k start
apache    2006  1916  0  2022 ?        10:39:12 /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -E /logs/httpd/httpd.log -k start
apache    2007  1916  0  2022 ?        10:41:55 /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -E /logs/httpd/httpd.log -k start
apache   21624  1916  0 Jul31 ?        00:34:44 /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -E /logs/httpd/httpd.log -k start
[root@cadtqaprlx016 p585600]# B=$(readlink -f /proc/$(ss -lntp | grep ":80 " | grep -oE "pid=[0-9]+" | head -1 | cut -d= -f2)/exe); echo "BIN=$B"
BIN=/opt/httpd/sbin/httpd
[root@cadtqaprlx016 p585600]# $B -S 2>&1 | head -30
httpd: Could not open configuration file /opt/rh/jbcs-httpd24/root/etc/httpd/conf/httpd.conf: No such file or directory
[root@cadtqaprlx016 p585600]# systemctl list-units --type=service --state=running | grep -iE "http|apache|jboss|nginx"
httpd-eap.service                  loaded active running The Apache HTTP Server
[root@cadtqaprlx016 p585600]#
