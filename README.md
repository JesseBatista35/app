@10.116.89.0:9999 /]
[domain@10.116.89.0:9999 /] exit
[root@sbrdeapllx069 p585600]# /opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.89.0:9999 --command="/host=*/server-config=*:read-attribute(name=group)" | grep -i portabilidade
[root@sbrdeapllx069 p585600]#




[root@sbrdeapllx104 p585600]#
[root@sbrdeapllx104 p585600]#
[root@sbrdeapllx104 p585600]#
[root@sbrdeapllx104 p585600]# cd /opt/jboss/jboss-eap/hc/configuration
[root@sbrdeapllx104 configuration]# sed -i.bak_20261224 '/name="sigec-portabilidade-batch_node1_lx104"/s/auto-start="true"/auto-start="false"/' host-slave.xml
[root@sbrdeapllx104 configuration]# diff host-slave.xml.bak_20261224 host-slave.xml
124c124
<        <server name="sigec-portabilidade-batch_node1_lx104" group="sigec-portabilidade-batch" auto-start="true">
---
>        <server name="sigec-portabilidade-batch_node1_lx104" group="sigec-portabilidade-batch" auto-start="false">
[root@sbrdeapllx104 configuration]# ls -l host-slave.xml*
-rw-rw-r-- 1 jboss jboss 12104 Dez 24 16:17 host-slave.xml
-rw-r--r-- 1 root  root  10527 Mar 18  2026 host-slave.xml.18032026
-rw-rw-r-- 1 jboss jboss 12103 Mar 18  2026 host-slave.xml.19052026
-rw-rw-r-- 1 jboss jboss 12103 Mai 19  2026 host-slave.xml.bak_20261224
[root@sbrdeapllx104 configuration]#
[root@sbrdeapllx104 configuration]#
[root@sbrdeapllx104 configuration]#
[root@sbrdeapllx104 configuration]#
[root@sbrdeapllx104 configuration]#

