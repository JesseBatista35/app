
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$ IPS="10.116.220.146 10.116.220.111 10.116.220.255 10.116.221.183 10.116.221.63
10.116.220.178 10.116.220.153 10.116.220.110 10.116.221.5 10.116.220.201
10.116.209.102 10.116.220.229 10.116.220.231 10.116.220.233 10.116.221.161
10.116.221.134 10.116.220.119"

testa() {
  local e rc
  e=$(LC_ALL=C timeout 2 bash -c "</dev/tcp/$1/$2" 2>&1); rc=$?
  if [ $rc -eq 0 ]; then echo "ABERTA"
  elif [ $rc -eq 124 ]; then echo "timeout"
  elif [[ $e == *refused* ]]; then echo "recusada"
  elif [[ $e == *"No route"* ]]; then echo "sem_rota"
  else echo "erro"; fi
}

{
echo "BANCO 10.116.100.186:22100 a partir do $(hostname -s): $(testa 10.116.100.186 22100)"
for ip in $IPS; do
  nome=$(timeout 3 getent hosts "$ip" | awk '{print $2}')
  ping -c 1 -W 1 "$ip" >/dev/null 2>&1 && p=OK || p=falhou
  linha="$ip nome=${nome:-sem_DNS} ping=$p"
  for porta in 22 3389 445 5985 443; do linha="$linha $porta=$(testa $ip $porta)"; done
  echo "$linha"
done
} | tee identifica_ips.txt
BANCO 10.116.100.186:22100 a partir do cadsvitrlx100: timeout
10.116.220.146 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.220.111 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.220.255 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.221.183 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.221.63 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.220.178 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.220.153 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.220.110 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.221.5 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.220.201 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.209.102 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.220.229 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.220.231 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.220.233 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.221.161 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.221.134 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
10.116.220.119 nome=sem_DNS ping=falhou 22=recusada 3389=recusada 445=timeout 5985=timeout 443=timeout
[p585600@cadsvitrlx100 ~]$
