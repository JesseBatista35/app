cd /opt/jboss/jboss-eap/bin
C="./jboss-cli.sh --connect --controller=10.116.88.20:9999"
H="/host=azure_teste_dr_sbrdeapllx067/server-config="

st() { $C --command="${H}$1:read-attribute(name=status)" </dev/null | awk -F'"' '$2=="result"{print $4}'; }

espera() {
  for i in $(seq 1 40); do
    s=$(st $1); echo "$(date +%T) $1 $s"
    [ "$s" = "STARTED" ] && return 0
    [ "$s" = "FAILED" ] && return 1
    [ -z "$s" ] && { echo "CLI sem resposta"; return 1; }
    sleep 30
  done
  return 1
}

if espera sifec-intranet3_node1_lx067; then
  for n in sifec-intranet2_node1_lx0067 sifec-intranet4_lx067 sifec-intranet5_lx0067; do
    echo "=== Iniciando $n"
    $C --command="${H}$n:start" </dev/null
    espera $n || { echo "PAROU em $n"; break; }
  done
else
  echo "PAROU: sifec-intranet3 nao chegou em STARTED"
fi
