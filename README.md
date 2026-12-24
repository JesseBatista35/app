
[root@sbrdeapllx104 p585600]#
[root@sbrdeapllx104 p585600]#
[root@sbrdeapllx104 p585600]# hostname; ps -ef | grep -i 'sigec-portabilidade' | grep -v grep | cut -c1-250
sbrdeapllx104.extra.caixa.gov.br
[root@sbrdeapllx104 p585600]#



[root@sbrdeapllx069 p585600]#
[root@sbrdeapllx069 p585600]# /opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.89.0:9999
[domain@10.116.89.0:9999 /]
[domain@10.116.89.0:9999 /]
[domain@10.116.89.0:9999 /]
[domain@10.116.89.0:9999 /] /host=sbrdeapllx104_credito/server-config=sigec-portabilidade-batch_node1_lx104:read-resource(include-runtime=true)
Failed to get the list of the operation properties: "WFLYCTL0030: No resource definition is registered for address [
    ("host" => "sbrdeapllx104_credito"),
    ("server-config" => "sigec-portabilidade-batch_node1_lx104")
]"
[domain@10.116.89.0:9999 /]
