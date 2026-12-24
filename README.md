
[root@sbrdeapllx104 p585600]# hostname; ps -ef | grep -i 'sigec-portabilidade' | grep -v grep | cut -c1-250
sbrdeapllx104.extra.caixa.gov.br
[root@sbrdeapllx104 p585600]# ps -ef | grep '[j]ava' | cut -c1-250
[root@sbrdeapllx104 p585600]# systemctl status jboss-eap7_hc --no-pager
● jboss-eap7_hc.service - JBoss EAP Systemctl - HC
   Loaded: loaded (/etc/systemd/system/jboss-eap7_hc.service; enabled; vendor preset: disabled)
   Active: failed (Result: exit-code) since Dom 2026-12-13 19:26:47 -03; 1 weeks 3 days ago
 Main PID: 102426 (code=exited, status=1/FAILURE)

Dez 23 20:37:43 sbrdeapllx104.extra.caixa.gov.br systemd[1]: [/etc/systemd/system/jboss-eap7_hc.service:12] Unknown lvalue 'ExecRestart' in section 'Service'
Dez 23 22:37:42 sbrdeapllx104.extra.caixa.gov.br systemd[1]: [/etc/systemd/system/jboss-eap7_hc.service:12] Unknown lvalue 'ExecRestart' in section 'Service'
Dez 24 00:37:38 sbrdeapllx104.extra.caixa.gov.br systemd[1]: [/etc/systemd/system/jboss-eap7_hc.service:12] Unknown lvalue 'ExecRestart' in section 'Service'
Dez 24 02:37:42 sbrdeapllx104.extra.caixa.gov.br systemd[1]: [/etc/systemd/system/jboss-eap7_hc.service:12] Unknown lvalue 'ExecRestart' in section 'Service'
Dez 24 04:37:41 sbrdeapllx104.extra.caixa.gov.br systemd[1]: [/etc/systemd/system/jboss-eap7_hc.service:12] Unknown lvalue 'ExecRestart' in section 'Service'
Dez 24 06:37:39 sbrdeapllx104.extra.caixa.gov.br systemd[1]: [/etc/systemd/system/jboss-eap7_hc.service:12] Unknown lvalue 'ExecRestart' in section 'Service'
Dez 24 08:37:40 sbrdeapllx104.extra.caixa.gov.br systemd[1]: [/etc/systemd/system/jboss-eap7_hc.service:12] Unknown lvalue 'ExecRestart' in section 'Service'
Dez 24 10:37:40 sbrdeapllx104.extra.caixa.gov.br systemd[1]: [/etc/systemd/system/jboss-eap7_hc.service:12] Unknown lvalue 'ExecRestart' in section 'Service'
Dez 24 12:37:41 sbrdeapllx104.extra.caixa.gov.br systemd[1]: [/etc/systemd/system/jboss-eap7_hc.service:12] Unknown lvalue 'ExecRestart' in section 'Service'
Dez 24 14:37:38 sbrdeapllx104.extra.caixa.gov.br systemd[1]: [/etc/systemd/system/jboss-eap7_hc.service:12] Unknown lvalue 'ExecRestart' in section 'Service'
[root@sbrdeapllx104 p585600]# find /opt/jboss -name 'host*.xml' -not -path '*history*' 2>/dev/null | xargs grep -n -i 'portabilidade'
/opt/jboss/jboss-eap/hc/configuration/host-slave-backup-090823.xml:93:        <server name="sigec-portabilidade3_node1_lx104" group="sigec-portabilidade3" auto-start="false">
/opt/jboss/jboss-eap/hc/configuration/host-slave-backup-090823.xml:102:        <server name="sigec-portabilidade2_node1_lx104" group="sigec-portabilidade2" auto-start="false">
/opt/jboss/jboss-eap/hc/configuration/host-slave.xml:88:        <jvm name="SIGEC-PORTABILIDADE2-BATCH-JVM">
/opt/jboss/jboss-eap/hc/configuration/host-slave.xml:103:        <jvm name="SIGEC-PORTABILIDADE2-JVM">
/opt/jboss/jboss-eap/hc/configuration/host-slave.xml:121:        <server name="sigec-portabilidade3_node1_lx104" group="sigec-portabilidade3" auto-start="false">
/opt/jboss/jboss-eap/hc/configuration/host-slave.xml:124:        <server name="sigec-portabilidade-batch_node1_lx104" group="sigec-portabilidade-batch" auto-start="true">
/opt/jboss/jboss-eap/hc/configuration/host-slave.xml:126:            <jvm name="SIGEC-PORTABILIDADE2-BATCH-JVM" debug-enabled="false"/>
/opt/jboss/jboss-eap/hc/configuration/host-slave.xml:131:        <server name="sigec-portabilidade2_node1_lx104" group="sigec-portabilidade2" auto-start="true">
/opt/jboss/jboss-eap/hc/configuration/host-slave.xml:132:            <jvm name="SIGEC-PORTABILIDADE2-JVM" debug-enabled="false">
[root@sbrdeapllx104 p585600]# find / -xdev -path '*sigec-portabilidade*' -name 'server.log' -exec ls -l --time-style=full-iso {} \; 2>/dev/null
[root@sbrdeapllx104 p585600]#



[domain@10.116.89.0:9999 /]
[domain@10.116.89.0:9999 /]
[domain@10.116.89.0:9999 /]
[domain@10.116.89.0:9999 /]
[domain@10.116.89.0:9999 /] :read-children-names(child-type=host)
{
    "outcome" => "success",
    "result" => [
        "DC_LX069",
        "sbrdeapllx099_habitacao",
        "sbrdeapllx103_financeiro",
        "sbrdeapllx105_corporativo",
        "sbrdeapllx110_servico",
        "sbrdeapllx111_orcamento",
        "sbrdeapllx112",
        "sbrdeapllx114_risco"
    ]
}
[domain@10.116.89.0:9999 /] /host=sbrdeapllx104_credito:read-children-names(child-type=server-config)
Failed to get the list of the operation properties: "WFLYCTL0030: No resource definition is registered for address [("host" => "sbrdeapllx104_credito")]"
[domain@10.116.89.0:9999 /]
[domain@10.116.89.0:9999 /]
[domain@10.116.89.0:9999 /]

