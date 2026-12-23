
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ ps -ef | grep '[j]boss' | grep -oE 'Process Controller|Host Controller|Server:[^] ]+|-Djboss\.(server|domain)\.(log|base)\.dir=[^ ]+|-Dorg\.jboss\.boot\.log\.file=[^ ]+' | sort -u
-Djboss.server.log.dir=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_siaha_inter_8086/log
-Djboss.server.log.dir=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_siaud_inter_8084/log
-Djboss.server.log.dir=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sibec_inter_8081/log
-Djboss.server.log.dir=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicif_inter_8085/log
-Djboss.server.log.dir=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/log
-Djboss.server.log.dir=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sifep_inter_8087/log
-Djboss.server.log.dir=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sirep_inter_8088/log
-Djboss.server.log.dir=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sisem_inter_8080/log
-Djboss.server.log.dir=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sisfg_inter_8082/log
-Dorg.jboss.boot.log.file=/opt/open/jboss/7.0.0/domain/log/host-controller.log
-Dorg.jboss.boot.log.file=/opt/open/jboss/7.0.0/domain/log/process-controller.log
Host Controller
Process Controller
Server:[^
Server:srjdeapllx156_siaha_inter_8086
Server:srjdeapllx156_siaud_inter_8084
Server:srjdeapllx156_sibec_inter_8081
Server:srjdeapllx156_sicif_inter_8085
Server:srjdeapllx156_sicnl_inter_8083
Server:srjdeapllx156_sifep_inter_8087
Server:srjdeapllx156_sirep_inter_8088
Server:srjdeapllx156_sisem_inter_8080
Server:srjdeapllx156_sisfg_inter_8082
[p585600@srjdeapllx156 ~]$ sudo find / -xdev -name "server.log*" -path "*sicnl*" 2>/dev/null
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ sudo find / -xdev -name jboss-cli.sh 2>/dev/null
[p585600@srjdeapllx156 ~]$ sudo <caminho>/jboss-cli.sh --connect --controller=10.116.95.1:9990 \
>   --commands="ls /host,/host=*/server-config=*:read-attribute(name=group)"
-bash: caminho: No such file or directory
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
