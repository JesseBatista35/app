
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$ hostname -i
10.116.88.20
[jboss@sbrdeapllx0001 configuration]$ netstat -ltnp 2>/dev/null | grep java | grep -E '999[0-9]'
tcp        0      0 10.116.88.20:9999           0.0.0.0:*                   LISTEN      6473/java
[jboss@sbrdeapllx0001 configuration]$ ps -ef | grep '[H]ost Controller' | grep -o 'host-config=[^ ]*\|jboss.bind.address.management=[^ ]*\|management.native.port=[^ ]*'
host-config=host-master.xml
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$ /opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.88.20:9999
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
