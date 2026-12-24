1. Tente subir uma instância pelo DC, sem SSH na 067

A VM está conectada ao domain, então o DC consegue mandar o start. Ela já tem auto-start=true, ou seja, deveria estar no ar. Se a falha foi só do restart em massa de 23/12, isso pode resolver.

No DC (ssh 10.116.89.177, depois sudo su):


cd /opt/jboss/jboss-eap/bin
C="./jboss-cli.sh --connect --controller=10.116.88.20:9999"
S="/host=azure_teste_dr_sbrdeapllx067/server-config=sifec-intranet3_node1_lx067"

$C --command="$S:start" </dev/null
for i in $(seq 1 10); do sleep 30; date; $C --command="$S:read-attribute(name=status)" </dev/null | grep result; done
