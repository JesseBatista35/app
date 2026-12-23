@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]# cp -p /etc/systemd/system/httpd-eap.service /opt/httpd-eap.service.bkp
sed -i 's/greceful-stop/graceful-stop/' /etc/systemd/system/httpd-eap.service
grep Exec /etc/systemd/system/httpd-eap.service
systemctl daemon-reload
ExecStart=/opt/httpd/sbin/apachectl -k start
ExecStop=/opt/httpd/sbin/apachectl -k graceful-stop
ExecReload=/opt/httpd/sbin/apachectl -k graceful
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]# /opt/httpd/sbin/apachectl -t
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]# systemctl reset-failed httpd-eap
systemctl start httpd-eap
systemctl status httpd-eap --no-pager -l | head -15
ss -lntp | grep -E 'httpd|java'
● httpd-eap.service - The Apache HTTP Server
     Loaded: loaded (/etc/systemd/system/httpd-eap.service; enabled; preset: disabled)
     Active: active (running) since Wed 2026-12-23 12:17:29 -03; 7ms ago
    Process: 1105625 ExecStart=/opt/httpd/sbin/apachectl -k start (code=exited, status=0/SUCCESS)
   Main PID: 1105634 (httpd)
      Tasks: 2 (limit: 23075)
     Memory: 6.0M
        CPU: 58ms
     CGroup: /system.slice/httpd-eap.service
             ├─1105634 /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -E /opt/httpd/logs/httpd.log -f /opt/httpd/conf/httpd.conf -E /opt/httpd/logs/httpd.log -f /opt/httpd/conf/httpd.conf -E /opt/httpd/logs/httpd.log -f /opt/httpd/conf/httpd.conf -E /opt/httpd/logs/httpd.log -f /opt/httpd/conf/httpd.conf -E /opt/httpd/logs/httpd.log -f /opt/httpd/conf/httpd.conf -E /opt/httpd/logs/httpd.log -k start
             └─1105637 /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -E /opt/httpd/logs/httpd.log -f /opt/httpd/conf/httpd.conf -E /opt/httpd/logs/httpd.log -f /opt/httpd/conf/httpd.conf -E /opt/httpd/logs/httpd.log -f /opt/httpd/conf/httpd.conf -E /opt/httpd/logs/httpd.log -f /opt/httpd/conf/httpd.conf -E /opt/httpd/logs/httpd.log -f /opt/httpd/conf/httpd.conf -E /opt/httpd/logs/httpd.log -k start

dez 23 12:17:29 caddeapllx2865.agil.nprd.caixa.gov.br systemd[1]: Starting The Apache HTTP Server...
dez 23 12:17:29 caddeapllx2865.agil.nprd.caixa.gov.br systemd[1]: Started The Apache HTTP Server.
dez 23 12:17:29 caddeapllx2865.agil.nprd.caixa.gov.br httpd[1105634]: Server configured, listening on: port 443, port 80
LISTEN 0      10000        0.0.0.0:8009       0.0.0.0:*    users:(("java",pid=1105211,fd=542))
LISTEN 0      50           0.0.0.0:9990       0.0.0.0:*    users:(("java",pid=1105211,fd=504))
LISTEN 0      50         127.0.0.1:3528       0.0.0.0:*    users:(("java",pid=1105211,fd=556))
LISTEN 0      10000        0.0.0.0:8080       0.0.0.0:*    users:(("java",pid=1105211,fd=534))
LISTEN 0      3            0.0.0.0:8778       0.0.0.0:*    users:(("java",pid=1105211,fd=16))
LISTEN 0      10000        0.0.0.0:8443       0.0.0.0:*    users:(("java",pid=1105211,fd=546))
LISTEN 0      511                *:443              *:*    users:(("httpd",pid=1105640,fd=6),("httpd",pid=1105639,fd=6),("httpd",pid=1105638,fd=6),("httpd",pid=1105634,fd=6))
LISTEN 0      511                *:80               *:*    users:(("httpd",pid=1105640,fd=4),("httpd",pid=1105639,fd=4),("httpd",pid=1105638,fd=4),("httpd",pid=1105634,fd=4))
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]# ls -la /opt/jboss-eap/standalone/deployments/
systemctl is-active jboss-eap-standalone httpd-eap
total 66212
drwxrwxr-x 2 jboss jboss      138 dez 23 12:12 .
drwxrwxr-x 8 jboss jboss       91 set 30  2024 ..
-rw-r--r-- 1 jboss jboss  7497817 nov  6 15:29 ojdbc8.jar
-rw-r--r-- 1 jboss jboss       10 nov  6 15:29 ojdbc8.jar.deployed
-rwxrwxr-x 1 jboss jboss     8888 jun 23  2021 README.txt
-rwxrw-rw- 1 jboss jboss 60278989 dez 21 16:30 sigsj_internet-ear.ear
-rw-r--r-- 1 jboss jboss       22 dez 21 16:30 sigsj_internet-ear.ear.deployed
active
active
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
