




<img width="1875" height="988" alt="image" src="https://github.com/user-attachments/assets/78059ce7-a346-4f92-a7bf-9bc9cd9c8b3b" />



[root@cadtqaprlx016 p585600]# /opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -S 2>&1 | head -30
VirtualHost configuration:
*:80                   __FQDN__ (/opt/httpd/conf.d/jboss-standalone.conf:1)
ServerRoot: "/opt/httpd"
Main DocumentRoot: "/opt/httpd/www/html"
Main ErrorLog: "/logs/httpd/error_log"
Mutex authdigest-opaque: using_defaults
Mutex watchdog-callback: using_defaults
Mutex rewrite-map: using_defaults
Mutex ssl-stapling-refresh: using_defaults
Mutex authdigest-client: using_defaults
Mutex ssl-stapling: using_defaults
Mutex proxy: using_defaults
Mutex ldap-cache: using_defaults
Mutex authn-socache: using_defaults
Mutex ssl-cache: using_defaults
Mutex default: dir="/opt/httpd/run/" mechanism=default
Mutex mpm-accept: using_defaults
PidFile: "/opt/httpd/run/httpd.pid"
Define: DUMP_VHOSTS
Define: DUMP_RUN_CFG
User: name="apache" id=48
Group: name="apache" id=48
[root@cadtqaprlx016 p585600]# grep -rniE "sifec|fec-web|ServerName|ServerAlias|ProxyPass|BalancerMember|AdvertiseGroup|EnableMCPMReceive|JkMount|worker\..*host" /opt/httpd/conf* 2>/dev/null | grep -vE ":[0-9]+:[[:space:]]*#" | head -50
/opt/httpd/conf/httpd.conf:166:ServerName localhost:80
/opt/httpd/conf.d/jboss-standalone.conf:3:      ServerName __FQDN__
/opt/httpd/conf.d/jboss-standalone.conf:19:     ProxyPass / http://localhost:8080/
/opt/httpd/conf.d/jboss-standalone.conf:20:     ProxyPassReverse / http://localhost:8080/
/opt/httpd/conf.d/old/mod_cluster.conf.sample:16:    EnableMCPMReceive
/opt/httpd/conf.d/old/mod_jk.conf.sample:30:JkMountFile conf.d/uriworkermap.properties
/opt/httpd/conf.d/old/workers.properties.sample:5:worker.worker1.host=IP_TO_SET_1
/opt/httpd/conf.d/old/workers.properties.sample:9:worker.worker2.host=IP_TO_SET_2
[root@cadtqaprlx016 p585600]# ls -laS /logs/httpd | head -15
total 624
drwxrwxr-x  2 apache apache 8192 Dez 24 03:42 .
-rw-r--r--  1 apache apache 4906 Dez  1 03:25 xxxxxx.caixa-error.log-20261201.gz
-rw-r--r--  1 apache apache 4705 Nov 26 03:39 xxxxxx.caixa-error.log-20261126.gz
-rw-r--r--  1 apache apache 4698 Nov 28 03:09 xxxxxx.caixa-error.log-20261128.gz
-rw-r--r--  1 apache apache 4617 Nov 25 03:28 xxxxxx.caixa-error.log-20261125.gz
-rw-r--r--  1 apache apache 4585 Nov 29 03:45 xxxxxx.caixa-error.log-20261129.gz
-rw-r--r--  1 apache apache 4585 Dez  2 03:20 xxxxxx.caixa-error.log-20261202.gz
-rw-r--r--  1 apache apache 4531 Nov 27 03:19 xxxxxx.caixa-error.log-20261127.gz
-rw-r--r--  1 apache apache 2100 Dez  1 03:25 xxxxxx.caixa-access.log-20261201.gz
-rw-r--r--  1 apache apache 2007 Nov 28 03:09 xxxxxx.caixa-access.log-20261128.gz
-rw-r--r--  1 apache apache 1960 Nov 26 03:39 xxxxxx.caixa-access.log-20261126.gz
-rw-r--r--  1 apache apache 1949 Dez  2 03:20 xxxxxx.caixa-access.log-20261202.gz
-rw-r--r--  1 apache apache 1944 Nov 25 03:28 xxxxxx.caixa-access.log-20261125.gz
-rw-r--r--  1 apache apache 1943 Nov 27 03:19 xxxxxx.caixa-access.log-20261127.gz
[root@cadtqaprlx016 p585600]#
[root@cadtqaprlx016 p585600]#
[root@cadtqaprlx016 p585600]#
[root@cadtqaprlx016 p585600]#
[root@cadtqaprlx016 p585600]#
[root@cadtqaprlx016 p585600]#
[root@cadtqaprlx016 p585600]# exit
exit
-sh-4.2$ exit
logout
Connection to 10.116.20.214 closed.
[p585600@cadsvitrlx100 ~]$ for n in sifec sifec1 sifec2 sifec3 sifec4 sifec5; do for d in tqs.caixa tqs.intranet.caixa; do
  r=$(getent hosts $n.$d) && echo "$r"
done; done

