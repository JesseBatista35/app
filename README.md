
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$ sudo find /opt/open/apache/2.4.6 /opt/open/apache/2.4.46 -path '*/https-*' -name '*.conf' ! -path '*/original/*' ! -path '*/extra/*' \
>  -exec grep -HniE '^[[:space:]]*(Listen|SSLProtocol|SSLCipherSuite)' {} + > /tmp/tls_conf_$USER.txt
[p585600@srjtqaprlx014 ~]$ cat /tmp/tls_conf_$USER.txt
/opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8622
/opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622/conf/vhost.conf:52:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622/conf/vhost.conf:53:        SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
/opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8618
/opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618/conf/vhost.conf:51:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618/conf/vhost.conf:52:        SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
/opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8607
/opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607/conf/vhost.conf:52:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8627/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8627
/opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8627/conf/vhost.conf:56:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8628/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8628
/opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8628/conf/vhost.conf:51:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-consulta-crf.tqs.inter.corerj.caixa8624_old_Migrado2446_WO0000069909976/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8624
/opt/open/apache/2.4.6/https-consulta-crf.tqs.inter.corerj.caixa8624_old_Migrado2446_WO0000069909976/conf/vhost.conf:55:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-consulta-crf.tqs.inter.corerj.caixa8624_old_Migrado2446_WO0000069909976/conf/vhost.conf:56:        SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
/opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa/conf/vhost.conf:1:Listen acessoseguro.sso.tqs.inter.corerj.caixa:443
/opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa/conf/vhost.conf:65:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.6/https-sipar.tqs.inter.corerj.caixa8615/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8615
/opt/open/apache/2.4.6/https-sipar.tqs.inter.corerj.caixa8615/conf/vhost.conf:55:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-sicsd.tqs.inter.corerj.caixa8631.20211018.OLD/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8631
/opt/open/apache/2.4.6/https-sicsd.tqs.inter.corerj.caixa8631.20211018.OLD/conf/vhost.conf:51:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-consulta-crf.tqs.inter.corerj.caixa8624.old/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8624
/opt/open/apache/2.4.6/https-consulta-crf.tqs.inter.corerj.caixa8624.old/conf/vhost.conf:55:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-consulta-crf.tqs.inter.corerj.caixa8624.old/conf/vhost.conf:56:        SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
/opt/open/apache/2.4.6/https-siamt-novo.tqs.inter.corerj.caixa8616/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8616
/opt/open/apache/2.4.6/https-siamt-novo.tqs.inter.corerj.caixa8616/conf/vhost.conf:52:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-siamt-novo.tqs.inter.corerj.caixa8616/conf/vhost.conf:53:        SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
/opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8608
/opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608/conf/vhost.conf:51:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8630
/opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630/conf/vhost.conf:60:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630/conf/vhost.conf:61:       SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA:ECDHE-ECDSA-AES128-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-RSA-AES256-SHA:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES256-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES256-SHA256
/opt/open/apache/2.4.6/https-siamt.tqs.inter.corerj.caixa8609/conf/vhost.conf:1:        Listen tqs.inter.corerj.caixa:8609
/opt/open/apache/2.4.6/https-siamt.tqs.inter.corerj.caixa8609/conf/vhost.conf:48:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8625
/opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625/conf/vhost.conf:51:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625/conf/vhost.conf:52:       SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA:ECDHE-ECDSA-AES128-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-RSA-AES256-SHA:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES256-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES256-SHA256
/opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8613
/opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613/conf/vhost.conf:55:        SSLProtocol all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613/conf/vhost.conf:56:        SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
/opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa/conf/vhost.conf:1:Listen webservice.acessoseguro.sso.tqs.inter.corerj.caixa:443
/opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa/conf/vhost.conf:62:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.6/https-sisgr.tqs.inter.corerj.caixa8629/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8629
/opt/open/apache/2.4.6/https-sisgr.tqs.inter.corerj.caixa8629/conf/vhost.conf:58:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8606
/opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606/conf/vhost.conf:57:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8604/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8604
/opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8604/conf/vhost.conf:70:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa/conf/vhost.conf:1:Listen identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa:443
/opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa/conf/vhost.conf:54:        SSLProtocol -all +SSLv3 +TLSv1
/opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa/conf/vhost.conf:55:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.6/https-siaha.tqs.inter.corerj.caixa8632/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8632
/opt/open/apache/2.4.6/https-siaha.tqs.inter.corerj.caixa8632/conf/vhost.conf:59:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-siaha.tqs.inter.corerj.caixa8632/conf/vhost.conf:60:       SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA:ECDHE-ECDSA-AES128-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-RSA-AES256-SHA:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES256-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES256-SHA256
/opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8612
/opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612/conf/vhost.conf:52:        SSLProtocol -all +TLSv1 +SSLv3
/opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612/conf/vhost.conf:53:        SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
/opt/open/apache/2.4.6/https-servicossociais.tqs.inter.corerj.caixa/conf/vhost.conf:1:Listen servicossociais.tqs.inter.corerj.caixa:443
/opt/open/apache/2.4.6/https-servicossociais.tqs.inter.corerj.caixa/conf/vhost.conf:50:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.6/https-sicns.tqs.inter.corerj.caixa8620.MigradoApache2_4_46.WO0000053488509/conf/vhost.conf:1:listen tqs.inter.corerj.caixa:8620
/opt/open/apache/2.4.6/https-sicns.tqs.inter.corerj.caixa8620.MigradoApache2_4_46.WO0000053488509/conf/vhost.conf:115:  SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8601-DESABILITADA-TAS000022028360/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8601
/opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8601-DESABILITADA-TAS000022028360/conf/vhost.conf:55:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.6/https-sicrf.tqs.inter.corerj.caixa8617_old_migrado2446/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8617
/opt/open/apache/2.4.6/https-sicrf.tqs.inter.corerj.caixa8617_old_migrado2446/conf/vhost.conf:55:        SSLProtocol -all +TLSv1 +SSLv3
/opt/open/apache/2.4.6/https-sicrf.tqs.inter.corerj.caixa8617_old_migrado2446/conf/vhost.conf:56:        SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
/opt/open/apache/2.4.6/https-sisfg.tqs.inter.corerj.caixa8626_migrado_2.4.46_TAS000033642557/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8626
/opt/open/apache/2.4.6/https-sisfg.tqs.inter.corerj.caixa8626_migrado_2.4.46_TAS000033642557/conf/vhost.conf:52:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.6/https-sisfg.tqs.inter.corerj.caixa8626_migrado_2.4.46_TAS000033642557/conf/vhost.conf:53:       SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
/opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8602
/opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602/conf/vhost.conf:58:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8603
/opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603/conf/vhost.conf:114:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8605
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf:51:        SSLProtocol +TLSv1.2 -SSLv2 -SSLv3
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf:52:        SSLCipherSuite "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384"
/opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623/conf/vhost.conf:10:Listen tqs.inter.corerj.caixa:8623
/opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623/conf/vhost.conf:85:        SSLProtocol +TLSv1.2 -SSLv2 -SSLv3
/opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623/conf/vhost.conf:86:        SSLCipherSuite "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384"
/opt/open/apache/2.4.46/https-siobr.tqs.inter.corerj.caixa8618/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8618
/opt/open/apache/2.4.46/https-siobr.tqs.inter.corerj.caixa8618/conf/vhost.conf:50:        SSLProtocol -all +TLSv1 +TLSv1.1 +TLSv1.2
/opt/open/apache/2.4.46/https-siobr.tqs.inter.corerj.caixa8618/conf/vhost.conf:51:        SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA:ECDHE-ECDSA-AES128-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-RSA-AES256-SHA:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES256-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES256-SHA256
/opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8617
/opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617/conf/vhost.conf:55:        SSLProtocol +TLSv1.2 -SSLv2 -SSLv3
/opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617/conf/vhost.conf:56:      SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
/opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8626
/opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626/conf/vhost.conf:52:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626/conf/vhost.conf:53:       SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
/opt/open/apache/2.4.46/https-consulta-crf.tqs.inter.corerj.caixa8624/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8624
/opt/open/apache/2.4.46/https-consulta-crf.tqs.inter.corerj.caixa8624/conf/vhost.conf:53:        SSLProtocol  all -SSLv2 -SSLv3
/opt/open/apache/2.4.46/https-consulta-crf.tqs.inter.corerj.caixa8624/conf/vhost.conf:54:        SSLCipherSuite ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-CBC3-SHA:!DSS
/opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8616
/opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616/conf/vhost.conf:52:        SSLProtocol +TLSv1.2 -SSLv2 -SSLv3
/opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616/conf/vhost.conf:53:        SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384
/opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8631
/opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631/conf/vhost.conf:51:      SSLProtocol +TLSv1.2 -SSLv2 -SSLv3
/opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631/conf/vhost.conf:52:      SSLCipherSuite "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384"
/opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621/conf/vhost.conf:1:Listen tqs.inter.corerj.caixa:8621
/opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621/conf/vhost.conf:59:        SSLProtocol +TLSv1.2 -SSLv2 -SSLv3
/opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621/conf/vhost.conf:60:        SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384
/opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa/conf/vhost.conf:1:Listen servicossociais.tqs.inter.corerj.caixa:443
/opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa/conf/vhost.conf:49:        SSLProtocol +TLSv1.2 -SSLv2 -SSLv3
/opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa/conf/vhost.conf:50:        SSLCipherSuite "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384"
/opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620/conf/vhost.conf:1:listen tqs.inter.corerj.caixa:8620
/opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620/conf/vhost.conf:151:        SSLProtocol -all +TLSv1 +TLSv1.1 +TLSv1.2
/opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620/conf/vhost.conf:152:        SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-SHA:ECDHE-ECDSA-AES256-SHA:ECDHE-ECDSA-AES128-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-RSA-AES256-SHA:ECDHE-RSA-AES128-SHA256:ECDHE-RSA-AES256-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES256-SHA256
/opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600/conf/vhost.conf:10:Listen tqs.inter.corerj.caixa:8600
/opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600/conf/vhost.conf:89:        SSLProtocol +TLSv1.2 -SSLv2 -SSLv3
/opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600/conf/vhost.conf:90:        SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$
[p585600@srjtqaprlx014 ~]$ H=tqs.inter.corerj.caixa
[p585600@srjtqaprlx014 ~]$ for p in $(sudo ss -ltn | grep -oE ':86[0-9]{2}' | tr -d ':' | sort -u); do
>   for v in tls1 tls1_1 tls1_2; do
>     c=$(echo | timeout 5 openssl s_client -connect $H:$p -servername $H -$v 2>/dev/null | awk '/^ *Cipher *:/{print $3}')
>     echo "$p $v ${c:-FALHOU}"
>   done
>   c=$(echo | timeout 5 openssl s_client -connect $H:$p -servername $H -tls1_2 -cipher 'ECDHE+AESGCM' 2>/dev/null | awk '/^ *Cipher *:/{print $3}')
>   echo "$p tls1_2+ECDHE-GCM ${c:-FALHOU}"
> done
8600 tls1 0000
8600 tls1_1 0000
8600 tls1_2 ECDHE-RSA-AES128-GCM-SHA256
8600 tls1_2+ECDHE-GCM FALHOU
8602 tls1 AES256-SHA
8602 tls1_1 AES256-SHA
8602 tls1_2 AES256-GCM-SHA384
8602 tls1_2+ECDHE-GCM FALHOU
8603 tls1 AES256-SHA
8603 tls1_1 AES256-SHA
8603 tls1_2 AES256-GCM-SHA384
8603 tls1_2+ECDHE-GCM FALHOU
8605 tls1 0000
8605 tls1_1 0000
8605 tls1_2 ECDHE-RSA-AES256-GCM-SHA384
8605 tls1_2+ECDHE-GCM FALHOU
8606 tls1 AES256-SHA
8606 tls1_1 AES256-SHA
8606 tls1_2 AES256-GCM-SHA384
8606 tls1_2+ECDHE-GCM FALHOU
8607 tls1 AES256-SHA
8607 tls1_1 AES256-SHA
8607 tls1_2 AES256-GCM-SHA384
8607 tls1_2+ECDHE-GCM FALHOU
8608 tls1 AES256-SHA
8608 tls1_1 AES256-SHA
8608 tls1_2 AES256-GCM-SHA384
8608 tls1_2+ECDHE-GCM FALHOU
8612 tls1 DHE-RSA-AES128-SHA
8612 tls1_1 DHE-RSA-AES128-SHA
8612 tls1_2 DHE-RSA-AES128-GCM-SHA256
8612 tls1_2+ECDHE-GCM FALHOU
8613 tls1 DHE-RSA-AES128-SHA
8613 tls1_1 0000
8613 tls1_2 0000
8613 tls1_2+ECDHE-GCM FALHOU
8615 tls1 DHE-RSA-AES256-SHA
8615 tls1_1 0000
8615 tls1_2 0000
8615 tls1_2+ECDHE-GCM FALHOU
8616 tls1 0000
8616 tls1_1 0000
8616 tls1_2 ECDHE-RSA-AES128-GCM-SHA256
8616 tls1_2+ECDHE-GCM FALHOU
8617 tls1 0000
8617 tls1_1 0000
8617 tls1_2 ECDHE-RSA-AES128-GCM-SHA256
8617 tls1_2+ECDHE-GCM FALHOU
8618 tls1 DHE-RSA-AES128-SHA
8618 tls1_1 0000
8618 tls1_2 0000
8618 tls1_2+ECDHE-GCM FALHOU
8620 tls1 ECDHE-RSA-AES256-SHA
8620 tls1_1 ECDHE-RSA-AES256-SHA
8620 tls1_2 ECDHE-RSA-AES256-GCM-SHA384
8620 tls1_2+ECDHE-GCM FALHOU
8621 tls1 0000
8621 tls1_1 0000
8621 tls1_2 ECDHE-RSA-AES256-GCM-SHA384
8621 tls1_2+ECDHE-GCM FALHOU
8622 tls1 DHE-RSA-AES128-SHA
8622 tls1_1 0000
8622 tls1_2 0000
8622 tls1_2+ECDHE-GCM FALHOU
8623 tls1 0000
8623 tls1_1 0000
8623 tls1_2 ECDHE-RSA-AES128-GCM-SHA256
8623 tls1_2+ECDHE-GCM FALHOU
8625 tls1 DHE-RSA-AES128-SHA
8625 tls1_1 0000
8625 tls1_2 0000
8625 tls1_2+ECDHE-GCM FALHOU
8626 tls1 ECDHE-RSA-AES128-SHA
8626 tls1_1 ECDHE-RSA-AES128-SHA
8626 tls1_2 ECDHE-RSA-AES128-GCM-SHA256
8626 tls1_2+ECDHE-GCM FALHOU
8627 tls1 AES256-SHA
8627 tls1_1 AES256-SHA
8627 tls1_2 AES256-GCM-SHA384
8627 tls1_2+ECDHE-GCM FALHOU
8628 tls1 DHE-RSA-AES256-SHA
8628 tls1_1 0000
8628 tls1_2 0000
8628 tls1_2+ECDHE-GCM FALHOU
8629 tls1 DHE-RSA-AES256-SHA
8629 tls1_1 0000
8629 tls1_2 0000
8629 tls1_2+ECDHE-GCM FALHOU
8630 tls1 DHE-RSA-AES128-SHA
8630 tls1_1 0000
8630 tls1_2 0000
8630 tls1_2+ECDHE-GCM FALHOU
8631 tls1 0000
8631 tls1_1 0000
8631 tls1_2 ECDHE-RSA-AES128-GCM-SHA256
8631 tls1_2+ECDHE-GCM FALHOU
8632 tls1 DHE-RSA-AES128-SHA
8632 tls1_1 0000
8632 tls1_2 0000
8632 tls1_2+ECDHE-GCM FALHOU
[p585600@srjtqaprlx014 ~]$
