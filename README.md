"
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]# systemctl stop jboss-eap-standalone
[root@caddeapllx2865 deployments]# BKP=/opt/backup_sirotcon_$(date +%Y%m%d_%H%M)
mkdir -p "$BKP"
mv sirotcon-ejb.jar sirotcon-ejb.jar.deployed sigsj_internet-ear.ear.failed "$BKP"/
touch sigsj_internet-ear.ear.dodeploy
chown jboss:jboss sigsj_internet-ear.ear.dodeploy
ls -la . "$BKP"
.:
total 66208
drwxrwxr-x 2 jboss jboss      138 dez 23 12:11 .
drwxrwxr-x 8 jboss jboss       91 set 30  2024 ..
-rw-r--r-- 1 jboss jboss  7497817 nov  6 15:29 ojdbc8.jar
-rw-r--r-- 1 jboss jboss       10 nov  6 15:29 ojdbc8.jar.deployed
-rwxrwxr-x 1 jboss jboss     8888 jun 23  2021 README.txt
-rwxrw-rw- 1 jboss jboss 60278989 dez 21 16:30 sigsj_internet-ear.ear
-rw-r--r-- 1 jboss jboss        0 dez 23 12:11 sigsj_internet-ear.ear.dodeploy

/opt/backup_sirotcon_20261223_1211:
total 872
drwxr-xr-x  2 root  root     100 dez 23 12:11 .
drwxr-xr-x. 9 root  root     150 dez 23 12:11 ..
-rw-r--r--  1 jboss jboss   3898 dez 22 15:02 sigsj_internet-ear.ear.failed
-rw-r--r--  1 jboss jboss 884041 nov  6 15:28 sirotcon-ejb.jar
-rw-r--r--  1 jboss jboss     16 nov  6 15:28 sirotcon-ejb.jar.deployed
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]# date
systemctl start jboss-eap-standalone
sleep 90

ls -la
grep -E 'WFLYEE0047|WFLYSRV0153|WFLYSRV0010|WFLYSRV0025|WFLYSRV0026' ../log/server.log | tail -10
qua 23 dez 2026 12:12:04 -03
total 66212
drwxrwxr-x 2 jboss jboss      138 dez 23 12:12 .
drwxrwxr-x 8 jboss jboss       91 set 30  2024 ..
-rw-r--r-- 1 jboss jboss  7497817 nov  6 15:29 ojdbc8.jar
-rw-r--r-- 1 jboss jboss       10 nov  6 15:29 ojdbc8.jar.deployed
-rwxrwxr-x 1 jboss jboss     8888 jun 23  2021 README.txt
-rwxrw-rw- 1 jboss jboss 60278989 dez 21 16:30 sigsj_internet-ear.ear
-rw-r--r-- 1 jboss jboss       22 dez 21 16:30 sigsj_internet-ear.ear.deployed
[root@caddeapllx2865 deployments]# systemctl status httpd-eap --no-pager -l
journalctl -u httpd-eap -n 30 --no-pager
× httpd-eap.service - The Apache HTTP Server
     Loaded: loaded (/etc/systemd/system/httpd-eap.service; enabled; preset: disabled)
     Active: failed (Result: exit-code) since Tue 2026-12-22 14:56:48 -03; 21h ago
   Duration: 1min 9.262s
    Process: 998946 ExecStop=/opt/httpd/sbin/apachectl -k greceful-stop (code=exited, status=1/FAILURE)
   Main PID: 987922 (code=exited, status=0/SUCCESS)
        CPU: 132ms

dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -S                 : a synonym for -t -D DUMP_VHOSTS -D DUMP_RUN_CFG
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -t -D DUMP_MODULES : show all loaded modules
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -M                 : a synonym for -t -D DUMP_MODULES
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -t -D DUMP_INCLUDES: show all included configuration files
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -t                 : run syntax check for config files
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -T                 : start without DocumentRoot(s) check
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -X                 : debug mode (only one worker, do not detach)
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br systemd[1]: httpd-eap.service: Control process exited, code=exited, status=1/FAILURE
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br systemd[1]: httpd-eap.service: Failed with result 'exit-code'.
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br systemd[1]: Stopped The Apache HTTP Server.
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]: httpd: illegal option -- k
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]: Usage: /opt/httpd/sbin/httpd [-D name] [-d directory] [-f file]
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:                              [-C "directive"] [-c "directive"]
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:                              [-k start|restart|graceful|graceful-stop|stop]
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:                              [-v] [-V] [-h] [-l] [-L] [-t] [-T] [-S] [-X]
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]: Options:
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -D name            : define a name for use in <IfDefine name> directives
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -d directory       : specify an alternate initial ServerRoot
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -f file            : specify an alternate ServerConfigFile
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -C "directive"     : process directive before reading config files
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -c "directive"     : process directive after reading config files
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -e level           : show startup errors of level (see LogLevel)
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -E file            : log startup errors to file
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -v                 : show version number
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -V                 : show compile settings
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -h                 : list available command line options (this page)
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -l                 : list compiled in modules
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -L                 : list available configuration directives
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -t -D DUMP_VHOSTS  : show parsed vhost settings
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -t -D DUMP_RUN_CFG : show parsed run settings
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -S                 : a synonym for -t -D DUMP_VHOSTS -D DUMP_RUN_CFG
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -t -D DUMP_MODULES : show all loaded modules
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -M                 : a synonym for -t -D DUMP_MODULES
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -t -D DUMP_INCLUDES: show all included configuration files
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -t                 : run syntax check for config files
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -T                 : start without DocumentRoot(s) check
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br apachectl[998948]:   -X                 : debug mode (only one worker, do not detach)
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br systemd[1]: httpd-eap.service: Control process exited, code=exited, status=1/FAILURE
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br systemd[1]: httpd-eap.service: Failed with result 'exit-code'.
dez 22 14:56:48 caddeapllx2865.agil.nprd.caixa.gov.br systemd[1]: Stopped The Apache HTTP Server.
[root@caddeapllx2865 deployments]#
