
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ J=/opt/open/jboss/7.0.0
[p585600@srjdeapllx156 ~]$ ps -eo pid,user,lstart,args | grep '[s]icnl_inter_8083' | cut -c1-110
 47100 spjbodr2 Wed Dec 23 04:12:00 2026 /opt/open/java/jdk1.8.0_261/bin/java -D[Server:srjdeapllx156_sicnl_in
[p585600@srjdeapllx156 ~]$ ls -lL $D/*/log/server.log
-rw-r--r-- 1 spjbodr2 jboss 8259 Aug 23  2024 /opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_siaha_inter_8086/log/server.log
-rw-r--r-- 1 spjbodr2 jboss 7802 Aug 23  2024 /opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_siaud_inter_8084/log/server.log
-rw-r--r-- 1 spjbodr2 jboss 9561 Aug 23  2024 /opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sibec_inter_8081/log/server.log
-rw-r--r-- 1 spjbodr2 jboss 8629 Aug 23  2024 /opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicif_inter_8085/log/server.log
-rw-r--r-- 1 spjbodr2 jboss 8100 Aug 23  2024 /opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/log/server.log
-rw-r--r-- 1 spjbodr2 jboss 9652 Aug 27  2024 /opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sifep_inter_8087/log/server.log
-rw-r--r-- 1 spjbodr2 jboss 7247 Aug 23  2024 /opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sirep_inter_8088/log/server.log
-rw-r--r-- 1 spjbodr2 jboss 7371 Aug 23  2024 /opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sisem_inter_8080/log/server.log
-rw-r--r-- 1 spjbodr2 jboss 7726 Aug 23  2024 /opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sisfg_inter_8082/log/server.log
[p585600@srjdeapllx156 ~]$ tail -5 $LOG/server.log
2024-08-23 12:34:05,878 DEBUG [org.jboss.as.config] (MSC service thread 1-8) VM Arguments: -D[Server:srjdeapllx156_sicnl_inter_8083] -Xms6144m -Xmx6144m -DSICNL_AMBIENTE=DES -DSICNL_HOSTNAME=https://des.inter.corerj.caixa:8626 -Djava.awt.headless=true -Djava.net.preferIPv4Stack=true -Djavax.net.ssl.trustStore=/infra_app/config/sicnl/cacerts -Djavax.net.ssl.trustStorePassword=changeit -Djavax.net.ssl.trustStoreType=jks -Djboss.as.management.blocking.timeout=1800 -Djboss.bind.address=srjdeapllx156 -Djboss.bind.address.management=srjdeapllx156 -Djboss.home.dir=/opt/open/jboss/7.0.0 -Djboss.management.http.port=9990 -Djboss.management.native.port=9999 -Djboss.modules.system.pkgs=org.jboss.byteman -Dsicpu.local=https://des.central.mobilidade.caixa.gov.br/sicpu -Dsimma.local=https://des.analytics.mobilidade.caixa.gov.br/analytics -Dsisit.local=https://des.central.mobilidade.caixa.gov.br/sisit -Dwebdav.properties=/infra_app/config/sicnl/sicnl_webdav.properties -Djboss.server.log.dir=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/log -Djboss.server.temp.dir=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/tmp -Djboss.server.data.dir=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/data -Dorg.jboss.boot.log.file=/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/log/server.log -Dlogging.configuration=file:/opt/open/jboss/7.0.0/domain/configuration/default-server-logging.properties
2024-08-23 12:34:06,144 INFO  [org.xnio] (MSC service thread 1-4) XNIO version 3.3.6.Final-redhat-1
2024-08-23 12:34:06,189 INFO  [org.xnio.nio] (MSC service thread 1-4) XNIO NIO Implementation Version 3.3.6.Final-redhat-1
2024-08-23 12:34:06,257 INFO  [org.jboss.remoting] (MSC service thread 1-4) JBoss Remoting version 4.0.18.Final-redhat-1
2024-08-23 12:34:11,514 INFO  [org.jboss.as.controller.management-deprecated] (ServerService Thread Pool -- 25) WFLYCTL0028: Attribute 'default-stack' in the resource at address '/subsystem=jgroups' is deprecated, and may be removed in future version. See the attribute description in the output of the read-resource-description operation to learn more about the deprecation.
[p585600@srjdeapllx156 ~]$ grep -nE '<file (relative-to|path)|<path name|logging-profile name' $J/domain/configuration/{domain,host}.xml
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:94:                    <file path="/infra_app/logs/SISTEMA/server-${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:121:                    <logging-profile name="SISTEMA-logger">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:127:                            <file path="/infra_app/logs/SISTEMA/${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:411:                    <file path="/infra_app/logs/sisem/server-${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:438:                    <logging-profile name="sisem-logger">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:444:                            <file path="/infra_app/logs/sisem/${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:846:                    <file path="/infra_app/logs/sibec/server-${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:873:                    <logging-profile name="sibec-logger">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:879:                            <file path="/infra_app/logs/sibec/${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:1363:                    <file path="/infra_app/logs/sisfg/server-${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:1390:                    <logging-profile name="sisfg-logger">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:1396:                            <file path="/infra_app/logs/sisfg/${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:1923:                    <file path="/infra_app/logs/sicnl/server-${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:1950:                    <logging-profile name="sicnl-logger">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:1956:                            <file path="/infra_app/logs/sicnl/${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:2312:                    <file path="/infra_app/logs/siaud/server-${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:2339:                    <logging-profile name="siaud-logger">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:2345:                            <file path="/infra_app/logs/siaud/${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:2699:                    <file path="/infra_app/logs/sicif/server-${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:2726:                    <logging-profile name="sicif-logger">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:2732:                            <file path="/infra_app/logs/sicif/${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:3187:                    <file path="/infra_app/logs/siaha/server-${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:3214:                    <logging-profile name="siaha-logger">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:3220:                            <file path="/infra_app/logs/siaha/${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:3665:                    <file path="/infra_app/logs/sifep/server-${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:3692:                    <logging-profile name="sifep-logger">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:3698:                            <file path="/infra_app/logs/sifep/${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:4043:                    <file path="/infra_app/logs/sirep/server-${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:4070:                    <logging-profile name="sirep-logger">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:4076:                            <file path="/infra_app/logs/sirep/${jboss.server.name}.log"/>
[p585600@srjdeapllx156 ~]$ df -h | grep -i log
[p585600@srjdeapllx156 ~]$ find -L /opt/open /var/log /log /logs -iname '*sicnl*' -newermt 2026-12-20 2>/dev/null | head -30
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/tmp/vfs/deployment/deploymentd41fe1915153542d/sicnl-ejb.jar-9148c575180e1803
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/tmp/vfs/deployment/deploymentd41fe1915153542d/sicnl-ejb.jar-9148c575180e1803/sicnl-ejb.jar
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/tmp/vfs/deployment/deploymentd41fe1915153542d/sicnl-web.war-8cf9aed3ac8e73fd
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/tmp/vfs/deployment/deploymentd41fe1915153542d/sicnl-web.war-8cf9aed3ac8e73fd/WEB-INF/classes/br/gov/caixa/sicnl
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/tmp/vfs/deployment/deploymentd41fe1915153542d/sicnl-web.war-8cf9aed3ac8e73fd/assets/css/sicnl-custom.css
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/tmp/vfs/deployment/deploymentd41fe1915153542d/sicnl-web.war-8cf9aed3ac8e73fd/assets/js/sicnl-custom.js
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/tmp/vfs/deployment/deploymentd41fe1915153542d/sicnl-web.war-8cf9aed3ac8e73fd/META-INF/maven/br.gov.caixa/sicnl-web
/opt/open/jboss/7.0.0/domain/servers/srjdeapllx156_sicnl_inter_8083/tmp/sicnl-ear.ear.sicnl-web.war
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ grep -n 'sicnl' $J/domain/configuration/{domain,host}.xml
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:1911:        <profile name="sicnl">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:1923:                    <file path="/infra_app/logs/sicnl/server-${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:1950:                    <logging-profile name="sicnl-logger">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:1951:                        <periodic-rotating-file-handler name="sicnl" autoflush="true">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:1956:                            <file path="/infra_app/logs/sicnl/${jboss.server.name}.log"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:1962:                                <handler name="sicnl"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:2102:                <mail-session name="java:/mail/sicnl" from="sicnl.aplicacao@caixa.gov.br" jndi-name="java:/mail/sicnl"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:2291:                <secure-deployment name="sicnl-web.war">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:4488:        <socket-binding-group name="sicnl" default-interface="public">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:4632:        <deployment name="sicnl-ear.ear" runtime-name="sicnl-ear.ear">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:4711:        <server-group name="sicnl" profile="sicnl">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:4712:            <jvm name="sicnl">
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:4715:            <socket-binding-group ref="sicnl"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:4718:                <deployment name="sicnl-ear.ear" runtime-name="sicnl-ear.ear"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:4722:                <property name="webdav.properties" value="/infra_app/config/sicnl/sicnl_webdav.properties" boot-time="true"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:4723:                <property name="javax.net.ssl.trustStore" value="/infra_app/config/sicnl/cacerts" boot-time="true"/>
/opt/open/jboss/7.0.0/domain/configuration/domain.xml:4728:                <property name="sicnl.properties" value="/infra_app/config/sicnl/sicnl.properties"/>
/opt/open/jboss/7.0.0/domain/configuration/host.xml:92:        <server name="srjdeapllx156_sicnl_inter_8083" group="sicnl" auto-start="true">
/opt/open/jboss/7.0.0/domain/configuration/host.xml:98:            <socket-bindings socket-binding-group="sicnl" port-offset="3"/>
[p585600@srjdeapllx156 ~]$ ls $J/bin/jboss-cli.sh
/opt/open/jboss/7.0.0/bin/jboss-cli.sh
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ date -u; curl -skI https://<auth-server-url do SICNL> | grep -i '^date'
-bash: syntax error near unexpected token `|'
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ grep -n 'auth-server-url' $J/domain/configuration/domain.xml
1345:                    <auth-server-url>https://logindes.caixa.gov.br/auth</auth-server-url>
1905:                    <auth-server-url>https://login.des.caixa.gov.br/auth</auth-server-url>
2295:                    <auth-server-url>https://logindes.caixa.gov.br/auth</auth-server-url>
2673:                    <auth-server-url>https://logindes.caixa.gov.br/auth</auth-server-url>
2681:                    <auth-server-url>https://login.des.caixa/auth</auth-server-url>
3169:                    <auth-server-url>https://logindes.caixa.gov.br/auth</auth-server-url>
[p585600@srjdeapllx156 ~]$
