1. Suba os outros três, um por vez

O script espera o SIFEC 3 terminar, só passa para o próximo quando o anterior fica STARTED e para se algum falhar. Pode demorar bastante, então deixe a janela aberta.

bash
H="/host=azure_teste_dr_sbrdeapllx067/server-config="

st() { $C --command="${H}$1:read-attribute(name=status)" </dev/null | awk -F'"' '$2=="result"{print $4}'; }

espera() {
  for i in $(seq 1 40); do
    s=$(st $1); echo "$(date +%T) $1 $s"
    [ "$s" = "STARTED" ] && return 0
    [ "$s" = "FAILED" ] && return 1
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

Se aparecer PAROU, não repita o start e me mande a saída.

2. Valide as URLs

bash
for i in 2 3 4 5; do
  echo "sifec$i: $(curl -sk -m 20 -o /dev/null -w '%{http_code}' https://sifec$i.des.caixa/fec-web/)"
done

200 ou 302 é bom sinal, mas confirme também no navegador, inclusive se o SIFEC 3 continua abrindo.

O que ainda fica pendente

TQS: não está neste domain. Me passe a URL ou a tela de erro para localizarmos o servidor.
sifec-internet: também está em FAILED na mesma VM, mas não foi citado na W.O. Deixe para o final, depois que o 2 a 5 estiverem estáveis.
Causa: ainda não sabemos por que as instâncias falharam, então pode acontecer de novo no próximo restart. Uma possibilidade é a VM não aguentar todas subindo juntas, mas só o log da 067 confirma. Por isso, mantenha com a infra o pedido de confirmação da chave SSH.

Me mande a saída do script e a URL de TQS.
