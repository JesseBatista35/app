1. Desligar o auto-start, no LX104

Com o HC parado, dá para editar o arquivo direto:

bash
cd /opt/jboss/jboss-eap/hc/configuration
sed -i.bak_20261224 '/name="sigec-portabilidade-batch_node1_lx104"/s/auto-start="true"/auto-start="false"/' host-slave.xml
diff host-slave.xml.bak_20261224 host-slave.xml
ls -l host-slave.xml*

O diff deve mostrar só a linha 124, e o dono do arquivo deve continuar o mesmo. Rollback: voltar o .bak_20261224.

Não suba o HC para testar. O sigec-portabilidade2 (linha 131) também está com auto-start="true"; pergunte ao dev se ele deve ser desligado também.

2. Procurar outra instância no domain

No bash do LX069, fora do CLI:

bash
/opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.89.0:9999 --command="/host=*/server-config=*:read-attribute(name=group)" | grep -i portabilidade

Se não voltar nada, nenhum host conectado ao domain tem o SIGEC Portabilidade.
