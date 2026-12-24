
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$ IPS="10.116.220.146 10.116.220.111 10.116.220.255 10.116.221.183 10.116.221.63
10.116.220.178 10.116.220.153 10.116.220.110 10.116.221.5 10.116.220.201
10.116.209.102 10.116.220.229 10.116.220.231 10.116.220.233 10.116.221.161
10.116.221.134 10.116.220.119"

for ip in $IPS; do
  echo "== $ip"
  if ! timeout 5 bash -c "</dev/tcp/$ip/22" 2>/dev/null; then
    echo "PORTA 22 INACESSIVEL a partir do $(hostname -s)"
    continue
  fi
  ssh -o ConnectTimeout=5 -o NumberOfPasswordPrompts=1 -o StrictHostKeyChecking=accept-new "$ip" 'bash -s' <<'EOF' || echo "FALHA NO SSH (ver erro acima)"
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
== 10.116.220.146
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.220.111
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.220.255
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.221.183
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.221.63
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.220.178
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.220.153
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.220.110
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.221.5
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.220.201
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.209.102
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.220.229
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.220.231
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.220.233
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.221.161
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.221.134
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
== 10.116.220.119
PORTA 22 INACESSIVEL a partir do cadsvitrlx100
[p585600@cadsvitrlx100 ~]$
