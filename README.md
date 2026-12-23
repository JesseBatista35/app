[p585600@srjdeapllx156 ~]$ D=/opt/open/jboss/7.0.0/domain/servers
[p585600@srjdeapllx156 ~]$ LOG=$D/srjdeapllx156_sicnl_inter_8083/log
[p585600@srjdeapllx156 ~]$ ls -lhL $LOG/
total 8.0K
-rw-r--r-- 1 spjbodr2 jboss 8.0K Aug 23  2024 server.log
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ grep -c "Token is not active" $LOG/server.log*
0
[p585600@srjdeapllx156 ~]$ grep -h "Token is not active" $LOG/server.log* | sort | tail -10
[p585600@srjdeapllx156 ~]$ grep -nE "PKIX|SSLHandshake|CertificateExpired|publicKey|Invalid token signature" $LOG/server.log* | tail -20
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ date; date -u
Wed Dec 23 16:11:22 -03 2026
Wed Dec 23 19:11:22 UTC 2026
[p585600@srjdeapllx156 ~]$ chronyc tracking || ntpq -p
-bash: chronyc: command not found
     remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
+10.252.96.12    10.122.210.165   3 u   96 1024  377    0.764    0.347   0.136
*10.122.142.12   10.122.210.165   3 u  800 1024  377    0.903   -0.052   0.230
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ rep -c "Token is not active" $D/*/log/server.log
-bash: rep: command not found
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ grep -c "Token is not active" $D/*/log/server.log
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_siaha_inter_8086/log/server.log:0
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_siaud_inter_8084/log/server.log:0
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sibec_inter_8081/log/server.log:0
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicif_inter_8085/log/server.log:0
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/log/server.log:0
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sifep_inter_8087/log/server.log:0
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sirep_inter_8088/log/server.log:0
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sisem_inter_8080/log/server.log:0
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sisfg_inter_8082/log/server.log:0
[p585600@srjdeapllx156 ~]$
