cd /opt/jboss/jboss-eap/bin
C="./jboss-cli.sh --connect --controller=10.116.88.20:9999"
H="/host=azure_teste_dr_sbrdeapllx067/server-config="
S2=sifec-intranet2_node1_lx0067
st() { $C --command="${H}$1:read-attribute(name=status)" </dev/null | awk -F'"' '$2=="result"{print $4}'; }

sobe() {
  [ "$(st $S2)" = "STARTED" ] || { echo "PARE: SIFEC 2 nao esta no ar"; return 1; }
  $C --command="${H}$1:start" </dev/null
  for i in $(seq 1 20); do
    sleep 30; a=$(st $1); b=$(st $S2)
    echo "$(date +%T) $1=$a | sifec2=$b"
    [ "$b" = "STARTED" ] || { echo "PARE: SIFEC 2 caiu"; return 1; }
    [ "$a" = "STARTED" ] && return 0
    [ "$a" = "FAILED" ] && { echo "$1 FALHOU"; return 0; }
  done
  echo "$1 passou de 10 min em $a"
}

sobe sifec-intranet5_lx0067 && sobe sifec-intranet4_lx067
