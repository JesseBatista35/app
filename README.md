
-sh-4.1$ sudo su
[sudo] password for p585600:
[root@sbrdeapllx0001 p585600]#
[root@sbrdeapllx0001 p585600]#
[root@sbrdeapllx0001 p585600]#
[root@sbrdeapllx0001 p585600]# cd /opt/jboss/jboss-eap/bin
[root@sbrdeapllx0001 bin]# C="./jboss-cli.sh --connect --controller=10.116.88.20:9999"
[root@sbrdeapllx0001 bin]# S="/host=azure_teste_dr_sbrdeapllx067/server-config=sifec-intranet3_node1_lx067"
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# $C --command="$S:start" </dev/null
{
    "outcome" => "success",
    "result" => "STARTING"
}
[root@sbrdeapllx0001 bin]# for i in $(seq 1 10); do sleep 30; date; $C --command="$S:read-attribute(name=status)" </dev/null | grep result; done
Thu Dec 24 14:09:40 -03 2026
    "result" => "STARTING"
Thu Dec 24 14:10:11 -03 2026
    "result" => "STARTING"
Thu Dec 24 14:10:41 -03 2026
    "result" => "STARTING"
Thu Dec 24 14:11:12 -03 2026
    "result" => "STARTING"
Thu Dec 24 14:11:43 -03 2026
    "result" => "STARTING"
Thu Dec 24 14:12:13 -03 2026
    "result" => "STARTING"
Thu Dec 24 14:12:44 -03 2026
    "result" => "STARTING"
Thu Dec 24 14:13:15 -03 2026
    "result" => "STARTING"
Thu Dec 24 14:13:46 -03 2026
    "result" => "STARTING"
Thu Dec 24 14:14:16 -03 2026
    "result" => "STARTING"
[root@sbrdeapllx0001 bin]#


testei na url so o sifec3 que voltou
