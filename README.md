
[root@caddeapllx2865 deployments]#
[root@caddeapllx2865 deployments]# hostname; hostname -I      # caddeapllx2865 / 10.116.202.55
cd /opt/jboss-eap/standalone/deployments && ls -la

# o EAR tem mesmo o sirotcon dentro?
for e in *.ear; do echo "== $e"; unzip -l "$e" | grep -i sirotcon; done

# alguém depende do jar avulso?
grep -n -i sirotcon ../configuration/standalone*.xml
for e in *.ear *.war; do [ -f "$e" ] && unzip -p "$e" '*jboss-deployment-structure.xml' 2>/dev/null | grep -i sirotcon; done

# quem são as duas origens do conflito?
grep -n -A3 WFLYEE0047 ../log/server.log | tail -20
systemctl list-units --type=service | grep -i -E 'jboss|eap'
caddeapllx2865.agil.nprd.caixa.gov.br
10.116.202.55
total 67080
drwxrwxr-x 2 jboss jboss      193 dez 22 15:02 .
drwxrwxr-x 8 jboss jboss       91 set 30  2024 ..
-rw-r--r-- 1 jboss jboss  7497817 nov  6 15:29 ojdbc8.jar
-rw-r--r-- 1 jboss jboss       10 nov  6 15:29 ojdbc8.jar.deployed
-rwxrwxr-x 1 jboss jboss     8888 jun 23  2021 README.txt
-rwxrw-rw- 1 jboss jboss 60278989 dez 21 16:30 sigsj_internet-ear.ear
-rw-r--r-- 1 jboss jboss     3898 dez 22 15:02 sigsj_internet-ear.ear.failed
-rw-r--r-- 1 jboss jboss   884041 nov  6 15:28 sirotcon-ejb.jar
-rw-r--r-- 1 jboss jboss       16 nov  6 15:28 sirotcon-ejb.jar.deployed
== sigsj_internet-ear.ear
   449038  12-21-2026 14:32   br.gov.caixa.farm-sirotcon-ejb-2.3.0.2-farm.jar
   111209  12-21-2026 14:32   lib/br.gov.caixa.farm-sirotcon-ejb-lib-2.3.0.2-farm.jar
    SIROT/CEF: o EAR traz em lib/ as versoes EAP 7 (ceflog-1.0.0.0-farm, ceflib e sirotcon-ejb-lib).
    <sub-deployment name="br.gov.caixa.farm-sirotcon-ejb-2.3.0.2-farm.jar">
● httpd-eap.service                  loaded failed failed  The Apache HTTP Server
  jboss-eap-standalone.service       loaded active running JBoss EAP Systemctl - STANDALONE
[root@caddeapllx2865 deployments]#

