V="/host=azure_teste_dr_sbrdeapllx067/server=sifec-intranet3_node1_lx067"

$C --command="$V:read-attribute(name=server-state)" </dev/null

$C --command="$V/deployment=*:read-attribute(name=status)" </dev/null > /tmp/dep3.txt
awk -F'"' '/"deployment" =>/{d=$4} $2=="result" && $4!=""{print d" | "$4}' /tmp/dep3.txt

$C --command="$V/core-service=platform-mbean/type=operating-system:read-attribute(name=system-load-average)" </dev/null
$C --command="$V/core-service=platform-mbean/type=memory:read-attribute(name=heap-memory-usage)" </dev/null

$C --command="$V/core-service=platform-mbean/type=threading:dump-all-threads(locked-monitors=false,locked-synchronizers=false)" </dev/null > /tmp/threads3.txt
ls -la /tmp/dep3.txt /tmp/threads3.txt
grep -nE '"thread-name" => "(MSC service|ServerService|Controller Boot)' /tmp/threads3.txt | head -40
