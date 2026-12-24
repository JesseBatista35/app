t@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# $C --command="/host=azure_teste_dr_sbrdeapllx067/core-service=platform-mbean/type=runtime:read-attribute(name=spec-version)" </dev/null | grep result
    "result" => "1.8"
[root@sbrdeapllx0001 bin]# $C --command="/host=azure_teste_dr_sbrdeapllx067/core-service=platform-mbean/type=runtime:read-attribute(name=system-properties)" </dev/null | grep '"java.version"'
        "java.version" => "1.8.0_451",
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# cp -p /opt/jboss/jboss-eap/dc/configuration/domain.xml /root/domain.xml.bkp_sifec3
[root@sbrdeapllx0001 bin]# J=$($C --command="ls /server-group=sifec-intranet3/jvm" </dev/null | tr -d ' \r\n'); echo "JVM: $J"
JVM: SIFEC-JVM
[root@sbrdeapllx0001 bin]# G="/server-group=sifec-intranet3/jvm=$J"
[root@sbrdeapllx0001 bin]# $C --command="$G:write-attribute(name=max-permgen-size,value=1024m)" </dev/null
{
    "outcome" => "success",
    "result" => undefined,
    "server-groups" => undefined
}
[root@sbrdeapllx0001 bin]# $C --command="$G:read-resource" </dev/null | grep -E "heap|permgen"
        "heap-size" => "2048m",
        "max-heap-size" => "2048m",
        "max-permgen-size" => "1024m",
        "permgen-size" => "512m",
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# sobe sifec-intranet3_node1_lx067
{
    "outcome" => "success",
    "result" => "STARTING"
}
14:48:15 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:48:46 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:49:17 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:49:49 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:50:20 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:50:51 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:51:23 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:51:54 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:52:25 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:52:57 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:53:28 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:53:59 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:54:31 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:55:02 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:55:33 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:56:05 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:56:36 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:57:07 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:57:39 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
14:58:10 sifec-intranet3_node1_lx067=STARTING | sifec2=STARTED
sifec-intranet3_node1_lx067 passou de 10 min em STARTING
[root@sbrdeapllx0001 bin]# grep -c . /dev/null; for n in sifec-intranet2_node1_lx0067 sifec-intranet3_node1_lx067 sifec-intranet4_lx067 sifec-intranet5_lx0067; do echo "$n: $(st $n)"; done
0
sifec-intranet2_node1_lx0067: STARTED
sifec-intranet3_node1_lx067: STARTING
sifec-intranet4_lx067: STARTED
sifec-intranet5_lx0067: STARTED
[root@sbrdeapllx0001 bin]#
