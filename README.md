
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# O="/host=azure_teste_dr_sbrdeapllx067/core-service=platform-mbean/type=operating-system"
[root@sbrdeapllx0001 bin]# $C --command="$O:read-attribute(name=available-processors)" </dev/null | grep result
    "result" => 4
[root@sbrdeapllx0001 bin]# $C --command="$O:read-attribute(name=system-load-average)" </dev/null | grep result
    "result" => 0.11
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# $C --command="${H}sifec-intranet2_node1_lx0067:start" </dev/null
{
    "outcome" => "success",
    "result" => "STARTING"
}
[root@sbrdeapllx0001 bin]# for i in $(seq 1 16); do
>   sleep 30
>   echo "$(date +%T) sifec2=$(st sifec-intranet2_node1_lx0067) sifec3=$(st sifec-intranet3_node1_lx067) load=$($C --command="$O:read-attribute(name=system-load-average)" </dev/null | awk '/result/{print $3}')"
> done
14:32:14 sifec2=STARTING sifec3=FAILED load=3.81
14:32:46 sifec2=STARTING sifec3=FAILED load=2.62
14:33:18 sifec2=STARTING sifec3=FAILED load=1.59
14:33:50 sifec2=STARTING sifec3=FAILED load=0.89
14:34:22 sifec2=STARTING sifec3=FAILED load=1.34
14:34:54 sifec2=STARTED sifec3=FAILED load=1.24
14:35:26 sifec2=STARTED sifec3=FAILED load=0.75
14:35:58 sifec2=STARTED sifec3=FAILED load=0.46
14:36:30 sifec2=STARTED sifec3=FAILED load=0.26
14:37:02 sifec2=STARTED sifec3=FAILED load=0.15
14:37:34 sifec2=STARTED sifec3=FAILED load=0.09
14:38:06 sifec2=STARTED sifec3=FAILED load=0.05
14:38:38 sifec2=STARTED sifec3=FAILED load=0.03
14:39:10 sifec2=STARTED sifec3=FAILED load=0.02
14:39:42 sifec2=STARTED sifec3=FAILED load=0.01




que merda vamos resolver log isso de vez
