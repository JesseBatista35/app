$C --command="/host=azure_teste_dr_sbrdeapllx067/core-service=platform-mbean/type=runtime:read-attribute(name=spec-version)" </dev/null | grep result
$C --command="/host=azure_teste_dr_sbrdeapllx067/core-service=platform-mbean/type=runtime:read-attribute(name=system-properties)" </dev/null | grep '"java.version"'

cp -p /opt/jboss/jboss-eap/dc/configuration/domain.xml /root/domain.xml.bkp_sifec3
J=$($C --command="ls /server-group=sifec-intranet3/jvm" </dev/null | tr -d ' \r\n'); echo "JVM: $J"
G="/server-group=sifec-intranet3/jvm=$J"
$C --command="$G:write-attribute(name=max-permgen-size,value=1024m)" </dev/null
$C --command="$G:read-resource" </dev/null | grep -E "heap|permgen"

sobe sifec-intranet3_node1_lx067
grep -c . /dev/null; for n in sifec-intranet2_node1_lx0067 sifec-intranet3_node1_lx067 sifec-intranet4_lx067 sifec-intranet5_lx0067; do echo "$n: $(st $n)"; done
