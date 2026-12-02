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
[domain@10.116.88.20:9999 /] /server-group=sifec-intranet/system-property=SICCR_PJ_TESTE_MOCK_RETORNO_SICLI:write-attribute(name=value,value=false)
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"sifec-intranet" => {"host" => {"credito_sbrdeapllx0009" => {"sifec-intranet_node1_lx0009" => {"response" => {
        "outcome" => "success",
        "result" => undefined
    }}}}}}
}
[domain@10.116.88.20:9999 /] /server-group=sifec-intranet/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:write-attribute(name=value,value=false)
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"sifec-intranet" => {"host" => {"credito_sbrdeapllx0009" => {"sifec-intranet_node1_lx0009" => {"response" => {
        "outcome" => "success",
        "result" => undefined
    }}}}}}
}
[domain@10.116.88.20:9999 /] /server-group=sifec-intranet2/system-property=SICCR_PJ_TESTE_MOCK_RETORNO_SICLI:write-attribute(name=value,value=false)
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"sifec-intranet2" => {"host" => {"azure_teste_dr_sbrdeapllx067" => {"sifec-intranet2_node1_lx0067" => {"response" => {
        "outcome" => "success",
        "result" => undefined
    }}}}}}
}
[domain@10.116.88.20:9999 /] /server-group=sifec-intranet2/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:write-attribute(name=value,value=false)
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => {"sifec-intranet2" => {"host" => {"azure_teste_dr_sbrdeapllx067" => {"sifec-intranet2_node1_lx0067" => {"response" => {
        "outcome" => "success",
        "result" => undefined
    }}}}}}
}
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /] /server-group=sifec-intranet/system-property=SICCR_PJ_TESTE_MOCK_RETORNO_SICLI:read-attribute(name=value)
{
    "outcome" => "success",
    "result" => "false"
}
[domain@10.116.88.20:9999 /] /server-group=sifec-intranet/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:read-attribute(name=value)
{
    "outcome" => "success",
    "result" => "false"
}
[domain@10.116.88.20:9999 /] /server-group=sifec-intranet2/system-property=SICCR_PJ_TESTE_MOCK_RETORNO_SICLI:read-attribute(name=value)
{
    "outcome" => "success",
    "result" => "false"
}
[domain@10.116.88.20:9999 /] /server-group=sifec-intranet2/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:read-attribute(name=value)
{
    "outcome" => "success",
    "result" => "false"
}
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /] /server-group=sifec-intranet:restart-servers
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => undefined
}
[domain@10.116.88.20:9999 /] /server-group=sifec-intranet2:restart-servers
Communication error: java.util.concurrent.CancellationException: Operation was cancelled: Operation was cancelled

[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$ ^C
[jboss@sbrdeapllx0001 configuration]$ diff domain.xml backup/domain.xml.WO0000082530092.02122026
58029,58030c58029,58030
<                 <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="false" boot-time="true"/>
<                 <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="false" boot-time="true"/>
---
>                 <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="true" boot-time="true"/>
>                 <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="true" boot-time="true"/>
58336,58337c58336,58337
<                 <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="false" boot-time="true"/>
<                 <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="false" boot-time="true"/>
---
>                 <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="true" boot-time="true"/>
>                 <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="true" boot-time="true"/>
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$



acho que deu merda ali
