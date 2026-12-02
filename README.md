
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
[domain@10.116.88.20:9999 /]
