
[p585600@srjtqaprlx014 ~]$ hostname; hostname -i; ip -4 addr | grep inet
srjtqaprlx014
10.116.20.75
    inet 127.0.0.1/8 scope host lo
    inet 10.116.20.75/23 brd 10.116.21.255 scope global eth2
    inet 10.116.20.78/23 brd 10.116.21.255 scope global secondary eth2:1
    inet 10.116.20.77/23 brd 10.116.21.255 scope global secondary eth2:2
    inet 10.116.20.96/23 brd 10.116.21.255 scope global secondary eth2:3
    inet 10.116.20.95/23 brd 10.116.21.255 scope global secondary eth2:4
    inet 10.116.20.193/23 brd 10.116.21.255 scope global secondary eth2:5
    inet 192.168.225.24/19 brd 192.168.255.255 scope global eth3
    inet 10.188.7.154/16 brd 10.188.255.255 scope global eth5
[p585600@srjtqaprlx014 ~]$ sudo ss -ltnp | grep ':443'
LISTEN     0      128            10.116.20.96:443                      *:*      users:(("httpd",53560,3),("httpd",53588,3),("httpd",53589,3),("httpd",58366,3),("httpd",122743,3))
LISTEN     0      128            10.116.20.77:443                      *:*      users:(("httpd",13032,3),("httpd",13036,3),("httpd",13037,3),("httpd",13038,3),("httpd",84985,3))
LISTEN     0      128           10.116.20.193:443                      *:*      users:(("httpd",58835,3),("httpd",58839,3),("httpd",58840,3),("httpd",58841,3),("httpd",82217,3))
LISTEN     0      128            10.116.20.95:443                      *:*      users:(("httpd",2773,3),("httpd",2777,3),("httpd",2778,3),("httpd",2779,3),("httpd",54779,3))
[p585600@srjtqaprlx014 ~]$ ps -ef | egrep -i 'httpd|apache|nginx|jboss' | grep -v grep
spapatr1   1906  14953  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606
root       2773      1  0  2023 ?        01:17:42 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa
root       2775   2773  0  2023 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa/logs/error.log.%Y%m%d 86400
root       2776   2773  0  2023 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa/logs/access.log.%Y%m%d 86400
spapatr1   2777   2773  0  2023 ?        00:00:12 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa
spapatr1   2778   2773  0  2023 ?        00:00:15 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa
spapatr1   2779   2773  0  2023 ?        00:00:12 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa
root       4220      1  0  2024 ?        00:49:57 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8627/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8627
root       4222   4220  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sicnl/logs/error.log.%Y%m%d 86400
root       4223   4220  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sicnl/logs/access.log.%Y%m%d 86400
spapatr1   4224   4220  0  2024 ?        00:00:17 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8627/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8627
spapatr1   4225   4220  0  2024 ?        00:00:15 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8627/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8627
spapatr1   4226   4220  0  2024 ?        00:00:16 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8627/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8627
root      11764      1  0  2024 ?        00:46:01 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622
root      11766  11764  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sisem/logs/error.log.%Y%m%d 86400
root      11767  11764  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sisem/logs/access.log.%Y%m%d 86400
spapatr1  11768  11764  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622
spapatr1  11769  11764  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622
spapatr1  11770  11764  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622
spapatr1  12527  14319  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613
root      12715      1  0  2024 ?        00:47:06 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8628/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8628
root      12717  12715  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sicnl/logs/error.log.%Y%m%d 86400
root      12718  12715  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sicnl/logs/access.log.%Y%m%d 86400
spapatr1  12719  12715  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8628/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8628
spapatr1  12720  12715  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8628/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8628
spapatr1  12721  12715  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8628/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8628
root      13032      1  0  2024 ?        00:51:32 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa
root      13034  13032  0  2024 ?        00:00:04 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa/logs/error.log.%Y%m%d 86400
root      13035  13032  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa/logs/access.log.%Y%m%d 86400
spapatr1  13036  13032  0  2024 ?        00:00:04 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa
spapatr1  13037  13032  0  2024 ?        00:00:04 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa
spapatr1  13038  13032  0  2024 ?        00:00:04 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa
root      13364      1  0  2024 ?        00:50:27 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608
root      13366  13364  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608/logs/error.log.%Y%m%d 86400
root      13367  13364  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608/logs/access.log.%Y%m%d 86400
spapatr1  13368  13364  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608
spapatr1  13369  13364  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608
spapatr1  13370  13364  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608
root      13685      1  0  2024 ?        00:50:09 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630
root      13687  13685  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/siaud/logs/error.log.%Y%m%d 86400
root      13688  13685  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/siaud/logs/access.log.%Y%m%d 86400
spapatr1  13689  13685  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630
spapatr1  13690  13685  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630
spapatr1  13691  13685  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630
root      14002      1  0  2024 ?        00:49:47 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625
root      14004  14002  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sifap/logs/error.log.%Y%m%d 86400
root      14005  14002  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sifap/logs/access.log.%Y%m%d 86400
spapatr1  14006  14002  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625
spapatr1  14007  14002  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625
spapatr1  14008  14002  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625
root      14319      1  0  2024 ?        00:49:09 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613
root      14321  14319  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sibns/logs/error.log.%Y%m%d 86400
root      14322  14319  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sibns/logs/access.log.%Y%m%d 86400
spapatr1  14323  14319  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613
spapatr1  14324  14319  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613
spapatr1  14325  14319  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sibns.tqs.inter.corerj.caixa8613
root      14636      1  0  2024 ?        00:44:55 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sisgr.tqs.inter.corerj.caixa8629/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sisgr.tqs.inter.corerj.caixa8629
root      14638  14636  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sisgr/logs/error.log.%Y%m%d 86400
root      14639  14636  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sisgr/logs/access.log.%Y%m%d 86400
spapatr1  14640  14636  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sisgr.tqs.inter.corerj.caixa8629/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sisgr.tqs.inter.corerj.caixa8629
spapatr1  14641  14636  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sisgr.tqs.inter.corerj.caixa8629/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sisgr.tqs.inter.corerj.caixa8629
spapatr1  14642  14636  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sisgr.tqs.inter.corerj.caixa8629/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sisgr.tqs.inter.corerj.caixa8629
root      14953      1  0  2024 ?        00:50:20 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606
root      14955  14953  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606/logs/error.log.%Y%m%d 86400
root      14956  14953  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606/logs/access.log.%Y%m%d 86400
spapatr1  14957  14953  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606
spapatr1  14958  14953  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606
spapatr1  14959  14953  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicrb.tqs.inter.corerj.caixa8606
root      16332      1  0  2024 ?        00:48:59 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602
root      16334  16332  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602/logs/error.log.%Y%m%d 86400
root      16335  16332  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602/logs/access.log.%Y%m%d 86400
spapatr1  16336  16332  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602
spapatr1  16337  16332  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602
spapatr1  16338  16332  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602
root      17239      1  0 Dec16 ?        00:00:34 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603
root      17241  17239  0 Dec16 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603/logs/error.log.%Y%m%d 86400
root      17242  17239  0 Dec16 ?        00:00:04 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603/logs/access.log.%Y%m%d 86400
root      18073      1  0  2025 ?        00:23:37 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612
root      18075  18073  0  2025 ?        00:00:04 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sicse/logs/error.log.%Y%m%d 86400
root      18076  18073  0  2025 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sicse/logs/access.log.%Y%m%d 86400
spapatr1  18077  18073  0  2025 ?        00:00:05 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612
spapatr1  18078  18073  0  2025 ?        00:00:05 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612
spapatr1  18079  18073  0  2025 ?        00:00:05 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612
spapatr1  22165  52864  0 Dec12 ?        00:00:08 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617
spapatr1  22193  52864  0 Dec12 ?        00:00:07 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617
spapatr1  22221  52864  0 Dec12 ?        00:00:07 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617
spapatr1  22249  52864  0 Dec12 ?        00:00:07 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617
spapatr1  22250  52864  0 Dec12 ?        00:00:07 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617
root      29528      1  0  2024 ?        00:48:50 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605
root      29530  29528  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/logs/error.log.%Y%m%d 86400
root      29531  29528  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/logs/access.log.%Y%m%d 86400
spapatr1  29532  29528  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605
spapatr1  29533  29528  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605
spapatr1  29534  29528  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605
spapatr1  29843  17239  0 10:02 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603
spapatr1  30024  17239  0 10:12 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603
spapatr1  30052  17239  0 10:12 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603
spapatr1  30201  17239  0 10:17 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifug.tqs.inter.corerj.caixa8603
root      30936      1  0  2024 ?        00:50:55 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618
root      30938  30936  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/siobr/logs/error.log.%Y%m%d 86400
root      30939  30936  0  2024 ?        00:00:03 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/siobr/logs/access.log.%Y%m%d 86400
spapatr1  30940  30936  0  2024 ?        00:00:06 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618
spapatr1  30941  30936  0  2024 ?        00:00:06 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618
spapatr1  30942  30936  0  2024 ?        00:00:06 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618
root      34108      1  0 Jun15 ?        00:10:49 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siaha.tqs.inter.corerj.caixa8632/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siaha.tqs.inter.corerj.caixa8632
root      34110  34108  0 Jun15 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/siaha/logs/error.log.%Y%m%d 86400
root      34111  34108  0 Jun15 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/siaha/logs/access.log.%Y%m%d 86400
spapatr1  34112  34108  0 Jun15 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siaha.tqs.inter.corerj.caixa8632/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siaha.tqs.inter.corerj.caixa8632
spapatr1  34113  34108  0 Jun15 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siaha.tqs.inter.corerj.caixa8632/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siaha.tqs.inter.corerj.caixa8632
spapatr1  34114  34108  0 Jun15 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siaha.tqs.inter.corerj.caixa8632/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siaha.tqs.inter.corerj.caixa8632
spapatr1  34255      1  0  2024 ?        00:55:09 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631
spapatr1  34257  34255  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sicsd/logs/error.log.%Y%m%d 86400
spapatr1  34258  34255  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sicsd/logs/access.log.%Y%m%d 86400
spapatr1  34259  34255  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631
spapatr1  34260  34255  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631
spapatr1  34288  34255  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631
root      35150      1  0  2024 ?        00:52:19 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621
root      35152  35150  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sitkn/logs/error.log.%Y%m%d 86400
root      35153  35150  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sitkn/logs/access.log.%Y%m%d 86400
spapatr1  35154  35150  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621
spapatr1  35155  35150  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621
spapatr1  35156  35150  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621
root      35890      1  0  2024 ?        00:54:36 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600
root      35892  35890  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600/logs/error.log.%Y%m%d 86400
root      35893  35890  0  2024 ?        00:00:01 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600/logs/access.log.%Y%m%d 86400
spapatr1  35894  35890  0  2024 ?        00:00:07 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600
spapatr1  35895  35890  0  2024 ?        00:00:07 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600
spapatr1  35896  35890  0  2024 ?        00:00:06 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600
spapatr1  49123 120487  0 Dec03 ?        00:00:04 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620
spapatr1  49179 120487  0 Dec03 ?        00:00:03 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620
spapatr1  52256 120487  0 Dec03 ?        00:00:03 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620
root      52864      1  0  2025 ?        00:29:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicrf.tqs.inter.corerj.caixa8617
root      52866  52864  0  2025 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sicrf/logs/error.log.%Y%m%d 86400
root      52867  52864  0  2025 ?        00:00:21 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sicrf/logs/access.log.%Y%m%d 86400
root      53349      1  0 May15 ?        00:14:53 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623
root      53351  53349  0 May15 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sibec/logs/error.log.%Y%m%d 86400
root      53352  53349  0 May15 ?        00:00:08 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sibec/logs/access.log.%Y%m%d 86400
spapatr1  53353  53349  0 May15 ?        00:00:40 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623
spapatr1  53354  53349  0 May15 ?        00:00:40 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623
spapatr1  53355  53349  0 May15 ?        00:00:40 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623
spapatr1  53449  53349  0 May15 ?        00:00:40 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sibec.tqs.inter.corerj.caixa8623
spapatr1  53560 122743  0 Nov19 ?        00:00:07 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa
spapatr1  53588 122743  0 Nov19 ?        00:00:07 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa
spapatr1  53589 122743  0 Nov19 ?        00:00:07 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa
spapatr1  54779   2773  0  2024 ?        00:00:12 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-identidadedigital.acessoseguro.sso.tqs.inter.corerj.caixa
spapatr1  58366 122743  0 Nov19 ?        00:00:07 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa
root      58835      1  0  2024 ?        01:04:24 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa
root      58837  58835  0  2024 ?        00:00:05 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sisgr/logs/error.log.%Y%m%d 86400
root      58838  58835  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sisgr/logs/access.log.%Y%m%d 86400
spapatr1  58839  58835  0  2024 ?        00:00:06 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa
spapatr1  58840  58835  0  2024 ?        00:00:06 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa
spapatr1  58841  58835  0  2024 ?        00:00:06 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa
root      64636      1  0  2023 ?        01:16:18 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sipar.tqs.inter.corerj.caixa8615/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sipar.tqs.inter.corerj.caixa8615
root      64638  64636  0  2023 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sipar/logs/error.log.%Y%m%d 86400
root      64639  64636  0  2023 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /infra_web/logs/sipar/logs/access.log.%Y%m%d 86400
spapatr1  64640  64636  0  2023 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sipar.tqs.inter.corerj.caixa8615/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sipar.tqs.inter.corerj.caixa8615
spapatr1  64641  64636  0  2023 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sipar.tqs.inter.corerj.caixa8615/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sipar.tqs.inter.corerj.caixa8615
spapatr1  64642  64636  0  2023 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sipar.tqs.inter.corerj.caixa8615/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sipar.tqs.inter.corerj.caixa8615
spapatr1  82217  58835  0  2024 ?        00:00:06 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-servicossociais.tqs.inter.corerj.caixa
spapatr1  84985  13032  0  2024 ?        00:00:04 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-acessoseguro.sso.tqs.inter.corerj.caixa
spapatr1  86312  18073  0  2025 ?        00:00:05 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicse.tqs.inter.corerj.caixa8612
spapatr1  90553 100442  0  2025 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626
spapatr1  96840  16332  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siies.tqs.inter.corerj.caixa8602
root     100442      1  0  2025 ?        00:42:01 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626
root     100444 100442  0  2025 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sisfg/logs/error.log.%Y%m%d 86400
root     100445 100442  0  2025 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sisfg/logs/access.log.%Y%m%d 86400
spapatr1 100446 100442  0  2025 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626
spapatr1 100447 100442  0  2025 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626
spapatr1 100448 100442  0  2025 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sisfg.tqs.inter.corerj.caixa8626
root     102402      1  0 May26 ?        00:13:51 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616
root     102404 102402  0 May26 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/siamt-novo/logs/error.log.%Y%m%d 86400
root     102405 102402  0 May26 ?        00:00:00 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/siamt-novo/logs/access.log.%Y%m%d 86400
spapatr1 102406 102402  0 May26 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616
spapatr1 102407 102402  0 May26 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616
spapatr1 102408 102402  0 May26 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616
spapatr1 103813 102402  0 May26 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-siamt-novo.tqs.inter.corerj.caixa8616
spapatr1 104266  35150  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sitkn.tqs.inter.corerj.caixa8621
root     105287      1  0 May26 ?        00:13:23 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607
root     105289 105287  0 May26 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607/logs/error.log.%Y%m%d 86400
root     105290 105287  0 May26 ?        00:00:00 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607/logs/access.log.%Y%m%d 86400
spapatr1 105291 105287  0 May26 ?        00:00:01 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607
spapatr1 105292 105287  0 May26 ?        00:00:01 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607
spapatr1 105293 105287  0 May26 ?        00:00:01 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607
spapatr1 105437 105287  0 May26 ?        00:00:01 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifag.tqs.inter.corerj.caixa8607
spapatr1 106979  14002  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sifap.tqs.inter.corerj.caixa8625
spapatr1 111738  13364  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sinot.tqs.inter.corerj.caixa8608
spapatr1 113697  34255  0  2024 ?        00:00:00 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicsd.tqs.inter.corerj.caixa8631
spapatr1 114368  35890  0  2024 ?        00:00:06 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sidun.tqs.inter.corerj.caixa8600
spapatr1 114480  13685  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siaud.tqs.inter.corerj.caixa8630
spapatr1 114893   4220  0  2024 ?        00:00:15 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8627/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sicnl.tqs.inter.corerj.caixa8627
spapatr1 117316  30936  0  2024 ?        00:00:06 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-siobr.tqs.inter.corerj.caixa8618
spapatr1 119394  64636  0  2024 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sipar.tqs.inter.corerj.caixa8615/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sipar.tqs.inter.corerj.caixa8615
root     120487      1  0 May15 ?        00:15:04 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620
root     120489 120487  0 May15 ?        00:00:18 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sicns/logs/error.log.%Y%m%d 86400
root     120490 120487  0 May15 ?        00:00:03 /opt/open/apache/2.4.46/bin/rotatelogs -l -f /infra_web/logs/sicns/logs/access.log.%Y%m%d 86400
spapatr1 122599 120487  0 Dec02 ?        00:00:03 /opt/open/apache/2.4.46/bin/httpd -f /opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620/httpd/httpd.conf -d /opt/open/apache/2.4.46/https-sicns.tqs.inter.corerj.caixa8620
root     122743      1  0  2024 ?        00:47:46 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa
root     122745 122743  0  2024 ?        00:00:01 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa/logs/error.log.%Y%m%d 86400
root     122746 122743  0  2024 ?        00:00:13 /opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-webservice.acessoseguro.sso.tqs.inter.corerj.caixa/logs/access.log.%Y%m%d 86400
spapatr1 122822  11764  0 Nov23 ?        00:00:00 /opt/open/apache/2.4.6/bin/httpd -f /opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622/httpd/httpd.conf -d /opt/open/apache/2.4.6/https-sisem.tqs.inter.corerj.caixa8622
[p585600@srjtqaprlx014 ~]$ sudo grep -RniE 'tqs\.inter|SSLProtocol|SSLCipherSuite' /etc/httpd /opt /usr/local 2>/dev/null | head -50
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:6:#  Job : Apache 2.4.46 - Cria siiso.tqs.inter.corerj.caixas DES TQS
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:8:#  Desc: Script para manipulacao do siiso.tqs.inter.corerj.caixa
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:12:URL=https-siiso.tqs.inter.corerj.caixa8605
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:23:  # verificando a quantidade de processos referentes ao siiso.tqs.inter.corerj.caixa
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:30:    # caso existam processos no ar, capturar o pid do siiso.tqs.inter.corerj.caixa e dar kill
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:41:        echo "Nao foi possivel parar o siiso.tqs.inter.corerj.caixa $URL. Mate o processo ($PID_SITE) manualmente."
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:44:        echo "O siiso.tqs.inter.corerj.caixa $URL foi parado com sucesso."
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:53:    echo "O siiso.tqs.inter.corerj.caixa $URL nao esta no ar."
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:58:  # obtendo o numero de processos referentes ao siiso.tqs.inter.corerj.caixa
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:61:  # caso existam processos, o siiso.tqs.inter.corerj.caixa ja esta em execucao
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:64:    echo "O siiso.tqs.inter.corerj.caixa $URL ja esta no ar!"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:67:    # caso nao existam processos, coloque o siiso.tqs.inter.corerj.caixa no ar
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:73:      echo "O siiso.tqs.inter.corerj.caixa $URL foi incializado com sucesso."
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:76:      echo "Nao foi possivel inicializar o siiso.tqs.inter.corerj.caixa $URL. Verifique se os arquivos de configuracao estao corretos"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:82:  # verificando a quantidade de processos referentes ao siiso.tqs.inter.corerj.caixa
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:88:    echo "O siiso.tqs.inter.corerj.caixa $URL esta em execucao (pid $PID_SITE)"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:90:    echo "O siiso.tqs.inter.corerj.caixa $URL nao esta em execucao..."
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/scripts/apache-admin:95:  echo "Reinicializando o siiso.tqs.inter.corerj.caixa $URL..."
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/original/extra/httpd-ssl.conf:51:SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/original/extra/httpd-ssl.conf:57:#   to the SSLCipherSuite list, and enable SSLHonorCipherOrder.
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/original/extra/httpd-ssl.conf:63:#SSLCipherSuite RC4-SHA:AES128-SHA:HIGH:MEDIUM:!aNULL:!MD5
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/extra/httpd-ssl.conf:51:SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/extra/httpd-ssl.conf:57:#   to the SSLCipherSuite list, and enable SSLHonorCipherOrder.
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/extra/httpd-ssl.conf:63:#SSLCipherSuite RC4-SHA:AES128-SHA:HIGH:MEDIUM:!aNULL:!MD5
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202109011320:1:Listen tqs.inter.corerj.caixa:8605
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202109011320:3:<VirtualHost tqs.inter.corerj.caixa:8605>
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202109011320:5:        DocumentRoot "/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/htdocs"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202109011320:6:        <Directory "/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/htdocs">
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202109011320:44:        CustomLog "|/opt/open/apache/2.4.46/bin/rotatelogs -l -f /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/logs/access.log.%Y%m%d 86400" common
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202109011320:45:        ErrorLog "|/opt/open/apache/2.4.46/bin/rotatelogs -l -f /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/logs/error.log.%Y%m%d 86400"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202109011320:50:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202109011320:51:        SSLCertificateFile "/opt/open/apache/2.4.46/alias/tqs.inter.corerj.caixa.crt"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202109011320:52:        SSLCertificateKeyFile "/opt/open/apache/2.4.46/alias/tqs.inter.corerj.caixa.key"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.20240828:1:Listen tqs.inter.corerj.caixa:8605
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.20240828:3:<VirtualHost tqs.inter.corerj.caixa:8605>
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.20240828:5:        DocumentRoot "/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/htdocs"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.20240828:6:        <Directory "/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/htdocs">
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.20240828:44:        CustomLog "|/opt/open/apache/2.4.46/bin/rotatelogs -l -f /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/logs/access.log.%Y%m%d 86400" common
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.20240828:45:        ErrorLog "|/opt/open/apache/2.4.46/bin/rotatelogs -l -f /opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/logs/error.log.%Y%m%d 86400"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.20240828:51:        SSLProtocol +TLSv1.2 -SSLv2 -SSLv3
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.20240828:52:        SSLCipherSuite "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.20240828:54:        SSLCertificateFile "/opt/open/apache/2.4.46/alias/tqs.inter.corerj.caixa.crt"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.20240828:55:        SSLCertificateKeyFile "/opt/open/apache/2.4.46/alias/tqs.inter.corerj.caixa.key"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202001151559.p788055:1:Listen tqs.inter.corerj.caixa:8605
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202001151559.p788055:3:<VirtualHost tqs.inter.corerj.caixa:8605>
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202001151559.p788055:5:        DocumentRoot "/opt/open/apache/2.4.6/https-siiso.tqs.inter.corerj.caixa8605/htdocs"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202001151559.p788055:6:        <Directory "/opt/open/apache/2.4.6/https-siiso.tqs.inter.corerj.caixa8605/htdocs">
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202001151559.p788055:47:        CustomLog "|/opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-siiso.tqs.inter.corerj.caixa8605/logs/access.log.%Y%m%d 86400" common
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202001151559.p788055:48:        ErrorLog "|/opt/open/apache/2.4.6/bin/rotatelogs -l -f /opt/open/apache/2.4.6/https-siiso.tqs.inter.corerj.caixa8605/logs/error.log.%Y%m%d 86400"
/opt/open/apache/2.4.46/https-siiso.tqs.inter.corerj.caixa8605/conf/vhost.conf.202001151559.p788055:53:        SSLCipherSuite ALL:!ADH:!EDH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
[p585600@srjtqaprlx014 ~]$ openssl version; httpd -v; cat /etc/redhat-release
OpenSSL 1.0.1e-fips 11 Feb 2013
-bash: httpd: command not found
Red Hat Enterprise Linux Server release 6.10 (Santiago)
[p585600@srjtqaprlx014 ~]$




