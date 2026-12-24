
[p585600@caddeapllx1501 ~]$
[p585600@caddeapllx1501 ~]$ H=HOST_DO_NFS
getent hosts $H
ip route get $(getent hosts $H | awk '{print $1; exit}')
for p in 2049 111; do timeout 5 bash -c "</dev/tcp/$H/$p" && echo "$p OK" || echo "$p FALHOU"; done
need at least a destination address
bash: linha 1: HOST_DO_NFS: Nome ou serviço desconhecido
bash: linha 1: /dev/tcp/HOST_DO_NFS/2049: Argumento inválido
2049 FALHOU
bash: linha 1: HOST_DO_NFS: Nome ou serviço desconhecido
bash: linha 1: /dev/tcp/HOST_DO_NFS/111: Argumento inválido
111 FALHOU
[p585600@caddeapllx1501 ~]$
[p585600@caddeapllx1501 ~]$
[p585600@caddeapllx1501 ~]$
[p585600@caddeapllx1501 ~]$ H=stgsiopivendasonline.blob.core.windows.net
getent ahostsv4 $H
IP=$(getent ahostsv4 $H | awk '{print $1; exit}')
echo "IP: $IP"
ip route get $IP
for p in 443 2049 111; do timeout 5 bash -c "</dev/tcp/$IP/$p" 2>/dev/null && echo "$p OK" || echo "$p FALHOU"; done
10.244.61.74    STREAM stgsiopivendasonline.privatelink.blob.core.windows.net
10.244.61.74    DGRAM
10.244.61.74    RAW
IP: 10.244.61.74
10.244.61.74 via 10.116.192.1 dev ens192 src 10.116.196.235 uid 10585600
    cache
443 FALHOU
2049 FALHOU
111 FALHOU
[p585600@caddeapllx1501 ~]$
