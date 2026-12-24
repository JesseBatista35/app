H=stgsiopivendasonline.blob.core.windows.net
getent ahostsv4 $H
IP=$(getent ahostsv4 $H | awk '{print $1; exit}')
echo "IP: $IP"
ip route get $IP
for p in 443 2049 111; do timeout 5 bash -c "</dev/tcp/$IP/$p" 2>/dev/null && echo "$p OK" || echo "$p FALHOU"; done
