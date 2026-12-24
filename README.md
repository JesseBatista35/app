
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$ for i in 2.4.6/https-siaud.tqs.inter.corerj.caixa8630 2.4.46/https-sitkn.tqs.inter.corerj.caixa8621; do
>   v=${i%%/*}; d=/opt/open/apache/$i
>   echo "== $i"
>   sudo /opt/open/apache/$v/bin/httpd -t -f $d/httpd/httpd.conf -d $d -c "SSLProtocol +TLSv1.2"
> done
== 2.4.6/https-siaud.tqs.inter.corerj.caixa8630
AH00526: Syntax error on line 1 of -c/-C directives:
SSLProtocol: Illegal protocol 'TLSv1.2'
== 2.4.46/https-sitkn.tqs.inter.corerj.caixa8621
Syntax OK
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$ A=/opt/open/apache
[p585600@srjtqaprlx014 ~]$ sudo ls -la $A/2.4.46/https-siobr.tqs.inter.corerj.caixa8618/
total 28
drwxrwxr-x+  7 root     root   4096 May 11  2023 .
drwxrwxr-x+ 29 spapatr1 apache 4096 Mar  6  2024 ..
drwxrwxr-x+  3 root     root   4096 Aug 28  2024 conf
drwxrwxr-x+  2 root     root   4096 May 11  2023 htdocs
drwxrwxr-x+  2 root     root   4096 May 11  2023 httpd
drwxrwxr-x+  2 root     root   4096 May 11  2023 logs
drwxrwxr-x+  2 root     root   4096 May 11  2023 scripts
[p585600@srjtqaprlx014 ~]$ sudo diff $A/2.4.6/https-siobr.tqs.inter.corerj.caixa8618/conf/vhost.conf $A/2.4.46/https-siobr.tqs.inter.corerj.caixa8618/conf/vhost.conf
5,6c5,6
<         DocumentRoot "/opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618/htdocs"
<         <Directory "/opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618/htdocs">
---
>         DocumentRoot "/opt/open/apache/2.4.46/https-siobr.tqs.inter.corerj.caixa8618/htdocs"
>         <Directory "/opt/open/apache/2.4.46/https-siobr.tqs.inter.corerj.caixa8618/htdocs">
45,46c45,46
<         CustomLog "|/opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/siobr/logs/access.log.%Y%m%d 86400" common
<         ErrorLog "|/opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/siobr/logs/error.log.%Y%m%d 86400"
---
>         CustomLog "|/opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/siobr/logs/access.log.%Y%m%d 86400" common
>         ErrorLog "|/opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/siobr/logs/error.log.%Y%m%d 86400"
48a49,51
>         SSLEngine on
>         SSLProtocol -all +TLSv1 +TLSv1.1 +TLSv1.2
>         SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA:ECDHE-ECDSA-AES128-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-RSA-AES256-SHA:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES256-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES256-SHA256
50,52d52
<         SSLEngine    on
<         SSLProtocol  all -SSLv2 -SSLv3
<         SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
55,57c55,57
<         SSLCertificateFile "/opt/open/apache/2.4.6/alias/tqs.inter.corerj.caixa.crt"
<         SSLCertificateKeyFile "/opt/open/apache/2.4.6/alias/tqs.inter.corerj.caixa.key"
<         SSLCertificateChainFile "/opt/open/apache/2.4.6/alias/CadeiaICPTestes.crt"
---
>         SSLCertificateFile "/opt/open/apache/2.4.46/alias/tqs.inter.corerj.caixa.crt"
>         SSLCertificateKeyFile "/opt/open/apache/2.4.46/alias/tqs.inter.corerj.caixa.key"
>         SSLCertificateChainFile "/opt/open/apache/2.4.46/alias/CadeiaICPTestes.crt"
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