C:\Users\p585600>curl -vkI https://tqs.inter.corerj.caixa/ 2>&1 | egrep -i 'connected|SSL connection|subject|issuer|server:|via:|set-cookie'
'egrep' não é reconhecido como um comando interno
ou externo, um programa operável ou um arquivo em lotes.

C:\Users\p585600>curl -vkI https://tqs.inter.corerj.caixa/ 2>&1 | egrep -i 'connected|SSL connection|subject|issuer|server:|via:|set-cookie'
'egrep' não é reconhecido como um comando interno
ou externo, um programa operável ou um arquivo em lotes.

C:\Users\p585600>curl -vkI https://tqs.inter.corerj.caixa/
* Host tqs.inter.corerj.caixa:443 was resolved.
* IPv6: (none)
* IPv4: 10.116.20.75
*   Trying 10.116.20.75:443...
* connect to 10.116.20.75 port 443 from 0.0.0.0 port 49684 failed: Connection refused
* Failed to connect to tqs.inter.corerj.caixa:443 after 2129 ms: Could not connect to server
* closing connection #0
curl: (7) Failed to connect to tqs.inter.corerj.caixa:443 after 2129 ms: Could not connect to server

C:\Users\p585600>curl -vkI --tlsv1.2 --tls-max 1.2 https://tqs.inter.corerj.caixa/
* Host tqs.inter.corerj.caixa:443 was resolved.
* IPv6: (none)
* IPv4: 10.116.20.75
*   Trying 10.116.20.75:443...
* connect to 10.116.20.75 port 443 from 0.0.0.0 port 65251 failed: Connection refused
* Failed to connect to tqs.inter.corerj.caixa:443 after 2088 ms: Could not connect to server
* closing connection #0
curl: (7) Failed to connect to tqs.inter.corerj.caixa:443 after 2088 ms: Could not connect to server

C:\Users\p585600>
