USUARIO=seu_usuario
IPS="10.116.220.146 10.116.220.111 10.116.220.255 10.116.221.183 10.116.221.63
10.116.220.178 10.116.220.153 10.116.220.110 10.116.221.5 10.116.220.201
10.116.209.102 10.116.220.229 10.116.220.231 10.116.220.233 10.116.221.161
10.116.221.134 10.116.220.119"

for ip in $IPS; do
  echo "== $ip"
  ssh -o ConnectTimeout=5 -o StrictHostKeyChecking=accept-new "$USUARIO@$ip" 'bash -s' <<'EOF' || echo "SEM ACESSO SSH"
hostname
ping -c 2 -W 2 10.116.100.186 >/dev/null 2>&1 && echo "PING OK" || echo "PING FALHOU"
erro=$(LC_ALL=C timeout 5 bash -c '</dev/tcp/10.116.100.186/22100' 2>&1); rc=$?
case $rc in
  0)   echo "22100 OK" ;;
  124) echo "22100 TIMEOUT" ;;
  *)   echo "22100 ERRO: $erro" ;;
esac
EOF
done 2>&1 | tee teste_agsqldes100.txt
