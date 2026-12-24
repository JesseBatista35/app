O="/host=azure_teste_dr_sbrdeapllx067/core-service=platform-mbean/type=operating-system"
$C --command="$O:read-attribute(name=available-processors)" </dev/null | grep result
$C --command="$O:read-attribute(name=system-load-average)" </dev/null | grep result


$C --command="${H}sifec-intranet2_node1_lx0067:start" </dev/null

for i in $(seq 1 16); do
  sleep 30
  echo "$(date +%T) sifec2=$(st sifec-intranet2_node1_lx0067) sifec3=$(st sifec-intranet3_node1_lx067) load=$($C --command="$O:read-attribute(name=system-load-average)" </dev/null | awk '/result/{print $3}')"
done
