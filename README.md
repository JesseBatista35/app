


[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$ ssh 10.116.94.187
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the RSA key sent by the remote host is
SHA256:26QsMQaxqUNirGgYE8xvLyDNJY4Vsku3VjW/Fq1MtBw.
Please contact your system administrator.
Add correct host key in /caixa/usr/p585600/.ssh/known_hosts to get rid of this message.
Offending RSA key in /caixa/usr/p585600/.ssh/known_hosts:213
Host key for 10.116.94.187 has changed and you have requested strict checking.
Host key verification failed.
[p585600@cadsvitrlx100 ~]$ ssh 10.116.94.187
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the RSA key sent by the remote host is
SHA256:26QsMQaxqUNirGgYE8xvLyDNJY4Vsku3VjW/Fq1MtBw.
Please contact your system administrator.
Add correct host key in /caixa/usr/p585600/.ssh/known_hosts to get rid of this message.
Offending RSA key in /caixa/usr/p585600/.ssh/known_hosts:213
Host key for 10.116.94.187 has changed and you have requested strict checking.
Host key verification failed.
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$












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
[jboss@sbrdeapllx0001 configuration]$ /opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.88.20:9999
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /] /opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.88.20:9999
Node path format is wrong around 'opt' (index=1).
[domain@10.116.88.20:9999 /] /host=credito_sbrdeapllx0009/server-config=sifec-intranet_node1_lx0009:read-attribute(name=status)
{
    "outcome" => "success",
    "result" => "STARTED"
}
[domain@10.116.88.20:9999 /] /host=azure_teste_dr_sbrdeapllx067/server-config=sifec-intranet2_node1_lx0067:read-attribute(name=status)
{
    "outcome" => "success",
    "result" => "STOPPING"
}
[domain@10.116.88.20:9999 /] /host=credito_sbrdeapllx0009/server=sifec-intranet_node1_lx0009:read-attribute(name=server-state)
{
    "outcome" => "success",
    "result" => "running"
}
[domain@10.116.88.20:9999 /] /host=azure_teste_dr_sbrdeapllx067/server=sifec-intranet2_node1_lx0067:read-attribute(name=server-state)
{
    "outcome" => "success",
    "result" => "stopping"
}
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /] /host=azure_teste_dr_sbrdeapllx067/server-config=sifec-intranet2_node1_lx0067:read-attribute(name=status)
{
    "outcome" => "success",
    "result" => "STOPPING"
}
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /] /host=azure_teste_dr_sbrdeapllx067/server-config=sifec-intranet2_node1_lx0067:start(blocking=false)
{
    "outcome" => "failed",
    "result" => undefined,
    "failure-description" => "JBAS014749: Falha no manuseador da operação: java.lang.IllegalStateException",
    "rolled-back" => true
}
[domain@10.116.88.20:9999 /]




