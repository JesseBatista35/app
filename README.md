
14:29:35 sifec-intranet3_node1_lx067 STARTING
14:30:06 sifec-intranet3_node1_lx067 STARTING
^C
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# V="/host=azure_teste_dr_sbrdeapllx067/server=sifec-intranet3_node1_lx067"
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# $C --command="$V:read-attribute(name=server-state)" </dev/null
Failed to get the list of the operation properties: "JBAS013493: O boot do sistema está em andamento; a execução das operações de gerenciamento remoto não está disponível no momento"
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# $C --command="$V/deployment=*:read-attribute(name=status)" </dev/null > /tmp/dep3.txt
[root@sbrdeapllx0001 bin]# awk -F'"' '/"deployment" =>/{d=$4} $2=="result" && $4!=""{print d" | "$4}' /tmp/dep3.txt
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# $C --command="$V/core-service=platform-mbean/type=operating-system:read-attribute(name=system-load-average)" </dev/null
Failed to get the list of the operation properties: "JBAS013493: O boot do sistema está em andamento; a execução das operações de gerenciamento remoto não está disponível no momento"
[root@sbrdeapllx0001 bin]# $C --command="$V/core-service=platform-mbean/type=memory:read-attribute(name=heap-memory-usage)" </dev/null
Failed to get the list of the operation properties: "JBAS013493: O boot do sistema está em andamento; a execução das operações de gerenciamento remoto não está disponível no momento"
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# $C --command="$V/core-service=platform-mbean/type=threading:dump-all-threads(locked-monitors=false,locked-synchronizers=false)" </dev/null > /tmp/threads3.txt
[root@sbrdeapllx0001 bin]# ls -la /tmp/dep3.txt /tmp/threads3.txt
-rw-r--r-- 1 root root 191 Dec 24 14:30 /tmp/dep3.txt
-rw-r--r-- 1 root root 191 Dec 24 14:30 /tmp/threads3.txt
[root@sbrdeapllx0001 bin]# grep -nE '"thread-name" => "(MSC service|ServerService|Controller Boot)' /tmp/threads3.txt | head -40
[root@sbrdeapllx0001 bin]#
