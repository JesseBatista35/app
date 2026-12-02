Para conferir, conecte de novo e veja o estado dos dois servidores:

bash
/opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.88.20:9999
/host=credito_sbrdeapllx0009/server-config=sifec-intranet_node1_lx0009:read-attribute(name=status)
/host=azure_teste_dr_sbrdeapllx067/server-config=sifec-intranet2_node1_lx0067:read-attribute(name=status)
/host=credito_sbrdeapllx0009/server=sifec-intranet_node1_lx0009:read-attribute(name=server-state)
/host=azure_teste_dr_sbrdeapllx067/server=sifec-intranet2_node1_lx0067:read-attribute(name=server-state)
